# RM 飛行模擬 — 技術驗證版 v3（建築加強）

v3 建築加強：保留棟數 9,000 → 18,000（Douglas-Peucker 簡化壓頂點，密度翻倍）、
白天降霧 + 降低環境光 + 飽和加強（不再洗白）、地面接觸 fake AO（真陰影太貴不開）、
台灣屋頂元素（白鐵水塔、鐵皮加蓋小屋、冷卻水塔、機房、女兒牆幾何，依類型/種子分配）、
立面層次（陽台樓板/欄杆/板下陰影、招牌色帶只色帶不寫字、騎樓柱列、老公寓磁磚紋）、
形體變化（大 footprint 高樓裙樓+塔樓/頂層退縮）、101 竹節環帶。夜晚亮燈維持 v2 水準。
仍是合併單一 Primitive 批次渲染。

驗證 CesiumJS 路線能不能做出 GeoFS 式網頁飛行：松山機場跑道 10 起飛，飛去看台北 101。
單頁靜態站（`index.html` + `data/buildings.json`），手機優先，繁體中文 UI。

## 操作
- 手機：右側油門滑桿推到底加速，左側搖桿往下拉抬頭起飛，左右傾斜轉彎。
- 電腦：W/S 油門、方向鍵（下=抬頭）、R 重置、C 視角、N 日夜。
- 按鈕：視角（追尾/座艙/自由）、夜晚、影像（高解析 Esri / 開放授權 EOX）、重置跑道。

## 本機預覽
```sh
python3 -m http.server 8931 --directory ~/workspace/rm-flight-sim
# 開 http://127.0.0.1:8931/
```
需要網路載入 CesiumJS CDN 與衛星圖磚。

## 驗證版限制（誠實清單）
- 地形是 ellipsoid 平地（台北盆地約海拔 6 m 處理），沒有山。正式版地形方案：
  Mapterhorn / AWS Terrain Tiles（Terrarium 格式）自建 quantized-mesh 或 heightmap 轉換，
  或申請 Cesium ion 免費 token 用 Cesium World Terrain（需 Chang 註冊，驗證版不做）。
- 建築只有松山—信義一帶 18,000 棟 OSM 量體（窗格為程序生成、非真照片貼圖；
  無高度資料者依類型/footprint 估計），飛出範圍就只有衛星圖。
  正式版要做 cell 串流（沿用開放世界賽車經驗）或 Cesium OSM Buildings（需 ion 免費 token，要註冊）。
- 高解析影像 Esri 授權正式上線前要確認（見 CREDITS.md）；EOX 開放授權版只有 10 m/px，低空糊。
- 飛行物理是街機版（升力/失速簡化），一架飛機、一個機場、無天氣、無多人、無導航儀表。
- 建築碰撞只做了台北 101 圓柱判定，其餘建築可穿模。

## 檔案
- `index.html` — 全部邏輯（Cesium 場景、物理、UI）
- `data/buildings.json` — OSM 建築快取（約 1.3 MB）
- `tools/build_buildings.py` — 建築資料產生腳本
- `tools/shots.mjs` — headless 手機尺寸截圖驗證腳本
- `screenshots/` — 驗證截圖
- `CREDITS.md` — 來源與授權
