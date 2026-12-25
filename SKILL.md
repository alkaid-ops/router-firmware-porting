---
name: Router Firmware TTL-LAN Porting
description: Adapt or port arbitrary router firmware to OpenWrt/ImmortalWrt using a TTL UART serial console plus LAN port access. Covers stock recon, complete NAND/MTD backup, U-Boot/flash-slot reverse engineering, smart-plug power-cycle control for automated testing, TFTP RAM-boot validation and standby-slot flash testing before partition merging, then merged kernel + UBI rootfs_data redesign, DTS/driver bring-up, stock Web/Telnet flashing, recovery helper images, sysupgrade/LuCI Web upgrade verification, a one-shot host tool plus mandatory end-to-end stock-to-custom one-shot validation, and mandatory final physical confirmation of LED states by the user. Use for router firmware porting, TTL/UART serial bring-up, NAND backup, U-Boot/MTD flashing, OpenWrt DTS, web/sysupgrade enablement, or LED GPIO mapping confirmation.
---

# Router Firmware TTL + LAN Porting

把任意路由器从原厂固件适配到 OpenWrt/ImmortalWrt 的可复用流程。核心入口：**TTL 串口（启动日志 + U-Boot + 救援）** 和 **LAN 口（原厂 Web/Telnet/SSH + 文件传输）**。

## 硬性规则（先看）

1. **先只读侦察，后写 flash。** 未完成完整分区备份前不写任何 NAND。
2. **永不写 bootloader / 校准 / 出厂身份分区**，除非已有可验证的离线备份并能通过编程器恢复。
3. **最小写入原则**：优先只写目标内核槽；只改选槽所需的最少字节；保留原厂校准/参数分区只读。
4. **每一步写后回读校验**（SHA-256/CRC/槽头 magic）；校验失败绝不切槽或继续下一步。**先 TFTP RAM 启动验证 → 备用槽刷写测试 → 通过后才合并分区/擦尾部分区。**
5. **U-Boot 没有 bootcount/panic 自动回退**：只有槽头/uImage 校验失败才可能试另一槽；内核 panic/挂起需 TTL 串口救援。首次切槽可能触发单副本 `saveenv`，保持供电稳定。
6. **只使用 OpenWrt/ImmortalWrt**；不开启未授权的激光/TX/OLT 注册。原厂凭据、完整备份、PBX 密码、设备 MAC/SN 不入公开仓库。
7. **最终必须由用户亲手确认 LED 灯状态**（见第 10 节）；未经确认不得把 GPIO 映射写死为已确认。
8. **原厂直升级验证**：发布一键工具/宣称“原厂可直接升级到自定义固件”前，必须用该一键工具从真实原厂状态端到端跑通并保留日志（见第 9 节）；只验证过手动命令或 RAM/本地环境不算完成。
9. **智能插座权限与安全**：开始自动化测试前确认已授权且可用的智能插座控制（`status/on/off/toggle`）；正常测试用 `off` → 等 5–10 秒 → `on` 模拟冷启动；**严禁在 NAND 擦写、槽写入、`saveenv` 或 sysupgrade 进行中切断电源**（除非专门做掉电恢复测试且已有可验证备份/救援）。插座凭据/token 只留本地或环境变量，不进仓库/文档。
10. 对用户回复保持干货：结论、命令、改动、风险；不要堆原理长文。需要原理/手动命令时单独放手动文档，与一键工具分开。

## 0. 测试前置条件与权限（全自动化）

开始前确认以下条件全部具备：

1. **TTL 串口**：USB-TTL 物理接入（GND/TX/RX，不接 VCC），主机可读 `/dev/ttyUSB*` 并抓完整启动日志。
2. **LAN 口**：主机接设备 LAN，DHCP/可达地址，能访问 Web/SSH/Telnet 与传输镜像（HTTP/wget）。
3. **智能插座开关权限**：已授权且可执行远程开关控制的智能插座（提供本地命令/API/环境变量，如 `$PLUG off|on|status|toggle`）；测试前先 `status` 确认设备接在该插座上，冷启动流程固定为 `off` → 等待 5–10 秒放电 → `on`；确认插头/设备对应关系，避免误切其他设备。
4. **串口日志采集权限**：能持续记录 bootloader/U-Boot/内核/重启日志，用于自动化判定启动成功/失败。
5. **构建与产物**：可复现构建目标固件、生成槽镜像/sysupgrade 包并计算 SHA-256/槽头校验。
6. **备份与恢复**：完整原厂备份已在主机私有目录；能通过 helper/TFTP/编程器之一执行原厂恢复。
7. **仓库/记录权限**：可推送固件代码到指定分支、归档日志/哈希。凭据、token、备份、MAC/SN 只在本地私有环境变量/目录。

> 自动化测试通过智能插座做可重复冷启动；但擦写 NAND、首次 `saveenv`、sysupgrade 过程中不得断电，避免损坏风险。需要测掉电恢复时单独标记测试场景并先确认恢复路径可用。

## 1. TTL 串口侦察

- 接线：USB-TTL 只接 **GND/TX/RX**，不要接 VCC；常见 3.3V TTL，常见 `115200 8N1`（以实际启动日志为准，无流控）。
- 主机配置/抓取：
  ```bash
  stty -F /dev/ttyUSB0 115200 cs8 -parenb -cstopb -icanon -echo -ixon -ixoff -crtscts clocal min 1 time 0
  timeout 120 cat /dev/ttyUSB0 | tee serial-boot.log
  ```
- U-Boot：倒计时内发送 CR/Enter 进入 prompt；停住启动并记录完整启动日志（bootheader/secondboot/U-Boot/NAND/partition/kernel cmdline）。
- 交互注意：写命令分短行发送；串口 FIFO 易丢长行；关键操作前后打印 marker；终端回显、ANSI、IAC（Telnet）要清洗。
- 早期串口 root/登录提示可能是进入只读侦察与备份的捷径；记录是否可登录、密码策略、启动后是否被禁用。

## 2. LAN 口与原厂系统基线

- 主机接原厂 LAN 口，DHCP 或同网段静态地址；先找到 Web/LuCI/SSH/Telnet/HTTP 端口。
- 只读采集并归档：
  ```sh
  cat /proc/mtd
  for d in /sys/class/mtd/mtd*; do
    echo "$d $(cat $d/name 2>/dev/null) offset=$(cat $d/offset 2>/dev/null) size=$(cat $d/size 2>/dev/null) erase=$(cat $d/erasesize 2>/dev/null)"
  done
  cat /proc/cmdline
  cat /proc/cpuinfo
  zcat /proc/config.gz 2>/dev/null
  mount; df -h; ps
  busybox --list
  ls -l /dev/mtd* /sys/class/net /sys/class/gpio 2>/dev/null
  ```
- 采集 `/sys/firmware/fdt`（`dtc -I dtb -O dts` 反编译）、PCI/USB、flash 芯片 ID、env、版本块、厂商脚本/init。
- **`/proc/mtd` 编号顺序不等于物理地址顺序**：同时用 sysfs `offset`、FDT 分区节点、备份哈希交叉验证（例如 `parameter_tags`/`others` 的物理偏移）。
- **完整备份**：优先原厂 root/只读通道或 `mtd_debug read`/`nanddump` 导出全部 MTD；含 OOB 更佳。每分区 `sha256sum` 校验，复制到主机离线私有目录；记录分区表与哈希清单。没有备份停止操作。

## 3. 固件/引导链逆向

- 用 REA 或反汇编分析 U-Boot/secondboot、升级程序（如 `fw_flashing`/升级包解析）、Web/Telnet 鉴权、槽头格式。
- 必须确认：
  - 启动介质与 flash 参数、分区物理偏移/大小/擦除块；
  - 内核槽头 magic、总长/ uImage 偏移、CRC32 字段（槽头 CRC、uImage CRC、uImage 头 CRC/数据 CRC）；
  - 选槽变量（例如 `others` 中 `BootImageNum=0x0000000X`）位置与切槽副作用；
  - U-Boot env 位置/副本数量/换槽是否自动 `saveenv`；
  - 是否支持 U-Boot CLI TFTP 启动；是否只扫描固定槽偏移；
  - 原厂升级工具是否有额外擦写副作用，避免使用不可控工具。
- 工具链/ABI：内核版本、软/硬浮点、musl/glibc、设备 DTS compatible、目标架构。

## 4. 先不合并分区：RAM 验证 → 备用槽测试 → 再合并分区

**顺序硬门禁：RAM 启动验证通过前不写持久 flash；备用槽刷写测试通过前不合并分区、不擦原厂尾部分区。** 不要在启动链、驱动、槽头格式还没稳定时先改分区表。

### 4.1 构建最小移植（沿用原厂分区表）

- 先按原厂分区表做最小 OpenWrt/ImmortalWrt target/DTS：优先 TTL 控制台（earlycon + console 时钟/超时）、timer、flash/MTD 只读访问、Ethernet；校准/出厂数据（MAC/SN/WiFi EEPROM）只读分区，不改布局、不合并内核槽、不擦尾部应用分区。
- 镜像仍是原厂槽格式（槽头 magic/长度/CRC + Legacy uImage + 原厂所需 marker/模板字段）；先保证能启动、能读 NAND、能通过 LAN/串口交互。
- 每个产物记录 size/SHA-256/slot check 值；构建后校验槽头和 uImage CRC。

### 4.2 U-Boot TFTP RAM 启动验证（无持久写入）

1. TTL 在 U-Boot 倒计时内发 CR/Enter 进 prompt；只临时设置 `ipaddr/serverip/netmask`，非必要不 `saveenv`。
2. TFTP 加载到 RAM 的安全地址（避开 U-Boot 网络缓冲；如 `0x48008000` 而非 `0x40008000`）并 `bootm <slot+0x1e0>`（或厂商要求的入口）。
3. 在 RAM 环境反复验证：串口日志、内核启动、timer/中断、NAND 只读、Ethernet/DHCP、SSH/LAN 传输、USB/WiFi/外设基础；发现问题就重新编译再 TFTP，**不消耗任何 flash 写入次数**。
4. 可选：同时 TFTP 启动原厂另一槽/备份镜像，确认 rescue 路径和 RAM 启动参数可用。

### 4.3 备用槽（非活动槽）刷写测试

- 先明确槽编号：从启动日志和 `BootImageNum` 判断当前活动槽；**写入非活动槽/备用槽**（例如当前活动为槽1则写槽0，反之亦然；不要想当然把“备用槽”固定叫 slot B）。
- 只写该槽覆盖的块并回读校验（槽头/uImage CRC/SHA-256）；**当前活动原厂槽、u-boot、parameter_tags、wlan 等绝不写**。
- 切选槽字节（如 `others` 偏移 22 单字节）指向备用槽；可用智能插座做多次冷启动（`off`→5–10 秒→`on`）验证切换持久性，重启/冷启动验证：
  - U-Boot 正确加载自定义镜像；
  - 重启两次保持；LAN/SSH/NAND 只读正常；
  - 原厂活动槽哈希不变，必要时可切回原厂槽。
- 失败时：保持/恢复原厂选槽指向原厂槽；U-Boot 没有 panic/挂起回退，只有槽头/CRC 错才会尝试另一槽，卡死需 TTL 进 U-Boot + TFTP 启动 RAM/恢复镜像。
- **这一阶段只证明自定义内核/镜像在真实槽位上可启动；不改分区布局。**

### 4.4 通过后才设计并合并分区

- 只有 4.2 + 4.3 都通过后，才做分区重构：合并内核槽减少 MTD、扩大 `rootfs_data` 做 UBI/UBIFS、处理未映射 gap（例如保留旧配置区不暴露不擦除）。
- 约束：镜像必须留在原厂槽 envelope 内（例如 ≤32 MiB），避免覆盖保留的原厂另一槽原始字节；合并后的命名要准确（例如合并为单 `kernel` 后不再说“写 kernel1 分区”，只说保留的原厂槽 1 字节在合并分区 `+offset`）。
- 擦原厂尾部分区前：先卸载其 JFFS2 挂载、结束占用进程（如 java）、确认 `jffs2_gcd` 退出，擦完逐块/分块回读全 `0xff`；否则首启 preinit 不会自动格式化。
- preinit overlay：明确自动 `ubiformat` 条件（如首 4 字节 `ffffffff` vs `UBI#`）；非空且非 UBI 默认保持 RAM-only；需要时 preinit 手动 `mknod` 动态 UBI 节点；实测 UBI attach、卷、UBIFS 挂载、重启持久化。
- 刷入合并布局镜像并完整复验（分区、overlay、外设、配置恢复、原厂槽1字节校验、恢复 helper）；之后再进入 sysupgrade/Web 升级与一键工具阶段。
- 镜像产物：
  - 独立 slot 镜像（槽头 + 自包含 initramfs uImage）；
  - sysupgrade tar（`CONTROL` + `kernel` 成员；`root` 若不被 U-Boot 挂载仅随包携带）；
  - 固定并记录 size/SHA-256/slot check 输出与备份目录。

## 5. 刷写路径（按风险从低到高）

### 5.1 U-Boot 串口 + TFTP（优先，安全）

1. TTL 在 U-Boot 倒计时内 CR 进 prompt；可只在 RAM 临时设置 `ipaddr/serverip/netmask`，非必要不 `saveenv`。
2. TFTP 下载到 RAM 并 `bootm <slot+0x1e0>` 启动 RAM OpenWrt/恢复 helper；先验证系统可用再写 flash。
3. 确认负载地址避开 U-Boot 网络缓冲（例如加载到 `0x48008000` 而非 `0x40008000`）。
4. helper 镜像可临时改回原厂分区表、不挂 overlay（volatile/RAM），用于恢复原厂全分区。

### 5.2 原厂 Web/Telnet root shell 最小写入（免拆路线 A）

- 原厂 Web 管理员登录（普通用户通常 Right=2，管理员 Right=1）；管理员页需有效 `_SESSION_TOKEN`；页面过期重 GET 刷新 token，不要反复错误尝试触发锁定。
- 开启 LAN Telnet（仅 LAN、关 WAN Telnet）；Telnet 登录可能被平台**动态口令**覆盖静态 `TS_UPwd`；先观察/推导再试，最多 1–2 次。
- 进 shell 后确认 `id`；非 root 用 `su` 提权并校验 `uid=0(root)`。
- 主机上传镜像：临时 `python3 -m http.server <port> --bind 0.0.0.0 --directory <dir>`；设备 `wget -q -O /tmp/img http://<host>:<port>/<file>`；回读 `sha256sum`/size。端口冲突换端口；`wget` 成功也要核对大小/哈希。
- 写入槽 0 仅覆盖镜像块：
  ```sh
  mtd_debug erase /dev/mtdX 0 0x<aligned_len>
  nandwrite -p -s 0 /dev/mtdX /tmp/image-pad.bin
  mtd_debug read /dev/mtdX 0 <len> /tmp/rb.bin
  sha256sum /tmp/rb.bin   # 必须匹配填充镜像
  ```
  原厂 BusyBox 可能无 `dd`、`flash_erase`；用 `mtd_debug`、`nandwrite`、`busybox head/tail/cmp -l`、`od`。`mtd_debug erase` 一次可擦整段；`nandwrite` 输出按块到 `Writing at ...` 正常。
- 首次启动要新 `rootfs_data` 全空时，先卸载旧尾部 JFFS2 挂载（结束占用进程如 java；确认 `jffs2_gcd` 已退出），再擦六个尾部分区；每 2 MiB 回读 SHA-256 全 `0xff`；确认起始字节 `ff ff ff ff`。不要在仍挂载 rw JFFS2 时擦完就 reboot（回写会弄脏）。
- 仅改选槽单字节（如 `others` 偏移 22 `'1'→'0'`）：
  ```sh
  mtd_debug read /dev/mtdY 0 131072 /tmp/o.orig
  busybox head -c 22 /tmp/o.orig > /tmp/o.new
  printf '0' >> /tmp/o.new
  busybox tail -c +24 /tmp/o.orig >> /tmp/o.new
  busybox cmp -l /tmp/o.orig /tmp/o.new   # 只能有 `23 61 60` 一行
  mtd_debug erase /dev/mtdY 0 0x20000
  nandwrite -p -s 0 /dev/mtdY /tmp/o.new
  # 回读 128K，校验 cmp 仍只有一行、字节 22 为 '0'
  sync; reboot
  ```
- 写入校验失败/未改 `others` 前：`BootImageNum` 仍指原厂可启动槽，重启仍回原厂；不要切槽。

### 5.3 原厂 Web 升级包

- 仅在完整解析封装/extent/CRC/签名/副作用路径并隔离验证后使用；否则优先路线 5.1/5.2。

## 6. 首启与恢复验证

- 串口确认：U-Boot 选槽日志、`saveenv` 实际擦写、内核加载、`ubi0 attached`、`good PEBs/bad PEBs`、`mount_root: switching to ubifs overlay`。
- SSH（OpenWrt 默认 root 空口令，立即改密码）：
  ```sh
  cat /proc/mtd
  . /lib/functions.sh; . /lib/upgrade/platform.sh; skd_layout_check && echo LAYOUT_OK   # 板级函数按实际
  head -c 40 /dev/mtd<others> | hexdump -C
  sha256sum /dev/mtd<u-boot>
  dd if=/dev/mtd<kernel> bs=1M skip=32 count=32 2>/dev/null | sha256sum  # 若保留原厂槽1
  hexdump -C -n 4 /dev/mtd<rootfs_data>  # 55 42 49 23
  mount | grep overlay; df -h /overlay
  ```
- 恢复旧 overlay 时过滤旧 tar：不要覆盖新系统 `uci-defaults`/`rc.d` 白化项（BusyBox tar 可能把白化 char 设备存成 hardlink）；只恢复 `etc/asterisk`、`etc/config`、`dropbear`、`init.d`、`lib/firmware` 等需要项；`sync; reboot`。凭据只在设备本地，不进仓库。
- 原厂恢复：需要恢复全部分区（含原厂尾部数据分区），仅切回 `BootImageNum=1` 不完整；使用 helper 镜像/备份写回并逐分区回读校验。

## 7. 启用并验证 sysupgrade / Web 升级

- `platform.sh` 校验：MTD 布局几何 + 擦除块、槽头 magic/长度/CRC、uImage CRC、镜像 ≤槽 envelope；只写单个 `kernel` 分区并 NAND 回读校验；保持 `BootImageNum=0`；若已是 0 不要无谓重写 `others`；`rootfs_data` overlay/配置保留。
- 不要在确认安全前留下永久禁用锁；需要 Web 升级时移除 `allow-sysupgrade` 类门控（或用明确开关），并用真实 Web 路径验证。
- 真实验证 LuCI/Web 升级（不要只跑 `sysupgrade --test`）：
  1. `POST /cgi-bin/luci/`（`luci_username`/`luci_password`）拿 cookie 和页面 `sessionid`。
  2. `POST /cgi-bin/cgi-upload` multipart（`sessionid`、`filename=/tmp/firmware.bin`、`filedata=@<sysupgrade.bin>`），核对返回 sha256sum/size 与设备文件一致。
  3. `POST /cgi-bin/luci/admin/ubus` JSON-RPC 调 `file.exec`，注意参数名是 `params`（不是 `args`）：
     - `/sbin/sysupgrade --test /tmp/firmware.bin` → code 0；
     - `system.validate_firmware_image` → `valid:true, forceable:true, allow_backup:true`；
  4. 同 RPC 调 `/sbin/sysupgrade /tmp/firmware.bin`；串口确认 `writing single kernel partition (...)`, `kernel written and verified; BootImageNum=0; rebooting`；等待重启。
  5. 复验：分区布局、`BootImageNum=0`、u-boot 哈希、原厂槽 1 切片、overlay、标记文件写入持久、Asterisk/PBX/FXS、`LAYOUT_OK`。
- 构建并更新所有引用：新 image/sysupgrade 的 size/SHA-256、padded SHA-256、slot check 值、工具 `KNOWN_IMAGE_SHA256`/`KNOWN_PADDED_SHA256`、文档与备份目录。

## 8. 一键主机工具规范

- 单文件 Python 3 标准库；前置条件 + **一条命令**：
  ```bash
  python3 sk-d743s/tools/flash-sk-d743s.py
  ```
- 不自动改主机网络，依赖 DHCP/原有可达 IP；通过 UDP socket 自动检测本机 IP（`--host-ip` 可显式覆盖，Mac/Windows 手动配好同网段静态 IP 后用 `--host-ip`）。不要求 `sudo`。
- 自动找镜像（CWD/脚本目录/父目录/`SK_IMAGE`），校验槽头/CRC/已知 SHA-256；支持已对齐 pad 文件；`--dry-run` 只校验不碰设备。
- 交互尽量少：只提示一次管理员口令（隐藏输入）；`su` 口令默认复用管理员口令；Telnet 口令可自动由 WLAN KeyPassphrase+管理员口令推导，静态回退；提供 env/参数覆盖：`SK_ADMIN_PASSWORD`、`SK_ROOT_PASSWORD`、`SK_TELNET_PASSWORD`、`--image`、`--host-ip`、`--telnet-password`、`--yes`。
- 只读预检：原厂 MTD 名称/大小/擦除块、槽头 magic、`others` 前缀与 `BootImageNum=1`；全部通过才写；确认计划后 5 秒倒计时可 Ctrl+C 中止（`--yes` 跳过）。
- 不保存任何凭据；失败停在安全点（未改 `others` 不重启到新槽）；清理设备 `/tmp` 大文件；文档区分“一键刷机”与“另一套手动流程”，不要把一键工具写成又臭又长的原理文档。

## 9. 原厂 → 自定义固件：一键工具端到端升级验证（交付门禁）

**目标：证明不是“手动命令能刷”，而是用户照前置条件执行一条工具命令，就能从原厂固件直接进入最终自定义固件。**

### 前置条件
- 前面的 RAM 启动、备用槽写入、分区合并、首启/overlay/外设/配置验证均已通过；最终槽镜像和 sysupgrade 包已构建并记录哈希。
- 主机有一份已验证的完整原厂分区备份和可用的原厂恢复 helper（能被证明可回退）；原厂设备可处于 factory-reset/默认固件状态，或能通过 helper 从备份恢复到该状态。
- 一键工具已更新为最终镜像的期望 SHA-256/尺寸/槽头校验，且不硬编码口令；`--dry-run` 能校验镜像。
- 设备原厂 LAN 口接主机、供电稳定；主机能通过 DHCP/可达 IP 访问原厂 Web/Telnet（不改主机网络）；知道默认/当前管理员口令（或先按原厂流程恢复默认并保留备份）。

### 执行步骤（必须不预先手动刷写）
1. **原厂基线确认**：从 TTL 串口和原厂 Web/shell 记录原厂版本、活动槽/`BootImageNum`、分区表、校准/身份分区；确认完整备份哈希；必要时先执行并记录一次原厂 factory reset（注意它会改写 usercfg/plugin_data 及 parameter_tags/wlan JFFS2，必须已有备份）。
2. **预检工具**：`python3 <tool> --dry-run` 验证最终镜像 SHA-256/slot 头/CRC；再验证错误镜像/错误布局会拒绝且不写 flash（至少人工检查预检日志）。
3. **一条命令直刷**：在**未先手动开启 Telnet、未手动写任何槽**的原厂设备上执行最终命令（无额外参数，或仅按公开前置条件提供镜像路径/管理员口令）：
   ```bash
   python3 sk-d743s/tools/flash-sk-d743s.py
   ```
   工具必须自己完成：Web 管理员登录 → 开 LAN Telnet（关 WAN）→ 动态/静态 Telnet 口令登录 → `su` root → 上传/校验镜像 → 只读预检原厂布局/槽头/`BootImageNum=1` → 写目标槽并回读校验 → 卸载/擦除尾部分区并全 `0xff` 校验 → 仅改 `others` 选槽字节并回读校验 → `sync` 重启。`sudo`/主机 IP 改动不应是必需条件。
4. **串口与首启确认**：抓完整串口日志，确认 U-Boot 选槽/首次 `saveenv`、加载自定义内核、首次启动自动 `ubiformat` 原 `rootfs_data`、`good PEBs/bad PEBs`、`mount_root: switching to ubifs overlay`；失败时工具停在安全点且设备仍可回退原厂。
5. **最终状态验证**：
   - SSH 验证：最终分区布局/数量/偏移、`LAYOUT_OK`、`BootImageNum=0`、u-boot 哈希未变、保留的原厂槽字节、校准/MAC 有效、overlay 可用。
   - 配置/业务（如适用）：恢复既有 overlay 后验证 Asterisk/PBX 注册、FXS/电话、WiFi EEPROM、USB/网络等；凭据仅在设备本地。
   - Web/LuCI 升级入口可用（第 7 节已验证的 sysupgrade 配置未因合并布局回流退）；如适用再记录一次 `--test`/validate 结果。
6. **可逆性验证**：用本地 helper/完整备份实际从最终自定义固件恢复回原厂（至少本轮周期内完成一次全分区恢复并启动原厂）；记录命令、回读哈希、原厂启动结果。只有升不回原厂则不得宣称无损/可回退。
7. **记录与更新**：归档本次一键工具运行的完整日志/串口/哈希/截图/命令输出；把工具、文档、备份目录里的镜像哈希与“已验证”状态更新；移除任何“尚未实机验证”标记。

### 失败/未通过处理
- 任一校验失败：不切槽、不改 `others`、不发布“已验证”；保持原厂可启动，按串口/日志修复后重试。
- 若工具无法自动登录（管理员/动态 Telnet/su 口令不匹配）：先修工具凭据推导/提示或文档前置条件，不要把失败路径算作通过。
- 没有真实原厂设备/没有恢复回原厂的验证：只能标“手动路线已验证，一键工具未端到端验证”，不得写成已验证。

---

## 10. 最后一步：用户亲手确认 LED 状态（强制）

在固件基本启动、网络/SSH 可用后，LED 映射必须按以下流程收尾：

1. **候选收集**：原厂 DTS/init 脚本/GPIO 默认值、面板丝印/照片、未焊空焊盘标注；区分 GPIO LED 与硬件链路 LED（LAN 灯由 PHY/交换芯片控制，不由 GPIO）。
2. **测试前记录**：记录每个候选 GPIO 当前 direction/value/active 电平；一次只测试一个 GPIO，避免同时变化无法对应。
3. **sysfs 逐脚测试**：
   ```sh
   G=<linux-gpio-number>
   cat /sys/class/gpio/gpio$G/value /sys/class/gpio/gpio$G/direction 2>/dev/null
   echo $G > /sys/class/gpio/export
   echo out > /sys/class/gpio/gpio$G/direction
   echo 0 > /sys/class/gpio/gpio$G/value   # 观察面板；再试 echo 1
   ```
   - 常见低电平点亮；记录实际亮/灭与有效电平，不要凭 GPIO 编号猜。
   - 指示灯/硬链接口灯通过实际插拔网线让用户观察；未焊接空焊盘无法用肉眼确认，标注“未确认”，不得猜一一对应。
4. **必须让用户物理确认**：把测试的 GPIO/动作/观察结果发给用户，明确请用户确认“哪一个面板 LED 亮了/灭了、是否为电源/PON/LOS/WiFi/LAN 等”。 **没有用户确认，不写入 DTS/gpio-leds/board.d，不宣称映射完成。**
5. **确认后的收尾**：
   - 记录用户确认的映射（面板标识 ↔ GPIO ↔ active low/high ↔ 初始状态）；
   - 恢复测试前 GPIO 状态，`unexport` 所有测试 GPIO；不清除用户设备的持久 LED 配置除非明确要求；
   - 才把映射写入 DTS `gpio-leds` / board.d / 默认 trigger；未确认项留待确认并文档标注；
   - 若测试期间做过临时配置，恢复并重启复验初始 LED 状态。

## 11. 交付与记录

- 固件源码提交并推送到指定仓库/分支（确认 `origin/<branch>` 与 HEAD 一致）；备份/镜像/overlay 保存私有目录并记录哈希。
- 日志归档：构建日志、串口启动日志、刷写/回读日志、Web 升级请求/响应/串口日志、验证命令输出。
- 文档拆分：一键刷机页只留前置条件 + 一条命令；原理、手动命令、PBX 恢复、回退、排错单独放手动流程文档；所有哈希/尺寸/分区名与实际构建一致；不写凭据/MAC/密钥。
- 清理主机临时 IP/HTTP 服务/编译缓存；`git status` 工作树干净。

## 参考

- 本次 SK-D743S 完整案例与对话历史摘要：`references/sk-d743s-case-study.md`
- 内部项目记录（本地私有）：`port-sk-d743s/PORT-PLAN.md`、`STOCK-TO-CUSTOM-UPGRADE.md`、`logs/flash/15*–21*`、`logs/voip/`
