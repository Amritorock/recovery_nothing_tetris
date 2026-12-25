# OrangeFox Recovery for Nothing CMF Phone 1 (Tetris)

## Build
Use the *Build Recovery* workflow (Actions tab), or in an OrangeFox 16.0 source tree with this repository at `device/nothing/Tetris`:

```bash
for p in device/nothing/Tetris/recovery/patches/*.patch; do git -C bootable/recovery apply "$PWD/$p"; done
source build/envsetup.sh
lunch fox_Tetris-ap2a-eng
mka adbd vendorbootimage
bash device/nothing/Tetris/.github/script/repack-stock-vendor-boot.sh
```

Output: `out/target/product/Tetris/vendor_boot-ofox-Tetris.img`. The repack step is required.
It sets `androidboot.selinux=permissive` by default (`--enforcing` turns that off).

## Flash

Back up both `vendor_boot` slots first.

```bash
fastboot flash vendor_boot vendor_boot-ofox-Tetris.img
fastboot reboot recovery
```

## Credits

Rebranded from [RipperHybrid/android_recovery_galaga](https://github.com/RipperHybrid/android_recovery_galaga) by AshBorn, including the recovery patches, scripts and build workflow.
OrangeFox and TWRP team
