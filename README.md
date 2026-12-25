# Router Firmware TTL-LAN Porting (Agent Skill)

Agent skill for porting arbitrary router firmware to OpenWrt/ImmortalWrt through a **TTL UART serial console + LAN port** workflow.

It encodes a staged, gate-driven process:

1. TTL serial recon and boot-log capture
2. LAN baseline collection and complete NAND/MTD backup
3. Boot chain / upgrade mechanism reverse engineering
4. Minimal port with stock partition layout → U-Boot TFTP RAM-boot validation
5. Non-active/standby slot flash test while keeping stock active slot intact
6. Only after those pass: partition merge / UBI `rootfs_data` redesign + first-boot validation
7. Config/peripheral restore and sysupgrade/LuCI Web upgrade verification
8. One-shot host tool spec **plus mandatory end-to-end stock → custom → stock-recovery validation**
9. Smart-plug power-cycle permissions for automated testing (with power-cut safety rules)
10. Mandatory final physical LED confirmation by the user before writing DTS/gpio-leds
11. Delivery, logs, hashes and private back-up hygiene

## Files

- `SKILL.md` — main skill instructions (Chinese; technical terms in English)
- `references/sk-d743s-case-study.md` — real-world Skyworth SK-D743S case study and lessons (sanitized; no credentials/backups)

## Install

Copy or clone this directory into your agent's skills directory. For OpenCode:

```bash
git clone https://github.com/alkaid-ops/router-firmware-porting.git \
  ~/.config/opencode/skills/router-firmware-porting
```

For other compatible skill discovery roots, clone/copy the same directory there so that `SKILL.md` is discoverable.

## Scope / Safety

- Use only on devices you own or are authorized to modify.
- Make a verified full backup before any NAND write.
- Never write bootloader/calibration/identity partitions without a verified offline backup and recovery path.
- Do not arm laser/TX or register with an OLT unless explicitly authorized.
- Credentials, device-specific MAC/SN, SIP/PBX secrets and full backups must stay private.
- The one-shot workflow must be validated end-to-end from a real stock state before claiming it is verified.

## License

MIT — see `LICENSE`.
