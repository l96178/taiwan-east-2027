# 花東＋南迴自駕 2027（1/14–1/17）

靜態網頁，沒有建置步驟，直接用 GitHub Pages（main 分支根目錄）發佈。

- `index.html`：版面、樣式、地圖繪製和分頁程式
- `trip.js`：**所有行程內容**（每天行程、住宿、提醒、地圖路線的經緯度點）。改行程只要改這個檔案
- `geo.js`：台灣本島海岸線與縣市界（Natural Earth 10m + g0v），由 `tools/make_geo.py` 產生，不要手改
- `img/`：照片（Wikimedia Commons，作者與授權寫在頁面上）
- `og.png`：分享預覽圖
