# 互動數學幾何與立體學習平台 | Interactive Geometry & 3D Mathematics Learning Hub

> 專為香港中學數學（中一至中六 / HKDSE 必修部分）設計的雙語互動幾何與立體視覺化教學平台。  
> A bilingual (Traditional Chinese / English) interactive geometry and 3D mathematics visualization hub designed for Hong Kong secondary Mathematics (S1–S6 / HKDSE Compulsory Part) at **CCC Kwei Wah Shan College (中華基督教會桂華山中學)**.

🌐 **線上瀏覽 / Live Site (GitHub Pages):** [https://leenicholes1214.github.io/math-hub/](https://leenicholes1214.github.io/math-hub/)

---

## ✨ 平台特色 | Key Features

- **中英雙語即時切換（Bilingual `繁體中文 / English`）**：所有介面、幾何證明步驟、理由及 HKDSE 題解均支援香港標準繁體中文與英文一鍵切換。
- **單一檔案架構（Zero-Build Single-File HTML）**：所有樣式、SVG/Canvas 繪圖及互動邏輯完整封裝於 `index.html`，免安裝、免編譯，可直接部署至 GitHub Pages 或嵌入 Google Sites。
- **多裝置課堂適配（PC / iPad / Phone）**：支援觸控旋轉 3D 模型、課堂投影字體縮放（Classroom Scale），適合電子白板及 iPad 互動教學。
- **精確數學座標與正交 3D 投影（Exact Geometry & Orthographic 3D）**：所有 2D/3D 圖形按真實邊長、角度及摺疊軸計算，支援 360° 旋轉、動態隱藏虛線及逐步證明動畫重播。
- **HKDSE 3D 試題原圖重設（`🎯 試題原圖 / Exam View`）**：33 道歷屆 HKDSE 3D 試題模型均附設一鍵還原至試卷原圖視角、摺疊狀態及關鍵線面高亮功能。
- **HKDSE 標準數學排版**：採用襯線數學字體、垂直堆疊分數及標準減號（`−`），與香港文憑試試卷格式一致。

---

## 📚 教學單元總覽 | Curriculum Modules

平台共收錄 **7 大分類**、**42 個互動單元**（含隨機題目生成器），並內置 **33 道 HKDSE 3D 歷屆試題立體模型**（涵蓋 SP、PP 及 2012–2024 年卷一甲／乙部及卷二選擇題）：

| # | 分類 (Category) | 適用年級 (Level) | 單元數 (Units) | 核心內容 (Highlights) |
| :-: | :--- | :-: | :-: | :--- |
| 1 | **圓形幾何性質** (Circles) | S4–S5 | 3 | 垂徑定理、圓心角與圓周角、半圓與同弓形圓周角、圓內接四邊形、切線與交錯弓形圓周角、隨機求角練習 |
| 2 | **三角形與三角學公式** (Triangles) | S2–S5 | 9 | 三角形四心（內心、外心、形心、垂心）示範與練習、中點定理、截線定理、畢氏定理、正弦／餘弦／希羅公式推導與題目生成器 |
| 3 | **四邊形與多邊形證明** (Polygons & Quadrilaterals) | S1–S3 | 6 | 多邊形內角和與外角和、平行四邊形性質與判定條件、長方形／菱形／正方形逐步動態證明 |
| 4 | **立體圖形體積與表面面積** (3D Measurements) | S1–S3 | 5 | 角柱體、圓柱體、角錐體、圓錐體、球體 360° 互動 3D 推導與展開圖 |
| 5 | **立體圖形截面探索** (3D Cross-Sections) | S1–S3 | 6 | 正方體、三角柱體、圓柱體、正四角錐體、圓錐體（圓錐曲線）、球體自由切割與 2D 真實截面同步預覽 |
| 6 | **立體圖形求角練習** (3D Figures — Find Angle) | S5–S6 | 6 | 線面角、兩面交角（二面角）、正四角錐、楔形三角柱、摺紙成四面體、最大仰角與最短距離生成器 |
| 7 | **HKDSE 3D 歷屆試題示範** (DSE 3D Examples) | S1–S6 | 7 | 33 道歷屆試題立體模型：乙部（摺紙與最大仰角、斜平面與立柱、稜錐與四面體、卷二 MC）及甲部（稜柱、圓錐與平截頭體、球體與組合立體） |

---

## 🚀 使用方式 | Usage

### 1. 線上直接使用（推薦）
直接開啟 GitHub Pages 網址：  
[https://leenicholes1214.github.io/math-hub/](https://leenicholes1214.github.io/math-hub/)

### 2. 本機離線預覽
直接以瀏覽器開啟 `index.html`，或啟動本機靜態伺服器：
```bash
python3 -m http.server 8000
```
然後開啟 `http://localhost:8000`。

### 3. 嵌入 Google Sites
在 Google Sites 選擇「嵌入（Embed）」→「透過網址（By URL）」，貼上 GitHub Pages 網址即可於課堂教學網頁中使用。

---

## 📁 倉庫結構 | Repository Structure

```text
math-hub/
├── index.html   # 單一檔案互動數學學習平台主程式（GitHub Pages 入口）
├── AGENTS.md    # AI 協作開發規範（依循教師個人標準與 HKDSE 互動網頁規範）
└── README.md    # 專案說明文件
```

---

## 🤝 開發與維護規範 | Development Guidelines

如使用 AI Coding Agent（例如 Antigravity、Codex、Claude Code 等）協助擴充單元或修正功能，請先閱讀 [AGENTS.md](./AGENTS.md)，確保符合單檔架構、雙語標準、HKDSE 數學排版及 3D 精確投影規範。
