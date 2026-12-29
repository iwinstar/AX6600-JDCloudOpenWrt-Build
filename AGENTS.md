# JDCloud AX6600: continuation guide

- Only device: JDCloud RE-CS-02, qualcommax/ipq60xx, eMMC; modded U-Boot. No UART.
- Base is OpenWrt 25.12.7 (not tested on a router). Two variants, Standard and NSS, using APK. The R5 release is still 25.12.6.
- Read README.md and RELEASE-NOTES.md before editing. RELEASE-NOTES.md is used as the GitHub release body and records what was verified on hardware.
- Main workflow: .github/workflows/openwrt.yml. It joins the common config with the variant config, builds, checks and publishes a pre-release from main.
- scripts/stage-nss.py layers the pinned hardware/NSS source onto the stable base. Do not change sources, drivers or kernel outside the request.
- Standard starts from the official config.buildinfo so that its vermagic equals the official one; the build fails if the official kmods feed for it is missing. Do not add kernel options to Standard or common.config that change the kernel config.
- No custom default settings: the firmware defaults are used. Do not add files/ or uci-defaults unless asked. block-mount is installed; mounts are enabled by hand.
- The Athena LED binary hash is not pinned or checked (owner request).
- A release with the same tag is deleted and recreated; workflow runs are queued.
- Shared packages: config/jdcloud-re-cs-02-common.config; Standard and NSS each have their own file.
- Software Flow Offloading was enabled by hand in an earlier test: lower CPU0 load, no proven throughput gain. It is not an image default.
- NSS offload of Ethernet WAN was seen on an earlier NSS build; not retested on 25.12.7.
- The owner no longer uses the RM502Q-AE. Do not add USB modem drivers, dialers or tools unless asked.
- HomeProxy comes from immortalwrt/homeproxy; sing-box is the latest stable SagerNet release binary (package/sing-box), not compiled and not from the feed.
- Keep the image/FIT/F2FS/LED/APK checks in the workflow. Factory images are unverified with the modded U-Boot; normal upgrades use sysupgrade.
- Use caches when suitable; do not default to clean builds. A successful build or release is separate from a router test.
- Keep README and release text short, in plain English. State changes and known limits accurately.
