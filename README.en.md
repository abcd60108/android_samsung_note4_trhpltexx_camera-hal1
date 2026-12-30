[繁體中文](README.md) | [English](README.en.md)

# Samsung Galaxy Note 4 SM-N910U: LineageOS 20 camera HAL1 changes

This repository contains the camera-related source changes and built files from the unofficial LineageOS 20 (Android 13, ARM 32-bit) port for the Samsung Galaxy Note 4 **SM-N910U (trhpltexx)**.

- **The main port already boots into the LineageOS 20 system on a real SM-N910U.**
- Main repository: [abcd60108/android_samsung_note4_trhpltexx_lineage-20](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20)
- These patches and sources are open for anyone to use, reference, or port to other models, such as the N910C or other Exynos 5433 devices; they have only been tested on the SM-N910U, so please verify them on your own device. This repository covers camera changes up to **r42**; the included built files are still from **r40**.

## Contents

| Path | Contents |
|---|---|
| `patches/<source path>/` | Full patches organized by Android source tree path. Apply them in the order of their numeric filenames. |
| `source/<source path>/` | Complete contents of every added and modified file after all patches are applied. |
| `reference/device/samsung/trelte-common/` | The device tree's existing camera wrapper, `libexynoscamera` shim code, configuration excerpts, and the original device patch that also contains other changes. For reference only. |
| `binaries/r40/system/` | Files extracted directly from the published r40 system image: `libcameraservice.so`, `libcamera_client.so`, `libandroid_runtime.so`, `framework.jar`, `services.jar`, and the related precompiled boot files (art/oat/vdex) and services precompiled files. |
| `SHA256SUMS` | Checksums for every file in this repository except itself. |
| `SHA256SUMS-r40-camera` | Checksums for the assets of the [Release](https://github.com/abcd60108/android_samsung_note4_trhpltexx_camera-hal1/releases/tag/v20.0-r40-camera-hal1). |

The `boot.img` for kernel `#55` (R39PDCAM) is available only from the [Release](https://github.com/abcd60108/android_samsung_note4_trhpltexx_camera-hal1/releases/tag/v20.0-r40-camera-hal1); it is not stored in Git.

## Changes

| Source tree | Change | Purpose |
|---|---|---|
| `kernel/samsung/universal5433` | `ae3f2e05f` (R39PDCAM, kernel `#55`) | Restores stock Runtime PM power on/off for `pd-cam1`, `pd-cam0`, and `pd-isp` only, so the original clock and power initialization runs when the camera opens. This change does not modify the kernel device tree (DTS). |
| `hardware/interfaces` | `camera.provider@2.4-service.rc` | Adds the `media` and `graphics` groups to the camera provider process, fixing `EACCES` when opening nodes such as `/dev/video109`. |
| `hardware/lineage/interfaces` | `camera/device/1.0-legacy/CameraDevice.cpp` | Includes `fcntl.h` to fix compilation of the legacy camera HAL wrapper. |
| `device/samsung/trelte-common` | Camera device configuration | Installs the binderized camera provider, changes its VINTF transport to `hwbinder`, and sets the group of `/dev/video20` to `camera`. This is the camera-only subset of the original patch in the main repository; the full original patch is in `reference/`. |
| `frameworks/av` | r36 | Restores Camera HAL1 (`device@1.0`) support in `libcameraservice`: CameraClient, CameraHardwareInterface, legacy flashlight control, and related code. |
| `frameworks/av` | r38 | Lowers the minimum HIDL version accepted by `CameraProviderManager::findDeviceInfoLocked()` to 1.0 and adds guards against invalid interface casts. |
| `frameworks/av` | r39 | `HidlDeviceInfo1::getCameraCharacteristics()` returns flash availability, lens facing, sensor orientation, and the LEGACY hardware level, allowing the Quick Settings flashlight to find the rear camera with a flash. |
| `frameworks/av` | r40 | Restores `connectLegacy()`, which the Camera2 shim uses to open legacy cameras. The new AIDL method is appended to the end of `ICameraService.aidl`, leaving existing Binder transaction codes unchanged. |
| `frameworks/base` | r40 | Ports the LineageOS-UL Camera2-over-HAL1 shim to Android 13 QPR3, including `android.hardware.camera2.legacy` and its JNI code, so the built-in CameraX/Camera2 app Aperture can use HAL1. |
| `device/samsung/trelte-common` | r41 (`rootdir/etc/init.universal5433.rc`) | Fixes the black screen caused by the Quick Settings flashlight. The camera provider process runs as `cameraserver` and could not write `/sys/class/camera/flash/rear_torch_flash`, which was owned by `media:system`. This caused `ENOSYS` and `Camera "0" has no flashlight`, crashing SystemUI. r41 changes the node's group in `on post-fs-data` to `media`, to which the camera provider belongs, and sets its mode to `0664`. This init rc file is the only difference between r41 and r40. |

The r40 ROM also enables persistent logcat by default. That setting is unrelated to the camera and is not included here; see the main repository.

## Test history

The old r37 and old r38 were earlier test builds. Version numbering later restarted at r37.

| Version | Changes and results |
|---|---|
| r36 | HAL1 restored and the rear camera enumerated, but opening `/dev/video109` failed with `EACCES`, crashing the camera HAL. |
| Old r37 | Adding the `media` and `graphics` groups allowed the device node to open, but switching the `mout_sclk_isp_spi0_user` clock timed out and the watchdog rebooted the phone. |
| Old r38 | An attempt to keep a single camera clock enabled progressed to the companion chip I2C write and then hung and rebooted again. |
| r37 (new) | Introduced kernel `#55` R39PDCAM. The phone booted and the camera power domains switched correctly, but the camera list was still empty because CameraProviderManager accepted only HIDL 3.2 and later. |
| r38 | Relaxing the device lookup made both the front and rear cameras detectable. **Open Camera (Camera API1) worked on the device: live preview on front and rear cameras, zoom, photo capture and saving, and the in-app rear flashlight.** The Quick Settings flashlight and Aperture still failed because Camera2 characteristics were missing. |
| r39 | Provides basic Camera2 characteristics for HAL1, fixing the **Quick Settings flashlight** (the power-button flashlight uses the same data). The r40 on-device logs showed that tapping the Quick Settings flashlight still crashed SystemUI because of the node permission problem above; r41 fixes this. |
| r40 | Restores the full Camera2-over-HAL1 shim so the **built-in Aperture** can use the front and rear cameras through the shim; retains the r39 flashlight fix. **r40 on-device test: the built-in Aperture camera works for preview, switching between front and rear cameras, taking photos, and recording and playing back 1080p video.** Tapping the Quick Settings flashlight still crashed SystemUI and blacked out the screen. r40 was produced by rebuilding the framework, runtime, and camera modules and inserting them into the system image, not by rebuilding the entire system. |
| r41 | [r41](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20/releases/tag/v20.0-20261230-trhpltexx-r41) fixes the flashlight node permissions so the camera provider can write `/sys/class/camera/flash/rear_torch_flash`; only the init rc changes. On-device testing failed; see the r42 section below for the cause and the fix. |

## r42: fix the flashlight permission commands

[r42](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20/releases/tag/v20.0-20261230-trhpltexx-r42) fixes the flashlight permission change that did not take effect in r41. r41 failed on-device testing: Android init has no `chgrp` command, and the boot log recorded `Invalid keyword 'chgrp'`, so the permission change never ran and tapping the Quick Settings flashlight still crashed SystemUI.

r42 removes `chgrp` from `/vendor/etc/init/hw/init.universal5433.rc` and instead runs `chown media media` and `chmod 0664` on `/sys/class/camera/flash/rear_torch_flash`, allowing the camera provider in the `media` group to write to it. This init rc file is the only difference between r42 and r41. No r42 on-device test result had been recorded when this was published.

The patch is `patches/device/samsung/trelte-common/0003-trelte-common-r42-fix-torch-permissions-with-chown.patch` and must be applied after the r41 patch `0002`. If earlier device patches from the main repository are applied but r41 or r42 is not, apply these two patches in order.

## Known issue

**The phone can hang and reboot after the camera is closed.** After the camera power domains are switched off, the GScaler clock mux `mout_aclk_gscl_333_user` times out, and the watchdog then reboots the phone. This is a kernel `#55` issue that is still present in r40, r41, and r42 and has not been fixed.

If an update causes problems, you can flash the full **r39** or **r36** package from the main repository.

## Applying the patches

The following base commits correspond to the local source trees used to create these patches. First prepare LineageOS 20 and the device trees as described in the main repository.

| Source tree | Base commit |
|---|---|
| `frameworks/av` | `10af8668d9e87c0f07a7840378a8af4b7abce6fb` |
| `frameworks/base` | `1e98e743ad0498b80e0f4a2b168ad2ad64858da0` |
| `kernel/samsung/universal5433` | `6202ddf5e3ca561326c5ee75a1270e3e5db6be12` |
| `hardware/interfaces` | `91fa300c9e17925cd9e6a422f2590eb475d695a0` |
| `hardware/lineage/interfaces` | `56bf43755bdc4045ec56b4c02eaaaf9894f91003` |
| `device/samsung/trelte-common` | `007fa9484ed246b2ed1c8633950075b9f27b1e74` |

The kernel patch must be applied to the new r37 kernel from the main repository (`#53`, `6202ddf5e`) because it depends on earlier power-domain changes.

```bash
# Run from the root of the Android source tree; CAM is the path to this repository
CAM=/path/to/android_samsung_note4_trhpltexx_camera-hal1

for repo in frameworks/av frameworks/base hardware/interfaces hardware/lineage/interfaces device/samsung/trelte-common; do
  for p in "$CAM"/patches/"$repo"/*.patch; do
    git -C "$repo" apply "$p" || break
  done
done

# Kernel: replace the path if your kernel is located elsewhere
git -C kernel/samsung/universal5433 apply "$CAM"/patches/kernel/samsung/universal5433/*.patch
```

Add `--check` to test whether a patch applies, or use `git am` to preserve the commit information in the patches. If you have already applied the device patches from the main repository, skip the `device/samsung/trelte-common` patches that are already applied; if the r41 patch `0002-trelte-common-r41-let-camera-provider-write-rear-torch-flash.patch` has not been applied, apply it separately. `source/device/samsung/trelte-common/rootdir/etc/init.universal5433.rc` includes other earlier changes this project made to that file; applying the patch is the recommended way to get the r41 fix. Do not copy `reference/`. If the main repository already contains some of these changes, do not apply them again.

The `frameworks/av` and `frameworks/base` patches must be applied together. Alternatively, copy the complete files in `source/` to their corresponding locations. If you do so, also manually remove the now-unused `frameworks/base/core/jni/android_hardware_camera2_utils_SurfaceUtils.cpp` (applying the patch handles this automatically).

Example build:

```bash
source build/envsetup.sh
lunch lineage_trhpltexx-userdebug
m libcamera_client libcameraservice libandroid_runtime framework-minus-apex services -j4
```

All components that link against `libcamera_client` or use the camera service interface, as well as the complete set of precompiled boot files, should be rebuilt together with the framework.

Verify files:

```bash
sha256sum -c SHA256SUMS
```

The published binaries are only for the r40 system of this project. When replacing files, replace the entire set of interdependent framework files and preserve the original ownership, permissions, and SELinux labels. Most users should flash the full installation package from the main repository.

## License and credits

- AOSP/LineageOS code and this project's modifications to it: Apache License 2.0; see [LICENSE](LICENSE).
- Kernel patch, kernel source, and kernel image: GNU General Public License 2.0; see [LICENSES/GPL-2.0](LICENSES/GPL-2.0).
- Thanks to [LineageOS-UL](https://github.com/LineageOS-UL) and its contributors for preserving legacy camera support. The r40 shim was ported from [frameworks/base 26ef16fbadb6](https://github.com/LineageOS-UL/android_frameworks_base/commit/26ef16fbadb6c3bf749db4a1867ead79337bf0c8) and [frameworks/av b24da7c94b12](https://github.com/LineageOS-UL/android_frameworks_av/commit/b24da7c94b12), originally authored by Kyle Harrison; the underlying shim code originated in AOSP.
- The device tree and kernel originally came from the ananjaser1211 / universal5433 lineage-18.1 trees. See [NOTICE](NOTICE) for details.
