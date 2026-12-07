# FroggerLabs

[PixelOS](https://pixelos.net) 17 (Android 17) for the **Nothing Phone (4a)** (`frogger`, SM7635).

Unofficial, work in progress. Not everything is tested on hardware yet.

## Repositories

All repos use the branch `seventeen` (kernel: `6.1/seventeen`).

| Repo | What |
|---|---|
| [manifest](https://github.com/FroggerLabs/manifest) | Local manifest (`frogger.xml`) for the PixelOS source tree |
| [android_device_nothing_frogger](https://github.com/FroggerLabs/android_device_nothing_frogger) | Device tree (`custom_frogger`) |
| [proprietary_vendor_nothing_frogger](https://github.com/FroggerLabs/proprietary_vendor_nothing_frogger) | Vendor blobs, incl. stock Nothing Camera (`NTCamera`) and its camera HAL |
| [android_hardware_nothing](https://github.com/FroggerLabs/android_hardware_nothing) | Nothing hardware HALs and sepolicy |
| [android_kernel_nothing_sm7635](https://github.com/FroggerLabs/android_kernel_nothing_sm7635) | Kernel |
| [android_kernel_nothing_sm7635-modules](https://github.com/FroggerLabs/android_kernel_nothing_sm7635-modules) | Kernel modules |
| [android_kernel_nothing_sm7635-devicetrees](https://github.com/FroggerLabs/android_kernel_nothing_sm7635-devicetrees) | Kernel devicetrees |
| [packages_apps_ParanoidGlyph](https://github.com/FroggerLabs/packages_apps_ParanoidGlyph), [packages_apps_GlyphAdapter](https://github.com/FroggerLabs/packages_apps_GlyphAdapter) | Glyph interface support |

## Building

```bash
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/frogger.xml https://raw.githubusercontent.com/FroggerLabs/pixelos/main/frogger.xml
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags

source build/envsetup.sh
breakfast frogger
m pixelos -j8
```

Run the build in `bash`. A full build needs about 32 GB RAM plus swap, because Soong analysis alone can use over 25 GB.

## Credits

Based on the LineageOS trees for `frogger` by [FroggerSpace](https://github.com/FroggerSpace), plus the LineageOS and PixelOS projects. Original copyright notices are kept.
