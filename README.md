# Sound Guiding - 《沐光島語》2026曹松清畫冊AI Podcast

這是一個 GitHub Pages 專案，用於線上播放音訊檔案。

## 功能特色

- 🎵 線上音訊播放器
- 📱 響應式設計，支援各種裝置
- 🎨 現代化美觀介面
- 🌐 GitHub Pages 自動部署

## 使用方式

### 本地預覽

1. 直接在瀏覽器開啟 `index.html` 檔案
2. 或使用本地伺服器：
   ```bash
   # 使用 Python
   python -m http.server 8000
   
   # 使用 Node.js (需要安裝 http-server)
   npx http-server
   ```

### GitHub Pages 部署

1. 將專案推送到 GitHub
2. 前往倉庫的 Settings > Pages
3. 選擇 Source 為 `main` 分支（或您的主分支）
4. 點擊 Save
5. 幾分鐘後，您的網站將在 `https://[您的用戶名].github.io/sound-guiding/` 上線

## 檔案說明

- `index.html` - 主頁面，包含音訊播放器
- `《沐光島語》2026曹松清畫冊AI Podcast.m4a` - 音訊檔案

## 技術說明

- 使用 HTML5 `<audio>` 標籤播放音訊
- 純 HTML/CSS，無需額外依賴
- 支援所有現代瀏覽器