# Hoon Hoon ice cream

GitHub Pages 靜態網站專案。

## 網頁入口
- `index.html`：公開商品展示／下單頁面（目前為預覽表單，尚未真正建立訂單）
- `admin.html`：賣家管理介面原型（目前資料僅存在開啟它的瀏覽器）

## 發布到 GitHub Pages
1. 建立名為 `hoon-hoon-ice-cream` 的 GitHub repository。
2. 將本資料夾內所有檔案與 `assets` 資料夾上傳至 repository 根目錄。
3. 到 repository 的 **Settings → Pages**。
4. 在 **Build and deployment** 選擇 **Deploy from a branch**。
5. Branch 選 `main`，資料夾選 `/(root)`，按 **Save**。
6. 等待 GitHub Pages 部署完成。

預期網址：
https://anya_shhhee.github.io/hoon-hoon-ice-cream/

管理介面網址：
https://anya_shhhee.github.io/hoon-hoon-ice-cream/admin.html

## 正式營運前仍需完成
此專案目前只有靜態前端。表單不會保存或寄出訂單，管理頁也不會和客人頁同步資料。
正式收單需要雲端資料庫、管理員驗證、檔案安全儲存及訂單通知；賣貨便寄件流程也需另行確認可用的官方整合方式。
不要將真實銀行帳號、密碼、API 金鑰或顧客個資寫入公開 repository。
