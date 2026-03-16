# 🇰🇷 韓語自由行 — 30天韓文學習計畫

> 專為韓國自由行設計的互動式韓文學習網頁，30天從零開始掌握旅遊韓文！

<p align="center">
  <img src="https://img.shields.io/badge/語言-繁體中文-blue" alt="繁體中文">
  <img src="https://img.shields.io/badge/課程-30天-orange" alt="30天課程">
  <img src="https://img.shields.io/badge/單字-200%2B-green" alt="200+ 單字">
  <img src="https://img.shields.io/badge/費用-完全免費-brightgreen" alt="完全免費">
  <img src="https://img.shields.io/badge/部署-GitHub%20Pages-black" alt="GitHub Pages">
</p>

## ✨ 功能特色

### 📚 系統化課程（30天 × 6週）
| 週次 | 主題 | 內容 |
|------|------|------|
| 第1週 | 發音基礎 | 母音、子音、拼音組合、雙母音、收尾音、數字 |
| 第2週 | 旅行必備 | 機場交通、住宿、餐廳點餐、購物、問路 |
| 第3週 | 日常會話 | 自我介紹、咖啡廳、美食、天氣時間、緊急狀況 |
| 第4週 | 進階旅遊 | 觀光景點、文化體驗、表達感受、道別社交 |
| 第5週 | 實用文法 | 是/不是、有/沒有、想要、可以/不可以、過去式 |
| 第6週 | 實戰應用 | 看招牌、讀菜單、搭地鐵、外來語解碼、畢業測驗 |

### 🔊 語音播放
- 所有字母、單字、句子、對話都支援韓文語音播放
- 三段語速調節（慢速 / 正常 / 快速）
- 使用瀏覽器內建 Web Speech API，無需額外安裝

### 👥 多人學習
- 支援多位使用者各自獨立的學習進度
- 家庭成員可共用同一裝置，進度互不干擾
- 一鍵切換使用者，隨時查看彼此進度

### 🏆 家庭排行榜
- 即時排名與分數統計
- 全家總分、完成課程數、最長連續天數
- 金銀銅牌視覺排名，激勵學習動力

### 🧠 每日複習（間隔記憶）
- 從已完成課程隨機抽取閃卡複習
- 自評「熟悉 / 還好 / 困難」追蹤學習狀態
- 收藏的內容優先出現在複習池

### ⭐ 收藏系統
- 單字和句子可加入個人收藏
- 集中管理、快速複習重點內容

### ✍️ 拼寫練習
- 每堂課附拼寫練習，強化手寫記憶
- 即時檢查正確 / 錯誤，支援顯示答案

### 📝 互動測驗
- 每課 5-7 題選擇題測驗
- 60% 以上通過，記錄最高分
- 支援重新測驗與重新學習

## 🚀 快速開始

### 方法一：直接開啟
下載 `index.html` 後，用瀏覽器直接開啟即可使用。

### 方法二：GitHub Pages 線上版
1. Fork 這個 Repository
2. 進入 Settings → Pages
3. Source 選擇 `main` branch，資料夾選 `/ (root)`
4. 點擊 Save，等待幾分鐘即可透過 `https://你的帳號.github.io/korean-travel-learner/` 存取

### 方法三：本地伺服器
```bash
git clone https://github.com/你的帳號/korean-travel-learner.git
cd korean-travel-learner
# 使用任何靜態伺服器，例如：
python3 -m http.server 8080
# 然後開啟 http://localhost:8080
```

## 📱 使用建議

- **瀏覽器**：建議使用 Chrome 或 Safari 以獲得最佳語音播放效果
- **裝置**：支援電腦、平板、手機，響應式設計自動適配
- **進度**：每天 15-20 分鐘完成一課，搭配語音與測驗鞏固記憶
- **輸入法**：拼寫練習需要韓文輸入法（手機內建 / 電腦可安裝韓文鍵盤）

## 🛠️ 技術架構

- **純前端**：單一 HTML 檔案，零後端依賴
- **字體**：Google Fonts — Noto Sans TC + Noto Sans KR
- **語音**：Web Speech API（瀏覽器原生）
- **儲存**：localStorage（學習進度保存在使用者瀏覽器中）
- **部署**：GitHub Pages / 任何靜態託管

## 📂 專案結構

```
korean-travel-learner/
├── index.html      # 主程式（所有功能集於一身）
├── README.md       # 專案說明
└── LICENSE         # MIT 授權
```

## 🤝 貢獻

歡迎提交 Issue 或 Pull Request！你可以：
- 修正韓文翻譯或拼音錯誤
- 新增更多課程內容
- 改善 UI/UX 設計
- 增加新的學習功能

## 📄 授權

本專案採用 [MIT License](LICENSE) 授權，歡迎自由使用、修改與分享。

## 💡 致謝

本學習工具由 AI 輔助開發，課程內容參考實際韓國旅遊情境設計，適合初學者使用。如有韓文內容錯誤，歡迎指正！

---

<p align="center">
  <strong>파이팅! 加油！🇰🇷✈️</strong><br>
  <em>祝你的韓國自由行順利愉快！</em>
</p>
