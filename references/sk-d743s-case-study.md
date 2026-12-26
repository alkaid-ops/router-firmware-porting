# SK-D743S 案例与当前对话历史总结

## 设备与目标

- 设备：创维 SK-D743S（ZXIC/Sanechips ZX279128S，双核 ARMv7 Cortex-A9，512 MiB DDR4，Winbond W25N02KV 256 MiB SPI NAND，2 KiB page/128 KiB erase）。
- 原厂：Linux 4.1.25+（Buildroot），U-Boot 2013.04，双 32 MiB 内核槽（`kernel0` @ `0x00200000`，`kernel1` @ `0x02200000`），`others` @ `0x04200000`，`parameter tags` @ `0x04800000`，`wlan` @ `0x05800000`。
- 目标：ImmortalWrt 25.12.2（Linux 6.12.103），OpenWrt-only 6 MTD 布局，自包含 initramfs slot 镜像 + 164 MiB `rootfs_data` UBI/UBIFS overlay；FXS/Asterisk + SIP PBX 分机 2001；不启用 GPON/OMCI/激光/Olt 注册。
- 当前 6 MTD：`u-boot` 2 MiB、`kernel` 64 MiB（合并原 kernel0+kernel1，槽0镜像在前部）、`others` 6 MiB、`parameter_tags` 4 MiB（只读）、`wlan` 4 MiB（只读）、`rootfs_data` 164 MiB。原 `usercfg`+`middleware` 12 MiB 为未映射 gap；原尾六分区 `phoneapp`/`phoneapp1`/`osgi`/`osgi1`/`plugin_data`/`awifi` 擦除合并进 `rootfs_data`。
- 6-MTD 无独立 `kernel1` 分区；原厂槽1原始字节保留在 `kernel` 分区 `+0x2000000`（SHA-256 `c920e70e...`），不再是独立 MTD/回退槽。镜像必须 ≤32 MiB。

## 已完成阶段（截至 2026-12-26）

1. **原厂侦察与备份**：通过早期串口/HTTP 只读采集原厂全分区、整片/OOB 备份（本地私有目录），REA 逆向 U-Boot 槽头、升级工具、Telnet/Web 认证；记录 LED 候选与 GPIO 初始电平。
2. **OpenWrt 移植**：DTS、串口/timer/PL011 修复、SPI NAND/UBI、Ethernet/WiFi（原厂校准只读提取）、USB xHCI；FXS TDM/Si3218x ProSLIC 驱动 `sk-fxs` + Asterisk 23.1 + `chan_en75xx`；PBX 分机 2001 注册；用户实体模拟话机测试通过；凭据仅设备本地 `/etc/asterisk/pjsip-credentials.conf`。
3. **7 MTD → 6 MTD**：commit `adcb90d`（7 MTD，164 MiB UBI），`09268ed`（合并 kernel0+kernel1 为 64 MiB `kernel`，6 MTD）；原厂 kernel1 字节保留在 `+0x2000000`。
4. **原厂恢复**：构造临时恢复 helper 镜像 `sk-d743s-restore-helper.uImage`（原厂分区表、无 rootfs_data、volatile overlay），从备份逐分区 `mtd write` 写回并回读校验，`others` 恢复 `BootImageNum=1`，原厂 V1.1.0 启动成功。
5. **原厂 → 6-MTD 免拆升级（路线 A，2026-12-24）**：原厂 Web 管理员登录 → 开启 LAN Telnet（`tele_sec_tserver_t.gch` + `_SESSION_TOKEN`，`TS_Enable=1/Wan_Enable=0/Lan_Enable=1`）→ Telnet（动态口令 + `su` root）→ 主机 HTTP 上传镜像 → 写原厂 `kernel0` 前 `0xc20000` 字节并回读校验 → 卸载/kill java/擦除原厂尾六分区并全 `0xff` 校验 → 仅改 `others` 偏移 22 `'1'→'0'` → `sync; reboot`。串口确认 U-Boot 选槽、自动 `saveenv`、内核启动与 UBI 自动格式化；恢复过滤后的旧 overlay（配置/固件/PBX 凭据），复验 PBX 2001 Registered、FXS idle、PBX/Asterisk 配置哈希不变。
   - 说明：原厂 factory reset 自身重写 `parameter_tags`/`wlan` 的 JFFS2（哈希由旧值变 `203d7a64...`/`bfc1bce0...`），升级未写这两个分区；出厂 MAC 与 WiFi EEPROM 内容验证一致，原始备份保留。
6. **e-waste 文档与一键工具**：
   - 仓库 https://github.com/alkaid-ops/e-waste ：
     - `8717c82` 初始设备文档；`83f4f09` 6-MTD 布局/升级说明；`3b807ca` 完整刷机教程；`9a17ff5` 一键工具；`065b909` 一条命令傻瓜化；`7f4503f` 澄清 `kernel1` 仅指原厂槽1残留字节；`f906819` 拆分一键刷机与单独手动流程；`9354938` 移除主机 IP 自动配置（依赖 DHCP，无 sudo）；`e0c6c06` 启用并记录验证过的 LuCI Web sysupgrade。
     - 当前文档结构：`FLASHING.zh-CN.md`/`FLASHING.md` 仅前置条件 + 一条命令 `python3 sk-d743s/tools/flash-sk-d743s.py`；`MANUAL.zh-CN.md`/`MANUAL.md` 是另一套手动命令流程（原理/手动命令/恢复/排错）。
     - 一键脚本 `tools/flash-sk-d743s.py`：自动找镜像、自动检测主机 IP（DHCP 即可，不改主机网络；`--host-ip` 可覆盖）、只提示一次 Web 管理员口令、自动推导动态 Telnet 口令/静态回退、开 Telnet、`su` root、只读预检、5 秒倒计时可 Ctrl+C、写 kernel0/回读/卸载擦尾/校验 `others` 单字节/重启；支持 `--dry-run`、`--yes`、环境变量口令；不保存凭据；不写 u-boot/parameter_tags/wlan/usercfg/middleware，也不覆盖 `kernel+0x2000000` 原厂槽1字节。
7. **启用并验证 Web/LuCI 升级（2026-12-25）**：
   - `sk-d743s-port` 代码：移除 `/etc/sk-d743s/allow-sysupgrade` 门控；保留 6-MTD 几何/槽头/uImage CRC/≤32 MiB 校验；单 `kernel` 分区写入 + NAND 回读校验；`BootImageNum` 已为 0 时不重写 `others`；`image/Makefile` 更新 6-MTD 注释。
   - 提交 `1af4055`（`sanechips: enable SK-D743S sysupgrade and LuCI web upgrade`），已推送 `alkaid-ops/immortalwrt` 的 `sk-d743s-port` 分支。
   - 构建产物：槽镜像 12,700,516 B，SHA-256 `74ae8250c283058bbc019db4a13b3b80f2a61df467501f2ed46317423721a7e5`，`sk_slot.py check`: total `0xc1cb64`/uimage `0xc1c984`/uimage_crc `0x687929cf`/header_crc `0x2ec0083b`；填充到 `0xc20000`（12,713,984 B）SHA-256 `1c4b86af360afa114e71d50bc0b37e5cddb5421da91d3f1b9a275bdec05ef9c4`；`sk-d743s-6mtd-sysupgrade.bin` 22,876,441 B，SHA-256 `0e75eb973f487c4946922203e4968f0726bb43f0b0047f86eb61e25ae9b9ccdf`。
   - 先把新镜像手动写入设备 `kernel` 并回读 SHA-256 一致，重启后确认新 platform/sh、`LAYOUT_OK`、PBX/FXS/overlay 正常。
   - **LuCI Web 升级端到端**：登录 `/cgi-bin/luci/` 获取 cookie/sessionid → `/cgi-bin/cgi-upload` 上传 `/tmp/firmware.bin`（size/sha256 与主机一致）→ `/cgi-bin/luci/admin/ubus` 调 `file.exec` 的 `sysupgrade --test` 返回 code 0 → `system.validate_firmware_image` 返回 `valid:true, forceable:true, allow_backup:true, fwtool_signature:true, fwtool_device_match:true` → 同 RPC 执行 `/sbin/sysupgrade /tmp/firmware.bin` → 串口确认 `SK-D743S: writing single kernel partition (12700516 bytes)`、`SK-D743S: kernel written and verified; BootImageNum=0; rebooting` → 重启成功；overlay 标记、Asterisk 配置哈希、PBX 2001、FXS、6-MTD、`LAYOUT_OK`、`BootImageNum=0`、u-boot 哈希 `6a81ca60...` 全部保持正常。
   - 备份目录更新：旧镜像保存为 `sk-d743s-6mtd-prewebupgrade.uImage`；当前 `sk-d743s-6mtd.uImage`、`sk-d743s-6mtd-sysupgrade.bin` 为新版；e-waste 工具期望哈希/尺寸同步更新。
   - 日志：`port-sk-d743s/logs/flash/19*`（构建/手动内核写入/串口）、`20*`（Web 预检/上传/测试/触发/串口）、`21*`（重启后验证）。

8. **FXS FSK Caller ID 时间下发（2026-12-26，多标准实现完成，话机实机自动校时验证通过）**：
   - 需求：通过 SK-D743S FXS 口向飞利浦 HCD1888(31)TSD 话机下发时间。同系列手册确认：FSK 制式来电自动纠正月、日、时、分（年份不变）；同时按用户要求支持主要 FSK 来电显示标准。
   - 实现：UAPI 增加 `EN75XX_VOICE_CAP_CID`/`SEND_CID`/`EN75XX_VOICE_LINEFEED_REVERSE_STANDBY`，CID 结构含 Bell 202 或 V.23、MDMF/SDMF、seizure/mark/tail 位数、linefeed 与 `IGNORE_HOOK`；`sk-fxs` 支持 Bell 202（1200/2200 Hz，stock Si3218x 预设）与 V.23（1300/2100 Hz，Si3219x ETSI 预设）原始位流及 MDMF/SDMF 校验和；`chan_en75xx` 支持 `cid_standard` 预设：`bellcore`（默认，首声 1 s 振铃后 +600 ms）、`etsi`（V.23 铃间）、`etsi_dtas`（振铃前 DT-AS）、`etsi_lrdtas`（反极+DT-AS）、`etsi_rpas`（铃脉冲提示）、`bt`（BT SIN 227）和 `custom`，并可在 `en75xx.conf` 覆盖时序/位数/格式/调制；`en75xx.conf.sample` 已列全选项。
   - 逻辑验证：PCM RX 录波解码确认 Bell 202 MDMF 的 300 交替位 + 180 mark 位 + `80 19 01 08 "12260201" 02 04 "2001" 07 07 "SKD743S" 26`（模 256 和为 0）；V.23 空口录波 575 ms、载波 1300/2100 Hz；SDMF 录波 595 ms；预振铃 DT-AS/反极/RP-AS 时序未在深夜做物理拨测（遵循禁止呼叫要求）。
   - 构建/提交：提交 `33ecce5`（`sanechips: support multi-standard SK-D743S FSK Caller ID`）推送 `sk-d743s-port`；新槽镜像 12,706,628 B SHA-256 `f792a0990d5734f7ae33ddb2484633375a6a3290e6f358fdda32e12a8156366c`，填充 `0xc20000` SHA-256 `63acabae273278960507b09d605f577633a7193a9a17772633d75c594f9177f9`，sysupgrade 22,886,681 B SHA-256 `f4ab7cc1d433812a134415c0ef6e9d3429a32036979dd762607bf88756c724ae`；e-waste `dab9962` + `e83c3ef`。
   - **实机验证（2026-12-26 白天）**：先用热更新模块在 12:41 发起真实来电（默认 `bellcore`：首声 1 s 铃后 +600 ms 发 MDMF），飞利浦 HCD1888(31)TSD 时间自动纠正成功；随后经 SSH `/sbin/sysupgrade /tmp/firmware.bin` 刷入完整 `33ecce5` 镜像（`sysupgrade --test` 通过，串口 `SK-D743S: writing single kernel partition (12706628 bytes)`、`kernel written and verified; BootImageNum=0; rebooting`；重启后 `LAYOUT_OK`、6 MTD、overlay/Asterisk 配置哈希/PBX 2001/FXS 保持，`/rom` 与运行模块哈希一致），12:45 再发起真实来电，用户确认话机时间更新为 12:45。默认 `bellcore` 实机通过；其余 V.23/ETSI/BT/RP-AS/DT-AS/SDMF 预设仅完成 PCM 逻辑验证，尚未逐项实机话机验证；e-waste 文档 `866c464` 已记录。

## 当前状态

- 设备运行 6-MTD OpenWrt：`LAYOUT_OK`，6 分区，`BootImageNum=0x00000000`，overlay 139.9M，Asterisk/chan_en75xx 正常，PBX 2001 Registered，FXS Si3218x idle/0 errors（完整 `33ecce5` 镜像已刷入，`/rom` 与运行模块哈希一致），SSH root（空口令）`<OpenWrt_IP>`。
- Web/LuCI 升级已启用并实测；单 `kernel` 布局无 A/B/bootcount 回退，升级需稳定供电。
- 固件分支 `sk-d743s-port` HEAD `33ecce5` 已推送；e-waste HEAD `866c464` 已推送。
- 本地私有记录（不随公开仓库分发）：`port-sk-d743s/PORT-PLAN.md`（阶段 1–6）、`STOCK-TO-CUSTOM-UPGRADE.md`（路线 A 研究与实机结果）、`sk-d743s-backup/` 全量原厂备份与镜像/blobs。

## 本次对话中解决的问题与教训

- 原厂管理员获取：默认/ factory reset 后 `CMCCAdmin` + 默认口令可用；普通标签用户仅 Right=2；曾用普通用户触发原厂 `devrestoreR` factory reset（会重写 usercfg/plugin_data 及 parameter_tags/wlan JFFS2，必须提前备份）。
- 原厂动态 Telnet 口令覆盖静态 `TS_UPwd`；动态口令可由 WLAN KeyPassphrase + 管理员口令推导（本机实测），失败不要连续试以免锁定。
- 原厂 shell 是 `uid=108(csp)`，需要 `su root`；BusyBox 无 `dd`/`flash_erase`，使用 `mtd_debug`、`busybox head/tail/cmp -l`、`od`。
- 6-MTD 合并后不要再说“不写 kernel1 分区”：6-MTD 中无独立 `kernel1`，只存在保留的原厂槽1字节位于合并 `kernel+0x2000000`。
- Web 升级锁定根因是 `platform.sh` 的 `allow-sysupgrade` 门控；移除后还要用真实 LuCI 上传+ubus RPC+串口/重启验证，不能只跑 `--test`。
- 一键工具不应自动改主机 IP（DHCP 即可，避免 sudo/Linux 依赖）；跨平台只需显式 `--host-ip`，其余走 Python 标准库。
- 教程要拆成一键“前置条件 + 一条命令”和单独的手动流程；用户要求最终必须由用户亲手确认 LED 状态，再写入 DTS/gpio-leds。
- 顺序原则：先 U-Boot TFTP RAM 启动验证 → 写非活动备用槽并切换测试（原厂活动槽保持可回退）→ 通过后才合并分区/擦尾部分区。SK-D743S 实际也是先 TFTP RAM 验证、再写槽0保留原厂槽1，最后才 7-MTD→6-MTD 合并；skill 的第 4 节已按此顺序固化。
- 自动化测试前置权限：测试环境的智能插座控制命令（如本地的 `$PLUG_CMD off|on|status|toggle`）用于冷启动/重启测试；实体映射与 token/凭据只保存在本地私有配置，不写入仓库或公开文档；使用固定 `off` → 5–10 秒 → `on` 流程，禁止在 NAND 擦写/`saveenv`/sysupgrade 中切断电源。skill 第 0 节已加入该前置权限。
- FSK 来电显示要按终端/地区标准选择：Bell 202（Bellcore/中国）通常首声铃后发送，V.23（ETSI/BT）可铃间或振铃前配合 DT-AS/反极/RP-AS；预振铃阶段话机可能施加直流负载（如 BT wetting pulse），不能仅凭瞬时 hook 误判摘机或中止 FSK。
- 一键工具验证状态：原厂→6-MTD 的手动路线 A 已于 2026-12-24 实机验证；但自动化脚本 `flash-sk-d743s.py` 尚未从原厂状态端到端运行一遍（设备当前已运行 OpenWrt）。按 skill 第 9 节交付门禁，发布/宣称“一键原厂直升级已验证”前必须补做真实原厂→自定义→恢复原厂的端到端验证并留日志。
