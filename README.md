# Redmi AC2100 LEDE firmware

This repository builds firmware for the Xiaomi Redmi Router AC2100 from the
latest `master` branch of [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede).
It targets only `ramips/mt7621` device profile
`xiaomi_redmi-router-ac2100`.

The build applies a small MT7621 Ethernet-driver fix so PHY mode is read from
the MAC device-tree node, where `phy-mode` is defined. The patch is checked
against the upstream source before it is applied; if upstream changes the
driver, the build fails rather than silently publishing an unpatched image.

## Build

In GitHub, open **Actions**, select **Build Redmi AC2100 firmware**, and choose
**Run workflow**. The build runs manually and does not require repository
secrets.

On success, download the `redmi-ac2100-*` artifact from that workflow run. It
contains all firmware images generated for the device profile, checksums, the
upstream source revision, and build metadata. GitHub retains the artifact for
the repository's configured Actions retention period.

## Flashing

The device profile includes separate NAND images such as `kernel1.bin` and
`rootfs0.bin`. Use only the image or images that match the router's current
firmware and documented upgrade/recovery procedure. Verify downloaded files
with `sha256sums.txt` before flashing. Flashing an image for a different model
or using the wrong upgrade path can make the router unbootable.

The build adds the standard `luci-light` collection for the English-language
web interface, including basic firewall controls, PPP support, and the
Bootstrap theme. It does not add optional applications such as proxy or
ad-blocking tools.
