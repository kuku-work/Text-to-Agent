# RaccoonAI Text-to-Agent MVP PRD
## 黑客松完整功能驗證版本

---

**文件版本**: `v1.1.0-mvp`
**最後更新**: `2026-01-28`
**主要作者**: `[產品經理 - 待填]`
**審核者**: `[技術負責人 - 待填], [設計負責人 - 待填]`
**狀態**: `開發中 (In Development)`

---

## 目錄

1. [專案總覽](#專案總覽)
2. [商業目標](#商業目標---為何做)
3. [使用者故事與允收標準](#使用者故事與允收標準---做什麼)
4. [MVP 目標與範圍](#一mvp-目標與範圍)
5. [核心功能規格](#二核心功能規格)
6. [UI/UX 規格](#三uiux-規格)
7. [技術實作規格](#四技術實作規格)
8. [開發時程](#五開發時程-黑客松-24-48-小時)
9. [Demo 腳本](#六demo-腳本)
10. [後續迭代計畫](#七後續迭代計畫)
11. [待辦問題與決策](#八待辦問題與決策)
12. [附錄](#九附錄)

---

## 專案總覽

| 區塊 | 內容 |
|:-----|:-----|
| **專案名稱** | RaccoonAI Text-to-Agent MVP |
| **專案代號** | `raccoon-t2a-mvp` |
| **狀態** | 開發中 (黑客松) |
| **目標發布日期** | 2026-01-29 (48 hours) |
| **開發時程** | 黑客松 (24-48 hours) |
| **核心團隊** | PM: [待填]<br>Lead Engineer: [待填]<br>Frontend: [待填]<br>Backend: [待填]<br>UX Designer: [待填] |
| **目標** | 完整實現「對話式 Agent 建置 + 即時可視化 + 實際部署」端到端體驗 |

---

## 商業目標 - 「為何做？」

*在投入資源前，我們必須清晰地定義問題、目標使用者和商業價值。*

### 1. 背景與痛點

**市場現狀：**
傳統 AI 客服建置流程複雜且耗時，企業面臨以下挑戰：

| 痛點 | 描述 | 影響 |
|------|------|------|
| **設定繁瑣** | 需填寫 10+ 頁的設定表單，涵蓋多個分散介面 | 非技術人員望而卻步 |
| **學習曲線陡峭** | 需要理解意圖、實體、對話流程等技術概念 | 平均需 2-3 天培訓 |
| **建置週期長** | 從需求到上線平均 2-4 週 | 錯失市場時機 |
| **迭代困難** | 修改設定需重新走完整流程 | 維護成本高 |

**目標使用者：**
- **主要用戶**：電商/SaaS 企業的客服主管、行銷人員
- **次要用戶**：需要快速部署 chatbot 的開發者
- **用戶特徵**：非技術背景、時間有限、希望快速看到成果

### 2. 策略契合度

| 戰略目標 | 本專案貢獻 |
|----------|-----------|
| 降低產品使用門檻 | 對話式 UX 讓非技術用戶也能建立 Agent |
| 提升用戶轉換率 | 10 分鐘內完成建置，縮短從註冊到價值實現的時間 |
| 差異化競爭優勢 | 市場首創「Text-to-Agent」體驗，對比傳統表單式建置 |
| 黑客松展示 | 驗證核心概念，收集早期用戶反饋 |

### 3. 成功指標 (Success Metrics)

| 指標類型 | KPI | 目標值 | 測量方式 |
|----------|-----|--------|----------|
| **主要指標** | 端到端完成率 | ≥80% 用戶完成 Step 1-5 | 事件追蹤 (完成/開始) |
| **主要指標** | 建置時間 | ≤15 分鐘 | 從開始到 Agent 建立完成計時 |
| **次要指標** | 預覽更新延遲 | <500ms | 效能監控 |
| **次要指標** | Agent 可用性 | 100% 建立的 Agent 可進行對話 | 自動化測試 |
| **體驗指標** | Demo 評價 | NPS ≥7.0 | 展示後問卷調查 |

---

## 使用者故事與允收標準 - 「做什麼？」

*連接「商業需求」與「技術實現」的橋樑。*

### Epic 1: 對話式 Agent 建置

| 故事 ID | 使用者故事 | 允收標準 (UAT) | 優先級 |
|:--------|:-----------|:---------------|:-------|
| **US-001** | **As a** 客服主管,<br>**I want to** 用自然對話設定 Agent 基本資訊,<br>**So that** 我不需要填寫複雜表單 | 1. 可透過對話設定 Agent 名稱<br>2. 可選擇單語言/多語言模式<br>3. 設定即時反映在預覽區 | P0 |
| **US-002** | **As a** 客服主管,<br>**I want to** 選擇 Agent 的對話風格,<br>**So that** Agent 語氣符合品牌形象 | 1. 提供至少 3 種風格選項<br>2. 可自訂歡迎訊息<br>3. 預覽區即時顯示風格變化 | P0 |
| **US-003** | **As a** 客服主管,<br>**I want to** 設定推薦問題,<br>**So that** 客戶可以快速找到常見問答 | 1. 可新增 0-5 個推薦問題<br>2. 預覽區顯示推薦問題按鈕 | P1 |

### Epic 2: 知識庫管理

| 故事 ID | 使用者故事 | 允收標準 (UAT) | 優先級 |
|:--------|:-----------|:---------------|:-------|
| **US-004** | **As a** 行銷人員,<br>**I want to** 上傳 FAQ 文件讓 Agent 學習,<br>**So that** Agent 可以回答產品相關問題 | 1. 支援 PDF/CSV/TXT/DOCX 格式<br>2. 檔案大小限制 ≤10MB<br>3. 上傳後顯示解析的 FAQ 數量 | P0 |
| **US-005** | **As a** 行銷人員,<br>**I want to** 預覽解析後的知識內容,<br>**So that** 我可以確認內容正確 | 1. 顯示解析出的問答列表<br>2. 可重新上傳覆蓋 | P1 |

### Epic 3: 腳本與流程設定

| 故事 ID | 使用者故事 | 允收標準 (UAT) | 優先級 |
|:--------|:-----------|:---------------|:-------|
| **US-006** | **As a** 客服主管,<br>**I want to** 設定特定關鍵字的自動回覆,<br>**So that** Agent 對特定問題有標準答案 | 1. 可設定觸發關鍵字<br>2. 可設定對應回覆內容<br>3. 腳本可啟用/停用 | P1 |
| **US-007** | **As a** 客服主管,<br>**I want to** 建立條件分支的對話流程,<br>**So that** Agent 可以引導客戶完成特定任務 | 1. 可建立 if-then 條件<br>2. 支援變數設定 | P1 |

### Epic 4: 渠道部署

| 故事 ID | 使用者故事 | 允收標準 (UAT) | 優先級 |
|:--------|:-----------|:---------------|:-------|
| **US-008** | **As a** 開發人員,<br>**I want to** 取得 Web Widget 嵌入代碼,<br>**So that** 我可以將 Agent 部署到網站 | 1. 產生可運作的 `<script>` 嵌入碼<br>2. 可複製到剪貼簿<br>3. 可自訂位置與主題色 | P1 |
| **US-009** | **As a** 開發人員,<br>**I want to** 預覽 Widget 外觀,<br>**So that** 我可以確認樣式符合網站風格 | 1. 即時預覽 Widget 外觀<br>2. 顏色/位置變更即時反映 | P1 |

### Epic 5: Agent 測試

| 故事 ID | 使用者故事 | 允收標準 (UAT) | 優先級 |
|:--------|:-----------|:---------------|:-------|
| **US-010** | **As a** 客服主管,<br>**I want to** 與建立的 Agent 進行測試對話,<br>**So that** 我可以驗證 Agent 回答品質 | 1. 可發送訊息給 Agent<br>2. Agent 回覆整合知識庫內容<br>3. 腳本正確觸發 | P0 |

---

## 一、MVP 目標與範圍

### 1.1 驗證假設

| # | 假設 | 驗證方式 |
|---|------|----------|
| H1 | 用戶可透過對話完成 Agent 完整設定 (Step 1-5) | 端到端流程測試 |
| H2 | 即時可視化能有效降低認知負擔 | 設定變更即時反映在預覽區 (<500ms) |
| H3 | 對話式 UX 比傳統表單更直覺 | 內部測試回饋 + 任務完成時間比較 |
| H4 | 知識庫上傳能有效增強 Agent 回答品質 | 上傳 FAQ 後對比 Agent 回答準確度 |
| H5 | 用戶可實際與建立的 Agent 對話 | 建立 Agent 後進行真實對話測試 |

### 1.2 MVP 範圍定義

```
┌─────────────────────────────────────────────────────────┐
│                    ✅ In Scope (MVP)                    │
├─────────────────────────────────────────────────────────┤
│  【核心對話建置流程】                                    │
│  • Step 1: 基本設定 (名稱、語言、多語言切換)             │
│  • Step 2: 對話邏輯 (風格、歡迎語、推薦問題)             │
│  • Step 3: 知識庫 (FAQ 上傳、文件解析、知識索引)         │
│  • Step 4: 腳本設定 (對話流程、條件分支、變數)           │
│  • Step 5: 渠道串接 (LINE/Web Widget 預覽與設定)         │
│                                                         │
│  【即時可視化】                                          │
│  • Agent 對話預覽 (根據設定即時更新)                     │
│  • 設定摘要卡片 (進度追蹤、即時更新)                     │
│  • 多語言預覽切換 (中/英/日)                             │
│                                                         │
│  【檔案處理】                                            │
│  • 檔案上傳功能 (PDF/CSV/TXT/DOCX)                       │
│  • 檔案解析與內容擷取                                    │
│  • 知識庫向量化儲存                                      │
│                                                         │
│  【後端整合】                                            │
│  • 後端 API 串接 (設定儲存/讀取)                         │
│  • Agent 實際建立與部署                                  │
│  • 測試對話功能 (與建立的 Agent 實際對話)                │
│                                                         │
│  【對話引擎】                                            │
│  • 規則式意圖識別 + LLM 增強                             │
│  • 欄位填充與驗證                                        │
│  • 上下文記憶管理                                        │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                    ❌ Out of Scope                      │
├─────────────────────────────────────────────────────────┤
│  • 登入/權限系統 (使用固定測試帳號或匿名模式)            │
│  • 多 Agent 管理 (僅支援單一 Agent 建置)                │
│  • Agent 版本控制與回滾功能                             │
│  • 對話數據分析儀表板                                   │
│  • 第三方 CRM/Helpdesk 整合                            │
│  • 多租戶 (Multi-tenant) 架構                          │
│  • 自動計費與訂閱功能                                   │
│  • 進階 NLU 訓練介面                                   │
│  • A/B 測試功能                                        │
│  • 對話歷史匯出                                        │
└─────────────────────────────────────────────────────────┘
```

### 1.2.1 功能驗收標準

| 功能模組 | 驗收條件 | 測試方式 |
|----------|----------|----------|
| Step 1-2 對話流程 | 完成基本設定對話 | 端到端流程測試 |
| Step 3 知識庫 | 成功上傳並解析檔案 | 上傳 PDF 後驗證內容擷取 |
| Step 4 腳本設定 | 建立可執行的對話腳本 | 腳本邏輯單元測試 |
| Step 5 渠道串接 | 產生有效的嵌入代碼 | Web Widget 實際載入測試 |
| 即時預覽 | 設定變更 <500ms 反映 | 效能監控測試 |
| Agent 建立 | 成功建立可對話的 Agent | 與 Agent 進行真實對話 |
| 多語言切換 | 介面與預覽正確切換語言 | 手動切換驗證 |

### 1.3 成功標準

| 標準 | 達成條件 | 優先級 |
|------|----------|--------|
| ✅ 對話流程完整 | 可完成 Step 1-5 全流程對話建置 | P0 |
| ✅ 知識庫功能 | 成功上傳檔案並解析為可查詢知識 | P0 |
| ✅ Agent 實際建立 | 建立的 Agent 可進行真實對話 | P0 |
| ✅ 可視化即時 | 設定變更 <500ms 反映在預覽 | P0 |
| ✅ 渠道串接 | 產生可運作的 Web Widget 嵌入碼 | P1 |
| ✅ 多語言切換 | 介面與預覽支援中/英/日切換 | P1 |
| ✅ 腳本設定 | 可建立含條件分支的對話腳本 | P1 |
| ✅ Demo 品質 | 可向 Stakeholder 展示完整端到端體驗 | P0 |

### 1.4 非功能性需求 (NFRs)

| 類別 | 需求 | 驗收標準 | 優先級 |
|------|------|----------|--------|
| **效能** | 預覽即時更新 | 設定變更 <500ms 反映在預覽區 | P0 |
| **效能** | API 回應時間 | <2s (p95) | P0 |
| **效能** | 檔案上傳 | 10MB 檔案上傳 <30s | P1 |
| **相容性** | 瀏覽器支援 | Chrome 90+, Firefox 90+, Safari 15+, Edge 90+ | P0 |
| **相容性** | 螢幕尺寸 | Desktop (≥1024px) 完整支援 | P0 |
| **相容性** | 響應式 | Tablet (768-1023px) 可用 | P1 |
| **可用性** | 錯誤提示 | 所有失敗操作顯示用戶友好訊息 | P0 |
| **可用性** | 載入狀態 | 所有非同步操作顯示載入指示器 | P1 |
| **安全性** | 傳輸加密 | 所有 API 請求使用 HTTPS | P0 |
| **安全性** | 檔案驗證 | 僅允許 PDF/CSV/TXT/DOCX，≤10MB | P0 |
| **安全性** | XSS 防護 | 用戶輸入內容需經過消毒處理 | P0 |
| **可維護性** | 錯誤日誌 | 關鍵錯誤記錄到 console/服務 | P1 |

### 1.5 假設與依賴

**假設 (Assumptions):**
| # | 假設 | 風險等級 |
|---|------|----------|
| A1 | 使用者具備穩定的網路連線 | 低 |
| A2 | 使用者使用現代瀏覽器（非 IE） | 低 |
| A3 | 黑客松期間 API 負載不會超過 100 QPS | 低 |
| A4 | 測試用戶會使用中/英文輸入 | 中 |
| A5 | 上傳的文件內容為純文字或可解析格式 | 中 |

**依賴 (Dependencies):**
| # | 依賴項目 | 類型 | 狀態 |
|---|----------|------|------|
| D1 | OpenAI API (GPT-4 / Embeddings) | 外部服務 | 需要 API Key |
| D2 | 向量資料庫 (Supabase pgvector / Pinecone) | 外部服務 | 需要設定 |
| D3 | Vercel / Netlify 部署平台 | 外部服務 | 可用 |
| D4 | shadcn/ui 組件庫 | 開源套件 | 可用 |
| D5 | Next.js 14 | 框架 | 可用 |

---

## 二、核心功能規格

### 2.1 對話流程 (完整版)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           完整對話流程圖                                   │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   START                                                                  │
│     │                                                                    │
│     ▼                                                                    │
│   ┌─────────────────────────────────┐                                    │
│   │  歡迎訊息                        │                                    │
│   │  「嗨！讓我們建立你的 AI 客服」  │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│   ═══════════════════════════════════════════════════════════════════    │
│   ║                    STEP 1: 基本設定                              ║    │
│   ═══════════════════════════════════════════════════════════════════    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  詢問 Agent 名稱                 │                                    │
│   │  「想為 AI 客服取什麼名字？」    │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │ 用戶回答                                              │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  確認 + 詢問語言                 │                                    │
│   │  「{name} 很棒！需要多語言嗎？」 │                                    │
│   │  [多語言] [單語言]               │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│   ═══════════════════════════════════════════════════════════════════    │
│   ║                    STEP 2: 對話邏輯                              ║    │
│   ═══════════════════════════════════════════════════════════════════    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  詢問對話風格                    │                                    │
│   │  「希望用什麼語氣說話？」        │                                    │
│   │  [專業正式] [親切友善] [活潑]    │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  詢問歡迎訊息                    │                                    │
│   │  「想用什麼開場白？」            │                                    │
│   │  [使用建議] [自己寫]             │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  推薦問題 (選填)                 │                                    │
│   │  「要加推薦問題嗎？」            │                                    │
│   │  [加入] [跳過]                   │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│   ═══════════════════════════════════════════════════════════════════    │
│   ║                    STEP 3: 知識庫                                ║    │
│   ═══════════════════════════════════════════════════════════════════    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  詢問知識來源                    │                                    │
│   │  「要上傳 FAQ 或文件嗎？」       │                                    │
│   │  [上傳檔案] [稍後再說]           │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│            ┌──────┴──────┐                                               │
│            │ 上傳檔案     │                                               │
│            ▼             ▼                                               │
│   ┌─────────────────────────────────┐                                    │
│   │  檔案上傳區                      │                                    │
│   │  支援: PDF/CSV/TXT/DOCX          │                                    │
│   │  [拖曳上傳] [選擇檔案]           │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  解析確認                        │                                    │
│   │  「已解析 {n} 條 FAQ，確認？」   │                                    │
│   │  [確認] [重新上傳]               │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│   ═══════════════════════════════════════════════════════════════════    │
│   ║                    STEP 4: 腳本設定                              ║    │
│   ═══════════════════════════════════════════════════════════════════    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  詢問是否需要腳本                │                                    │
│   │  「要設定特定對話流程嗎？」      │                                    │
│   │  [設定腳本] [使用預設]           │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│            ┌──────┴──────┐                                               │
│            │ 設定腳本     │                                               │
│            ▼             ▼                                               │
│   ┌─────────────────────────────────┐                                    │
│   │  腳本建置器                      │                                    │
│   │  • 觸發條件 (關鍵字/意圖)        │                                    │
│   │  • 回覆內容 (文字/按鈕/卡片)     │                                    │
│   │  • 條件分支 (if-then)            │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│   ═══════════════════════════════════════════════════════════════════    │
│   ║                    STEP 5: 渠道串接                              ║    │
│   ═══════════════════════════════════════════════════════════════════    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  選擇部署渠道                    │                                    │
│   │  「要在哪裡使用這個 Agent？」    │                                    │
│   │  [Web Widget] [LINE] [兩者都要]  │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  Web Widget 設定                 │                                    │
│   │  • 位置 (右下/左下)              │                                    │
│   │  • 主題色                        │                                    │
│   │  • 顯示樣式                      │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  產生嵌入碼                      │                                    │
│   │  <script src="..."></script>     │                                    │
│   │  [複製代碼] [測試預覽]           │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│   ═══════════════════════════════════════════════════════════════════    │
│   ║                    完成 & 部署                                   ║    │
│   ═══════════════════════════════════════════════════════════════════    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  建立 Agent                      │                                    │
│   │  「正在建立 {name}...」          │                                    │
│   │  [建立中...] → [建立完成!]       │                                    │
│   └───────────────┬─────────────────┘                                    │
│                   │                                                      │
│                   ▼                                                      │
│   ┌─────────────────────────────────┐                                    │
│   │  測試對話                        │                                    │
│   │  「來測試看看 {name} 吧！」      │                                    │
│   │  [開始測試] [查看設定] [分享]    │                                    │
│   └─────────────────────────────────┘                                    │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.2 資料模型 (完整版)

```typescript
interface AgentConfigMVP {
  // Step 1: 基本設定
  basic: {
    name: string;                    // 必填
    language: 'multi' | 'single';    // 預設 multi
    defaultLang: string;             // 預設 'zh-TW'
    supportedLangs: string[];        // ['zh-TW', 'en', 'ja']
    avatar?: string;                 // Agent 頭像 URL
  };

  // Step 2: 對話邏輯
  conversation: {
    style: 'professional' | 'friendly' | 'playful';
    stylePrompt: string;             // 根據 style 自動生成
    welcomeMessage: string;          // 必填
    welcomeMessages?: {              // 多語言歡迎訊息
      [lang: string]: string;
    };
    suggestedQuestions: string[];    // 0-5 項
  };

  // Step 3: 知識庫
  knowledge: {
    enabled: boolean;
    sources: KnowledgeSource[];
    faqs: FAQItem[];
    vectorStoreId?: string;          // 向量儲存 ID
  };

  // Step 4: 腳本設定
  scripts: {
    enabled: boolean;
    flows: ScriptFlow[];
    fallbackMessage: string;         // 無法處理時的回覆
  };

  // Step 5: 渠道設定
  channels: {
    webWidget: WebWidgetConfig;
    line?: LineChannelConfig;
  };

  // 元資料
  metadata: {
    createdAt: string;
    updatedAt: string;
    status: 'draft' | 'active' | 'paused';
    agentId?: string;                // 建立後的 Agent ID
  };
}

// 知識來源
interface KnowledgeSource {
  id: string;
  type: 'file' | 'url' | 'text';
  name: string;
  content?: string;
  fileUrl?: string;
  mimeType?: string;
  parsedAt?: string;
  itemCount: number;                 // 解析出的 FAQ/知識條數
}

// FAQ 項目
interface FAQItem {
  id: string;
  question: string;
  answer: string;
  keywords: string[];
  sourceId?: string;                 // 來源檔案 ID
}

// 腳本流程
interface ScriptFlow {
  id: string;
  name: string;
  trigger: {
    type: 'keyword' | 'intent' | 'event';
    value: string;
    conditions?: ScriptCondition[];
  };
  actions: ScriptAction[];
  isActive: boolean;
}

interface ScriptCondition {
  field: string;
  operator: 'equals' | 'contains' | 'startsWith' | 'regex';
  value: string;
}

interface ScriptAction {
  type: 'message' | 'buttons' | 'card' | 'handoff' | 'setVariable';
  content: any;
}

// Web Widget 設定
interface WebWidgetConfig {
  enabled: boolean;
  position: 'bottom-right' | 'bottom-left';
  primaryColor: string;
  borderRadius: number;
  showOnMobile: boolean;
  embedCode?: string;
}

// LINE 渠道設定
interface LineChannelConfig {
  enabled: boolean;
  channelId?: string;
  channelSecret?: string;
  webhookUrl?: string;
}

// 預設值
const DEFAULT_CONFIG: AgentConfigMVP = {
  basic: {
    name: '',
    language: 'multi',
    defaultLang: 'zh-TW',
    supportedLangs: ['zh-TW', 'en', 'ja']
  },
  conversation: {
    style: 'friendly',
    stylePrompt: '',
    welcomeMessage: '',
    suggestedQuestions: []
  },
  knowledge: {
    enabled: false,
    sources: [],
    faqs: []
  },
  scripts: {
    enabled: false,
    flows: [],
    fallbackMessage: '抱歉，我不太理解您的問題。請換個方式描述，或聯繫真人客服。'
  },
  channels: {
    webWidget: {
      enabled: true,
      position: 'bottom-right',
      primaryColor: '#6366f1',
      borderRadius: 16,
      showOnMobile: true
    }
  },
  metadata: {
    createdAt: '',
    updatedAt: '',
    status: 'draft'
  }
};
```

### 2.3 對話風格 Prompt 模板

```typescript
const STYLE_PROMPTS = {
  professional: `你是一位專業謹慎的客服助理。使用正式用語，回答清晰準確，避免使用表情符號。`,
  friendly: `你是一位友善熱情的客服助理。語氣溫暖，像朋友般與客戶對話，適時使用表情符號。`,
  playful: `你是一位活潑開朗的客服助理。語氣輕鬆有趣，善用表情符號讓對話更生動。`
};

const WELCOME_TEMPLATES = {
  professional: (name: string) => 
    `您好，我是 ${name}，很高興為您服務。請問有什麼可以幫助您的？`,
  friendly: (name: string) => 
    `嗨！我是 ${name} 😊 有任何問題都可以問我喔！`,
  playful: (name: string) => 
    `嘿～我是 ${name} ✨ 今天想聊什麼呢？`
};
```

---

## 三、UI/UX 規格

### 3.1 頁面架構

```
┌─────────────────────────────────────────────────────────────────────┐
│  RaccoonAI │ Agent Builder                              [繁] [EN]   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌───────────────────────────────┐  ┌─────────────────────────────┐ │
│  │                               │  │                             │ │
│  │      💬 對話建置區            │  │     👁️ 即時預覽區           │ │
│  │         (55%)                 │  │        (45%)                │ │
│  │                               │  │                             │ │
│  │  ┌─────────────────────────┐  │  │  ┌───────────────────────┐  │ │
│  │  │ 🦝 嗨！讓我們一起建立   │  │  │  │    Agent 預覽         │  │ │
│  │  │    你的 AI 客服吧！     │  │  │  │                       │  │ │
│  │  └─────────────────────────┘  │  │  │  ┌─────────────────┐  │  │ │
│  │                               │  │  │  │ 🦝 小美          │  │  │ │
│  │  ┌─────────────────────────┐  │  │  │  │                 │  │  │ │
│  │  │ 🦝 想為 AI 客服取什麼   │  │  │  │  │ 嗨！有什麼可以  │  │  │ │
│  │  │    名字呢？             │  │  │  │  │ 幫助你的嗎？😊  │  │  │ │
│  │  └─────────────────────────┘  │  │  │  └─────────────────┘  │  │ │
│  │                               │  │  │                       │  │ │
│  │         ┌─────────────────┐   │  │  │  ┌───────────────┐    │  │ │
│  │         │ 叫她小美        │   │  │  │  │ 查詢訂單進度  │    │  │ │
│  │         └─────────────────┘   │  │  │  └───────────────┘    │  │ │
│  │                               │  │  │  ┌───────────────┐    │  │ │
│  │  ┌─────────────────────────┐  │  │  │  │ 商品相關問題  │    │  │ │
│  │  │ 🦝 「小美」很棒！✨     │  │  │  │  └───────────────┘    │  │ │
│  │  │    是個親切的名字呢     │  │  │  │                       │  │ │
│  │  └─────────────────────────┘  │  │  └───────────────────────┘  │ │
│  │                               │  │                             │ │
│  │  ┌─────────────────────────┐  │  │  ┌───────────────────────┐  │ │
│  │  │ 輸入訊息...         [➤] │  │  │  │   📋 設定摘要        │  │ │
│  │  └─────────────────────────┘  │  │  │                       │  │ │
│  │                               │  │  │   名稱: 小美 ✓        │  │ │
│  └───────────────────────────────┘  │  │   語言: 多語系 ✓      │  │ │
│                                     │  │   風格: 親切友善 ✓    │  │ │
│  ●───●───○───○───○                  │  │   歡迎語: ✓           │  │ │
│  Step 1   Step 2                    │  │   推薦問題: 2 項      │  │ │
│                                     │  │                       │  │ │
│                                     │  │   [預覽對話] [重設]   │  │ │
│                                     │  └───────────────────────┘  │ │
│                                     │                             │ │
│                                     └─────────────────────────────┘ │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3.2 即時預覽區組件

#### 3.2.1 Agent Chat Preview (模擬對話介面)

```tsx
interface AgentPreviewProps {
  config: AgentConfigMVP;
  isAnimating: boolean;
}

// 預覽區會即時顯示：
// 1. Agent 名稱 + 頭像
// 2. 歡迎訊息 (根據設定即時更新)
// 3. 推薦問題按鈕 (動態顯示)
// 4. 模擬的對話氣泡樣式
```

#### 3.2.2 Config Summary Card (設定摘要卡片)

```tsx
interface ConfigSummaryProps {
  config: AgentConfigMVP;
  currentStep: number;
  completedFields: string[];
}

// 摘要卡片會顯示：
// ✓ 已完成的設定項目 (綠色勾勾)
// ○ 進行中的設定項目 (黃色圓點)
// · 尚未設定的項目 (灰色)
```

### 3.3 視覺動效規格

| 觸發事件 | 動效 | 時長 |
|----------|------|------|
| 設定變更 | 預覽區 Highlight Flash | 300ms |
| 欄位完成 | 摘要卡片 Check Animation | 400ms |
| 步驟切換 | Progress Bar Slide | 500ms |
| 訊息出現 | Fade In + Slide Up | 300ms |
| 按鈕 Hover | Scale 1.02 + Shadow | 150ms |

### 3.4 響應式斷點

| 螢幕 | 佈局 |
|------|------|
| Desktop (≥1024px) | 左右雙欄 55/45 |
| Tablet (768-1023px) | 上下堆疊，預覽可收合 |
| Mobile (<768px) | 全螢幕對話，Tab 切換預覽 |

---

## 四、技術實作規格

### 4.1 技術選型 (快速開發優先)

| 層級 | 技術 | 理由 |
|------|------|------|
| Framework | **Next.js 14** | 快速建置、內建路由 |
| UI Library | **Tailwind + shadcn/ui** | 快速出 UI、一致風格 |
| State | **Zustand** | 輕量、簡單 |
| Animation | **Framer Motion** | 簡單的動效 API |
| 對話引擎 | **規則 + GPT API** | MVP 用規則為主 |

### 4.2 專案結構

```
/app
  /page.tsx                     # 主頁面 (Agent Builder)
  /layout.tsx                   # 全局 Layout
  /api
    /agent
      /route.ts                 # Agent CRUD API
      /[id]/route.ts            # 單一 Agent 操作
    /knowledge
      /upload/route.ts          # 檔案上傳 API
      /parse/route.ts           # 檔案解析 API
    /chat
      /route.ts                 # 測試對話 API
    /embed
      /[agentId]/route.ts       # Widget 嵌入腳本

/components
  /chat
    ChatContainer.tsx           # 對話區容器
    ChatMessage.tsx             # 對話訊息組件
    ChatInput.tsx               # 輸入框
    QuickReply.tsx              # 快速回覆按鈕
    TypingIndicator.tsx         # 輸入中指示器

  /preview
    PreviewContainer.tsx        # 預覽區容器
    AgentPreview.tsx            # Agent 對話預覽
    ConfigSummary.tsx           # 設定摘要卡片
    LanguageSwitch.tsx          # 語言切換器

  /knowledge
    FileUploader.tsx            # 檔案上傳元件
    FileList.tsx                # 已上傳檔案列表
    FAQPreview.tsx              # FAQ 解析預覽
    KnowledgeStats.tsx          # 知識庫統計

  /scripts
    ScriptBuilder.tsx           # 腳本建置器
    FlowCard.tsx                # 流程卡片
    TriggerEditor.tsx           # 觸發條件編輯
    ActionEditor.tsx            # 動作編輯器
    ConditionBuilder.tsx        # 條件建置器

  /channels
    ChannelSelector.tsx         # 渠道選擇器
    WebWidgetConfig.tsx         # Web Widget 設定
    LineChannelConfig.tsx       # LINE 設定
    EmbedCodeDisplay.tsx        # 嵌入碼顯示

  /agent
    AgentTester.tsx             # Agent 測試對話
    DeployStatus.tsx            # 部署狀態顯示

  /ui
    (shadcn components)

/lib
  /conversation
    engine.ts                   # 對話引擎 (狀態機)
    intents.ts                  # 意圖定義
    responses.ts                # 回覆模板
    llm.ts                      # LLM 增強處理

  /knowledge
    parser.ts                   # 檔案解析器
    vectorize.ts                # 向量化處理
    retrieval.ts                # 知識檢索

  /scripts
    executor.ts                 # 腳本執行器
    validator.ts                # 腳本驗證

  /api
    client.ts                   # API 客戶端
    types.ts                    # API 類型定義

  /store
    agentConfig.ts              # Zustand Store (Agent 設定)
    conversation.ts             # 對話狀態 Store
    ui.ts                       # UI 狀態 Store

  /constants
    styles.ts                   # 風格模板
    templates.ts                # 歡迎語模板
    languages.ts                # 語言設定

  /utils
    file.ts                     # 檔案處理工具
    validation.ts               # 驗證工具

/public
  /widget
    widget.js                   # Web Widget 腳本
    widget.css                  # Widget 樣式
```

### 4.3 核心 Store 設計

```typescript
// lib/store/agentConfig.ts
import { create } from 'zustand';

interface AgentConfigStore {
  // State
  config: AgentConfigMVP;
  currentStep: number;
  conversationHistory: Message[];
  
  // Actions
  updateBasic: (data: Partial<AgentConfigMVP['basic']>) => void;
  updateConversation: (data: Partial<AgentConfigMVP['conversation']>) => void;
  setStep: (step: number) => void;
  addMessage: (message: Message) => void;
  reset: () => void;
}

export const useAgentConfig = create<AgentConfigStore>((set) => ({
  config: DEFAULT_CONFIG,
  currentStep: 1,
  conversationHistory: [],
  
  updateBasic: (data) => set((state) => ({
    config: {
      ...state.config,
      basic: { ...state.config.basic, ...data }
    }
  })),
  
  updateConversation: (data) => set((state) => ({
    config: {
      ...state.config,
      conversation: { ...state.config.conversation, ...data }
    }
  })),
  
  setStep: (step) => set({ currentStep: step }),
  
  addMessage: (message) => set((state) => ({
    conversationHistory: [...state.conversationHistory, message]
  })),
  
  reset: () => set({
    config: DEFAULT_CONFIG,
    currentStep: 1,
    conversationHistory: []
  })
}));
```

### 4.4 對話引擎 (規則式 MVP)

```typescript
// lib/conversation/engine.ts

type ConversationState = 
  | 'INIT'
  | 'ASK_NAME'
  | 'CONFIRM_NAME'
  | 'ASK_LANGUAGE'
  | 'ASK_STYLE'
  | 'ASK_WELCOME'
  | 'ASK_QUESTIONS'
  | 'COMPLETE';

interface ConversationContext {
  state: ConversationState;
  config: AgentConfigMVP;
}

export function processInput(
  input: string, 
  context: ConversationContext
): { response: BotResponse; nextState: ConversationState; configUpdate?: Partial<AgentConfigMVP> } {
  
  const { state, config } = context;
  
  switch (state) {
    case 'INIT':
      return {
        response: {
          text: '嗨！我是 RaccoonAI 建置助手 🦝\n讓我們一起打造你的 AI 客服吧！\n\n首先，想為 AI 客服取什麼名字呢？',
          quickReplies: []
        },
        nextState: 'ASK_NAME'
      };
      
    case 'ASK_NAME':
      // 從輸入中提取名字
      const name = extractName(input);
      if (name) {
        return {
          response: {
            text: `「${name}」是個很棒的名字！✨\n\n${name} 需要能用多種語言回覆客人嗎？\n（例如：中文、英文、日文都能通）`,
            quickReplies: [
              { text: '是，需要多語言', value: 'multi' },
              { text: '不用，只要中文', value: 'single' }
            ]
          },
          nextState: 'ASK_LANGUAGE',
          configUpdate: { basic: { name } }
        };
      }
      return {
        response: {
          text: '可以告訴我想取什麼名字嗎？例如「小美」、「阿寶」',
          quickReplies: []
        },
        nextState: 'ASK_NAME'
      };
      
    case 'ASK_LANGUAGE':
      const language = input.includes('多') || input === 'multi' ? 'multi' : 'single';
      return {
        response: {
          text: `好的！${language === 'multi' ? '會自動偵測語言回覆' : '專注用中文服務'}～\n\n接下來，${config.basic.name} 說話的風格要怎麼樣呢？`,
          quickReplies: [
            { text: '專業正式 👔', value: 'professional' },
            { text: '親切友善 😊', value: 'friendly' },
            { text: '活潑俏皮 ✨', value: 'playful' }
          ]
        },
        nextState: 'ASK_STYLE',
        configUpdate: { basic: { language } }
      };
      
    case 'ASK_STYLE':
      const style = parseStyle(input);
      const stylePrompt = STYLE_PROMPTS[style];
      const suggestedWelcome = WELCOME_TEMPLATES[style](config.basic.name);
      
      return {
        response: {
          text: `${getStyleEmoji(style)} 風格設定好了！\n\n現在來設定歡迎訊息吧～\n客人開始對話時，${config.basic.name} 要怎麼打招呼？\n\n我幫你想了一個：\n「${suggestedWelcome}」`,
          quickReplies: [
            { text: '就用這個！', value: 'use_suggested' },
            { text: '我想自己寫', value: 'custom' }
          ]
        },
        nextState: 'ASK_WELCOME',
        configUpdate: { 
          conversation: { style, stylePrompt } 
        }
      };
      
    case 'ASK_WELCOME':
      let welcomeMessage: string;
      if (input === 'use_suggested' || input.includes('就用')) {
        welcomeMessage = WELCOME_TEMPLATES[config.conversation.style](config.basic.name);
      } else if (input === 'custom' || input.includes('自己')) {
        return {
          response: {
            text: '好的！請輸入你想要的歡迎訊息：',
            quickReplies: []
          },
          nextState: 'ASK_WELCOME'
        };
      } else {
        welcomeMessage = input;
      }
      
      return {
        response: {
          text: `歡迎訊息設定好了！👍\n\n最後，要在歡迎訊息下方加一些「推薦問題」嗎？\n讓客人可以快速點擊常見問題～`,
          quickReplies: [
            { text: '好，幫我加', value: 'add_questions' },
            { text: '先跳過', value: 'skip' }
          ]
        },
        nextState: 'ASK_QUESTIONS',
        configUpdate: { conversation: { welcomeMessage } }
      };
      
    case 'ASK_QUESTIONS':
      if (input === 'skip' || input.includes('跳過')) {
        return {
          response: {
            text: `🎉 太棒了！${config.basic.name} 的基本設定完成了！\n\n看看右邊的預覽，這就是客人會看到的樣子～\n\n（完整版還可以上傳 FAQ、串接 LINE 等更多功能喔！）`,
            quickReplies: [
              { text: '看起來不錯！', value: 'done' },
              { text: '我想重新設定', value: 'reset' }
            ]
          },
          nextState: 'COMPLETE',
          configUpdate: { conversation: { suggestedQuestions: [] } }
        };
      }
      
      if (input === 'add_questions' || input.includes('幫我加')) {
        return {
          response: {
            text: '請輸入第一個推薦問題：\n（例如：「查詢訂單進度」）',
            quickReplies: []
          },
          nextState: 'ASK_QUESTIONS'
        };
      }
      
      // 收集推薦問題
      const questions = [...config.conversation.suggestedQuestions, input];
      if (questions.length < 3) {
        return {
          response: {
            text: `已加入「${input}」✓\n\n要再加一個嗎？（目前 ${questions.length} 個）`,
            quickReplies: [
              { text: '再加一個', value: 'add_more' },
              { text: '這樣就好', value: 'done_questions' }
            ]
          },
          nextState: 'ASK_QUESTIONS',
          configUpdate: { conversation: { suggestedQuestions: questions } }
        };
      }
      
      return {
        response: {
          text: `🎉 ${config.basic.name} 設定完成！\n\n已加入 ${questions.length} 個推薦問題，看看右邊的預覽吧～`,
          quickReplies: [
            { text: '完成！', value: 'done' },
            { text: '重新設定', value: 'reset' }
          ]
        },
        nextState: 'COMPLETE',
        configUpdate: { conversation: { suggestedQuestions: questions } }
      };
      
    case 'COMPLETE':
      if (input === 'reset' || input.includes('重新')) {
        return {
          response: {
            text: '好的，讓我們重新開始！\n\n想為 AI 客服取什麼名字呢？',
            quickReplies: []
          },
          nextState: 'ASK_NAME'
        };
      }
      return {
        response: {
          text: '設定已完成！在完整版中，你可以繼續上傳 FAQ、設定腳本、串接通訊渠道～',
          quickReplies: []
        },
        nextState: 'COMPLETE'
      };
      
    default:
      return {
        response: {
          text: '抱歉，我沒有理解。可以再說一次嗎？',
          quickReplies: []
        },
        nextState: state
      };
  }
}

// Helper functions
function extractName(input: string): string | null {
  // 簡單的名字提取邏輯
  const patterns = [
    /叫[她他它]?(.{1,10})/,
    /名字[是叫](.{1,10})/,
    /取名?(.{1,10})/,
    /^(.{1,10})$/  // 直接輸入名字
  ];
  
  for (const pattern of patterns) {
    const match = input.match(pattern);
    if (match && match[1]) {
      return match[1].trim().replace(/[吧呢啊喔好了]$/, '');
    }
  }
  return input.length <= 10 ? input : null;
}

function parseStyle(input: string): 'professional' | 'friendly' | 'playful' {
  if (input.includes('專業') || input === 'professional') return 'professional';
  if (input.includes('活潑') || input.includes('俏皮') || input === 'playful') return 'playful';
  return 'friendly';
}

function getStyleEmoji(style: string): string {
  switch (style) {
    case 'professional': return '👔';
    case 'friendly': return '😊';
    case 'playful': return '✨';
    default: return '👍';
  }
}
```

### 4.5 核心組件實作

#### ChatMessage 組件

```tsx
// components/chat/ChatMessage.tsx
'use client';

import { motion } from 'framer-motion';
import { cn } from '@/lib/utils';

interface ChatMessageProps {
  type: 'bot' | 'user';
  content: string;
  quickReplies?: { text: string; value: string }[];
  onQuickReply?: (value: string) => void;
}

export function ChatMessage({ 
  type, 
  content, 
  quickReplies,
  onQuickReply 
}: ChatMessageProps) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 10 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.3 }}
      className={cn(
        'flex gap-3 mb-4',
        type === 'user' && 'flex-row-reverse'
      )}
    >
      {type === 'bot' && (
        <div className="w-8 h-8 rounded-full bg-primary flex items-center justify-center text-white text-sm">
          🦝
        </div>
      )}
      
      <div className={cn(
        'max-w-[80%] rounded-2xl px-4 py-3',
        type === 'bot' 
          ? 'bg-gray-100 text-gray-800' 
          : 'bg-primary text-white'
      )}>
        <p className="whitespace-pre-wrap">{content}</p>
        
        {quickReplies && quickReplies.length > 0 && (
          <div className="flex flex-wrap gap-2 mt-3">
            {quickReplies.map((reply) => (
              <motion.button
                key={reply.value}
                whileHover={{ scale: 1.02 }}
                whileTap={{ scale: 0.98 }}
                onClick={() => onQuickReply?.(reply.value)}
                className="px-3 py-1.5 bg-white border border-primary text-primary rounded-full text-sm hover:bg-primary/5 transition-colors"
              >
                {reply.text}
              </motion.button>
            ))}
          </div>
        )}
      </div>
    </motion.div>
  );
}
```

#### AgentPreview 組件

```tsx
// components/preview/AgentPreview.tsx
'use client';

import { motion, AnimatePresence } from 'framer-motion';
import { useAgentConfig } from '@/lib/store/agentConfig';

export function AgentPreview() {
  const { config } = useAgentConfig();
  const { basic, conversation } = config;
  
  return (
    <div className="bg-white rounded-2xl shadow-lg overflow-hidden border">
      {/* Header */}
      <div className="bg-primary text-white px-4 py-3 flex items-center gap-3">
        <div className="w-10 h-10 rounded-full bg-white/20 flex items-center justify-center">
          🦝
        </div>
        <div>
          <motion.h3 
            key={basic.name}
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            className="font-semibold"
          >
            {basic.name || 'AI 客服'}
          </motion.h3>
          <p className="text-xs text-white/80">線上</p>
        </div>
      </div>
      
      {/* Chat Area */}
      <div className="p-4 min-h-[300px] bg-gray-50">
        <AnimatePresence mode="wait">
          {conversation.welcomeMessage && (
            <motion.div
              key={conversation.welcomeMessage}
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0, y: -10 }}
              className="flex gap-3"
            >
              <div className="w-8 h-8 rounded-full bg-primary/10 flex items-center justify-center text-sm">
                🦝
              </div>
              <div className="bg-white rounded-2xl px-4 py-3 shadow-sm max-w-[80%]">
                <p className="text-gray-800">{conversation.welcomeMessage}</p>
              </div>
            </motion.div>
          )}
        </AnimatePresence>
        
        {/* Suggested Questions */}
        <AnimatePresence>
          {conversation.suggestedQuestions.length > 0 && (
            <motion.div
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              className="flex flex-wrap gap-2 mt-4"
            >
              {conversation.suggestedQuestions.map((q, i) => (
                <motion.button
                  key={i}
                  initial={{ opacity: 0, scale: 0.9 }}
                  animate={{ opacity: 1, scale: 1 }}
                  transition={{ delay: i * 0.1 }}
                  className="px-3 py-1.5 bg-white border rounded-full text-sm text-gray-600 hover:border-primary hover:text-primary transition-colors"
                >
                  {q}
                </motion.button>
              ))}
            </motion.div>
          )}
        </AnimatePresence>
      </div>
      
      {/* Input (Disabled Preview) */}
      <div className="p-3 border-t bg-white">
        <div className="flex gap-2">
          <input
            disabled
            placeholder="輸入訊息..."
            className="flex-1 px-4 py-2 bg-gray-100 rounded-full text-sm text-gray-400"
          />
          <button 
            disabled
            className="w-10 h-10 bg-gray-200 rounded-full flex items-center justify-center text-gray-400"
          >
            ➤
          </button>
        </div>
      </div>
    </div>
  );
}
```

#### ConfigSummary 組件

```tsx
// components/preview/ConfigSummary.tsx
'use client';

import { motion } from 'framer-motion';
import { Check, Circle, Minus } from 'lucide-react';
import { useAgentConfig } from '@/lib/store/agentConfig';

export function ConfigSummary() {
  const { config, currentStep } = useAgentConfig();
  
  const fields = [
    { 
      label: '名稱', 
      value: config.basic.name, 
      step: 1,
      display: config.basic.name || '未設定'
    },
    { 
      label: '語言', 
      value: config.basic.language, 
      step: 1,
      display: config.basic.language === 'multi' ? '多語系' : '單語系'
    },
    { 
      label: '風格', 
      value: config.conversation.style, 
      step: 2,
      display: getStyleLabel(config.conversation.style)
    },
    { 
      label: '歡迎語', 
      value: config.conversation.welcomeMessage, 
      step: 2,
      display: config.conversation.welcomeMessage ? '✓ 已設定' : '未設定'
    },
    { 
      label: '推薦問題', 
      value: config.conversation.suggestedQuestions.length, 
      step: 2,
      display: `${config.conversation.suggestedQuestions.length} 項`
    },
  ];
  
  return (
    <div className="bg-white rounded-xl border p-4">
      <h3 className="font-semibold text-gray-800 mb-4 flex items-center gap-2">
        📋 設定摘要
      </h3>
      
      <div className="space-y-3">
        {fields.map((field, index) => {
          const isCompleted = !!field.value;
          const isCurrent = field.step === currentStep && !isCompleted;
          
          return (
            <motion.div
              key={field.label}
              initial={{ opacity: 0, x: -10 }}
              animate={{ opacity: 1, x: 0 }}
              transition={{ delay: index * 0.05 }}
              className="flex items-center justify-between"
            >
              <div className="flex items-center gap-2">
                {isCompleted ? (
                  <motion.div
                    initial={{ scale: 0 }}
                    animate={{ scale: 1 }}
                    className="w-5 h-5 rounded-full bg-green-500 flex items-center justify-center"
                  >
                    <Check className="w-3 h-3 text-white" />
                  </motion.div>
                ) : isCurrent ? (
                  <div className="w-5 h-5 rounded-full bg-yellow-400 flex items-center justify-center">
                    <Circle className="w-3 h-3 text-white fill-current" />
                  </div>
                ) : (
                  <div className="w-5 h-5 rounded-full bg-gray-200 flex items-center justify-center">
                    <Minus className="w-3 h-3 text-gray-400" />
                  </div>
                )}
                <span className="text-sm text-gray-600">{field.label}</span>
              </div>
              
              <motion.span
                key={field.display}
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                className={cn(
                  'text-sm font-medium',
                  isCompleted ? 'text-gray-800' : 'text-gray-400'
                )}
              >
                {field.display}
              </motion.span>
            </motion.div>
          );
        })}
      </div>
    </div>
  );
}

function getStyleLabel(style: string): string {
  switch (style) {
    case 'professional': return '專業正式';
    case 'friendly': return '親切友善';
    case 'playful': return '活潑俏皮';
    default: return '未設定';
  }
}
```

---

## 五、開發時程 (黑客松 24-48 小時)

### 5.1 時間分配

```
┌──────────────────────────────────────────────────────────────────────────┐
│  黑客松開發計畫 (建議 2-3 人團隊平行開發)                                  │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════     │
│  ║              Phase 1: 基礎架構 (4 hours)                         ║     │
│  ═══════════════════════════════════════════════════════════════════     │
│                                                                          │
│  Hour 1-2  ████████ 專案初始化 & 基礎架構                                │
│            • Next.js + Tailwind + shadcn 設定                            │
│            • 專案結構建立                                                 │
│            • Zustand Store 設定 (完整資料模型)                            │
│            • API Routes 基礎架構                                          │
│                                                                          │
│  Hour 3-4  ████████ 資料庫 & 後端基礎                                    │
│            • 資料庫 Schema 設計 (Prisma/Drizzle)                          │
│            • API Client 設定                                              │
│            • 基礎 CRUD 端點                                               │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════     │
│  ║              Phase 2: 核心對話建置 (8 hours)                     ║     │
│  ═══════════════════════════════════════════════════════════════════     │
│                                                                          │
│  Hour 5-7  ████████████ 對話介面 UI (Step 1-2)                           │
│            • ChatContainer / ChatMessage 組件                             │
│            • ChatInput / QuickReply 組件                                  │
│            • 對話引擎 (狀態機 + 意圖識別)                                 │
│            • Step 1-2 對話流程實作                                        │
│                                                                          │
│  Hour 8-10 ████████████ 即時預覽區                                       │
│            • AgentPreview 組件                                            │
│            • ConfigSummary 組件                                           │
│            • 動效實作 (Framer Motion)                                     │
│            • 多語言預覽切換                                               │
│                                                                          │
│  Hour 11-12 ████████ Step 3-5 對話流程擴展                               │
│             • 知識庫相關對話流程                                          │
│             • 腳本設定對話流程                                            │
│             • 渠道選擇對話流程                                            │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════     │
│  ║              Phase 3: 知識庫功能 (6 hours)                       ║     │
│  ═══════════════════════════════════════════════════════════════════     │
│                                                                          │
│  Hour 13-15 ████████████ 檔案上傳 & 解析                                 │
│             • FileUploader 組件                                           │
│             • 檔案上傳 API (multipart/form-data)                          │
│             • PDF/CSV/TXT/DOCX 解析器                                     │
│             • FAQ 擷取邏輯                                                │
│                                                                          │
│  Hour 16-18 ████████████ 知識庫儲存 & 檢索                               │
│             • 向量化處理 (OpenAI Embeddings)                              │
│             • 向量儲存 (Pinecone/Supabase pgvector)                       │
│             • 檢索 API 實作                                               │
│             • FAQ 預覽 UI                                                 │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════     │
│  ║              Phase 4: 腳本 & 渠道 (6 hours)                      ║     │
│  ═══════════════════════════════════════════════════════════════════     │
│                                                                          │
│  Hour 19-21 ████████████ 腳本設定功能                                    │
│             • ScriptBuilder 組件                                          │
│             • 觸發條件編輯器                                              │
│             • 動作編輯器                                                  │
│             • 腳本執行器                                                  │
│                                                                          │
│  Hour 22-24 ████████████ 渠道串接                                        │
│             • Web Widget 設定 UI                                          │
│             • Widget 嵌入腳本產生                                         │
│             • Widget 獨立運行檔                                           │
│             • LINE Channel 設定 (Optional)                                │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════     │
│  ║              Phase 5: Agent 建立 & 測試 (6 hours)                ║     │
│  ═══════════════════════════════════════════════════════════════════     │
│                                                                          │
│  Hour 25-27 ████████████ Agent 建立流程                                  │
│             • Agent 建立 API                                              │
│             • 設定驗證邏輯                                                │
│             • 建立進度顯示                                                │
│             • Agent 部署邏輯                                              │
│                                                                          │
│  Hour 28-30 ████████████ Agent 測試對話                                  │
│             • AgentTester 組件                                            │
│             • 對話 API (整合知識庫 + 腳本)                                │
│             • 對話歷史記錄                                                │
│             • 回答品質監控                                                │
│                                                                          │
│  ═══════════════════════════════════════════════════════════════════     │
│  ║              Phase 6: 整合測試 & Demo (6 hours)                  ║     │
│  ═══════════════════════════════════════════════════════════════════     │
│                                                                          │
│  Hour 31-33 ████████████ 整合測試                                        │
│             • 端到端流程測試                                              │
│             • 跨瀏覽器測試                                                │
│             • 效能優化                                                    │
│             • Bug 修復                                                    │
│                                                                          │
│  Hour 34-36 ████████████ Demo 準備                                       │
│             • Demo 腳本準備                                               │
│             • Demo 環境部署                                               │
│             • 文件更新                                                    │
│             • 簡報製作                                                    │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 5.2 開發 Checklist

```markdown
## Phase 1: 基礎架構 (4 hours)

### Hour 1-2: 專案初始化
- [ ] npx create-next-app@latest raccoon-text-to-agent --typescript --tailwind --app
- [ ] 安裝依賴: zustand, framer-motion, lucide-react, axios
- [ ] npx shadcn-ui@latest init && add button input card dialog tabs
- [ ] 建立完整專案結構資料夾
- [ ] 設定 Zustand Store (完整資料模型)
- [ ] 建立基礎 Layout (雙欄佈局)

### Hour 3-4: 資料庫 & API
- [ ] 選擇資料庫 (SQLite for MVP / PostgreSQL for production)
- [ ] 設計 Schema (Agent, Knowledge, Script, Channel)
- [ ] 建立 API Routes 基礎結構
- [ ] 設定 API Client (axios/fetch wrapper)

## Phase 2: 核心對話建置 (8 hours)

### Hour 5-7: 對話介面 UI
- [ ] ChatContainer 基本架構
- [ ] ChatMessage 組件 (bot/user 樣式)
- [ ] ChatInput 組件 (輸入框 + 送出按鈕)
- [ ] QuickReply 按鈕組件
- [ ] TypingIndicator 組件
- [ ] 對話引擎 (狀態機實作)
- [ ] Step 1-2 意圖處理

### Hour 8-10: 即時預覽區
- [ ] PreviewContainer 架構
- [ ] AgentPreview 組件 (模擬對話介面)
- [ ] ConfigSummary 組件 (設定摘要卡片)
- [ ] 預覽區動效
- [ ] 多語言切換 UI
- [ ] Store 連接 & 即時更新驗證

### Hour 11-12: 完整對話流程
- [ ] Step 3 (知識庫) 對話流程
- [ ] Step 4 (腳本) 對話流程
- [ ] Step 5 (渠道) 對話流程
- [ ] 對話引擎擴展

## Phase 3: 知識庫功能 (6 hours)

### Hour 13-15: 檔案上傳 & 解析
- [ ] FileUploader 組件 (drag & drop)
- [ ] 檔案上傳 API Route
- [ ] PDF 解析器 (pdf-parse)
- [ ] CSV 解析器 (papaparse)
- [ ] TXT/DOCX 解析器
- [ ] FAQ 自動擷取邏輯
- [ ] 解析結果預覽 UI

### Hour 16-18: 知識庫儲存
- [ ] OpenAI Embeddings 整合
- [ ] 向量儲存設定 (Supabase pgvector / Pinecone)
- [ ] 知識檢索 API
- [ ] FAQPreview 組件
- [ ] KnowledgeStats 組件

## Phase 4: 腳本 & 渠道 (6 hours)

### Hour 19-21: 腳本設定
- [ ] ScriptBuilder 組件架構
- [ ] FlowCard 組件 (視覺化流程卡片)
- [ ] TriggerEditor 組件 (關鍵字/意圖觸發)
- [ ] ActionEditor 組件 (訊息/按鈕/卡片)
- [ ] ConditionBuilder 組件
- [ ] 腳本驗證邏輯
- [ ] 腳本執行器

### Hour 22-24: 渠道串接
- [ ] ChannelSelector 組件
- [ ] WebWidgetConfig 組件
- [ ] Widget 主題色/位置設定
- [ ] 嵌入碼產生邏輯
- [ ] EmbedCodeDisplay 組件 (複製功能)
- [ ] widget.js 獨立檔案
- [ ] Widget 預覽功能

## Phase 5: Agent 建立 & 測試 (6 hours)

### Hour 25-27: Agent 建立
- [ ] Agent 建立 API (/api/agent POST)
- [ ] 設定完整性驗證
- [ ] 建立進度 UI (步驟指示器)
- [ ] DeployStatus 組件
- [ ] Agent 部署邏輯

### Hour 28-30: Agent 測試
- [ ] AgentTester 組件
- [ ] 對話 API (/api/chat POST)
- [ ] 知識庫檢索整合
- [ ] 腳本執行整合
- [ ] 對話歷史記錄
- [ ] 回答品質指標顯示

## Phase 6: 整合測試 & Demo (6 hours)

### Hour 31-33: 整合測試
- [ ] 端到端流程測試 (Step 1-5 + 建立 + 測試)
- [ ] 跨瀏覽器測試 (Chrome, Firefox, Safari)
- [ ] 響應式測試 (Desktop, Tablet)
- [ ] 效能監控 (預覽更新 <500ms)
- [ ] Bug 修復

### Hour 34-36: Demo 準備
- [ ] 準備 Demo 腳本
- [ ] 部署到 Vercel/Netlify
- [ ] 準備測試資料 (示範用 FAQ 檔案)
- [ ] README 更新
- [ ] 簡報/投影片製作
```

### 5.3 團隊分工建議 (2-3 人)

| 角色 | 負責範圍 | 時數 |
|------|----------|------|
| **前端工程師** | 對話 UI、預覽區、腳本建置器、Widget 設定 | 18h |
| **後端工程師** | API Routes、知識庫處理、Agent 建立/對話 | 18h |
| **全端/整合** | Store 設計、整合測試、部署、Demo | 12h |

---

## 六、Demo 腳本

### 6.1 展示流程 (8 分鐘完整版)

```
═══════════════════════════════════════════════════════════════════════════
║  Part 1: 開場 & 基本設定 (2 分鐘)                                       ║
═══════════════════════════════════════════════════════════════════════════

1. 開場 (20 秒)
   「這是 RaccoonAI Text-to-Agent，讓我們看看如何用對話建立完整的 AI 客服」
   「整個流程只需要跟著對話走，不需要填表單或寫程式」

2. Step 1: 基本設定 (40 秒)
   - 進入頁面，看到歡迎訊息
   - 輸入「我想建一個叫小美的客服」
   - 指出：右側預覽立即顯示「小美」
   - 選擇「多語言」
   - 指出：摘要卡片更新

3. Step 2: 對話邏輯 (60 秒)
   - 選擇「親切友善」風格
   - 使用建議的歡迎語
   - 指出：預覽區的對話氣泡即時更新
   - 加入 2 個推薦問題
   - 展示：語言切換功能，預覽區切換為英文

═══════════════════════════════════════════════════════════════════════════
║  Part 2: 知識庫上傳 (2 分鐘)                                            ║
═══════════════════════════════════════════════════════════════════════════

4. Step 3: 知識庫 (120 秒)
   - 選擇「上傳檔案」
   - 拖曳示範用的 FAQ.csv 檔案
   - 等待解析完成，顯示「已解析 25 條 FAQ」
   - 展示：FAQ 預覽列表
   - 確認上傳
   - 指出：「現在小美可以回答這些問題了」

═══════════════════════════════════════════════════════════════════════════
║  Part 3: 腳本設定 (1 分鐘)                                              ║
═══════════════════════════════════════════════════════════════════════════

5. Step 4: 腳本設定 (60 秒)
   - 選擇「設定腳本」
   - 展示腳本建置器
   - 建立一個簡單腳本：當用戶說「訂單」時，詢問訂單編號
   - 指出：「這讓 Agent 可以處理特定的對話流程」

═══════════════════════════════════════════════════════════════════════════
║  Part 4: 渠道串接 & 部署 (1.5 分鐘)                                     ║
═══════════════════════════════════════════════════════════════════════════

6. Step 5: 渠道設定 (40 秒)
   - 選擇「Web Widget」
   - 設定主題色 (品牌橘色)
   - 設定位置 (右下角)
   - 展示產生的嵌入碼

7. 建立 Agent (50 秒)
   - 點擊「建立 Agent」
   - 展示建立進度動畫
   - 看到「小美已就緒！」

═══════════════════════════════════════════════════════════════════════════
║  Part 5: 實際測試 (1.5 分鐘)                                            ║
═══════════════════════════════════════════════════════════════════════════

8. 測試對話 (90 秒)
   - 點擊「開始測試」
   - 輸入「我想查訂單」→ 展示腳本觸發，詢問訂單編號
   - 輸入「退貨政策是什麼？」→ 展示從知識庫檢索回答
   - 指出：「這就是真正的 Agent 回答，不是模擬的」

═══════════════════════════════════════════════════════════════════════════
║  總結 (30 秒)                                                           ║
═══════════════════════════════════════════════════════════════════════════

9. 總結
   「只用了 8 分鐘，我們就建立了一個：
    ✓ 可以回答 25 個 FAQ 的
    ✓ 有自訂腳本的
    ✓ 可以部署到網站的
    完整 AI 客服」

   「傳統做法可能需要數天甚至數週，現在只需要一場對話」
```

### 6.2 關鍵展示點

| 時機 | 展示重點 | 預期反應 |
|------|----------|----------|
| 輸入名字後 | 預覽區 Header 即時更新 | 「哇，馬上就出現了」 |
| 語言切換時 | 整個預覽區切換語言 | 「多語言也支援」 |
| 上傳檔案後 | 顯示解析的 FAQ 數量 | 「自動解析！」 |
| 建立腳本後 | 腳本視覺化呈現 | 「不用寫程式」 |
| 產生嵌入碼 | 可複製的程式碼 | 「就這樣放到網站」 |
| Agent 建立完成 | 進度動畫 + 成功提示 | 「就這樣完成了」 |
| 測試對話回答 | 真實的 AI 回答 | 「它真的會回答！」 |

### 6.3 Demo 備註

**準備事項：**
- 準備示範用 FAQ.csv (25 條常見問題)
- 確保網路穩定 (API 呼叫需要)
- 預先測試完整流程至少 2 次

**應急方案：**
- 如果檔案上傳失敗 → 展示已上傳的知識庫
- 如果 Agent 建立超時 → 展示預先建立好的 Agent
- 如果測試對話延遲 → 說明「真實 AI 需要思考時間」

---

## 七、後續迭代計畫

### 7.1 MVP → Beta → GA 路線圖

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              迭代路線圖                                    │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  MVP (黑客松)          Beta (Week 2-4)        GA (Week 8+)              │
│  ┌───────────────┐     ┌───────────────┐     ┌───────────────┐          │
│  │ Step 1-5 完整 │  →  │ 用戶反饋優化  │  →  │ 生產環境就緒  │          │
│  │ 知識庫上傳    │     │ 效能優化      │     │ 監控 & 分析   │          │
│  │ 腳本設定      │     │ 錯誤處理強化  │     │ 計費系統      │          │
│  │ 渠道串接      │     │ UI/UX 精修    │     │ 多租戶支援    │          │
│  │ Agent 測試    │     │ 安全性強化    │     │ 企業功能      │          │
│  └───────────────┘     └───────────────┘     └───────────────┘          │
│                                                                          │
│  驗證：                 驗證：                 驗證：                     │
│  • 端到端流程可用      • 內部測試無重大 Bug   • 生產環境穩定              │
│  • Agent 可實際對話    • 用戶可自助完成建置   • 可處理生產負載            │
│  • Demo 展示成功       • 錯誤率 < 5%          • 用戶付費意願              │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 7.2 MVP 完成後的優先項目 (Beta 階段)

| 優先級 | 功能 | 預估時間 | 說明 |
|--------|------|----------|------|
| **P0** | 登入/權限系統 | 3 days | NextAuth.js + 用戶管理 |
| **P0** | 錯誤處理強化 | 2 days | 全局錯誤邊界、用戶友好提示 |
| **P0** | 資料持久化 | 2 days | 生產資料庫遷移、備份策略 |
| **P1** | 效能優化 | 2 days | 預覽區防抖、API 快取 |
| **P1** | 安全性強化 | 2 days | API 認證、輸入驗證、速率限制 |
| **P1** | LINE 渠道完整整合 | 3 days | Webhook 設定、訊息推送 |
| **P2** | 知識庫增強 | 3 days | URL 爬取、自動更新 |
| **P2** | 分析儀表板 | 3 days | 對話數量、回答品質統計 |
| **P2** | 多 Agent 管理 | 2 days | Agent 列表、切換、複製 |

### 7.3 技術債務清理

| 項目 | 說明 | 優先級 |
|------|------|--------|
| 測試覆蓋 | 單元測試 + 整合測試 (目標 >80%) | P1 |
| 程式碼重構 | 抽取共用邏輯、統一錯誤處理 | P2 |
| 文件完善 | API 文件、元件 Storybook | P2 |
| CI/CD 優化 | 自動化測試、Preview 部署 | P1 |

---

## 八、待辦問題與決策

*記錄專案討論過程中的待解決問題與已確定決策。*

### 8.1 待辦問題 (Open Questions)

| 問題 ID | 描述 | 狀態 | 負責人 | 目標日期 |
|:--------|:-----|:-----|:-------|:---------|
| **Q-001** | 知識庫向量儲存採用 Pinecone 還是 Supabase pgvector？ | 待決定 | Tech Lead | 開發 Day 1 |
| **Q-002** | 檔案上傳大小上限設定為多少？(建議 10MB) | 待確認 | PM | 開發 Day 1 |
| **Q-003** | Demo 展示時使用的示範 FAQ 資料內容？ | 待準備 | PM | Demo 前 |
| **Q-004** | LINE 渠道在 MVP 是否實作？還是僅 UI 預留？ | 待討論 | PM, Tech Lead | 開發 Day 1 |
| **Q-005** | Agent 建立後的測試對話是否需要真實 LLM 回答？ | 待決定 | Tech Lead | 開發 Day 1 |

### 8.2 已確定決策 (Decisions Made)

| 決策 ID | 描述 | 決定日期 | 決策者 | 備註 |
|:--------|:-----|:---------|:-------|:-----|
| **D-001** | 採用 Next.js 14 + App Router 作為前端框架 | 2026-01-28 | Tech Lead | 快速開發、內建 API Routes |
| **D-002** | 採用 shadcn/ui + Tailwind CSS 作為 UI 方案 | 2026-01-28 | Tech Lead | 一致風格、快速出 UI |
| **D-003** | 採用 Zustand 作為狀態管理方案 | 2026-01-28 | Tech Lead | 輕量、簡單、適合 MVP |
| **D-004** | MVP 不實作登入系統，使用匿名/測試模式 | 2026-01-28 | PM | 縮短開發時間 |
| **D-005** | 對話引擎採用規則式 + LLM 增強混合方案 | 2026-01-28 | Tech Lead | MVP 用規則為主，LLM 輔助 |
| **D-006** | 預覽更新延遲目標設定為 <500ms | 2026-01-28 | PM | 確保即時回饋體驗 |

### 8.3 風險登記 (Risk Register)

| 風險 ID | 描述 | 可能性 | 影響 | 緩解措施 |
|:--------|:-----|:-------|:-----|:---------|
| **R-001** | OpenAI API 回應延遲影響使用體驗 | 中 | 高 | 加入 loading 狀態、設定 timeout |
| **R-002** | 檔案解析失敗導致知識庫無法使用 | 中 | 高 | 提供手動輸入 FAQ 備案 |
| **R-003** | 黑客松時間不足完成所有功能 | 中 | 中 | 優先完成 P0 功能，P1 視時間 |
| **R-004** | Demo 時網路不穩定 | 低 | 高 | 準備離線備案/預錄影片 |

---

## 九、附錄

### A. 快速啟動指令

```bash
# 建立專案
npx create-next-app@latest raccoon-text-to-agent --typescript --tailwind --app

# 安裝核心依賴
cd raccoon-text-to-agent
npm install zustand framer-motion lucide-react axios

# 安裝 shadcn/ui
npx shadcn-ui@latest init
npx shadcn-ui@latest add button input card dialog tabs textarea select badge progress toast

# 安裝檔案處理依賴
npm install pdf-parse papaparse mammoth
npm install -D @types/papaparse

# 安裝向量資料庫依賴 (選擇其一)
npm install @supabase/supabase-js    # Supabase pgvector
# 或
npm install @pinecone-database/pinecone  # Pinecone

# 安裝 OpenAI SDK
npm install openai

# 安裝資料庫 ORM (選擇其一)
npm install prisma @prisma/client    # Prisma
# 或
npm install drizzle-orm              # Drizzle

# 啟動開發
npm run dev
```

### B. 環境變數

```env
# .env.local

# OpenAI (必要)
OPENAI_API_KEY=sk-xxx

# 資料庫 (必要)
DATABASE_URL=postgresql://xxx

# 向量資料庫 (選擇其一)
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_ANON_KEY=xxx
# 或
PINECONE_API_KEY=xxx
PINECONE_INDEX=xxx

# RaccoonAI API (如有後端)
RACCOON_API_URL=https://api.raccoonai.co
RACCOON_API_KEY=xxx

# 應用程式
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### C. 設計參考

| 參考 | 連結 | 取用點 |
|------|------|--------|
| Intercom Fin | intercom.com | 對話 UI 風格 |
| Typeform | typeform.com | 對話式表單體驗 |
| Notion AI | notion.so | 即時預覽概念 |

---

**文件版本**: 1.1.0-mvp
**建立日期**: 2026-01-28
**更新日期**: 2026-01-28
**預計開發**: 黑客松 (24-48 hours)
**團隊規模**: 2-3 人

---

### 版本歷史

| 版本 | 日期 | 變更說明 |
|------|------|----------|
| 1.1.0-mvp | 2026-01-28 | 依 VibeCoding 模板優化：新增商業目標、使用者故事、NFRs、待辦問題與決策 |
| 1.0.0-mvp | 2026-01-28 | 擴展 MVP 範圍至完整功能（Step 1-5、知識庫、Agent 建立） |
| 0.1.0-poc | 2026-01-28 | 初始 PoC 版本（僅 Step 1-2） |

---

*© 2026 RaccoonAI. Internal Use Only.*
