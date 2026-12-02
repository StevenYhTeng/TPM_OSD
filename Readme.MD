## TPM_OSD (`com.tpm.osd`) Release Notes (v2.1.2)

**v2.1.2 (`versionCode 212`)**
* **[OSD Readability] 1.5x Enlarged Bold Typography:** Increased overlay text size from `13sp` to `20sp` bold (`Typeface.DEFAULT_BOLD`) with expanded padding (`28, 16, 28, 16`) for clear visibility on large POS displays.
* **[Visual Contrast] Darker Overlay Backdrop:** Darkened the translucent black background (`alpha` from `150` to `190`) so yellow status text remains legible over bright or white app screens (e.g., Chrome).
* **[Dynamic Configuration] Runtime Font-Size Broadcast Extra:** Added optional `--ef size <sp>` support to the `com.tpm.osd.UPDATE` broadcast, enabling live font scaling via ADB without rebuilding the APK.
* **[Status Text]** Updated default standby watermark text to `TPM OSD v2.1.2 Ready`.

**v2.1.1 (`versionCode 211`)**
* **[Branding] Updated Dedicated TPM_OSD Icon:** Replaced launcher iconography with the dedicated `TPM_APM` / `TPM_OSD` visual theme.
* **[Build Pipeline] Automated 1:1 Center-Crop:** Added automatic square center-cropping in the Colab build workflow prior to generating `mipmap-mdpi` through `mipmap-xxxhdpi` assets to prevent icon stretching from wide source images.
* **[Status Text]** Updated default standby watermark text to `TPM OSD v2.1.1 Ready`.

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

**v2.1.2（`versionCode 212`）**
* **[字體顯示] 放大 1.5 倍並改為粗體：** 浮水印字體由 `13sp` 放大至 `20sp` 粗體（`Typeface.DEFAULT_BOLD`），同步加大邊距（`28, 16, 28, 16`），提升大尺寸 POS 螢幕辨識度。
* **[畫面對比] 加深半透明底色：** 將黑底透明度由 `alpha=150` 提高至 `alpha=190`，確保在純白畫面（如 Chrome）上黃字依然清晰。
* **[動態調整] 支援 Broadcast 即時改字體大小：** 於 `com.tpm.osd.UPDATE` 廣播新增可選參數 `--ef size <數值>`，可直接透過 ADB 動態調整字體而不需重新編譯。
* **[狀態文字]** 預設待機浮水印更新為 `TPM OSD v2.1.2 Ready`。

**v2.1.1（`versionCode 211`）**
* **[圖示更新] 套用新版 TPM_OSD 專屬圖示：** 換上專用風格的 `TPM_APM` / `TPM_OSD` 應用程式 Icon。
* **[編譯流程] 新增 1:1 自動置中裁切：** 於 Colab 圖示產生步驟加入自動置中正方形裁切，再輸出 `mipmap-mdpi` 至 `xxxhdpi`，避免寬螢幕原圖在 Android 桌面變形。
* **[狀態文字]** 預設待機浮水印更新為 `TPM OSD v2.1.1 Ready`。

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