# FroggerLabs

[crDroid](https://crdroid.net) 13.x (Android 17) for the **Nothing Phone (4a)** (`frogger`, SM7635). It is an official crDroid device, so downloads, changelogs and install steps live on [crdroid.net/frogger](https://crdroid.net/frogger).

Tested on an A069 (EEA). Wi-Fi, SIM, 5G, VoLTE and VoWiFi, Bluetooth, GPS, NFC, audio, fingerprint, Glyph, Aperture and the stock Nothing Camera work. Known issue: Widevine drops to L3 after unlocking the bootloader.

Support and discussion: [Telegram group](https://t.me/crdroid_frogger), [XDA thread](https://xdaforums.com/t/rom-17-unofficial-crdroid-13-2-for-nothing-phone-4a-frogger.4811968/).

## Sources

The sources are in the crDroid organization:

| Repo | What |
|---|---|
| [android_device_nothing_frogger](https://github.com/crdroidandroid/android_device_nothing_frogger) | Device tree (`lineage_frogger`), branch `17.0` |
| [proprietary_vendor_nothing_frogger](https://gitlab.com/crdroidandroid/proprietary_vendor_nothing_frogger) | Vendor blobs, incl. stock Nothing Camera (GitLab, LFS) |
| [android_hardware_nothing](https://github.com/crdroidandroid/android_hardware_nothing/tree/17.0-frogger) | Nothing hardware HALs and sepolicy, branch `17.0-frogger` |
| [android_kernel_nothing_sm7635](https://github.com/crdroidandroid/android_kernel_nothing_sm7635) | Kernel, with `-modules` and `-devicetrees` |
| [android_packages_apps_ParanoidGlyph](https://github.com/crdroidandroid/android_packages_apps_ParanoidGlyph), [android_packages_apps_GlyphAdapter](https://github.com/crdroidandroid/android_packages_apps_GlyphAdapter) | Glyph interface support |

The stock camera needs a small service in `frameworks/av`, proposed as [android_frameworks_av#57](https://github.com/crdroidandroid/android_frameworks_av/pull/57).

## Building

Follow the [crDroid build guide](https://github.com/crdroidandroid/android). The device tree pulls its dependencies through `crdroid.dependencies`, so `breakfast frogger` is enough.

## Credits

Based on the LineageOS trees for `frogger` by [FroggerSpace](https://github.com/FroggerSpace), plus the LineageOS and crDroid projects. The NFC detection fix, the stock camera policy and the `media.offline` approach come from [justjoshin78/frogger-lineage](https://github.com/justjoshin78/frogger-lineage), used with the author's permission. Original copyright notices are kept.
