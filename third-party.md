---
layout: default
title: Third-party notices
permalink: /third-party/
---

# Third-party notices

The amu app shell is under the Apache License 2.0 in [LICENSE](https://github.com/zerg000000/amu/blob/main/LICENSE). The patches in `ios/cores/patches/` change a core's source and carry that core's license. The emulator cores that amu bundles keep their own licenses, listed below. Each license was read from the core's license file at the commit that `ios/cores/build.sh` or `ios/cores/extra.sh` pins.

## Store builds are free and have no in-app purchases

The Play Store and App Store builds of amu are free. They have no in-app purchases, no ads, and no donation link, because three bundled cores forbid commercial use:

- FBNeo: "You may not sell, lease, rent or otherwise seek to gain monetary profit from FB Neo" and "You may not ask for donations to support your work on any project that uses the FB Neo source code." FBNeo also carries the MAME license, which says redistributions "may not be sold, nor may they be used in a commercial product or activity."
- Genesis Plus GX: "Redistributions may not be sold, nor may they be used in a commercial product or activity."
- Snes9x: permission is granted "for non-commercial purposes", and its libretro port says "Under no circumstances will commercial rights be given".

Of these three, Android ships only FBNeo. iOS ships all three.

## Cores

| Core | Systems | Android | iOS | License | Posture |
|---|---|---|---|---|---|
| 2048 | Built-in game | Yes | Yes | Public domain (Unlicense) | No conditions |
| Gambatte | Game Boy, Game Boy Color | Yes | Yes | GPLv2 | Source offer |
| FCEUmm | NES | No | Yes | GPLv2 or later | Source offer |
| mGBA | Game Boy Advance | Yes | Yes | MPL-2.0 | Source offer |
| Snes9x | SNES | No | Yes | Snes9x license | Non-commercial |
| Genesis Plus GX | Mega Drive and Genesis | No | Yes | Genesis Plus GX license | Non-commercial |
| FBNeo | Arcade | Yes | Yes | FBNeo license and MAME license | Non-commercial, no donations |
| Flycast (`parallel_dc`) | Dreamcast | Yes | Yes | GPLv2 | Source offer |
| PCSX ReARMed | PlayStation | Yes | Yes | GPLv2 or later | Source offer |

## iOS sources

Each iOS core is built from `github.com/libretro/<repository>` at a pinned commit, plus the listed patch from this repository. Print the pins with:

```sh
rg -n -A1 '^commit=' ios/cores/build.sh ios/cores/extra.sh
```

| Core | Repository | Commit | License file | Patch |
|---|---|---|---|---|
| 2048 | `libretro-2048` | `39333f7b13dc` | `COPYING` | None |
| Gambatte | `gambatte-libretro` | `b14881d382d2` | `COPYING` | None |
| FCEUmm | `libretro-fceumm` | `fb919fb6fa88` | `Copying` | None |
| mGBA | `mgba` | `1cf9aba08f86` | `LICENSE` | None |
| Snes9x | `snes9x` | `204ea1c0b851` | `LICENSE` | None |
| Genesis Plus GX | `Genesis-Plus-GX` | `51348f65738b` | `LICENSE.txt` | None |
| FBNeo | `FBNeo` | `19d8c553077f` | `src/license.txt` | None |
| Flycast | `flycast` | `150625cc31c7` | `LICENSE` | `ios/cores/patches/parallel_dc_libretro.patch` |
| PCSX ReARMed | `pcsx_rearmed` | `921faa093e58` | `COPYING` | `ios/cores/patches/pcsx_rearmed_libretro.patch` |

## Android sources

Android cores are libretro buildbot nightlies from `https://buildbot.libretro.com/nightly/android/latest/<abi>/`, for `arm64-v8a` and `x86_64`. Before a build, `app/build.gradle.kts` downloads 2048, Gambatte, mGBA, `parallel_dc`, and FBNeo when the file is missing. `pcsx_rearmed_libretro_android.so` is copied into `app/src/main/assets/<abi>/` by hand.

Two build steps edit the downloaded binaries. `tools/patch_2048_sample_rate.py` rewrites the sample rate and aspect that 2048 reports. `tools/patch_parallel_dc_wx.py` clears the write bit on the segments of `parallel_dc` that are both writable and executable.

## Known gaps

- The Android build does not record which upstream commit each nightly came from. GPLv2 section 3 asks for the complete source that corresponds to the shipped binary, so the Android source offer cannot name that source yet.
- The Android APK also links LibretroDroid 0.14.0, whose Maven POM declares GPL-3.0.
- FBNeo, Genesis Plus GX, and Snes9x each require their license text or copyright notice to ship with every copy. Neither app shows these texts yet.
