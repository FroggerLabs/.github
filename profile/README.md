# FroggerLabs

[crDroid](https://crdroid.net) 13.2 (Android 17) for the **Nothing Phone (4a)** (`frogger`, SM7635).

Unofficial build, tested on an A069 (EEA). Wi-Fi, SIM, 5G, VoLTE and VoWiFi, Bluetooth, GPS, NFC, audio, fingerprint, Glyph and the stock Nothing Camera work, see the [release notes](https://github.com/FroggerLabs/crdroid/releases) for the full status.

Support and discussion: [Telegram group](https://t.me/crdroid_frogger).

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
curl -o .repo/local_manifests/frogger.xml https://raw.githubusercontent.com/FroggerLabs/crdroid/17.0/frogger.xml
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags

source build/envsetup.sh
brunch frogger
```

Run the build in `bash`. A full build needs about 32 GB RAM plus swap, because Soong analysis alone can use over 25 GB.

## Credits

Based on the LineageOS trees for `frogger` by [FroggerSpace](https://github.com/FroggerSpace), plus the LineageOS and crDroid projects. The NFC detection fix, the stock camera policy and the `media.offline` approach come from [justjoshin78/frogger-lineage](https://github.com/justjoshin78/frogger-lineage), used with the author's permission. Original copyright notices are kept.
