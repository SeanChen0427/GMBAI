# AGENTS.md — GMB 地圖排名 AI 工具箱

給後續接手這個 repo 的任何 AI 協作工具（Claude Code、Codex 等）看的專案說明。這份文件跟著 repo 走，換工具、換機器都要能看懂目前狀況。

## 這是什麼

熊恩Sean「Google 商家地圖獲客實戰」課程的學員工具頁。單頁靜態網站，教學員照三個步驟操作：

1. 用 Gemini Gem「地圖關鍵字發想大師」找出地圖搜尋關鍵字
2. 用 Gemini Gem「商家說明優化大師」把關鍵字寫成商家說明文案
3. 用 Make.com 串接 Gemini API，搭配 Gemini Gem「五星客服指令生成器」自動回覆 Google 商家評論

三個 Gem 的完整 system prompt 內容同時寫死在 `index.html`（給網頁複製按鈕用）跟 `gems/*.md`（純文字備份，方便之後編輯內容時不用改 HTML）。**兩邊內容必須保持一致**，改其中一邊記得同步修改另一邊。

## 技術棧與原因

單一 `index.html` 靜態檔，不需要建置流程：

- Tailwind CSS（CDN 版）
- React 18 + ReactDOM（UMD 版）+ Babel standalone（瀏覽器內即時轉譯 JSX）
- Lucide icons（CDN 版）

這是熊恩Sean 所有課程小工具共用的做法（可參考 https://github.com/SeanChen0427/Image-Hosting），優點是可以直接丟 GitHub Pages，不需要 npm/build 流程。**新增功能時請維持這個單檔模式**，不要引入 npm/Vite 之類的建置工具，除非使用者明確要求換架構。

## 版型規範（不要隨意更動）

頁首／頁尾樣式是熊恩Sean 所有工具頁共用的品牌識別，來自 `Image-Hosting` repo 的版型：

- 頁首：圓形大頭照（`https://i.ibb.co/35mStRnx/Gemini-Generated-Image-8xg52z8xg52z8xg5.jpg`）→ 徽章 pill「熊恩Sean 社群經營 x AI實戰 課程專屬」→ H1 標題 → 一段說明文字
- 頁尾：「CONNECT WITH SEAN」標題 → 4 個社群連結按鈕（Instagram / Facebook / Threads / LINE）→ 版權列「© 熊恩Sean • AI 實戰教學系列工具」

徽章文字固定是「熊恩Sean 社群經營 x AI實戰 課程專屬」，**不要**改成課程專屬的自訂文字（曾經改過一次又被要求改回來）。

中間內容（本頁的三步驟卡片、外部連結按鈕）才是這個工具頁專屬、可以自由調整的部分。

## 內容語言與風格

- 全部繁體中文，不使用 emoji
- Gem 卡片裡的示範店名固定用「星際萌寵」（五星客服指令生成器的範例本來就用這個名字，不要改掉）

## 響應式排版規則

`ExternalToolLink` 元件預設 `w-full`（手機版滿版，避免按鈕寬度不一）。需要在桌機版並排、依內容寬度排列時，呼叫端要另外加 `sm:w-auto`（例如頂部的「本課程使用工具」快捷列）；需要跟旁邊的按鈕平分寬度時要加 `sm:flex-1`（例如每個 Gem 卡片底部「複製說明內容」+「開啟 Gemini」那一排）。修改按鈕排版時延用這個模式，不要讓按鈕在手機版變回不等寬。

## 子頁面：商家月報產生器（`monthly-report/index.html`）

2026-07-10 新增的第二個工具頁，靈感來自外部系統（googlemapproject.on-forge.com 的自動月報），但刻意做成**免登入、免後端**的版本：學員自己從 Google 商家後台「成效」頁抄數據進表單，前端即時產出含環比成長率、關鍵字排行、SVG 趨勢圖、AI 分析段落的月報，用瀏覽器列印存成 PDF。

設計重點：

- 與首頁同一套技術棧與頁首頁尾版型，單檔即可部署
- 數據存 `localStorage`（key：`gmb-monthly-reports-v1`），同商家下個月產報告時自動帶入上月數字算成長率；有兩個月以上紀錄才會出現趨勢圖區塊
- 趨勢圖是純 SVG、關鍵字排行是 CSS 長條，**刻意不用 Chart.js**（列印安全、少一個 CDN 依賴），改欄位定義只要動 `METRICS` 常數
- 範例數據按鈕用「星際萌寵」（遵守示範店名規範）
- 列印樣式：`.no-print` 隱藏網站頁首頁尾與表單，只印報告本體
- 首頁 `index.html` 的「課後實戰」卡片以相對路徑 `monthly-report/` 連過來

### 自動抓取模式（2026-07-10 加入，Sean 指定的方向）

Sean 明確要求「學員自己申請 GBP API、自己填憑證」而不是 Sean 中央代管，AI 分析也用學員自己的 Gemini API Key（呼應課程 STEP 3 已教過去 AI Studio 申請金鑰）。實作：

- **GBP OAuth（純前端，無後端）**：學員照頁面內建的六步驟教學（`SetupGuide` 元件）建自己的 GCP 專案 → 啟用 4 支 API（Business Profile Performance / Account Management / Business Information / 舊版 Google My Business API 抓評論）→ 提交 GBP API 存取申請（唯一要等 Google 審核的步驟）→ OAuth 同意畫面停「測試模式」加自己 email 當測試使用者（免送驗證）→ 建網頁應用程式 OAuth Client ID，「已授權的 JavaScript 來源」填工具頁網域（教學文字用 `window.location.origin` 動態顯示，部署到哪就顯示哪）
- 連結流程：Google Identity Services token flow（`initTokenClient`，scope `business.manage`，token 一小時效期不落地）→ 列帳號 → 列商家 → 選店 → 一次抓「本月＋上月」每日成效加總（`fetchMultiDailyMetricsTimeSeries`，曝光=四個 IMPRESSIONS 指標加總、互動=通話+網站+導航+CONVERSATIONS）＋月粒度搜尋關鍵字（threshold 值有 fallback）＋舊版 v4 評論（分頁掃描、只計報告月份、失敗就靜默略過讓學員手填）
- **Gemini 一鍵分析**：學員貼自己的 API Key（`type=password` 欄位），前端直接打 `generativelanguage.googleapis.com`（模型常數 `GEMINI_MODEL`，目前 `gemini-2.5-flash`），產出填入分析欄；「複製提示詞」保留為備用路徑
- Client ID 與 Gemini Key 存 `localStorage`（key：`gmb-report-settings-v1`），只在學員自己瀏覽器
- 手動填寫模式完整保留（API 還沒核准前的過渡、也是備援）
- 錯誤訊息都翻成學員看得懂的中文（`explainGbpError`：401 重新連結、403 提示 API 未啟用/未核准/非管理員帳號）
- **測試現狀**：OAuth 與 API 呼叫用 stub 模擬過整條管線（連結→列店→抓取→填表→環比正確），但**還沒用真實憑證跑完 OAuth**——Sean 2026-07-10 已在自己的 GCP 專案（starpet）實測到啟用 API 這一步
- **舊版評論 API 的真相（2026-07-10 爬文查證）**：一開始以為它死了（新專案搜不到、直達連結載入錯誤），後來查官方 basic-setup 文件確認是**刻意隱藏**——「Google My Business API 只對已提交並通過存取權申請的使用者顯示」。評論功能仍在 `mybusiness.googleapis.com/v4`（官方 review-data 文件 2025-08 更新、無除役公告），`fetchMonthReviews` 的端點寫法正確不用改。教學步驟 3 已加註：核准後回程式庫再搜尋啟用；Console UI 啟用頁有已知的載入失敗 bug，備案是 Cloud Shell 跑 `gcloud services enable mybusiness.googleapis.com`

另外 2026-07-10 修了一個共用 `Icon` 元件的舊 bug：`window.lucide.icons` 的 key 是 PascalCase（如 `Eye`），原本用 kebab-case 查找導致所有 lucide 圖示從未渲染。兩個頁面的 `Icon` 元件都已改為轉 PascalCase 後查找。

## 目前狀態（2026-07-01）

- 已完成第一版並推上 https://github.com/SeanChen0427/GMBAI（分支 `main`）
- **GitHub Pages 尚未啟用**：要到 repo Settings → Pages，Source 設成 `main` 分支 `/ (root)`，才會有對外可分享的網址
- 三個「開啟 Gemini 建立 Gem」按鈕目前都指向通用網址 `https://gemini.google.com/app`。等熊恩Sean 把三個 Gem 實際在 Gemini 建好、產生各自的分享連結後，應該把 `index.html` 裡的 `GEMINI_URL` 常數或個別按鈕換成對應的 Gem 分享連結
- Make.com 自動化那個 STEP 3 卡片目前只有文字說明兩個步驟，還沒有情境截圖／圖解，如果之後要加圖解可以參考 6W 工具頁（`../6W主題專講提示詞產出幫手/index.html`）裡 API Key 說明區塊的做法（灰底步驟卡 + 展開/收合）
- 內部規劃筆記 `工作筆記.md` 刻意不放進這個 repo（`.gitignore` 排除），只留在本機

## 常見後續任務

- 更新 Gem 內容：同時改 `index.html` 裡 `GEMS` 物件的 `content` 欄位，以及 `gems/` 對應的 `.md` 檔
- 新增第四個 Gem 或新步驟：比照 `GemCard` 元件的 props（`stepLabel`、`title`、`subtitle`、`description`、`content`），在 `GEMS` 物件加一筆，再呼叫 `<GemCard gemKey="..." gem={GEMS.xxx} .../>`
- 本機預覽：`python3 -m http.server 8934`，開 `http://localhost:8934/index.html`（純開啟 file:// 也可以看畫面，但 clipboard 複製功能在非 https/localhost 環境可能被瀏覽器擋掉，建議用本機伺服器測試）
