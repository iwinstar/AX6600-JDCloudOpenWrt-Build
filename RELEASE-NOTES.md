eMMC only. Published automatically after build and image checks.

| Variant | Contents |
|---|---|
| **Standard** | For general use |
| **NSS** | Adds Qualcomm NSS/ECM flow acceleration |

### OpenWrt 25.12.7, Standard and NSS

- Standard is built with the official kernel config. `apk add kmod-...` can use the official OpenWrt feed. This does not apply to NSS.
- Added the NSS variant: NSS 11.4 firmware, ECM, Wi-Fi offload, bridge/VLAN/PPPoE.
- OpenWrt 25.12.6 → 25.12.7 (kernel 6.12.112 → 6.12.122), with lots of security fix.
- Updated the LiBwrt NSS/hardware source and nss-packages. Athena LED is unchanged.
- Added HomeProxy with the latest stable official sing-box binary. Proxy traffic handled by sing-box is not NSS accelerated.
- Added block-mount with ext4 support, and ip-full. Enable mount points yourself in LuCI.
- No custom default settings; the firmware defaults are used.
- LuCI uses its stock theme and default language. Argon is removed.
- Removed the web terminal and all USB modem support. Only base USB drivers remain.
- Releases are published by the build workflow. Project text is in English.
- The workflow drops the riscv64 exclusion in luajit to avoid a Kconfig recursion (aarch64 is unaffected).
- Removed the nonexistent `nss_packages` APK URL on NSS. The workflow can build either or both variants, with caching.

### Install

- Upgrade in LuCI with the matching `sysupgrade.bin` and untick **Keep settings**. Do not Force upgrade.
- Firmware default settings apply: LAN `192.168.1.1`, Wi-Fi off, no root password. Connect by cable, set a password, then configure Wi-Fi.
- The Athena LED screen is off until you enable it in LuCI.
- `factory.bin` has not been verified with the modded U-Boot.
- Verify downloads against `SHA256SUMS`. `build-info-*.zip` holds the config, source commits and check results.