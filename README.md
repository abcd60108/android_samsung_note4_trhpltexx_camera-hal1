[繁體中文](README.md) | [English](README.en.md)

# Samsung Galaxy Note 4 SM-N910U：LineageOS 20 相機 HAL1 修改

這是 Samsung Galaxy Note 4 **SM-N910U（trhpltexx）**非官方 LineageOS 20（Android 13，ARM 32 位元）移植的相機相關原始碼修改與編譯檔案。

- **主移植專案已可在 SM-N910U 實機開機進入 LineageOS 20 系統。**
- 主要儲存庫：[abcd60108/android_samsung_note4_trhpltexx_lineage-20](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20)
- 這裡的補丁和原始碼開放給任何人使用、參考，或移植到其他機型，例如 N910C 或其他 Exynos 5433 裝置；目前只在 SM-N910U 上測試過，請在自己的裝置上確認能否正常運作。本儲存庫收錄截至 **r42** 的相機修改；收錄的編譯檔仍取自 **r40**。

## 目錄

| 路徑 | 內容 |
|---|---|
| `patches/<原始碼路徑>/` | 依 Android 原始碼樹路徑分類的完整補丁，檔名編號即套用順序 |
| `source/<原始碼路徑>/` | 套用全部補丁後，所有新增及修改檔案的完整內容 |
| `reference/device/samsung/trelte-common/` | 裝置樹既有的相機包裝層、`libexynoscamera` 轉接程式碼、設定摘錄，以及含其他修改的原始裝置補丁；僅供參考 |
| `binaries/r40/system/` | 直接取自已發布 r40 系統映像的檔案：`libcameraservice.so`、`libcamera_client.so`、`libandroid_runtime.so`、`framework.jar`、`services.jar`，以及相關的開機預編譯檔（art／oat／vdex）與 services 預編譯檔 |
| `SHA256SUMS` | 本儲存庫內除它本身以外所有檔案的校驗碼 |
| `SHA256SUMS-r40-camera` | [Release](https://github.com/abcd60108/android_samsung_note4_trhpltexx_camera-hal1/releases/tag/v20.0-r40-camera-hal1) 附件的校驗碼 |

核心 `#55`（R39PDCAM）的 `boot.img` 僅放在 [Release](https://github.com/abcd60108/android_samsung_note4_trhpltexx_camera-hal1/releases/tag/v20.0-r40-camera-hal1)，不放入 Git。

## 各項修改

| 原始碼樹 | 修改 | 作用 |
|---|---|---|
| `kernel/samsung/universal5433` | `ae3f2e05f`（R39PDCAM，核心 `#55`） | 只讓 `pd-cam1`、`pd-cam0`、`pd-isp` 恢復原廠的 Runtime PM 開關流程，開相機時執行原本的時脈與電源初始化。這項修改沒有改動核心裝置樹（DTS）。 |
| `hardware/interfaces` | `camera.provider@2.4-service.rc` | 為相機提供者程序加入 `media` 與 `graphics` 群組，解決開啟 `/dev/video109` 等節點時的 `EACCES`。 |
| `hardware/lineage/interfaces` | `camera/device/1.0-legacy/CameraDevice.cpp` | 加入 `fcntl.h`，修正舊式相機 HAL 包裝層的編譯。 |
| `device/samsung/trelte-common` | 相機裝置設定 | 安裝 binderized 相機提供者、將 VINTF 傳輸改為 `hwbinder`，並把 `/dev/video20` 的群組設為 `camera`。這是主要儲存庫原始補丁中只與相機有關的部分；完整原始補丁放在 `reference/`。 |
| `frameworks/av` | r36 | 為 `libcameraservice` 補回 Camera HAL1（`device@1.0`）：CameraClient、CameraHardwareInterface、舊式手電筒控制等。 |
| `frameworks/av` | r38 | 將 `CameraProviderManager::findDeviceInfoLocked()` 接受的最低 HIDL 版本降到 1.0，並加入防護，避免錯誤的介面轉型。 |
| `frameworks/av` | r39 | `HidlDeviceInfo1::getCameraCharacteristics()` 回傳閃光燈、鏡頭朝向、感測器方向與 LEGACY 硬體等級，讓快速設定手電筒能找到有閃光燈的後鏡頭。 |
| `frameworks/av` | r40 | 恢復 `connectLegacy()`，供 Camera2 轉接層開啟舊式相機。新的 AIDL 方法放在 `ICameraService.aidl` 最後，不改變既有 Binder 交易編號。 |
| `frameworks/base` | r40 | 移植 LineageOS-UL 的 Camera2-over-HAL1 轉接層至 Android 13 QPR3，包含 `android.hardware.camera2.legacy` 及其 JNI，讓使用 CameraX／Camera2 的內建相機 Aperture 能使用 HAL1。 |
| `device/samsung/trelte-common` | r41（`rootdir/etc/init.universal5433.rc`） | 修正快速設定手電筒造成的黑屏。相機提供者程序以 `cameraserver` 身分執行，無法寫入原本屬於 `media:system` 的 `/sys/class/camera/flash/rear_torch_flash`，導致 `ENOSYS`、`Camera "0" has no flashlight`，SystemUI 因此當掉。r41 在 `on post-fs-data` 將該節點的群組改為相機提供者所屬的 `media`，權限設為 `0664`。r41 與 r40 的唯一差異就是這個 init rc 檔。 |

r40 的 ROM 還預設開啟了持續保存 logcat 的功能。該設定與相機無關，因此沒有收錄在這裡；請參閱主要儲存庫。

## 測試紀錄

舊 r37、舊 r38 是早期的測試版，之後版本編號從 r37 重新開始。

| 版本 | 內容與結果 |
|---|---|
| r36 | 補回 HAL1，後鏡頭可被列舉；但開啟 `/dev/video109` 時發生 `EACCES`，導致相機 HAL 崩潰。 |
| 舊 r37 | 加入 `media`、`graphics` 群組後可開啟裝置節點，但切換 `mout_sclk_isp_spi0_user` 時脈超時，看門狗重開。 |
| 舊 r38 | 嘗試保留單一相機時脈，進度到協同處理晶片的 I2C 寫入時再次卡死重開。 |
| r37（新） | 開始使用核心 `#55` R39PDCAM。可開機，相機電源區開關正常，但相機清單仍是 0，原因是 CameraProviderManager 只接受 HIDL 3.2 以上。 |
| r38 | 放寬裝置查找後，前後兩顆鏡頭都能被偵測到。**Open Camera（Camera API1）實機測試正常：前後鏡頭即時預覽、變焦、拍照存檔，以及 App 內的後鏡頭手電筒。** 快速設定手電筒和 Aperture 仍因缺少 Camera2 特性資料而失敗。 |
| r39 | 提供 HAL1 的基本 Camera2 特性資料，修復**快速設定手電筒**（電源鍵手電筒也使用同樣的資料）。r40 的實機記錄顯示，按下快速設定手電筒仍會因上述節點權限問題讓 SystemUI 當掉，r41 修正了這個問題。 |
| r40 | 補回完整的 Camera2-over-HAL1 轉接層，讓**內建 Aperture** 能透過轉接層使用前後鏡頭；保留 r39 的手電筒修正。**r40 實機測試：內建 Aperture 相機可正常預覽、切換前後鏡頭、拍照，以及錄製和播放 1080p 影片。** 按下快速設定手電筒仍會讓 SystemUI 當掉並黑屏。r40 是重新編譯框架、執行環境與相機模組後放入系統映像的版本，並非完整重編整個系統。 |
| r41 | [r41](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20/releases/tag/v20.0-20261230-trhpltexx-r41) 修正手電筒節點權限，讓相機提供者可以寫入 `/sys/class/camera/flash/rear_torch_flash`；僅修改 init rc。實機測試失敗，原因與修正方式見下方 r42 說明。 |

## r42：修正手電筒權限指令

[r42](https://github.com/abcd60108/android_samsung_note4_trhpltexx_lineage-20/releases/tag/v20.0-20261230-trhpltexx-r42) 修正 r41 未能生效的手電筒權限設定。r41 的實機測試失敗：Android init 沒有 `chgrp` 指令，開機記錄為 `Invalid keyword 'chgrp'`，因此權限變更從未執行，按下快速設定手電筒時 SystemUI 仍會當掉。

r42 在 `/vendor/etc/init/hw/init.universal5433.rc` 移除 `chgrp`，改為對 `/sys/class/camera/flash/rear_torch_flash` 執行 `chown media media` 和 `chmod 0664`，讓屬於 `media` 群組的相機提供者可以寫入。這個 init rc 檔是 r42 與 r41 的唯一差異。發布時尚未記錄 r42 的實機測試結果。

修補檔為 `patches/device/samsung/trelte-common/0003-trelte-common-r42-fix-torch-permissions-with-chown.patch`，需在 r41 的 `0002` 補丁之後套用。若主要儲存庫的舊裝置補丁已套用但尚未套用 r41 或 r42，請依序套用這兩個補丁。

## 已知問題

**關閉相機後可能卡死並重開。** 相機電源區斷電後，GScaler 的時脈切換 `mout_aclk_gscl_333_user` 發生超時，接著被看門狗重開。這是核心 `#55` 的問題，r40、r41 與 r42 仍然存在，尚未修正。

若更新後出現異常，可刷回主要儲存庫的 **r39** 或 **r36** 完整安裝包。

## 套用補丁

以下基準 commit 對應本機建立補丁時的原始碼。請先依主要儲存庫準備 LineageOS 20 與裝置樹。

| 原始碼樹 | 基準 commit |
|---|---|
| `frameworks/av` | `10af8668d9e87c0f07a7840378a8af4b7abce6fb` |
| `frameworks/base` | `1e98e743ad0498b80e0f4a2b168ad2ad64858da0` |
| `kernel/samsung/universal5433` | `6202ddf5e3ca561326c5ee75a1270e3e5db6be12` |
| `hardware/interfaces` | `91fa300c9e17925cd9e6a422f2590eb475d695a0` |
| `hardware/lineage/interfaces` | `56bf43755bdc4045ec56b4c02eaaaf9894f91003` |
| `device/samsung/trelte-common` | `007fa9484ed246b2ed1c8633950075b9f27b1e74` |

核心補丁必須套在主要儲存庫新 r37 的核心（`#53`，`6202ddf5e`）上，因為它依賴先前的電源域修改。

```bash
# 在 Android 原始碼根目錄執行；CAM 為本儲存庫的路徑
CAM=/path/to/android_samsung_note4_trhpltexx_camera-hal1

for repo in frameworks/av frameworks/base hardware/interfaces hardware/lineage/interfaces device/samsung/trelte-common; do
  for p in "$CAM"/patches/"$repo"/*.patch; do
    git -C "$repo" apply "$p" || break
  done
done

# 核心：若核心目錄不同，請換成實際路徑
git -C kernel/samsung/universal5433 apply "$CAM"/patches/kernel/samsung/universal5433/*.patch
```

可以先加上 `--check` 檢查是否能套用，也可以用 `git am` 保留補丁中的提交資訊。如果已套用主要儲存庫的裝置補丁，請略過 `device/samsung/trelte-common` 中已套用的補丁；若尚未套用 r41 的 `0002-trelte-common-r41-let-camera-provider-write-rear-torch-flash.patch`，請另外套用它。`source/device/samsung/trelte-common/rootdir/etc/init.universal5433.rc` 包含本專案先前加入該檔案的其他修改，建議以套用補丁的方式取得 r41 修正。`reference/` 不需要複製。若主要儲存庫已包含某些修改，請不要重複套用。

`frameworks/av` 與 `frameworks/base` 的補丁必須一起套用。也可以把 `source/` 內的完整檔案複製到對應位置；這樣做時，還要手動移除已不再使用的 `frameworks/base/core/jni/android_hardware_camera2_utils_SurfaceUtils.cpp`（套用補丁會自動處理）。

編譯範例：

```bash
source build/envsetup.sh
lunch lineage_trhpltexx-userdebug
m libcamera_client libcameraservice libandroid_runtime framework-minus-apex services -j4
```

所有連結到 `libcamera_client` 或使用相機服務介面的元件，以及整組開機預編譯檔，都應與框架一起重新編譯。

驗證檔案：

```bash
sha256sum -c SHA256SUMS
```

發布的二進位檔僅適用於本專案 r40 的系統。更換檔案時，請整組更換相互依賴的框架檔，並保留原本的擁有者、權限與 SELinux 標籤。一般使用者建議直接刷主要儲存庫的完整安裝包。

## 授權與致謝

- AOSP／LineageOS 的程式碼與本專案對其所作的修改：Apache License 2.0，見 [LICENSE](LICENSE)。
- 核心補丁、核心原始碼與核心映像：GNU General Public License 2.0，見 [LICENSES/GPL-2.0](LICENSES/GPL-2.0)。
- 感謝 [LineageOS-UL](https://github.com/LineageOS-UL) 及其貢獻者保留舊式相機支援。r40 轉接層移植自 [frameworks/base 26ef16fbadb6](https://github.com/LineageOS-UL/android_frameworks_base/commit/26ef16fbadb6c3bf749db4a1867ead79337bf0c8) 與 [frameworks/av b24da7c94b12](https://github.com/LineageOS-UL/android_frameworks_av/commit/b24da7c94b12)，原作者 Kyle Harrison；更原始的轉接層程式碼來自 AOSP。
- 裝置樹與核心原始來源為 ananjaser1211／universal5433 的 lineage-18.1。詳見 [NOTICE](NOTICE)。
