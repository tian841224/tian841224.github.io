---
doc_type: structure
---

# 目錄結構

## Layout

```text
.github/workflows/  排程與自動化
assets/images/      首頁與專案圖片
assets/readmes/     同步產生的專案 README HTML
css/                樣式
data/               同步腳本的來源清單
js/                 前端行為
scripts/            Node.js 維護腳本
docs/               專案文件
```

## Placement rules

- 首頁樣式寫在 `css/dark-sidebar.css`。
- `assets/readmes/` 由 `scripts/sync-readmes.mjs` 產生，不手動修改。
- 修改首頁引用的 CSS／JavaScript 時，同步更新 `index.html` 上的 `?v=` 版本號。

## Unverified

- `css/`、`js/` 中未被 `index.html` 引用的檔案是否仍有頁面使用。
