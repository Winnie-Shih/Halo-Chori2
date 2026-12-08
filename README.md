# 微光合唱團站位調配台

單一網頁檔（`index.html`），不需安裝或建置。資料存在 Firebase（Google）的免費雲端資料庫：

- **任何人**：打開網址就能看展示畫面，不用登入，內容約每 10 秒自動更新。
- **編排者**：按右上角「編排者登入」，用 Firebase 的信箱與密碼登入後，才能進編排畫面；修改後自動存到雲端。

## 用 GitHub Pages 上架
1. 登入 GitHub，按右上角「+」→「New repository」建立新的儲存庫（免費帳號要用 GitHub Pages 需設為 Public）。
2. 在儲存庫頁面按「Add file」→「Upload files」，拖入 `index.html` 與 `README.md`，按「Commit changes」。
3. 到「Settings」→「Pages」，Source 選 `Deploy from a branch`，分支選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等幾分鐘，同一頁會顯示網站網址。以後更新網頁，只要在儲存庫重新上傳 `index.html` 覆蓋即可；站位資料在雲端，不會被覆蓋。

## 第一次匯入現有資料
1. 打開網站，按「編排者登入」，輸入信箱與密碼。
2. 回到「音樂會列表」，按「開啟檔案」，選備份檔（.json）。系統會在雲端新增一場音樂會。
3. 備份檔含團員姓名，**請不要上傳到公開的儲存庫**。

## Firebase 設定（已完成，供日後參考）
- 專案：`halostar-829d9`。Firestore 規則：任何人可讀 `choir` 集合，只有指定信箱的帳號可寫。
- 編排者帳號在 Firebase 主控台「Security → Authentication → Users」管理（改密碼、新增帳號）。要讓第二位編排者能寫入，需把規則裡的信箱判斷改成多個信箱。
- 免費額度（Spark）每天讀取 5 萬次；展示畫面為輪詢，團員同時大量開啟時請留意用量。

## 注意
- 網頁裡的 `apiKey`、`projectId` 不是機密，真正保護資料的是 Firestore 規則。
- 沒有登入的人完全看不到編排畫面。
- 「下載檔案」「下載整場備份檔」仍可隨時另存一份備份。
