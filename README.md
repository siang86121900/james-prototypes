# James 的 Prototypes

這個 repo 集中展示 James 的原型和小產品。根目錄的 `index.html` 是作品總目錄。

## 目錄結構

- `index.html` 是作品總目錄，包含作品清單。
- `<slug>/index.html` 是單一作品的入口。每個作品各用一個資料夾。
- `.nojekyll` 是空檔，讓 GitHub Pages 直接提供靜態檔案。

## 加入作品

1. 在根目錄建立 `<slug>/`，用小寫英文字母、數字或連字號命名，並放入作品的 `index.html`。
2. 在根目錄 `index.html` 的 `projects` 陣列加一筆。欄位為 `name`（名稱）、`description`（一句說明）、`status`（`prototype` 或 `可用`）及 `href`（相對路徑 `./<slug>/`）。
3. 開啟總目錄，確認卡片文字、狀態與連結。

## 公開注意事項

此 repo 為公開用途。請勿放入未公開的產品點子或個人資料。發布前請一併檢查作品的原始碼與素材。
