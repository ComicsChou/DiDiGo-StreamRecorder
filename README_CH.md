# 🎬 DiDiGo StreamRecorder — 現代直播串流無人值守下載 & 錄製中心

<p align="center">
  <img src="icons/icon128.png" width="100" height="100" alt="DiDiGo StreamRecorder Logo" />
</p>

<p align="center">
  <b>專為現代 HLS / LL-HLS (`#EXT-X-PART`) / fMP4 動態切片直播打造的通用型瀏覽器擴充功能與本機錄影系統</b><br>
  支援 Chromium 核心瀏覽器 (Brave、Chrome、Edge)；Firefox 支援處於實驗性質
</p>

<p align="center">
  <a href="README_CH.md"><b>繁體中文 (完整版)</b></a> | 
  <a href="README.md"><b>標準版 (瀏覽器擴充功能)</b></a> | 
  <a href="README_EN.md">English</a> | 
  <a href="README_JA.md">日本語</a> | 
  <a href="README_DE.md">Deutsch</a> | 
  <a href="README_RU.md">Русский</a> | 
  <a href="README_ES.md">Español</a> | 
  <a href="README_FR.md">Français</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.4.9.1-brightgreen.svg" alt="Version 1.4.9.1" />
  <img src="https://img.shields.io/badge/Manifest-V3-blue.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Languages-7%20Languages-yellow.svg" alt="7 Languages" />
  <img src="https://img.shields.io/badge/Chromium-Supported-brightgreen.svg" alt="Chromium Supported" />
  <img src="https://img.shields.io/badge/Firefox-Experimental-orange.svg" alt="Firefox Experimental" />
  <img src="https://img.shields.io/badge/License-MIT-purple.svg" alt="License MIT" />
</p>

---

## ✨ v1.4.9 最新更新亮點

- 🚦 **下載能力控管與高重試自動煞車**：新增「最大同時下載數」與「可用頻寬上限 (Mbps)」設定，搭配每 5 秒即時回報下載速度與切片重試率，偵測到高重試率時自動暫緩新下載。
- ⭐ **優先下載序與快速置頂/置底排隊**：每條追蹤規則皆支援高 / 中 / 低優先級與 `⤒` / `▲` / `▼` / `⤓` 排序；達上限時進入「⏳ 排隊中」，釋出名額自動補位，並提供選配「高優先搶佔讓位」開關。
- 🎬 **雙軌 CMAF 空視訊清單自動降級**：修復 MyFreeCams 等雙軌串流在最高畫質回傳空視訊清單時只錄到音訊的問題，連續 3 次空清單自動切換備援畫質。
- 🛡️ **403 / 廣告過渡防空轉與自動解鎖**：強化 403 重試上限與自動模式初始解析失敗自動釋放鎖定。

---


## 📖 專案簡介與版本架構 (Introduction & Editions)

**DiDiGo StreamRecorder** 是一套專為現代網路串流設計的通用型直播下載與即時錄製工具（Manifest V3）。針對低延遲直播協定（如 LL-HLS `#EXT-X-PART` 微切片、fMP4 初始化區段、獨立音軌與定時排程追蹤），提供底層切片解析、排重鎖定、開播/中斷防抖偵測、單次時長上限防護與自訂大小分段存檔。

為兼顧輕量使用與進階多工需求，DiDiGo 採用 **「三層模組化架構」**：

| 版本 / 模組 | 定位與適用情境 | 核心功能 | 取得與執行方式 |
| :--- | :--- | :--- | :--- |
| **1. 🌐 瀏覽器擴充功能標準版**<br>*(Standard Extension)* | 免額外安裝軟體、即裝即用的輕量串流嗅探與錄影工具 | • M3U8 / LL-HLS / DASH / FLV (LIVE) 串流嗅探與下載<br>• **🕵️ 老闆鍵偽裝 (`Alt+B`)**、**🔇 巡檢分頁自動靜音**<br>• **📨 Discord / Telegram 遠端通知**、自訂 MB/GB 分段存檔 | 直接載入瀏覽器擴充功能（或由 Chrome 線上應用程式商店安裝） |
| **2. 🧩 外部站台擴充規則包**<br>*(External Add-on Pack `.json`)* | 模組化熱更新插槽，網站改版免重裝外掛 | • 透過匯入 `.json` 規則檔，動態擴充 CDN 代理白名單與防盜鏈標頭<br>• **🎯 內建網頁視覺化元素拾取器**：免開 F12，直接在網頁點一下離線／付費提示即可自動產生規則 | 於擴充功能「📁 存檔庫」頁籤點擊「📥 Import Pack (.json)」或使用視覺化點選擷取 |
| **3. 🚀 本機桌面引擎專業版**<br>*(Desktop Pro Engine `.exe`)* | 適合長時間掛機、多開錄製與雙軌自動無損合併的進階玩家 | • **`DiDiGoHub.exe`**：Windows 原生 GUI 啟動器、系統匣常駐、自動配置免安裝 FFmpeg<br>• **🖼️ 自動產出 4x4 十六宮格時間軸預覽縮圖 (`_preview.jpg`)**<br>• **💾 錄製期間即時硬碟空間警戒守護** ＋ **`DiDiGoMuxer.exe`** | 執行 `DiDiGoHub.exe` 或取得 `DiDiGo_Desktop_Pro` 免安裝綠色包 |

---

## ✨ 核心特色 (Key Features)

### 1. ⚡ 支援標準 HLS 與低延遲 LL-HLS (`#EXT-X-PART`) 串流下載
- **微切片底層解析**：攔截低延遲 HLS (`lowLatency`) 串流，解析包含在 `#EXT-X-PART` 內的獨立微切片。
- **動態輪詢清理**：自動清洗 M3U8 輪詢網址中過期的 `HLS_msn` 與 `HLS_part` 阻礙參數，取得最新播放列表。
- **前導片段過濾**：識別並跳過播放清單中的前導廣告或過渡標籤，連線穩定後切入主視訊內容。

### 2. 📺 直播畫質動態適配與解析度選單
- **依串流實際提供動態適配**：下載頁面與選單完全依據當前直播 Master Playlist 實際具備的解析度動態渲染（如 1080p、720p、480p 或特製解析度），不寫死固定選項。
- **子流智慧推導**：若頁面僅暴露單一子切片，亦能推導出串流可用之變體，並預設以「🌟 自動最高畫質 (Best)」為優先。
- **一鍵快捷切換**：依實際可用畫質動態產生快捷按鈕，錄製中切換畫質亦能重啟下載。

### 3. 📁 內建錄製存檔庫 & 歷史記錄 (Library & History)
- **存檔庫分頁**：直接在彈出視窗第三分頁檢視歷史錄製成果，掌握每位主播的存檔時間、檔案大小與分段卷數。
- **快速開啟資料夾**：一鍵在系統「下載」管理員中定位已完成的影片檔，或清除歷史記錄維持整潔。

### 4. ⏱️ 單次錄製時長上限防護 (Max Duration Limit)
- **硬碟空間保護機制**：可自訂錄製上限（如 30 分鐘、60 分鐘、120 分鐘、240 分鐘或不限時）。
- **超時自動封裝**：錄製時間到達上限後，系統將安全收尾並自動存檔停止，防止掛機無人值守時硬碟容量過度耗用。

### 5. 🌐 串流協定相容性矩陣與可追溯測試紀錄

本專案針對未加密之標準 HLS / LL-HLS / fMP4 串流協定設計解析與封裝機制。為確保資訊真實可信，**所有標為「已驗證」之項目皆須連結至 [`TEST_RECORDS.md`](TEST_RECORDS.md) 中的可追溯測試紀錄**；尚未具備真人實機完整測試紀錄之串流架構與瀏覽器，一律誠實標記為 **「實驗性 (Experimental)」** 或 **「未驗證 (Unverified)」**：

| 測試對象 / 串流架構 | 協定 / 機制 | 自動化邏輯測試 | 真人實機測試 | 影音處理方式 | 狀態與限制說明 |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **本機管理中心 (`app/server.js`)** | HTTP API / FFmpeg 調度 | ✅ [已驗證 (TR-LOCAL-001)](TEST_RECORDS.md#tr-local-001) | ➖ 本機服務 | FFmpeg 雙軌合併 / 分段 | 支援 Extension ID 初次配對與白名單鎖定 |
| **代理重導向與防抖狀態機** | `PROXY_FETCH` / 停止決策 | ✅ [已驗證 (TR-LOCAL-002)](TEST_RECORDS.md#tr-local-002) | ➖ 核心邏輯 | ➖ | 阻擋非白名單與內網重導向；中斷需連續確認 |
| **Add-on 規則包動態擴充機制** | JSON 規則匯入 / 熱更新 | ✅ [已驗證 (TR-LOCAL-002)](TEST_RECORDS.md#tr-local-002) | ➖ 核心邏輯 | 動態白名單 / DOM 規則 | 支援匯入外部 `.json` 擴充 CDN 與狀態選擇器 |
| **LL-HLS 低延遲微切片架構** | `#EXT-X-PART` / `#EXT-X-MAP` (fMP4) | ✅ [解析邏輯測試](TEST_RECORDS.md#tr-local-002) | 🧪 實驗性 (待補實機紀錄) | 影音同軌 / 獨立音軌 | 具備微切片輪詢與前導標籤過濾邏輯；特定平台 DOM 選擇器需搭配 Add-on 與真人實測確認 |
| **HLS 音畫分離雙軌串流架構** | Master Playlist + 獨立 Audio M3U8 | ✅ [白名單與邏輯測試](TEST_RECORDS.md#tr-local-002) | 🧪 實驗性 (待補實機紀錄) | Master 推導 / 雙軌合併 | 具備主清單回推與獨立音軌配對邏輯；建議搭配 Desktop Pro (`FFmpeg`) 自動合流 |
| **標準 HLS (`.ts` / `.m4s`) 公開直播** | 標準 `#EXTINF` 切片清單 | ✅ [白名單與邏輯測試](TEST_RECORDS.md#tr-local-002) | 🧪 實驗性 (待補實機紀錄) | 視訊音訊同軌 | 支援畫質變體推導與自動分段下載 |
| **HTTP-FLV / 直播串流 (`.flv`)** | HTTP-FLV 連續串流 | ✅ [白名單與邏輯測試](TEST_RECORDS.md#tr-local-002) | 🧪 實驗性 (待補實機紀錄) | 轉派本機 FFmpeg / 瀏覽器存檔 | 支援 17LIVE、浪直播等串流嗅探，一鍵轉送本機 FFmpeg 進行無損封裝存檔 |
| **一般 HTML5 `<video>` / MSE 播放器** | `captureStream()` / `MediaSource` | ➖ | ❓ 未驗證 / 實驗性 | 瀏覽器即時擷取封裝 | 僅適用於無 DRM 加密與無特殊存取控制之公開串流 |

#### 📋 測試紀錄索引 (詳見 [`TEST_RECORDS.md`](TEST_RECORDS.md))
| 紀錄編號 | 測試日期 | 作業系統 | 測試環境 | DiDiGo 版本 | 測試範圍 | 結果 | 已知限制 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [**TR-LOCAL-001**](TEST_RECORDS.md#tr-local-001) | 2026-10-22 | Windows (Node 22) | 本機迴路 `127.0.0.1` | v1.4.0 | 本機管理中心 API 安全、Extension ID 配對鎖定、程序清理 | ✅ 通過 | 僅驗證本機伺服器安全與程序控制，不包含外部直播站台連線 |
| [**TR-LOCAL-002**](TEST_RECORDS.md#tr-local-002) | 2026-10-22 | Windows (Node 22) | 本機測試伺服器 & Mock | v1.4.0 | `PROXY_FETCH` 逐步重導向攔截、直播停止狀態機與 Add-on 規則包邏輯 | ✅ 通過 | 真實網站前端 DOM 選擇器若改版，仍需透過 Add-on 更新並由真人實機驗證 |
| [**TR-LOCAL-003**](TEST_RECORDS.md#tr-local-003) | 2026-10-25 | Windows (Node 22) | 本機單元測試套件 | v1.4.1 | Add-on `probeActions` 站台嗅探、自動解凍與 DOM 喚醒邏輯 | ✅ 通過 | 前端若改動全域變數名稱需在 Add-on 規則包同步更新 |
| [**TR-LOCAL-004**](TEST_RECORDS.md#tr-local-004) | 2026-10-31 | Windows (Node 22) | 本機單元測試套件 | v1.4.2 | 任務生命週期、斷線重連、Master 畫質解析、全域 i18n 與 24 小時制日誌 | ✅ 通過 | 真實 CDN 節點若出現未知加密保護，仍需真人實測確認相容性 |

> 💡 如需登記真人實機測試結果，請依 [`TEST_RECORDS.md`](TEST_RECORDS.md) 中的範本填寫（請勿寫入真實個人頻道網址、Token、Cookie 或未授權內容）。

> [!WARNING]
> **合規與授權宣告**：
> 1. 上述矩陣僅為通用串流協定技術相容性測試結果，**不代表任何第三方平台授權或許可使用者任意錄製或轉載內容**。
> 2. 各平台服務條款（Terms of Service）通常對未經授權的內容錄製、截取與散布設有限制；使用者應自行確認內容授權與法律合規性。
> 3. 本工具**不具備亦不提供**規避 DRM（數位版權管理）、繞過付費牆或存取控制之技術。

### 6. 🎯 自訂多個追蹤目標 & 每 5 分鐘節流巡檢 (無人值守)
- **多目標獨立管理**：支援將指定公開直播頁面加入追蹤清單，支援通配符（如 `example.com/channel*`）。
- **輕量省電巡檢**：每 5 分鐘巡檢一次，避免持續高頻請求造成客戶端 CPU 與網路頻寬浪費。
- **單一分頁排重鎖定**：實施「一個來源網頁只開一個下載工作台」的狀態持久化與鎖定機制，防止重複開啟視窗。

### 7. 📦 自訂大小自動分段存檔 & 靜默下載 (Auto-Split & Silent Save)
- **隨意設定分段門檻**：支援依 `MB` 或 `GB` 單位自動分段（例如每 200 MB、500 MB、1 GB 存一卷，設 0 代表不分段單檔）。
- **獨立初始化檔頭**：每個新 fMP4 分卷頭部皆自動附帶 `#EXT-X-MAP` 初始化檔頭 (`init.mp4`)，使大部分主流播放器皆可正常識別各段分卷。
- **免手動確認**：透過 Chrome/Brave Downloads API 整合，避免每次分段皆彈出瀏覽器另存新檔確認框，自動存入指定的「下載」子目錄。

### 8. 🕵️ 進階隱私防護、遠端通知與視覺化規則擷取 (Pro Utilities)
- **🕵️ 旗艦級老闆鍵偽裝模式 (`Alt + B`)**：在下載工作台點擊「老闆鍵偽裝」或按下 `Alt + B`，瞬間將整頁替換為 1:1 高仿真 **Google Sheets / Excel 雲端成本分析報表**，分頁標題與分頁圖示 (Favicon) 一併偽裝為綠色試算表圖示，並自動打碼敏感網址；右上角低調展示同步進度，後台下載錄製絲毫不中斷，安全隱蔽性 100%。
- **🔇 背景巡檢自動靜音**：定時開啟追蹤分頁探測時預設自動靜音，防止深夜掛機突然爆出聲音。
- **🎯 免開 F12 視覺化元素拾取器**：於「存檔庫 -> Add-on 規則包」點擊「🎯 網頁點選擷取」，直接在網頁上點擊離線或私人付費提示框，即自動計算 CSS Selector 並存入規則包。
- **📨 Discord / Telegram 遠端通知**：支援填入自訂 Webhook 網址，開播自動錄製與分段存檔完成時即時推播至手機。
- **🖼️ 自動九宮格時間軸預覽圖 & 硬碟警戒守護 (`Desktop Pro`)**：本機管理中心錄製完成後自動透過 FFmpeg 產出 `4x4` 時間軸預覽圖 (`_preview.jpg`)，並於硬碟剩餘空間不足時自動優雅收尾存檔。

---

## 🖥️ 介面預覽 (UI Preview)

| 功能面板 | 功能說明 |
| :--- | :--- |
| **📡 當前頁嗅探 & 畫面擷取** | 即時偵測當前分頁的所有串流，提供網頁播放器 CaptureStream 錄製與 MSE 緩衝抓取。 |
| **🎯 自訂多個追蹤頁** | 管理多個目標頁面規則、自訂個別儲存目錄、設定每 5 分鐘巡檢週期與分段大小。 |
| **🔴 下載器工作台** | 獨立下載介面，清楚顯示名稱、目前傳輸速率 (MB/s)、分卷進度與即時日誌。 |

---

## 🚀 安裝指南 (Installation)

本擴充功能依據 Manifest V3 標準打造，推薦使用基於 Chromium 核心的現代瀏覽器（Google Chrome、Brave、Microsoft Edge）。

### 🦁 Chromium 核心瀏覽器 (Chrome / Brave / Edge)
1. 取得本專案原始碼：
   ```bash
   git clone https://github.com/ComicsChou/DiDiGo-StreamRecorder.git
   ```
2. 打開瀏覽器並前往擴充功能管理頁面：
   - **Chrome**: `chrome://extensions/`
   - **Brave**: `brave://extensions/`
   - **Edge**: `edge://extensions/`
3. 開啟右上角的 **「開發人員模式 (Developer mode)」**。
4. 點擊 **「載入未封裝項目 (Load unpacked)」**。
5. 選取本專案根目錄（即包含 `manifest.json` 的資料夾）。
6. 安裝完成！點擊瀏覽器工具列上的 DiDiGo 圖示即可開始使用。

### 🦊 Mozilla Firefox 相容性提示
- 本專案已提供 `browser_specific_settings`，支援在 Firefox（版本 109+）以暫時性附加元件（`about:debugging`）載入進行技術測試。
- 惟因 Firefox 對部分 Manifest V3 service worker、`declarativeNetRequest` 與背景下載行爲與 Chromium 存在差異，建議在 Chrome 或 Brave 下獲得最完整與穩定的自動化體驗。

---

## 💡 使用教學與運作限制 (Usage & Technical Constraints)

### 方式 A：當前頁面直接錄製 (Video CaptureStream / MSE 攔截)
1. 進入任何直播或影片播放網頁。
2. 點擊右上角 **DiDiGo 圖示**。
3. 點選 **「🎥 手動開始錄製畫面」**，或勾選 **「⚡ 自動偵測模式 (開播即錄，下播即停)」**。
4. **重要環境限制**：此模式直接攔截網頁播放器 DOM 視訊元素與 MediaSource 緩衝，**來源直播分頁必須保持開啟**；若分頁被關閉、或遭作業系統／瀏覽器省電機制休眠暫停（Tab Discarding），畫面擷取將隨之中斷。

### 方式 B：無人值守追蹤目標直播頁面 (M3U8 下載工作台)
1. 開啟 DiDiGo 彈窗，切換至 **「🎯 自訂多個追蹤頁」** 標籤。
2. 點擊 **「➕ 加入目前瀏覽的網頁」** 或手動輸入公開直播網址。
3. 確認巡檢週期（預設：每 5 分鐘巡檢一次）。
4. **背景工作分頁機制**：當偵測到開播時，擴充功能會自動建立專屬的「下載工作台（Downloader Tab）」以拉取切片。只要瀏覽器主程序保持運行且電腦未進入系統睡眠，下載工作台即可持續運行；若電腦進入睡眠或網路連線中斷，切片請求會超時中斷。

### 方式 C：搭配本機 FFmpeg 管理中心 (傻瓜式一鍵執行檔 `.exe` 獨立錄製)
1. 進入專案目錄（或 `dist/DiDiGo_Desktop_Pro/` 綠色免安裝目錄），直接雙擊執行 **`DiDiGoHub.exe`**（服務僅監聽於本機 `127.0.0.1:3000`，支援最小化至右下角系統匣常駐；若電腦尚未安裝 FFmpeg，啟動器會提示並支援一鍵自動下載配置至 `app/bin/ffmpeg.exe`，免手動設定環境變數）。
2. 在擴充功能嗅探到的卡片上點擊 **「🖥️ 傳送至 DiDiGo App (FFmpeg)」**，首次連線會自動完成 Extension ID 白名單配對鎖定，並由本機 FFmpeg 進行雙軌影音合併與切片錄製；或雙擊 **`DiDiGoMuxer.exe`** 自動掃描／拖曳合併音畫分離檔案。
3. **優勢**：由本機獨立程序直接透過 HTTP 抓取串流存檔，錄製期間即使關閉瀏覽器分頁亦不影響本機 FFmpeg 進行中的任務。

### 方式 D：匯入外部站台擴充規則包 (Add-on Pack `.json` 熱更新)
1. 點擊瀏覽器右上角 DiDiGo 圖示，切換至 **「📁 存檔庫」** 頁籤。
2. 在底部 **「🧩 站台擴充規則包 (Add-on Pack)」** 區塊點擊 **「📥 匯入規則包 (.json)」**，選取擴充包（如 `addons/live-sites-addon-pack.json`）。
3. 即可動態擴充 CDN 白名單網域與站台下播／私人秀 DOM 選擇器，目標網站改版時無須重新安裝擴充功能。

---

## ⚙️ 專案技術架構 (Architecture)

```text
DiDiGo/
├── manifest.json              # Chrome MV3 擴充功能設定清單 (最小化必要權限)
├── background.js              # Service Worker：封包嗅探、逐步重導向校驗、Add-on 動態白名單、5分鐘巡檢
├── content.js                 # Content Script：安全 postMessage 來源校驗、注入腳本與擴充後台通訊
├── inject.js                  # 注入至網頁 MAIN 環境：純邏輯防抖狀態機、DOM 選擇器監測、CaptureStream 錄製
├── downloader.html / .js      # 獨立 M3U8 / LL-HLS 下載工作台介面與 fMP4 分段封裝邏輯
├── popup.html / .js           # 擴充功能控制彈窗、追蹤規則管理、Add-on 規則包匯入與 Extension ID 自動配對
├── partner.js                 # 贊助與推廣安全模組 (XOR 混淆防爬蟲，符合 MV3 與無外部腳本規範)
├── DiDiGoHub.exe              # Windows 原生 GUI 智慧啟動器 (系統匣常駐 + 自動檢測/下載免安裝 FFmpeg)
├── DiDiGoMuxer.exe            # Windows 原生極速合併工具 (支援檔案拖曳或雙擊自動掃描配對合併)
├── addons/                    # 外部可熱更新之站台擴充規則包範本 (live-sites-addon-pack.json)
├── app/
│   ├── server.js              # 本機 FFmpeg 管理中心 (綁定 127.0.0.1、Extension ID 白名單鎖定、路徑防護)
│   └── public/                # 管理控制台靜態介面 (含安全授權設定面板與 FFmpeg 狀態偵測)
└── icons/                     # 擴充功能與執行檔圖示資源
```

---

## 💖 贊助與支持開發 (Donate & Support)

如果 **DiDiGo StreamRecorder** 幫您節省了寶貴時間，歡迎小額贊助支持我們持續維護站台相容性與開發新功能（詳細贊助與推廣設定請參閱 [`SPONSOR_AND_MONETIZATION_GUIDE.md`](SPONSOR_AND_MONETIZATION_GUIDE.md)）：

- ☕ **Ko-fi 贊助 / 取得 Desktop Pro 懶人包**：[https://ko-fi.com/didigo](https://ko-fi.com/didigo)
- 🛡️ **跨區解鎖與串流加速推薦（Surfshark VPN，含推廣連結）**：[前往取得優惠方案](https://get.surfshark.net/SH5od)

---

## ⚠️ 免責聲明 (Disclaimer)

- 本工具僅供個人技術學習、網路串流除錯與合理備份之用。
- 使用者應嚴格遵守所在地區法律及各網站之服務條款（Terms of Service）。請勿利用本工具進行侵犯版權或非授權之商業散布行為。
- 專案開發者不對使用者的任何行為及衍生責任承擔法律責任。

---

## 📄 開源授權 (License)

本專案採用 [MIT License](LICENSE) 授權開放。
