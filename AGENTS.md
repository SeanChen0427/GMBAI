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
