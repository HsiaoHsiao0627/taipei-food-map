# 台北美食地圖

台灣老派街頭風格的台北美食地圖，收錄 187 個餐廳、咖啡廳、甜點店與景點。

## 功能

- 直式招牌切換分類，可用行政區、東吳城中附近、關鍵字、不限時、有插座、有貓篩選
- 點菜單式勾選，存在瀏覽器裡，可整張複製給朋友
- 隨機抽一家餐廳、飲料店抽籤轉盤
- 繁體、簡體中文切換

## 在本機打開

不需要安裝或編譯。直接用瀏覽器打開 `index.html`，或在這個資料夾執行：

```bash
python3 -m http.server 8790
```

再打開 http://localhost:8790 。字型和 Leaflet 從 CDN 載入，需要網路。

## 檔案

| 檔案 | 內容 |
|---|---|
| `index.html` | 頁面、樣式與互動 |
| `places.js` | 地點資料 |
| `geo.js` | 行政區、河流、公園、道路、捷運圖層 |
| `t2s.js` | 繁轉簡字形對照 |

`places.js` 每筆的欄位依序是：店名、分類、行政區、緯度、經度、評分、評論數、價位、介紹、標籤（L 不限時、P 插座、W Wi-Fi、C 貓）、來源代碼、Google 地圖 cid。新增地點後，記得一起改 `index.html` 裡寫的地點總數。

## 資料來源

- 地圖圖層：© [OpenStreetMap](https://www.openstreetmap.org/copyright) 貢獻者，ODbL 授權
- 部分咖啡廳參考 [Maggie 的不限時咖啡廳清單](https://maps.app.goo.gl/uDK1DjvPgqamG8xq7)
- 評分、評論數與價位為 2026 年 12 月 15 日在 Google 地圖所見，不會自動更新
