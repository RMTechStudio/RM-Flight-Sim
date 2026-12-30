# 資料來源與授權

## 影像（兩種模式，頁面右上角可切換）

### 高解析模式（預設）：Esri World Imagery
- 來源：`https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}`
- 顯示 attribution：`Imagery: Esri, Maxar, Earthstar Geographics, and the GIS User Community`
- 解析度：台北市區可到 zoom 18–19，約 0.3–0.6 m/px 等級，低空看得到跑道標線與屋頂。
- 授權注意：Esri basemap 依 Esri Master Agreement / Terms of Use；非營利、附 attribution 使用較無爭議，
  但正式公開/營利使用前必須再確認條款，Esri 官方說法是 app 使用可能需要 ArcGIS 帳號或 Location Platform 授權。
  本驗證版僅供技術驗證與非營利預覽，正式 v1 上線前要決定：申請 ArcGIS 免費開發者帳號（<100 萬 tile/月條件）
  或改用其他授權乾淨的影像來源。

### 開放授權模式：EOX Sentinel-2 cloudless 2016
- 來源：`https://tiles.maps.eox.at/wmts/1.0.0/s2cloudless_3857/default/g/{z}/{y}/{x}.jpg`
- 授權：CC BY 4.0（2016 年版；2018 年後版本為 CC BY-NC-SA 4.0，所以只用 2016）
- 顯示 attribution：`EOxCloudless https://cloudless.eox.at by EOX IT Services GmbH (Contains modified Copernicus Sentinel data 2016 & 2017), CC BY 4.0`
- 解析度限制：10 m/px、最高 zoom 14。飛高看地形地貌可以，低空（跑道、街道）會糊成色塊，
  不適合當飛行模擬主影像；價值是授權乾淨、可當全球底圖或 fallback。

## 建築與地標
- 建築量體：© OpenStreetMap contributors，ODbL。2026-12-30 以 Overpass 抓取
  bbox 25.020–25.080, 121.520–121.580 共 28,440 棟 way，簡化後保留 18,000 棟（v3；v2 為 9,000 棟）
  快取於 `data/buildings.json`（高度優先用 OSM `height`/`building:levels`，無資料者以面積估計）。
  產生腳本：`tools/build_buildings.py`。
- 台北 101：位置與高度取自 OSM way 1159328965（height=508），量體為自行程序建模，非任何遊戲資產。
- 松山機場跑道：端點座標與尺寸來自 OurAirports / SkyVector 公開資料
  （RWY 10: 25.069901, 121.540001；RWY 28: 25.069099, 121.566002；2605×60 m，真航向約 092°）。
  跑道標線貼圖為自行以 canvas 繪製。

## 飛機模型（v6）
- Boeing 737-800 / Airbus A380 詳細版：3D Model: 旅客機3D図鑑 by 旅そら
  (https://aviation3d.jp)。授權：免費商用、需 credit、禁止再散布模型檔本身
  （含修改後模型檔），故遊戲由作者官方站遠端載入、不打包進 repo：
  https://aviation3d.jp/models/Boeing_737-800.glb 、
  https://aviation3d.jp/models/Airbus_A380.glb （CORS Access-Control-Allow-Origin: * 已實測），
  備援為作者 HuggingFace dataset tabisora3d/japan-airliners-3d。
  塗裝為 RM 自家塗裝（程式上色+色帶/RM 字樣貼花），非航空公司官方塗裝。
- F-16（Zuujis CC0）/ Cessna 172（e737 CC BY 4.0 via Sketchfab）/ 熱氣球（Mint CC0）
  候選已驗證、架構預留，之後版本才加入；本版選機只開放 737/A380，不打包其模型檔。
- 備用小飛機：自行程序建模，僅作模型載入失敗 fallback。
- 選機預覽圖 assets/aircraft/b738.png、a380.png 為上述模型本機渲染圖。

## 引擎
- CesiumJS 1.124（Apache 2.0），CDN 載入，無 Cesium ion token。
- 地形：EllipsoidTerrainProvider（平地）。正式版地形方案見 README。

## 全球地圖 / 機場資料（v5）
- 地圖：Leaflet 1.9.4（BSD-2-Clause）+ OpenStreetMap 圖磚（© OpenStreetMap contributors，ODbL，attribution 顯示於地圖）。
- 機場清單與跑道補資料：OurAirports 公開資料（public domain，https://ourairports.com/data/），
  下載 airports.csv/runways.csv 後以 tools/build_airports.py 篩 large/medium 機場整理為 data/airports.json。
- 機場幾何（跑道/滑行道/停機坪/航廈/空橋）：© OpenStreetMap contributors（ODbL），
  飛行接近時以 Overpass 即時抓 aeroway 標籤生成，IndexedDB 快取 7 天。
- 地名搜尋：Nominatim（© OpenStreetMap contributors），依使用政策限流（搜尋間隔 ≥1.1 秒、debounce）、結果附 attribution。
