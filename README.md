# 尋星誌 Star Atlas

Project B 互動星圖。搜尋天體或直接在圖上點選，支援全天赤道星圖、地平星圖、觀測時間、臺灣城市、自訂座標與位置授權。使用 5,044 顆恆星、88 個星座、部分深空天體，以及 Astronomy Engine 提供的日月行星位置。

## 操作方式

1. 搜尋「參宿四」，切換「神話故事」查看星座文化資料。
2. 切換「地平星圖」，設定地點與臺灣時間。方位角自北順時針計量，高度角為負代表在地平線下。這些數值是幾何估計，地平線以下、日光、光害和天氣會影響可見性。
3. 上傳 JPG、PNG 或 WebP，或先用「載入獵戶座範例」。點「辨識照片」，選擇候選後回到星圖定位或儲存紀錄。
4. 以 Google 登入可以同步收藏與照片定位紀錄。訪客紀錄留在目前瀏覽器。

## 技術與範圍

- HTML、CSS、JavaScript、Canvas 與 GitHub Pages。
- Firebase Authentication（Google）和 Cloud Firestore。個人資料由 UID 隔離。只儲存收藏與確認的星區、座標、辨識來源、時間。
- 本機辨識從照片擷取亮點，配對星表三角形，容許旋轉、縮放與反射，並用多顆星重疊程度驗證候選。涵蓋 16 個常見星區。目前為近似定位，廣角變形、雲層和光害都可能降低辨識率。課程指定的 Gemini Developer API 限制未滿 18 歲者使用，以及未滿 18 歲者可能使用的應用，本專案使用上述本機方法。原始照片只留在操作當下的瀏覽器。
- D3-Celestial 星表與連線資料已合併為 sky.json，新版介面引入 Astronomy Engine 與近似 J2000 地平座標轉換。絕大多數星星提供天球座標／視星等，部分亮星另有距離、光譜與神話。

## 開發

公開首頁 index.html 為整合版。模組化原始檔放在 StarAtlas-Source.zip。解壓後執行 node serve.mjs 或直接執行 node bundle.mjs 生成離線版。若更換 Firebase 專案，在 site/firebase-config.js 填入新 Web App 公開設定，Firebase Authentication 啟用 Google 並加入新授權網域，再依 firestore.rules 設定 Firestore。

## 資料來源

- [D3-Celestial](https://github.com/ofrohn/d3-celestial)
- [Astronomy Engine](https://github.com/cosinekitty/astronomy)
- [USNO altitude and azimuth](https://aa.usno.navy.mil/faq/alt_az)
- [NASA Orion](https://science.nasa.gov/universe/stories/quick-reads/discovering-the-universe-through-the-constellation-orion/)
- [Gemini API 條款](https://ai.google.dev/gemini-api/terms)

