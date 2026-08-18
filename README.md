# 🌟 AI 作品集 (AI Interactive Showcase & Web Tools)

一個純前端、現代化且極具質感的 **AI 互動網頁作品集**。本專案收錄了多款以純前端技術開發的互動模擬遊戲、街機動作遊戲與生活效率工具，並配備流暢的響應式（RWD）入口首頁。

---

## 📸 專案入口首頁 (`index.html`)

- **🎨 視覺美學**：暗黑流光與玻璃擬態（Glassmorphism）設計，搭配 Google Fonts（`Outfit`、`Noto Sans TC`）現代排版。
- **📱 響應式佈局 (RWD)**：支援手機、平板與桌面寬螢幕自適應排版。
- **🔍 即時搜尋與分類**：支援即時關鍵字過濾以及「全部 / 互動遊戲 / 生活工具」分類切換。
- **⚡ 即時彈窗預覽**：無需離開首頁即可直接透過內嵌彈窗快速試玩與體驗各個作品。

---

## 🎮 收錄作品一覽

| 作品名稱 | 檔案 | 類型 / 分類 | 特色亮點 |
| :--- | :--- | :--- | :--- |
| **雪人的深夜燒鳥** | [`bbqgame.html`](bbqgame.html) | 🍢 模擬經營 / 休閒節奏 | 溫暖日式居酒屋風、逼真炭火翻烤機制、生熟度掌控、療癒料理音效 |
| **打蟑螂大作戰** | [`roachgame.html`](roachgame.html) | 🪳 動作街機 / 爽快舒壓 | HTML5 Canvas 高效物理渲染、霓虹流光粒子爆炸、連擊得分與打擊音效 |
| **Hydrate Track 喝水助手** | [`water.html`](water.html) | 💧 健康管理 / 生活效率 | 物理動態水波紋動畫、每日飲水進度追蹤、歷史數據統計與定時提醒 |

---

## 📂 專案目錄結構

```text
ai-tools/
├── index.html        # AI 作品集首頁（含即時預覽、分類與搜尋）
├── bbqgame.html      # 作品 1：雪人的深夜燒鳥（居酒屋燒烤遊戲）
├── roachgame.html    # 作品 2：打蟑螂大作戰（Canvas 街機遊戲）
├── water.html        # 作品 3：Hydrate Track 喝水助手（健康追蹤工具）
├── .gitignore        # Git 版本控制忽略檔
└── README.md         # 專案說明文件
```

---

## 🚀 快速開始

本專案為 **100% 純前端架構**，無需安裝 Node.js 或建置工具，開箱即用：

### 方法 1：直接使用瀏覽器開啟
直接雙擊點擊 `index.html` 即可在任一現代瀏覽器（Chrome, Edge, Safari, Firefox）中開啟使用。

### 方法 2：透過本機 HTTP 伺服器開啟（推薦）
使用 Python 或 Node.js 啟動輕量伺服器：

```bash
# 使用 Python 3
python3 -m http.server 3000

# 或使用 npx serve
npx serve .
```

啟動後於瀏覽器造訪 `http://localhost:3000` 即可體驗完整作品集。

---

## 🛠️ 開發技術棧

- **核心技術**：HTML5, CSS3 (Custom Properties & Flexbox/Grid), Modern Vanilla JavaScript (ES6+)
- **繪圖渲染**：HTML5 Canvas 2D Context (粒子系統與物理碰撞)
- **字型與圖標**：Google Fonts (Outfit, Noto Sans TC, Zen Maru Gothic), Font Awesome 6
- **設計模式**：響應式網頁設計 (RWD), 玻璃擬態 (Glassmorphism), 深色模式優化
