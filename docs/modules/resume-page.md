---
doc_type: module
covers:
  - index.html
  - css/dark-sidebar.css
  - js/dark-sidebar.js
  - js/i18n.js
---

# 履歷首頁

## Responsibility

單頁履歷的內容、版面、中英文切換、截圖檢視與 PDF 匯出。專案 README 的同步不在此模組。

## Entrypoints

- 瀏覽器開啟 `index.html`。
- 右下角膠囊按鈕：下載 PDF、切換語言。
- 瀏覽器列印（按鈕或 Ctrl+P）。

## Flow

- 語言：`localStorage` 的 `site-lang` > `i18n.js` 切換顯示與標籤 > 發出 `langchange` > 開啟中的截圖視窗更新說明。
- PDF：按鈕 > `window.print()` > `beforeprint` 展開收合項目 > `@media print` 版面 > 瀏覽器另存 PDF > `afterprint` 還原。

## Shared state

- `document.documentElement.dataset.lang`：`i18n.js` 寫入，`dark-sidebar.js` 讀取。

## Invariants and gotchas

- 手機版與窄螢幕斷點使用 `@media screen`：A4 可列印寬度小於 720px，否則列印會套用手機版面。
- 流程圖節點外框用子選擇器只套在直接子層（`.pipe > li.group > span`、`.pipe > li.duo > span`），節點內還有語言 span。
- 流程圖輔助節點的 class 是 `.aux`；`.side` 只代表側欄。
- `.float-actions` 的水平位置依 `.page` 的最大寬度 1180px 與右欄外距計算，改版面寬度時要一起改。
- ACTIVITY 是手機版最後一區，底部留白給浮動按鈕；調整區塊順序時一起移動。

## Unverified

- 手機實機與 App 內建瀏覽器是否支援 `window.print()`。
