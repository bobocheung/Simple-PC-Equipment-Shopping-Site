# 簡易 PC 設備購物站

單一 `index.html` 的靜態示範站，展示 PC 設備商品清單、搜尋/篩選/排序與簡易購物車體驗。無後端、無資料庫，直接以瀏覽器開啟即可。

- **倉庫**: [Simple-PC-Equipment-Shopping-Site](https://github.com/bobocheung/Simple-PC-Equipment-Shopping-Site.git)
- **技術**: 單檔前端（HTML 內嵌樣式與少量原生 JS）
- **用途**: 教學、原型展示、靜態頁示例

## 功能特色
- **商品展示**：卡片網格呈現 CPU、主機板、記憶體、儲存、顯示卡、周邊等
- **搜尋與篩選**：關鍵字搜尋、依分類篩選、價格/名稱排序
- **購物車**：加入/移除、數量調整、金額小計，使用 `localStorage` 記錄
- **運費邏輯（示範）**：滿 2000 免運，否則固定 60
- **無後端**：結帳為示意，不會送出真實訂單

## 快速開始
- 直接用瀏覽器開啟 `index.html`。
- 或啟動簡單本機伺服器（可選）：
  ```bash
  cd htmlcsstest
  python3 -m http.server 8080
  # 瀏覽 http://localhost:8080
  ```

## 結構
```
htmlcsstest/
├─ index.html   # 單檔頁面（含結構、樣式與簡易互動）
├─ README.md    # 專案說明
└─ INTRO.md     # 簡介文案（可貼到倉庫描述或社群）
```

## 部署（GitHub Pages 範例）
1. 推送到 GitHub 的 `main` 分支
2. 進入 Settings → Pages
3. Build and deployment：
   - Source: Deploy from a branch
   - Branch: main / /(root)
4. 儲存後等待建置完成，取得公開網址

## 自訂
- 直接編輯 `index.html` 中的 `products` 陣列增減商品
- 如需拆分程式碼，可將樣式/腳本抽出為 `style.css`、`app.js`
- 若需真實結帳與訂單流程，需自行串接金流與後端 API

## 授權
本示範僅供學習與展示用途，請依實際需求自行調整授權策略。