# 影城時刻表計算機：Cloudflare Pages 自動部署

這個目錄的 `site/index.html` 來自原本手動上傳的 ZIP。網站是單一靜態 HTML 檔，沒有建置步驟。每次推送到 GitHub 儲存庫的 `main` 分支，GitHub Actions 會把 `site/` 部署到現有的 Cloudflare Pages 專案 `movieky`；也可以在 GitHub 的 **Actions → Deploy Cloudflare Pages → Run workflow** 手動執行。

## 一次性設定

1. 將此目錄放入 GitHub 儲存庫，使用 `main` 作為正式分支。請確認 Cloudflare Pages 專案 `movieky` 的 **Production branch** 也是 `main`，這樣 Wrangler 部署會更新正式網站 `https://movieky.pages.dev/`。
2. 在 Cloudflare 帳戶建立 API Token，權限設為 **Account → Cloudflare Pages → Edit**，帳戶範圍選擇包含 `movieky` 的帳戶。從 Cloudflare 帳戶首頁取得 **Account ID**。
3. 在 GitHub 儲存庫的 **Settings → Secrets and variables → Actions → Repository secrets** 新增：
   - `CLOUDFLARE_API_TOKEN`：上一步的 API Token。
   - `CLOUDFLARE_ACCOUNT_ID`：Cloudflare Account ID。
4. 推送到 `main`，在 **Actions** 查看部署結果，再打開 `https://movieky.pages.dev/` 確認網站。

日後修改 `site/index.html` 並推送到 `main` 即會自動部署。不要將 API Token 寫入程式碼或提交到 Git。

Cloudflare 官方說明：[Direct Upload 搭配 CI](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/)、[Pages Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/)。
