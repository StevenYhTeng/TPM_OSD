## TPM_OSD (`com.tpm.osd`) Release Notes (v2.1.0)
**v2.1.0 (`versionCode 210`)**
* **[Branding] Added Custom HP-Themed App Icon:** Introduced custom HP-blue launcher icons featuring OSD overlay and biometric fingerprint motifs across all standard Android densities (`mdpi`–`xxxhdpi`).
* **[Manifest]** Configured `android:icon="@mipmap/ic_launcher"` and `android:roundIcon="@mipmap/ic_launcher_round"` in `AndroidManifest.xml`.
* **[Status Text]** Updated default standby watermark text to `TPM OSD v2.1.0 Ready`.
* **[Headless Operation] Zero-Button Silent Startup:** Converted `MainActivity` to a translucent, no-UI launcher (`Theme.TPM.Translucent`, `excludeFromRecents="true"`) that starts `OverlayService` silently and finishes immediately once overlay permission is granted.
* **[Permission Flow] Automatic Overlay Permission Routing:** Automatically redirects to `Settings.ACTION_MANAGE_OVERLAY_PERMISSION` on first launch if `SYSTEM_ALERT_WINDOW` is not yet granted.
* **[Test Automation Alignment]** Retained `OverlayService` (`com.tpm.osd.UPDATE` broadcast with `||` multi-line support, non-focusable/non-touchable overlay) and exported `BiometricTestActivity` (`auto_finish` extra and `TPM_BIOMETRIC_TEST` logcat markers) for seamless integration with `TPM_APM_PC`.

**v2.0.0 (`versionCode 200`)**
* **[Initial v2 Release] Interactive OSD & Biometric Utility:** Delivered an on-screen display overlay service (`SYSTEM_ALERT_WINDOW`) paired with a button-based UI for manually starting the watermark overlay and running biometric checks.
* **[Biometric Testing]** Integrated `BiometricTestActivity` (`androidx.biometric:biometric`) to support Android `BiometricPrompt` functional stress testing.

---
**v2.1.0（`versionCode 210`）**
* **[圖示新增] 加入 HP 風格專屬 App Icon：** 首次導入結合 HP 藍、OSD 浮動框架與指紋意象的應用程式圖示，完整覆蓋 `mdpi`～`xxxhdpi` 解析度。
* **[設定更新]** 於 `AndroidManifest.xml` 綁定 `android:icon` 與 `android:roundIcon` 資源。
* **[狀態文字]** 預設待機浮水印更新為 `TPM OSD v2.1.0 Ready`。
* **[背景化改造] 無按鈕透明靜默啟動：** 將 `MainActivity` 改為透明無介面模式（`Theme.TPM.Translucent`、`excludeFromRecents="true"`），已授權時啟動即背景掛載 `OverlayService` 並自動關閉主視窗，避免干擾自動化壓測。
* **[權限流程] 自動引導懸浮視窗授權：** 首次啟動若尚未取得 `SYSTEM_ALERT_WINDOW` 權限，自動跳轉系統權限設定頁。
* **[自動化對齊]** 維持 `OverlayService`（監聽 `com.tpm.osd.UPDATE` 廣播、支援 `||` 換行、不攔截觸控與焦點）及 `exported="true"` 的 `BiometricTestActivity`（支援 `auto_finish` 與 `TPM_BIOMETRIC_TEST` Logcat 標記），供 `TPM_APM_PC` 呼叫。

**v2.0.0（`versionCode 200`）**
* **[v2 初版] 互動式 OSD 與生物辨識工具：** 提供具按鈕操作介面的主畫面，支援手動啟動螢幕狀態浮水印與指紋功能測試。
* **[生物辨識測試]** 內建 `BiometricTestActivity`（`androidx.biometric:biometric`），提供標準 Android `BiometricPrompt` 壓力測試入口。
**v2.0.0 (`versionCode 200`)**
[Initial v2 Release] Interactive OSD & Biometric Utility:** Delivered an on-screen display overlay service (`SYSTEM_ALERT_WINDOW`) paired with a button-based UI for manually starting the watermark overlay and running biometric checks.
[Biometric Testing]** Integrated `BiometricTestActivity` (`androidx.biometric:biometric`) to support Android `BiometricPrompt` functional stress testing.
