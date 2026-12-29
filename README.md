# OpenWrt for JDCloud AX6600

For the **RE-CS-02**, eMMC. The source uses **OpenWrt 25.12.7**, which has not been tested on a router yet.

## Download

[All releases](https://github.com/iwinstar/AX6600-JDCloudOpenWrt-Build/releases). New builds are published as pre-releases.

| Variant | Contents |
|---|---|
| **Standard** | No NSS/ECM flow acceleration; official kernel config, so official kmods can be installed |
| **NSS** | Adds Qualcomm NSS/ECM |

The firmware has HomeProxy (with sing-box), the Athena LED screen and base USB drivers. To use the free eMMC partition (`storage`), enable it in LuCI under System → Mount Points. It has no web terminal or USB modem support.
The older [R5 release](https://github.com/iwinstar/AX6600-JDCloudOpenWrt-Build/releases/tag/v25.12.6-jdcloud-r5) (25.12.6) still includes both.
[Changes and test status](RELEASE-NOTES.md).

## Flash

Upload the matching `*-sysupgrade.bin` in LuCI. Untick **Keep settings** to get all new defaults.
Firmware defaults apply: LAN `192.168.1.1`, Wi-Fi off, no root password. Connect by cable and set a password first.
The Athena LED screen is off until enabled in LuCI.
Check `SHA256SUMS`; do not Force upgrade. Factory images have not been verified with the modded U-Boot.

## Build your own

[Actions → Build and release → Run workflow](https://github.com/iwinstar/AX6600-JDCloudOpenWrt-Build/actions/workflows/openwrt.yml):
choose `standard`, `nss` or `both`. Leave **Clean build** off to use the cache.
Runs are queued, one at a time. A successful run on `main` publishes a pre-release and replaces an existing release with the same tag. Pushes to `main` that change the build inputs also do this.

| File | What it controls |
|---|---|
| [RELEASE-NOTES.md](RELEASE-NOTES.md) | Text of each GitHub release |
| [common.config](config/jdcloud-re-cs-02-common.config) | Shared packages |
| [standard.config](config/jdcloud-re-cs-02-standard.config) | Standard only |
| [nss.config](config/jdcloud-re-cs-02-nss.config) | NSS only |

Standard starts from the official `config.buildinfo` of the release, then adds these files. It builds all kernel modules, so it takes much longer than NSS.
`CONFIG_PACKAGE_name=y` includes a package; `# CONFIG_PACKAGE_name is not set` leaves it out.
Packages outside the feeds need their source added and dependencies checked before building.

## Continuing with another AI

Share the repository link and ask it to read [AGENTS.md](AGENTS.md), the config, the workflow and the release notes.
Say which packages you want and which variant to build.
