# 課堂搶答系統

本專案是大學部軟體工程課程期末專題，目的是提供課堂活動中的教師與學生一套本機搶答流程。教師可以建立活動、匯入 Guided Notes、開放學生加入並控制搶答階段；學生以小組參與並提交答案。活動結束後，學生可查看各題勝出組別與答案，教師可查看完整作答紀錄，並預覽後將結果寫回 Google Sheets。

系統以本機模擬為主要情境，也支援將服務設定為可信任的教室區域網路位址，供同一網路內的學生裝置連線。預設 API 綁定 `127.0.0.1`，其他電腦或手機無法直接連線；若只在同一台電腦模擬不同身分，可使用不同瀏覽器、無痕視窗或不同瀏覽器個人資料。

## 功能介紹

| 功能 | 用途 |
| --- | --- |
| 教師登入與角色切換 | 教師使用設定的帳密登入；應用程式提供返回角色選擇的操作。學生可選擇學生身分。 |
| 活動與加入管理 | 教師建立活動並取得活動代碼，決定何時開放學生加入。學生建立小組或輸入小組邀請碼加入。 |
| 小組與即時狀態 | 教師查看小組名冊及在線狀態；同組學生查看本組狀態。小組最多容納兩位在線學生。 |
| Guided Notes 匯入 | 教師連結 Google 試算表工作表，辨識題號、題目及作答欄位，並匯入題目與填空對應。 |
| 搶答與答案提交 | 教師開始搶答後，學生依題目填寫各空格並提交。每組每題只接受第一次作答；每題第一筆受理答案為勝出答案。搶答沒有倒數時間，持續至教師手動結束。 |
| 即時進度與結果 | 搶答期間教師可查看各題已作答組別與進度；學生只能查看本組的即時作答狀態。活動結束後，學生可查看各題勝出組別及答案。 |
| 教師歷史與檢討 | 教師可瀏覽自己建立的活動，並在活動結束後查看完整作答紀錄。 |
| Guided Notes 匯出 | 教師建立答案預覽並確認後，將勝出組別與答案寫回原試算表；系統會檢查目標格，避免覆寫已有內容。 |
| 工作階段恢復 | 重新載入頁面可恢復已保存的本機工作階段；工作階段結束或過期時，需重新選擇角色或依畫面指示重新加入。 |

## 系統架構

### 技術

- 前端：React、TypeScript、Vite、Tailwind CSS
- 後端：Node.js、Express、TypeScript、WebSocket（`ws`）
- 資料庫：SQLite（`better-sqlite3`）
- 共用資料契約：TypeScript workspace `@quiz-buzzer/shared`
- 測試：Vitest
- Guided Notes：Google Sheets API（`googleapis`）

### 專案目錄

| 路徑 | 說明 |
| --- | --- |
| `client/` | React 前端、畫面元件及呼叫 API / WebSocket 的服務。 |
| `server/` | Express API、WebSocket 即時服務、應用服務、資料存取及資料庫遷移。 |
| `shared/` | 前後端共用的資料型別與 API / 即時事件契約。 |
| `tests/` | 單元、整合與驗收測試，依功能分類。 |
| `specs/` | 功能規格、規劃、資料模型、任務及驗收文件。 |
| `diagrams/` | PlantUML 原始圖與產生的 PNG 圖。 |
| `data/` | 本機 SQLite 資料庫所在目錄；資料庫檔案不納入 Git。 |
| `.env.example` | 本機環境設定範例。請複製為 `.env` 後填入設定。 |
| `THIRD_PARTY_NOTICES.md` | 第三方套件與授權來源記錄。 |

前端依功能拆分為 `user-stage-sync`、`buzzer-flow`、`results-review` 及 `guided-notes`；後端也以相同功能領域分層，主要包含 API 路由、application 服務、persistence 資料存取，以及需要時使用的 realtime 或 Google Sheets 整合。`server/src/app.ts` 負責建立 Express 應用程式、掛載各功能路由並啟動 WebSocket 與 SQLite。前後端透過 `shared/` 的契約保持資料格式一致。

SQLite 遷移檔位於 `server/src/features/user-stage-sync/persistence/migrations/`，啟動資料庫時會套用尚未執行的遷移。建置後端時，遷移檔會複製至執行輸出所需的位置。

## 運作機制

### 活動與小組流程

1. 教師登入並建立活動，取得活動代碼。
2. 教師可先匯入 Guided Notes 題目，再明確開放學生加入。
3. 學生輸入活動代碼，建立小組並取得邀請碼，或以邀請碼加入現有小組。加入僅在活動準備階段開放；每組最多兩位在線學生。
4. 教師開始答題後，活動進入搶答階段，停止加入新組別。
5. 教師手動結束活動後，系統提供結果檢視與匯出流程。

### 答案提交與即時更新

前端透過 HTTP API 建立活動、加入小組及提交答案；伺服器會依工作階段身分、活動階段和組別關係驗證操作，並將資料存入 SQLite。答案提交會在資料庫交易中處理，限制每組每題只能提交一次，並依受理順序記錄每題第一筆答案為勝出答案。

前端另以 WebSocket `/ws` 訂閱有權存取的活動。伺服器推送活動階段、教師小組名冊與作答進度，或同組成員狀態；不同身分收到的資料範圍不同。重新連線時伺服器會傳送目前狀態快照，前端依版本資訊套用更新，以避免舊事件覆蓋新狀態。

學生連線中斷時，伺服器會依工作階段逾時規則處理離線狀態及席位釋出；教師離線時也有活動狀態的逾時處理。詳細規則可參考 `server/src/features/user-stage-sync/application/` 與 `specs/` 中對應文件。

### Guided Notes 匯入與匯出

匯入時，後端透過 Google Sheets API 讀取工作表，依版面辨識題號、題目及填答空格，並將題目與每個空格的位置保存至 SQLite。若格式不明確、題號重複或找不到安全的填答格，匯入會回報錯誤，避免猜測儲存格位置。

活動結束後，教師可建立匯出預覽。確認寫回前，伺服器會重新檢查試算表結構、目標格是否仍為空白，以及答案結果是否與預覽時一致；寫入後也會讀回驗證。預覽有效時間為五分鐘。Google Sheets 整合的自動化測試使用替代 gateway 驗證流程；是否可連接特定試算表仍取決於服務帳戶設定及分享權限。

## 環境需求

- Node.js `22.12` 或更新版本（可能需額外安裝）。
- npm（通常可隨 Node.js 一同安裝）。
- 以下指令以 Windows PowerShell 為例；其他作業系統請使用相應的 shell 指令。
- Guided Notes 需要 Google Cloud 專案、Google Sheets API 和有試算表權限的服務帳戶；這項設定可在完成一般安裝後再處理。

## 使用方式

### 第一次安裝

1. 在 Windows PowerShell 開啟專案根目錄並安裝套件：

   ```powershell
   cd "$env:USERPROFILE\Desktop\quiz-buzzer"
   npm.cmd ci
   ```

2. 建立本機設定檔（若 `.env` 已存在，請保留，不要覆蓋）：

   ```powershell
   if (-not (Test-Path .env)) { Copy-Item .env.example .env }
   ```

3. 確認 `.env` 中教師帳密已設定。預設值為帳號 `teacher`、密碼 `0000`；可改用自己的 `TEACHER_USERNAME` 和 `TEACHER_PASSWORD`。這兩項不可留白，否則 API 無法啟動。其他變數用途和區域網路設定範例請參考 [`.env.example`](./.env.example)。
4. 依照下方「啟動與關閉」開啟服務。一般本機使用不需要先執行建置或測試。

`.env` 是本機設定檔，已列入 `.gitignore`。請勿將它或其中的帳密、金鑰提交至 GitHub。

### 啟動與關閉

需要使用系統時，開啟兩個 PowerShell 視窗，並在兩個視窗都切換到專案根目錄。**每次重新啟動服務時都要同時啟動 API 和前端**；如果兩個服務仍在執行，只需在瀏覽器開啟或重新整理頁面。

視窗一啟動 API：

```powershell
npm.cmd run dev --workspace=server
```

視窗二啟動前端：

```powershell
npm.cmd run dev --workspace=client
```

在瀏覽器開啟 Vite 顯示的網址，預設為 <http://127.0.0.1:5173/>。`http://127.0.0.1:3000/` 是 API，不提供前端首頁；可開啟 <http://127.0.0.1:3000/health> 查看 API 是否回應。

要關閉服務時，在兩個 PowerShell 視窗分別按 `Ctrl+C`。下次使用時不必重新安裝套件或複製 `.env`，回到專案根目錄後重新執行上述兩個啟動指令即可。SQLite 資料保存在 `data/`，不會因關閉開發服務而清除。

### 選擇性：測試與建置

日常啟動不需要執行這些指令。要執行測試或產生建置輸出時，在專案根目錄操作：

```powershell
npm.cmd test
npm.cmd run build
```

`npm.cmd test` 使用 Vitest 執行測試；`npm.cmd run build` 依序建置 `shared`、`server` 和 `client`。若要啟動建置後的 API，可執行：

```powershell
npm.cmd run start --workspace=server
```

此 `start` 指令不會自動載入 `.env`，啟動前須先將必要設定載入程序環境。平常本機開發請使用前述 `npm.cmd run dev --workspace=server`，它會透過 Node.js `--env-file` 載入根目錄 `.env`。前端開發伺服器預設使用 `127.0.0.1:5173`，API 預設使用 `127.0.0.1:3000`。

## Google Sheets 設定

使用 Guided Notes 前，請依以下步驟準備：

1. 在 [Google Cloud](https://console.cloud.google.com/) 建立專案。
2. 啟用 [Google Sheets API](https://console.cloud.google.com/apis/library/sheets.googleapis.com)。
3. 在 [服務帳戶頁面](https://console.cloud.google.com/iam-admin/serviceaccounts) 建立服務帳戶，依頁面提示完成設定。
4. 進入服務帳戶的金鑰頁面，建立並下載 JSON 金鑰；在本機 `.env` 設定：

```env
GOOGLE_SERVICE_ACCOUNT_EMAIL=服務帳戶JSON的client_email
GOOGLE_PRIVATE_KEY="服務帳戶JSON中的private_key"
```

請勿將 `.env`、服務帳戶 JSON 或私鑰提交至 GitHub。將 Guided Notes 要使用的試算表分享給服務帳戶（使用 JSON 中的 email）：匯入活動至少需要檢視權限，寫回答案需要編輯權限。更新 `.env` 後請重啟後端。未設定 Google Sheets 憑證時，其他本機功能仍可啟動，但 Guided Notes 操作需要有效設定。

## 教師登入帳號密碼

預設帳號為 `teacher`，預設密碼為 `0000`。這些是範例預設值；請在本機 `.env` 設定 `TEACHER_USERNAME` 和 `TEACHER_PASSWORD`。兩者必須設定且不可為空，否則服務無法啟動。詳細規格請參考 [`.env.example`](./.env.example)。

## 注意事項與已知限制

- 若要讓同一可信任區域網路內的學生裝置連線，依 `.env.example` 設定 API `HOST`、前端 `VITE_HOST`、`CLIENT_ORIGIN` 和 `VITE_API_BASE_URL`。伺服器僅接受設定允許的本機或可信任區域網路 HTTP 位址；此設定不代表可公開至網際網路。
- 活動加入只在準備階段開放；每組最多兩位在線學生。搶答不設倒數，教師須手動結束。

## 修補與功能調整紀錄

以下依據 `specs/` 內的實作報告整理，記錄已文件化的重要功能調整與缺陷防護：

| 時間／規格 | 修正或改善 |
| --- | --- |
| `001-user-stage-sync` | 建立角色、活動階段、組別加入、WebSocket 同步及重新整理／重新連線恢復流程；加入答案可見範圍與階段權限檢查。實作報告記錄該階段測試與建置通過。 |
| `005-role-return` | 增加共用的返回角色選擇操作及伺服器端工作階段退役；處理失敗重試、已失效工作階段及教師／學生操作隔離。不可用活動恢復功能明確延後。 |
| `007-live-team-activity` | 加入活動名冊與小組狀態的即時版本、教師與小組範圍的即時事件、重新連線快照；改善學生離線後的工作階段回收與小組席位釋出。Guided Notes 匯出增加目標格預檢、預覽逾時及寫入後驗證，降低覆寫或重複處理風險。實作報告記錄自動化測試、建置及即時容量情境檢查通過；未執行真實 Google Sheets 寫入測試。 |

修補紀錄依據 `specs/` 中的實作報告；詳情可查閱各功能規格、任務與驗收文件。紀錄不代表本次重新驗證目前版本。

## 相關文件

- 功能規格、規劃、任務及驗收步驟：[`specs/`](./specs/)。
- PlantUML 原始圖與 PNG 圖：[`diagrams/`](./diagrams/)。
- 第三方套件與授權來源：[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)。