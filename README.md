## ReFrame v1.5.3

Give old, forgotten Android tablets a second life as a dedicated digital photo frame. Designed to run smoothly on legacy hardware with zero Google Play Services dependencies and no Google login required on the tablet.

### What's New in v1.5.3
* **Pinch-to-Zoom, Double-Tap Zoom & Pan:** Pinch (`1.0x`–`4.0x`) or double-tap (`2.5x`) to zoom into photos and drag to pan around details; swiping between photos resumes automatically at `1.0x`.
* **7-Day Weather Forecast:** Compact 7-day forecast strip in the live Open-Meteo weather overlay with a toggle in Settings.
* **Day + Time Schedules:** Configure day-of-week + time schedules for **Brightness**, **Music**, and **Alarms** (with inline Alarm Schedule management in Settings).
* **Screen Off Brightness Slots & Full Auto-Save:** Schedule Screen Off slots in Brightness; all Settings auto-save immediately, with **Configuration (JSON)** export/import at the bottom.
* **Resilient Google Drive Photo Loading:** Single-flight OkHttp downloader with retries, automatic OAuth token refresh, a bounded 200 MB disk cache, and high-res thumbnail fallback.
* **UI & Gesture Polish:** Second-tap HUD dismissal on the main screen and corner-drag widget resizing directly in Move mode.

### Highlights
* **Legacy Tablet Support:** Compatible with **Android 5.0+ (API 21)** and Amazon Fire OS.
* **No Google Play Required:** Standalone APK sideloading with zero Play Services bloat.
* **Flexible Photo Sources:**
  * **Offline SD Card / Local Folder:** 100% private, no internet required (`.jpg`, `.png`, `.webp`).
  * **Shared Google Drive (Folder ID + API Key)** or **Private Google Drive (OAuth 2.0 + PKCE):** Update photos remotely from any phone or PC.
* **Smart Overlays & Controls:** Clock, capture date + GPS location, live weather + 7-day forecast, Hong Kong KMB/LWB/Citybus ETAs, background music (SD card & Spotify), alarms with Sunrise Screen Wake, and Voice / Gemini / Google Home support.

### Controls & Gestures
* **Single Tap:** Show/hide the top & bottom control bars.
* **Swipe Left / Right (at `1.0x`):** Jump to the next or previous photo.
* **Pinch / Double-Tap:** Zoom in (`1.0x`–`4.0x`) and pan around the current photo.
* **Long-Press or Tap Move:** Drag Clock, Date/Location, Weather, Bus ETA, or Music Bar anywhere on screen and drag corners to resize.

### Quick Install
1. Download `ReFrame-v1.5.3.apk` from **Releases** onto your tablet.
2. Open the file and tap **Install** (enable **Unknown sources** if prompted).

> **Old Tablet Tip (Play Store Crash During Install):**
> If Google Play Protect crashes while scanning the APK on an older tablet, turn on **Airplane Mode**, temporarily disable **Google Play Store** (*Settings → Apps → Google Play Store → Force Stop → Disable*), install the APK, then turn Wi-Fi back on.

---

## ReFrame v1.5.3（繁體中文）

讓塵封在抽屜裡的舊 Android 平板重獲新生，變身專屬電子相框。專為舊款硬體優化設計，完全不依賴 Google Play 服務，平板端也無需登入 Google 帳號。

### v1.5.3 最新功能
* **雙指縮放、雙擊放大與拖曳瀏覽：** 支援雙指縮放（`1.0x`–`4.0x`）、雙擊切換 `2.5x` 放大及單指拖曳查看細節；恢復 `1.0x` 後可正常左右滑動切換相片。
* **7 天天氣預報：** 即時 Open-Meteo 天氣小工具新增 7 天預報列，並可在設定中自由開啟或關閉。
* **星期＋時段排程：** 亮度、音樂及鬧鐘均支援「星期幾＋時間」排程，並可在設定頁面直接管理鬧鐘排程。
* **亮度時段支援關閉螢幕（Screen Off）與全自動儲存：** 所有設定即時自動儲存，並將 **Configuration (JSON)** 匯出／匯入移至設定頁底部。
* **更穩定的 Google 雲端硬碟載圖：** 改用 OkHttp 單線程去重下載、自動重試、OAuth 權杖自動更新、200 MB 本機快取及高畫質縮圖備援。
* **介面與手勢優化：** 支援再次點擊螢幕隱藏控制列，並在「移動元件」模式支援拖曳角落調整元件大小。

### 功能亮點
* **支援舊款平板：** 相容 **Android 5.0+ (API 21)** 及 Amazon Fire OS。
* **免 Google Play 商店：** 獨立 APK 直接安裝，零多餘背景服務負擔。
* **彈性相片來源：**
  * **離線 SD 卡 / 本機資料夾：** 100% 隱私，無需網路即可播放（`.jpg`、`.png`、`.webp`）。
  * **共用 Google 雲端硬碟（資料夾 ID + API 金鑰）** 或 **私人 Google 雲端硬碟（OAuth 2.0）**：隨時從手機或電腦遠端更新相片。
* **豐富資訊與智慧控制：** 時鐘、拍攝日期與地點、即時天氣與 7 天預報、香港巴士（九巴／龍運／城巴）到站時間、背景音樂（SD 卡／Spotify）、日出喚醒鬧鐘，以及語音／Gemini／Google Home 控制。

### 快速安裝
1. 從 **Releases** 下載 `ReFrame-v1.5.3.apk` 至平板。
2. 點擊檔案並選擇**安裝**（若系統提示，請開啟**允許安裝未知來源應用程式**）。

> **舊平板安裝提示（安裝時 Play 商店閃退）：**
> 若舊款平板在掃描 APK 時導致 Google Play 安全防護閃退，請先開啟**飛航模式**，暫時停用 **Google Play 商店**（*設定 → 應用程式 → Google Play 商店 → 強制停止 → 停用*），完成安裝後再重新開啟 Wi-Fi 即可。

---

### Support / 支持開發
If ReFrame helped rescue an old tablet from the drawer, you can support development here / 如果 ReFrame 幫你成功拯救了舊平板，歡迎請我喝杯咖啡支持開發：
[Buy Me a Coffee](https://buymeacoffee.com/bakingtrick)
