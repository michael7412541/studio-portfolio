# 澄格軟體開發｜PRO360 接案互動作品集

本專案為純靜態 HTML / CSS / JavaScript 作品集，**零建置步驟、零主機費用**，可直接部署至 **GitHub Pages**、**Vercel** 或 **Cloudflare Pages**。

## 專案結構

- `index.html` — 接案工作室總首頁（含即時專案預算試算器、作品展示、合作流程）
- `demos/artisan-roastery/index.html` — **Demo #1**：品牌一頁式形象官網（霧嶺焙所精品咖啡，含焙度篩選與預約彈窗）
- `demos/salon-booking-bot/index.html` — **Demo #2**：LINE 24H 自動預約與 AI 客服互動模擬器（LUMIÈRE 美學沙龍，右側手機預約即時同步至左側店家後台）
- `demos/biz-automation-dashboard/index.html` — **Demo #3**：企業自動報價單與營收儀表板（QuoteFlow，支援即時 A4 報價預覽、5% 營業稅試算、列印 PDF、匯出 CSV）

## 3 分鐘免費上線（GitHub Pages）

1. 在 GitHub 建立一個新的公開 Repository（例如 `studio-portfolio`）。
2. 在本資料夾執行：
   ```powershell
   git remote add origin https://github.com/你的帳號/studio-portfolio.git
   git branch -M main
   git push -u origin main
   ```
3. 到 GitHub Repository 的 **Settings → Pages**，將 Source 設為 `Deploy from a branch`，Branch 選 `main` / `(root)` 並按 Save。
4. 約 1 分鐘後即可獲得公開網址：`https://你的帳號.github.io/studio-portfolio/`

> **上線前提醒**：請記得將 `index.html` 最下方的「聯絡信箱」與「LINE 諮詢」改成你自己的真實聯絡方式！
