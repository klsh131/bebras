# Bebras Excel 成績查詢系統

## 檔案
- `index.html`：學生查詢網頁
- `students.xlsx`：Excel 資料庫（第一個工作表需包含欄位：學號、姓名、分數、全國PR值、密碼）

## GitHub Pages 部署
1. 建立 GitHub Repository。
2. 將 `index.html` 與 `students.xlsx` 放在 Repository 根目錄。
3. 進入 Settings → Pages。
4. Source 選擇 Deploy from a branch。
5. Branch 選 `main`，資料夾選 `/ (root)`，按 Save。
6. 等待部署完成，開啟 GitHub Pages 網址測試。

## 更新成績
在 Excel 中更新資料，保留上述欄位名稱及第一個工作表，存檔後重新上傳 `students.xlsx` 並覆蓋舊檔即可。

## 注意
此版本純前端讀取公開 Excel。訪客可下載 Excel 並讀取全部資料及密碼；網頁上的學號密碼比對只是介面篩選，不是安全的身分驗證。請勿放置不可公開的學生個資或密碼。
