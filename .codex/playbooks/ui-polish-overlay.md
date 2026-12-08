# UI Polish Overlay

## 目的
- 本檔覆寫使用者全域 `antislop-design`（`Vanszs/AntiSlopUI`，已內含 `ui-ux-pro-max` 搜尋腳本）的預設行為，並固化本專案群的 Web UI 工程準則
- 官方 skill 原樣保留、不手改；與既有設計系統或本檔衝突時，一律以本檔與目標 repo 的 `AGENTS.md` 為準

## 載入門檻（按需載入，避免 token 浪費）
- 純後端／Apex／SOQL／Git／WI 操作：不讀本檔也不載入 `antislop-design`
- 既有頁面小幅 UI 微調（元件微調、圖示、排序、表單修正）：只讀本檔，不載入 18KB 的 `antislop-design`
- 新建頁面、版面重構、視覺重設計、完整 UI/無障礙審查：先讀本檔，再載入 `antislop-design`，並只按需讀 `references/dashboards.md`、`references/charts.md`、`references/slop-uiux-patterns.md`

## 對 `antislop-design` 的環境覆寫
- **內部工具／儀表板優先**：既有專案沿用既定設計 token、字體與語意色盤；跳過行銷頁條款（full-bleed break、hero section、social proof、editorial display font），不載入 `references/awards-craft.md`
- **Vanilla JS `innerHTML` 例外**：非 React 的純靜態前端（如 `devops-tracker`）允許透過 `innerHTML` 組合樣板，條件是所有外部或使用者輸入資料都必須經 `esc()` 或 `DOMPurify` 消毒
- **相容既有多主題架構**：改版型時優先以 `data-style` / CSS token 切換，不破壞既有業務邏輯、D1/API 結構或舊版型切換能力

## 個人 UI 鐵律（反 AI 設計感）
1. **反圓角卡片症（Precision First）**：
   - 預設採「平面連續畫布 ＋ 1px Hairline 分隔線 ＋ 字級留白層級」，不把每個指標或每段清單都包成獨立 `12–20px` 圓角白框（Card Soup）
   - 圓角階梯極收斂：控制項／標籤 `2–4px`、面板 `4–6px`、浮層 Modal/Drawer `8px`；`999px` 膠囊只保留給純數字徽章或頭像
   - 禁止靜態卡片 `box-shadow`（陰影只保留給浮層 Modal / Drawer / Dropdown / Popover）、禁止裝飾性彩色／粉紫漸層底、禁止卡片左邊 4px 彩色粗條（`X3`），狀態改用 6px 語意圓點或克制精準標籤
   - 頂部 KPI 改為單一橫向 Hairline 指標帶（`tabular-nums` 等寬數字＋1px 垂直分隔線），不放整排獨立彩色圓角方塊
2. **零 Emoji ＋ 雙主題雙色 SVG**：
   - Web UI 全面禁用彩色／象形 Emoji；統一以 `icons.js` 24×24 雙色 SVG 呈現（隨主題切換 duotone fill / two-tone pure hairline），並以自動化測試防回歸
   - Teams / 純文字推播改用精簡標籤（如 `[ETA]`、`[ENV]`），不放 Emoji
3. **非全員功能零存在感（Zero-Presence）**：
   - 個人或小眾輔助功能在未啟用時不新增側欄分頁、不渲染空區塊；入口貼齊既有動作列、命名中性精簡
4. **清單基本人體工學**：
   - 所有工項／資料清單預設支援「編號（ID）升降冪」與「直接拖曳自訂排序」（每容器局部合併，互不覆蓋其他區塊）
