# FroggerLabs

[crDroid](https://crdroid.net) 17 (Android 17) for the **Nothing Phone (4a)** (`frogger`, SM7635).

Unofficial, work in progress. Not everything is tested on hardware yet.

## Repositories

All repos use the branch `17.0`.

| Repo | What |
|---|---|
| [crdroid](https://github.com/FroggerLabs/crdroid) | Local manifest (`frogger.xml`) for the crDroid source tree |
| [android_device_nothing_frogger](https://github.com/FroggerLabs/android_device_nothing_frogger) | Device tree (`lineage_frogger`) |
| [proprietary_vendor_nothing_frogger](https://github.com/FroggerLabs/proprietary_vendor_nothing_frogger) | Vendor blobs, incl. stock Nothing Camera (`NTCamera`) and its camera HAL |
| [android_hardware_nothing](https://github.com/FroggerLabs/android_hardware_nothing) | Nothing hardware HALs and sepolicy |
| [android_kernel_nothing_sm7635](https://github.com/FroggerLabs/android_kernel_nothing_sm7635) | Kernel |
| [android_kernel_nothing_sm7635-modules](https://github.com/FroggerLabs/android_kernel_nothing_sm7635-modules) | Kernel modules |
| [android_kernel_nothing_sm7635-devicetrees](https://github.com/FroggerLabs/android_kernel_nothing_sm7635-devicetrees) | Kernel devicetrees |
| [packages_apps_ParanoidGlyph](https://github.com/FroggerLabs/packages_apps_ParanoidGlyph), [packages_apps_GlyphAdapter](https://github.com/FroggerLabs/packages_apps_GlyphAdapter) | Glyph interface support |

## Building

```bash
repo init -u https://github.com/crdroidandroid/android.git -b 17.0 --git-lfs
mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/frogger.xml https://raw.githubusercontent.com/FroggerLabs/crdroid/main/frogger.xml
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags

source build/envsetup.sh
breakfast frogger
mka bacon
```

Run the build in `bash`. A full build needs about 32 GB RAM plus swap, because Soong analysis alone can use over 25 GB.

## Credits

Based on the LineageOS trees for `frogger` by [FroggerSpace](https://github.com/FroggerSpace), plus the LineageOS and crDroid projects. Original copyright notices are kept.
