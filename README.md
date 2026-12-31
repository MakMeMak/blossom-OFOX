# OrangeFox Recovery for Xiaomi blossom (MT6762 / MT6765)

Device tree for building [OrangeFox Recovery](https://orangefox.download/) (fox_12.1)
for the Xiaomi blossom family:

- `dandelion` (Redmi 9A / 9i / 9i Sport / 10A)
- `angelica` (Redmi 9C), `angelican` (Redmi 9C NFC)
- `cattail` (Redmi 9 Activ / 9 India / 9A Sport / 9AT)
- `angelicain` (POCO C3 / C31)

## Layout

| Path | Purpose |
|---|---|
| `BoardConfig.mk` | Board/kernel offsets, partitions, AVB, TWRP/OrangeFox flags |
| `device.mk`, `twrp_blossom.mk` | Product definition (prebuilt kernel, gatekeeper/TEE, fastbootd, props) |
| `vendorsetup.sh` | OrangeFox build flags, Magisk download, automatic patch application |
| `patches/` | Patches applied to `bootable/recovery` at envsetup time |
| `prebuilt/Image.gz` | Kernel image (built from the Nadeko kernel) |
| `prebuilt/dtb/mt6765.dtb` | Device tree blob for the recovery boot image |
| `prebuilt/dtbo.img` | DTBO partition image |
| `recovery/root/` | Recovery ramdisk overlay (fstab, TWRP flags, vendor firmware, TEE/TA, keymaster) |
| `gatekeeper/`, `libshim_beanpod/` | Recovery gatekeeper service + beanpod shim |

## Building

1. Sync an OrangeFox `fox_12.1` source tree (OrangeFox recovery manifest).
2. Clone this repo into `device/xiaomi/blossom`.
3. Build:

```sh
source build/envsetup.sh
lunch twrp_blossom-eng
mka recoveryimage
```

or use the OrangeFox build helper (`fox build` / `fox_12.1` script) which
picks up `vendorsetup.sh` automatically (the recovery patches in `patches/`
are applied to `bootable/recovery` by `vendorsetup.sh`).

The flashable zip is written next to `out/` (e.g. `out/OrangeFox-*.zip`).

## Notes

- The prebuilt kernel `Image.gz` comes from the Nadeko kernel build
  (`out/arch/arm64/boot/Image.gz`); update it if you rebuild the kernel with
  changes that affect recovery (display, touch, storage).
- `vendorsetup.sh` downloads the latest Magisk zip at build time for OrangeFox's
  Magisk helper; remove `download_magisk` if you build offline.
- Partition paths are hardcoded for the MTK `bootdevice/by-name` layout.
