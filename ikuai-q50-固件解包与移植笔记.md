# iKuai Q50 固件解包与移植笔记（小米 4A V1 / R4A）

小米路由器 4A V1（R4A）目前没有现成的第三方适配版 iKuai 固件，而 iKuai 官方仅针对自家商用机型发布固件。好在硬件方案对得上：Q50 的 `release` 文件中标明了 `EMBED_CPU_TYPE=MT7621`、`EMBED_WIFI_TYPE=MT7603,MT7612`，与 R4A 的 MT7621A + MT7603EN（2.4G）+ MT7612EN（5G）完全一致。

因此，本次移植以 Q50 的 **3.7.20** 固件为底包，解包后按 R4A 的硬件规格进行适配与裁剪，再通过 BREED 刷入。整个过程主要涉及两类核心工作：

1. **空间裁剪**：Q50 配备 32MB 闪存，而 R4A 只有 16MB。Q50 解包出的原始 rootfs（squashfs）就高达 20.7MB，整个闪存根本装不下。必须重新规划分区布局、删减无用功能、压缩静态资源，每一步都要卡着尺寸推进。
2. **功能与行为适配**：Q50 面向商用场景，内置了一整套外置 AP / AC 管理模块，对没有外置 AP 的 R4A 属于冗余；部分被隐藏或精简的页面反而需要恢复。同时，在排查过程中还定位并修复了原厂固件自带的两个 Bug。

> 注：文中的 IP、MAC、SSID、密码均为占位示例，并非真实环境数据。

---

## 1. 硬件规格与分区布局

小米路由器 4A V1（R4A）硬件配置如下：

| 项目 | 规格 |
| --- | --- |
| SoC | MT7621A（MIPS32R2，双核四线程） |
| 2.4G WiFi | MT7603EN（PCI `14c3:7603`） |
| 5G WiFi | MT7612EN（PCI `14c3:7662`） |
| 闪存 | 16MB SPI NOR |
| 内存 | 128MB |
| 引导 | BREED |

源固件为 iKuai Q50（3.7.20，32MB 闪存），采用 Linux 5.10.x SMP 内核，WiFi 走开源 `mt76` 驱动栈 + `mac80211/cfg80211`。由于两者在闪存容量、分区表和射频布局上均存在差异，无法直接刷入，必须重排分区表、调整 DTS 双 WiFi 节点并重新核对驱动与地址映射。

> **刷机前注意**：R4A 存在硬件修订版差异。早期版本 5G 芯片为 **MT7612EN**，后期修订版更换为 **MT7613BEN**（PCI `14c3:7613`），两者使用的驱动不同。

### 分区表

从 R4A 的 DTB `reg` 属性中可读取出 4 个核心分区：

| 分区 | 起始偏移 | 大小 | 说明 |
| --- | --- | --- | --- |
| Factory | `0x040000` | `0x010000` | 无线校准与出厂数据，严禁覆盖 |
| kernel | `0x050000` | `0x380000` | uImage（LZMA 内核 + 尾部数据） |
| rootfs | `0x3D0000` | `0xA30000` | squashfs（xz 压缩），硬上限 `10,682,368` B |
| cfg | `0xE00000` | `0x200000` | JFFS2 配置区（2 MiB） |

待刷入的镜像从 `0x050000` 一直延伸至 Flash 末尾，总长度为 `0xFB0000`（`16,449,536` B）。由于不包含前部的 bootloader 和 Factory，镜像文件比整片 16MB Flash 少 `0x50000`。

```text
0x000000  ┌─ bootloader（不在镜像中）
0x040000  ├─ [Factory 预留，严禁覆盖]
0x050000  ├─ uImage（64B 头 + LZMA kernel）
 ...      │
0x3D0000  ├─ squashfs（xz）
 ...      │
0xE00000  ├─ JFFS2 配置区（2 MiB）
0x1000000 └─ flash 末尾
```

Factory 分区保存着每台设备独一无二的无线校准参数，一旦丢失无法恢复，因此绝对不能打包进分发镜像或被刷机覆盖。

判断打包后的 `squashfs` 是否能塞进分区，可读取 superblock 偏移 40 处的 `bytes_used`（小端 `u64`）：

```python
import struct

hdr = open("root.sqfs", "rb").read(64)
bytes_used = struct.unpack_from("<Q", hdr, 40)[0]  # 不含 padding 的真实占用
```

只要满足 `bytes_used <= 0xA30000` 即可写入，差值即为剩余可用空间。

---

## 2. 固件解包

1. **解析 uImage**：magic 为 `0x27051956`，读取 64 字节头部，获取数据段长度、加载地址与入口地址。
2. **解压内核**：数据段为 LZMA 流，使用 `lzma -d` 或 Python 的 `lzma` 模块解压。
3. **提取 DTB**：DTB 位于解压产物尾部，magic 为 `0xd00dfeed`，按其 `totalsize` 字段截取。
4. **展开 rootfs**：rootfs 位于 `0x3D0000`，squashfs 的 magic 为 `hsqs`，用 `unsquashfs` 解包。
5. **交叉检查**：最后用 `binwalk` 扫描一遍，确认没有遗漏其他内嵌段。

```python
import struct, lzma

img = open("firmware.bin", "rb").read()
uimg = img[0x50000:0x50000 + 0x380000]
hdr = struct.unpack(">4s4LLLLL4sL", uimg[:32])  # 简化示例，完整字段顺序见 U-Boot 规范
kdata = uimg[64:64 + hdr[4]]
open("vmlinux.bin", "wb").write(lzma.decompress(kdata))
```

```bash
unsquashfs -d root root.sqfs
```

---

## 3. 根文件系统结构与运行机制

```text
/usr/ikuai/
  function/     功能入口层：func_api.sh + 指向 ../script/*.sh 的软链
  script/       各功能的 shell 实现（<func_name>.sh）
  include/      公共函数库（参数校验、sqlite 封装、WiFi 相关）
  www/          前端资源：webpack 产物 + JSON 配置 + i18n
```

iKuai 管理界面的后端本质上是一组 shell 脚本：前端点击操作后，后端调用对应脚本的指定 action。

### 3.1 `func_api.sh`：统一功能入口

```bash
func_api.sh <func_name> <action> [k=v ...]
```

调用要求 `/usr/ikuai/function/<func_name>` 存在（通常为指向 `../script/<func_name>.sh` 的软链）。若不存在，会直接返回：

```json
{"Result":30002,"ErrMsg":"Not found funcname(xxx)"}
```

**传参注意**：多个 `k=v` 参数必须用**空格**分隔，作为独立参数传入：

```bash
# 正确写法
./func_api.sh wls_black add 'enabled=yes' 'mode=0' 'lmac=00:11:22:33:44:55' ...
```

若使用逗号或分号拼接参数，会触发 `{"Result":30001,"ErrMsg":"错误: ...非法字符: ;"}`。参数值内部自带的逗号不受影响（例如 `TYPE=data,total` 仍视为同一个参数的值）。

接口统一返回 `{"Result":...,"ErrMsg":...,"Data":{...}}`，常见状态码如下：

| 返回码 | 含义 |
| --- | --- |
| `30000` | 执行成功 |
| `30001` | 添加失败或参数错误 |
| `30002` | 模块不存在（`Not found funcname`）或动作非法（`invalid action`） |
| `30006` | `show` 的 `TYPE` 参数不可识别 |

脚本中以下划线 `_` 开头的函数为内部私有函数（如 `__show_data`、`__exec_rule_add`），对外暴露的通常是 `show` / `add` / `del` / `up` / `down` / `save` 等 action。

### 3.2 菜单与隐藏机制

| 层级 | 路径 | 说明 |
| --- | --- | --- |
| 静态菜单 | `/usr/ikuai/www/json/menu.json` | 树形 JSON，节点含 `label` / `func_name` / `linkTo` |
| 动态菜单 | `/usr/ikuai/www/dynamic/menu/<group_id>.json` | OpenResty 运行时生成，按权限组裁剪 |
| 隐藏清单 | `/etc/function_hide` | 每行一个 `func_name` |

裁剪逻辑位于 `webman.lua` 初始化阶段：

```lua
if not func_hide[t.func_name]
   and funcore_config[t.func_name] ~= "0"
   and CheckFuncnamePerm(group_conf, t.func_name, Permission.IS_R) then
    -- 保留该菜单项
end
```

`func_hide` 即黑名单，列在其中的功能不会出现在菜单里。修改 `/etc/function_hide` 后，必须重载 Nginx/OpenResty 以触发动态菜单重建：

```bash
/usr/sbin/nginx -s reload   # 或 kill -HUP <openresty master pid>
```

前端实际读取的是 `/json/menu.json` 与动态菜单的合并结果，页面路由定义在 webpack 的 app chunk 中并按 `name → chunk` 懒加载。手动修改前端 JS 时注意 chunk 文件带 hash 命名，避免改错文件。

### 3.3 多语言（i18n）

词条文件位于 `/usr/ikuai/www/static/i18n/{zh-CN,zh-TW,en-US}.json`，菜单文案键位于 `left-menu` 下（如 `left-menu.ac-setting.ac-setting`）。

修改时建议使用**定点字符串替换**，不要用 `json.load` + `json.dumps` 整体重写：

```python
src = open(p).read()
src = src.replace('"ac-setting": "AC管理"', '"ac-setting": "无线管理"')
src = src.replace('"ac-management": "AC管理"', '"ac-management": "无线管理"')
```

原因在于三个语言文件的原始缩进并不统一（中文 4 空格、英文 TAB、冒号后带空格）。整体序列化会引入两百多行无关的格式差异，既淹没真实改动，也可能导致文件体积无端增减几十 KB。此外，个别词条里的 `\r\n` 是为适配菜单宽度刻意加的换行，不要误当 Bug 删掉。

### 3.4 内存库 `iktimerc` 与持久化库 `config.db`

系统的数据分为两套：

* **内存数据库**：由 `iktimerd` 维护，`iktimerc` 是 Lua 编写的命令行客户端，语法接近 SQLite。典型表为 `ac_online_user`（无线终端在线表），包含 `mac`、`ssid`、`frequencies`、`signal`、`is_local_wifi`、`apmac`、`bssid`、`total_up` 等字段。

  ```bash
  iktimerc 'select count() from ac_online_user'
  iktimerc '.json; select * from ac_online_user'  # 加 .json; 前缀以 JSON 格式输出
  ```
* **持久化配置**：保存在 `/etc/mnt/ikuai/config.db`（标准 SQLite 数据库，可用 `sqlite3` 直接查询）。

排查查不到数据时，先确认目标数据的归属：在线状态在内存库，配置规则在 `config.db`。

### 3.5 `hostapd` 原厂私有扩展

无线配置生成于 `/var/run/hostapd-phy0.conf`（2.4G）和 `/var/run/hostapd-phy1.conf`（5G），其中包含原厂私有选项：

```ini
ikprobe=/tmp/iktmp/probe_manager.conf
ikmacacl=/tmp/iktmp/wireless_mac_filter
ikpsk_enable=0
```

`ikmacacl` 规则文件以 `[Start]` 分段：

```text
[Start]
<ssid> <B|W> <星期hex> <时间段> [apmac]
<mac1>
<mac2>
```

| 字段 | 含义 |
| --- | --- |
| `ssid` | 精确的 SSID 字符串（详见 8.2） |
| `B / W` | `B` = 黑名单，`W` = 白名单 |
| `星期hex` | 位图表示，`1234567` → Σ2^(i-1) = `0x7F`（每天） |
| `时间段` | `HH:MM-HH:MM` |
| `apmac` | 留空表示本地 WiFi；填写值表示对应外置 AP |

规则文件更新后，通过写入 `/var/run/hostapd-macacl-event` 触发重载（`hostapd` 使用 `inotify` 监听 `IN_CLOSE_WRITE` 事件）。该文件由 `wls_black.sh` 中的 `__create_rule_file` 生成，**仅在写库类 action（`add`/`del`/`up`/`down`）时重建**，`show` 只读不触发。

这部分无公开文档，上述通配行为与重载时机均为实测反推所得。

---

## 4. 固件重打包

### 4.1 打包 squashfs

```bash
mksquashfs root root.sqfs -noappend -comp xz -b 1M -processors 4 \
  -force-uid 0 -force-gid 0
```

* 块大小使用 `-b 1M`（不要用 `128K`，老内核与解压侧可能存在兼容问题）。
* 如需构建可复现镜像，可补充 `-all-time` / `-mkfs-time` 固定时间戳。
* 打包完成后立即校验 `bytes_used <= 0xA30000`。

### 4.2 处理 uImage 与 DTB

修改内核或 DTB 后，必须重算 uImage 头部的两个校验值：`hcrc`（头部 CRC）与 `dcrc`（数据段 CRC）。DTB 常见的修改点包括：

* `reg` 属性中的分区偏移与长度
* `bootargs` 中的 rootfs 位置
* 适配 BREED 的加载约定

校验时确保 magic、`ih_size` 正确，`lzma.decompress` 可正常解压，且 DTB 的 `reg` 与最终镜像拼接偏移严格一致。

### 4.3 生成配置区与镜像拼接

使用 `mkfs.jffs2` 生成 2MB 的配置区（SPI NOR 需带 cleanmarker，按默认参数生成并核对数量与间隔），随后按分区顺序拼接镜像：

```text
0x050000  uImage（0xFF 补齐至 0x3D0000）
0x3D0000  squashfs（0xFF 补齐至 0xE00000）
0xE00000  JFFS2 配置区（0x200000）
          总长度 = 0xFB0000
```

### 4.4 发布前校验清单

* \[ \] `squashfs` magic 为 `hsqs`，且 `bytes_used` 未超出分区上限
* \[ \] uImage 头部与数据段 CRC 正确，LZMA 可正常解压
* \[ \] DTB 的 `reg` 定义与镜像实际拼接偏移一致
* \[ \] Factory 分区（`0x040000`）未被包含或改动
* \[ \] 最终镜像总长度等于 `0xFB0000`
* \[ \] 计算并记录全量 SHA-256 校验值

---

## 5. 16MB 空间裁剪策略

R4A 的 rootfs 上限约 10MB，裁剪原则是**先动不影响核心功能的部分，最后才裁功能**：

| 裁剪手段 | 预计收益 |
| --- | --- |
| 将协议识别库（`libproto.gz` 类）替换为最小空包 | \~750 KB |
| 静态资源瘦身：16 个 SVG 替换为 41B 占位图、清空 fonts 目录、删除多余 favicon | \~150 KB |
| 移除无用的 PPP 模块 | \~30 KB |
| 在 `menu.json` 删除节点并在 `/etc/function_hide` 隐藏 | KB 级 |

实操提示：

* 批量替换 SVG 前先建立「原文件 → 占位文件」映射表，防止引用断链。
* `fonts` 目录中的 CJK 字体占用极大，若界面可接受系统字体回退，清空该目录性价比最高。
* 每完成一步裁剪都重新执行 `mksquashfs` 查看体积变化，并保留基线 MD5。

---

## 6. 硬件差异适配（DTS 与驱动）

### 6.1 Flash 与分区差异

| 项目 | Q50 | R4A |
| --- | --- | --- |
| 闪存容量 | 32 MiB | 16 MiB |
| 分区数量 | 7（boot / config / factory / firmware / panic_oops / ikuai_cfg / ikuai_log） | 7（all / boot / config / factory / firmware / rootfs / ikuai_cfg） |
| 内核区 `firmware` | `0x1bb0000`（28.3 MB） | `0x380000`（3.5 MB） |
| 配置区 `ikuai_cfg` | `0x2e0000`（2.9 MB） | `0x200000`（2 MB） |
| 根分区 | 与 kernel 合并 | 独立 `rootfs`，`0xA30000` |

这是必须瘦身的根本原因：Q50 原始 `squashfs` 高达 20.7MB，无法直接放入 R4A 的 10 MiB rootfs 分区。

另外有一个容易踩的坑：`ikuai_cfg` 在 Q50 中是 2.9MB，初期若按 1MB 打包，`config.db`（1.05MB 模板）会被截断成 malformed 数据库，表现为能正常登录但修改密码卡死。最终将配置区定为 2MB，并把数据库的 `PRAGMA page_size` 调整为 `1024`（体积从 1072KB 降至 412KB）。

### 6.2 DTS 双 WiFi 节点配置

Q50 的源 DTS 仅在 `pcie@1,0` 下声明了一个 WiFi 节点：

```dts
pcie@1,0 -> wifi@0,0
    compatible = "mediatek,mt76"
    mediatek,mtd-eeprom = <0x10 0x00>    // eeprom 偏移 0
    dbdc { mtd-mac-address = <0x10 0xe000>; }
```

R4A 配备两颗独立射频芯片，DTS 中必须拆分为**两个节点**：

```dts
pcie@0,0 -> wifi@0,0   mediatek,mtd-eeprom = <0x10 0x8000>   // 5G，eeprom 偏移 0x8000
pcie@1,0 -> wifi@0,0   mediatek,mtd-eeprom = <0x10 0x00>     // 2.4G，eeprom 偏移 0x00
```

若未修改，实测会出现两个问题：

1. 5G 无驱动（内核不知道该 PCIe 设备下挂有无线芯片）。
2. 2.4G 校准错位（两个射频共用同一偏移，读出错误数据）。

同时需修正 MAC 地址偏移为 `<0x10 0xe000>` 和 `<0x10 0xe006>`（对应 Factory 中的 D0/D1）。Factory 内 EEPROM 的 2.4G 块位于 `0x0000`（magic `03 76 01 02`），5G 块位于 `0x8000`（magic `62 76 01 00`），这正是两节点偏移不同的原因。

### 6.3 驱动现状

当前内核版本为 `5.10.194`，模块目录 `lib/modules/5.10.194/` 中包含以下 WiFi 相关 `.ko`：

| 模块 | 作用 |
| --- | --- |
| `mt76.ko` | 公共核心层 |
| `mt7603e.ko` | 2.4G（MT7603E） |
| `mt76x2e.ko` | 5G（MT7612E / MT76x2） |
| `mt76x2-common.ko`、`mt76x02-lib.ko` | 5G 配套库 |
| `mt76-connac-lib.ko` | 新一代芯片公共层（包内存在，当前未用到） |
| `mac80211.ko`、`cfg80211.ko` | mac80211 无线协议栈 |

这些模块的 `vermagic` 为 `5.10.194 SMP mod_unload MIPS32_R2 32BIT`，编译自 `mt76-2023-03-01-c32d6d84`（OpenWrt `mipsel_24kc` 工具链）。通过 `readelf -SW` 未发现 `__versions` 段，说明内核未开启 `CONFIG_MODVERSIONS`——替换模块时不校验符号 CRC，只要 `vermagic` 一致且符号能解析即可加载。

移植过程中保留了完整的 `mt76` 驱动栈，仅移除了 10 个 USB/蓝牙相关模块（`asix`、`ax88179_178a`、`cdc_ether`、`ipheth`、`option`、`r8152`、`rndis_host`、`usb_wwan`、`usbserial`、`batman-adv`），模块总数从 41 个精简至 31 个。

### 6.4 适配 MT7613BEN 修订版的思路

后期修订版 R4A 将 5G 芯片换为 **MT7613BEN**（PCI `14c3:7613`），其在 `mt76` 中归 `mt7615e` 驱动管理。由于 Q50 固件不含 `mt7615e.ko`，可按成本从低到高考虑四种方案：

1. 获取同 `mt76` 版本的 OpenWrt `kmod-mt7615e`，提取 `.ko` 后通过二进制等长替换将 `vermagic` 改为 `5.10.194`。
2. 从同代、同厂商固件中提取，天然匹配 `vermagic`。
3. 修改 `.ko` 内 `.rodata` 的 PCI ID 表（较脆弱）。
4. 使用 OpenWrt SDK（`mt7621` / `mipsel_24kc`）自行编译 `mt76`。

此外，mt7615 系列还需在 `/lib/firmware/` 中放入 `mt7615_n9.bin` 与 `mt7615_rom_patch.bin`，且 LED GPIO 映射不同，DTS 需同步调整。完成后可用 `dmesg | grep -i mt76` 验证 PCI 枚举、驱动绑定与固件加载情况。

---

## 7. 调试速查

| 故障现象 | 优先排查点 |
| --- | --- |
| 页面报 `Not found funcname(x)` | 检查 `/usr/ikuai/function/` 下是否存在对应软链或脚本 |
| 菜单缺失条目 | 检查 `/etc/function_hide`；修改后是否执行 `nginx -s reload` |
| 修改 i18n 未生效 | 强刷浏览器缓存；检查 JSON 语法是否损坏 |
| 规则类功能不生效 | 规则文件是否重建（仅写库 action 触发）；是否写入 event 触发 hostapd 重载 |
| 无线终端列表为空 | 数据在内存库 `ac_online_user`，不在 `config.db` |
| 上传的二进制文件损坏 | 切勿用 `cat` 走文本通道（UTF-8 解码会破坏字节）；改用 base64 分块传输再 `base64 -d` |
| 脚本体积仅 78 字节 | 属于被裁剪的占位桩：`echo "Feature omitted ..." >&2` |

常用诊断命令：

```bash
# 查看内核识别与驱动日志
dmesg | grep -iE 'mt76|pci|7613'

# 查询在线无线终端（内存库）
iktimerc 'select mac,frequencies,ssid from ac_online_user'

# 查看无线侧 STA 状态
iw dev <ifname> station dump

# 查看当前生效的 hostapd 配置
cat /var/run/hostapd-phy0.conf

# 查看功能入口对应的实际脚本
readlink -f /usr/ikuai/function/<func_name>
```

---

## 8. 原厂固件的两个 Bug 与修复

### 8.1 无线终端 VLAN 页面 SSID 下拉列表为空

* **现象**：在 VLAN 页面添加规则时，SSID 下拉框只有「全部」选项。
* **根因**：`wls_mvlan.sh` 的 `__show_ssidlist` 只读取 `/tmp/iktmp/cache/ssid_cache`，但该文件并不存在。实际上 `wifi.sh` 的 `__create_ssid_cache()` 生成的是 `ssid_cache_self`（本地 WiFi 全部 SSID），另一路 `__create_wifi_ssid_cache()` 生成的才是 `ssid_cache_wifi`。同目录的 `wls_black.sh` 同时读取了两者，因此正常；`wls_mvlan.sh` 漏掉了 `ssid_cache_self`。
* **修复**：在 `wls_mvlan.sh` 中补上对 `ssid_cache_self` 的读取，接口即可从 `ssidlist:[]` 恢复为返回真实 SSID 列表。

### 8.2 黑白名单选择「全部 SSID」时不生效

* **现象**：黑白名单规则中，SSID 选「全部」不生效，手动勾选两个具体 SSID 则生效。
* **根因**：`__exec_rule_add` 将「全部」转换成了通配符 `*`：

  ```bash
  [ "$ssid" = "ALL" ] && ssid='*'
  ```

  但 `hostapd` 的 `ikmacacl` 解析器要求第一列必须是**精确的 SSID 名称**，`*` 会被当作字面字符串进行比对，导致永远无法匹配。
* **修复**：当 `lssid=ALL` 时，读取缓存中的真实 SSID 并逐个展开，为每个 SSID 分别生成一段 `[Start]` 规则：

  ```bash
  local __ssid_list__
  if [ "$lssid" = "ALL" ]; then
      if [ -f /tmp/iktmp/cache/ssid_cache_self ]; then
          __ssid_list__=$(cat /tmp/iktmp/cache/ssid_cache_self | tr '\n' ' ')
      fi
      if [ -f /tmp/iktmp/cache/ssid_cache ]; then
          __ssid_list__+=" $(cat /tmp/iktmp/cache/ssid_cache | tr '\n' ' ')"
      fi
      [ -z "$__ssid_list__" ] && __ssid_list__="$lssid"
  else
      __ssid_list__=${lssid//,/ }
  fi
  
  for ssid in $__ssid_list__; do
      [ "$ssid" = "ALL" ] && continue
      echo "[Start]" >> $rule_file_tmp
      echo "$ssid $action $weekdays $time_ranges $lap" >> $rule_file_tmp
      echo "${lmac//,/$LINE_N}" >> $rule_file_tmp
  done
  ```

  修复后，`lssid=ALL` 会为每个 SSID 各生成一条规则，效果与手动勾选全部 SSID 一致。`wls_mvlan.sh` 中存在同一份复制粘贴的实现，需同步修复。

> 这两个问题都是通过将异常的 `wls_mvlan.sh` 与正常的 `wls_black.sh` 逐段 diff 定位到的；私有 `hostapd` 扩展的具体行为则通过构造最小规则文件、触发 reload 并观察终端是否掉线反推验证。

---

## 9. 速查卡片

```text
# 解包
squashfs bytes_used:  superblock 偏移 40, u64 LE
unsquashfs -d root root.sqfs
uImage: magic 0x27051956 (64B 头), LZMA 负载
DTB:    magic 0xd00dfeed

# 目录与数据库
/usr/ikuai/function/<func>  → ../script/<func>.sh
/usr/ikuai/script/*.sh      功能实现脚本
/etc/function_hide          每行一个 func_name（隐藏菜单）
/usr/ikuai/www/dynamic/menu/*.json   运行时生成，需 nginx -s reload 重建
/usr/ikuai/www/static/i18n/{zh-CN,zh-TW,en-US}.json   i18n（定点替换，勿整体重写）
iktimerc 'select ... from ac_online_user'   在线无线终端（内存库）
/etc/mnt/ikuai/config.db                    持久化配置（sqlite3）

# 重打包
mksquashfs root root.sqfs -noappend -comp xz -b 1M -force-uid 0 -force-gid 0
# rootfs 上限 0xA30000 = 10,682,368 B
# 拼接: 0x3D0000 起 squashfs, 0xE00000 起 2MiB JFFS2, 总长 0xFB0000

# 触发 hostapd 规则重载
echo 1 > /var/run/hostapd-macacl-event      # inotify(IN_CLOSE_WRITE)
```

| 术语 | 解释 |
| --- | --- |
| uImage | U-Boot 镜像格式，含 64 字节头与 CRC 校验 |
| DTB / FDT | 设备树二进制文件，用于向内核描述硬件布局 |
| squashfs | 只读压缩文件系统，实际大小记录在 `bytes_used` |
| JFFS2 | 适用于 NOR Flash 的日志型文件系统，带 cleanmarker |
| vermagic | 内核模块版本戳，包含内核版本与架构信息 |
| ikmacacl | 原厂 `hostapd` 的 MAC 访问控制扩展，规则按 `[Start]` 分段 |
| i18n | 多语言字典配置 |