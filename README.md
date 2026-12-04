# 微光合唱團站位調配台

單一網頁檔（`index.html`），不需安裝或建置。

## 用 GitHub Pages 上架
1. 登入 GitHub，按右上角「+」→「New repository」建立新的儲存庫（免費帳號要用 GitHub Pages 需設為 Public）。
2. 在儲存庫頁面按「Add file」→「Upload files」，拖入 `index.html` 與 `README.md`，按「Commit changes」。
3. 到「Settings」→「Pages」，Source 選 `Deploy from a branch`，分支選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等幾分鐘，同一頁會顯示網站網址。

## 帶入目前的站位資料
1. 打開網站，按「開啟檔案」，輸入密碼。
2. 選備份檔（.json）。系統會新增一場音樂會，不會覆蓋原有內容。

備份檔含團員姓名，**請不要上傳到公開的儲存庫**。

## 使用限制
- 資料只存在各自的瀏覽器，**不會在不同裝置之間同步**，「複製展示網址」也不會把資料帶給別人。
- 其他裝置要看到站位，需各自匯入備份檔。
- 清除瀏覽器資料會一併清掉站位，改完請用「下載檔案」存一份備份。
- 後台密碼寫在網頁原始碼中，只能防止誤闖。
- `index.html` 不含任何團員名單或站位資料。
