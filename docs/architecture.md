---
doc_type: architecture
---

# 系統架構

個人履歷網站，純靜態 HTML／CSS／JavaScript，沒有建置步驟，以 GitHub Pages 發布（`CNAME`、`.nojekyll`）。

- 首頁：`index.html` 只載入 `css/dark-sidebar.css`、`js/i18n.js`、`js/dark-sidebar.js`。
- 資料同步：`.github/workflows/sync-readmes.yml` 執行 `scripts/sync-readmes.mjs`，依 `data/readme-sources.json` 產生 `assets/readmes/`。
- 對外依賴：Google Fonts、首頁 ACTIVITY 區塊的第三方統計圖服務、專案截圖的 GitHub raw 檔案。

## 分層

- `index.html` 放內容與結構；樣式放 `css/`，行為放 `js/`。
- 中英文內容以 `.t-zh`／`.t-en` 與 `data-aria-zh`／`data-aria-en` 標記，由 `js/i18n.js` 統一切換。

## 文件索引

- [structure.md](structure.md)：目錄結構與放置規則。
- [modules/resume-page.md](modules/resume-page.md)：首頁、語言切換與 PDF 匯出。
