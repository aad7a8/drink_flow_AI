# 前端信息架構規範 - 手搖飲行銷助手

---

**文件版本 (Document Version):** `v1.0`
**最後更新 (Last Updated):** `2026-01-29`
**主要作者 (Lead Author):** `TaskMaster Hub`
**審核者 (Reviewers):** `PM, Technical Lead`
**狀態 (Status):** `草稿 (Draft)`

---

## 1. 文檔目的與範圍

### 1.1 目的 (Purpose)

本文檔旨在提供「手搖飲行銷助手」前端的完整信息架構規範，作為前端開發、設計與測試的**單一事實來源 (SSOT)**。

**核心目標：**
- 定義清晰的用戶旅程與頁面職責
- 規範導航結構與URL設計
- 確保飲料店店長和店員能輕鬆操作

### 1.2 目標用戶

| 用戶類型 | 特徵 | 主要需求 |
|:---|:---|:---|
| **飲料店店長** | 管理者角色，需全局視野 | 成本管理、審核發佈、店舖設定 |
| **飲料店店員** | 操作者角色，需快速執行 | 生成內容、預覽編輯 |

---

## 2. 核心設計原則

### 2.1 設計哲學

**核心價值主張：**
> 「讓沒有行銷經驗的店員，也能在 10 分鐘內產出專業級的行銷內容並發佈到 IG」

**第一性原理推演：**
```
商業目標：降低行銷人力成本
    ↓
用戶需求：快速產出高品質內容
    ↓
設計策略：AI 自動化 + 簡化審核流程
    ↓
架構決策：3 步驟完成（生成→審核→發佈）
```

### 2.2 資訊架構原則

#### 2.2.1 簡化原則 (Simplification)

- **保留**：內容生成、審核發佈、成本管理
- **移除**：複雜的數據分析報表（Phase 2）
- **專注**：一鍵式操作體驗

#### 2.2.2 認知負荷優化

- **決策點數量**：從傳統行銷的 10+ 步驟減少到 3 步驟
- **每頁專注度**：每個頁面只有 1 個主要目標
- **資訊分層**：先總覽再深入

---

## 3. 資訊架構總覽

### 3.1 系統層次結構

```mermaid
graph TB
    subgraph "Layer 0: 入口層"
        A[登入頁<br/>身份驗證]
    end

    subgraph "Layer 1: 主控層"
        B[儀表板<br/>快速總覽]
    end

    subgraph "Layer 2: 功能層"
        C[內容生成<br/>AI 文案/圖片]
        D[成本管理<br/>原物料/飲品]
        E[發佈管理<br/>審核/發佈]
    end

    subgraph "Layer 3: 設定層"
        F[店舖設定<br/>IG 綁定]
    end

    A -->|登入成功| B
    B -->|開始創作| C
    B -->|管理成本| D
    B -->|查看待審| E
    B -->|設定| F
    C -->|生成完成| E

    style A fill:#EF4444,color:#fff
    style B fill:#3B82F6,color:#fff
    style C fill:#10B981,color:#fff
    style D fill:#F59E0B,color:#fff
    style E fill:#8B5CF6,color:#fff
    style F fill:#6B7280,color:#fff
```

### 3.2 頁面總覽矩陣

| # | 頁面檔名 | 頁面名稱 | 主要職責 | 用戶目標 | 導航深度 |
|:--|:---------|:---------|:---------|:---------|:---------|
| 0 | `login.tsx` | 登入頁 | 身份驗證 | 進入系統 | Level 0 |
| 1 | `dashboard.tsx` | 儀表板 | 快速總覽和導航 | 了解狀態、快速操作 | Level 1 |
| 2 | `content/create.tsx` | 內容生成 | AI 生成文案和圖片 | 產出行銷內容 | Level 2 |
| 3 | `content/review.tsx` | 內容審核 | 審核和編輯內容 | 確認內容品質 | Level 2 |
| 4 | `content/list.tsx` | 內容列表 | 瀏覽歷史內容 | 查看發佈歷史 | Level 2 |
| 5 | `cost/ingredients.tsx` | 原物料管理 | 管理原物料成本 | 更新原物料價格 | Level 2 |
| 6 | `cost/products.tsx` | 飲品管理 | 管理飲品配方 | 設定飲品成本 | Level 2 |
| 7 | `settings/store.tsx` | 店舖設定 | IG 帳號綁定 | 連接 IG 帳號 | Level 3 |

**總計：** 8 頁

---

## 4. 核心用戶旅程

### 4.1 主要旅程：內容生成與發佈

```mermaid
graph LR
    A[儀表板<br/>30秒] --> B[內容生成<br/>2-3分鐘]
    B --> C[內容審核<br/>1-2分鐘]
    C --> D[發佈成功<br/>30秒]

    style A fill:#3B82F6,color:#fff
    style B fill:#10B981,color:#fff
    style C fill:#8B5CF6,color:#fff
    style D fill:#22C55E,color:#fff
```

### 4.2 用戶旅程映射表

| 階段 | 頁面 | 用戶心理狀態 | 設計目標 | 主要 CTA |
|:-----|:-----|:-------------|:---------|:--------|
| **啟動** | 儀表板 | 期待、需要方向 | 提供清晰的操作入口 | 「開始創作」 |
| **生成** | 內容生成 | 好奇、等待 | 顯示進度、展示結果 | 「生成文案」 |
| **審核** | 內容審核 | 評估、決策 | 支援編輯、預覽效果 | 「發佈到 IG」 |
| **完成** | 發佈成功 | 滿足、確認 | 確認成功、提供下一步 | 「查看 IG」 |

---

## 5. 網站地圖與導航結構

### 5.1 完整網站地圖

```
手搖飲行銷助手 (/)
│
├─ 0. /login [入口層]
│  └─ → /dashboard (登入成功)
│
├─ 1. /dashboard [主控層]
│  ├─ → /content/create (開始創作)
│  ├─ → /content/list (查看歷史)
│  ├─ → /cost/products (成本管理)
│  └─ → /settings/store (店舖設定)
│
├─ 2. /content [內容功能]
│  ├─ /content/create [內容生成]
│  │  └─ → /content/review?id={contentId}
│  ├─ /content/review [內容審核]
│  │  ├─ Query Params: ?id={contentId} (必須)
│  │  ├─ → /content/list (發佈後)
│  │  └─ ← /content/create (重新生成)
│  └─ /content/list [內容列表]
│     └─ → /content/review?id={contentId} (查看/編輯)
│
├─ 3. /cost [成本管理]
│  ├─ /cost/ingredients [原物料管理]
│  └─ /cost/products [飲品管理]
│     └─ → /content/create?product={productId} (推薦商品)
│
└─ 4. /settings [設定]
   └─ /settings/store [店舖設定]
      └─ #ig-connect (錨點：IG 綁定)
```

### 5.2 導航連結矩陣

| 來源 \ 目標 | 儀表板 | 內容生成 | 內容審核 | 內容列表 | 成本管理 | 設定 |
|:----------|:-------|:---------|:---------|:---------|:---------|:-----|
| **儀表板** | - | ✅ 主要 | ⚠️ 有待審時 | ✅ 次要 | ✅ 次要 | ✅ 次要 |
| **內容生成** | ✅ 返回 | - | ✅ 生成後 | ✅ 側欄 | ❌ | ❌ |
| **內容審核** | ✅ 返回 | ✅ 重新生成 | - | ✅ 發佈後 | ❌ | ❌ |
| **內容列表** | ✅ 返回 | ✅ 新建 | ✅ 查看 | - | ❌ | ❌ |
| **成本管理** | ✅ 返回 | ✅ 推薦商品 | ❌ | ❌ | - | ❌ |
| **設定** | ✅ 返回 | ❌ | ❌ | ❌ | ❌ | - |

---

## 6. 頁面詳細規格

### 6.1 儀表板 (Dashboard)

#### 基本信息

| 屬性 | 值 |
|:-----|:---|
| **URL** | `/dashboard` |
| **頁面類型** | 儀表板頁 |
| **導航深度** | Level 1 |

#### 職責與目標

| 項目 | 內容 |
|:-----|:-----|
| **主要任務** | 提供系統總覽和快速操作入口 |
| **次要任務** | 顯示待審核內容和低成本推薦 |
| **用戶目標** | 快速了解狀態、開始操作 |

#### 關鍵組件結構

```html
<page-structure>
  <!-- 1. 頁面標頭 -->
  <header class="page-header">
    <greeting>歡迎回來，{店名}</greeting>
    <date>今天是 {日期}，{天氣}</date>
  </header>

  <!-- 2. 快速操作區 -->
  <section class="quick-actions">
    <action-card primary>
      <icon>✨</icon>
      <title>開始創作</title>
      <description>AI 生成今日行銷內容</description>
      <button>立即生成</button>
    </action-card>
  </section>

  <!-- 3. 待審核提醒 -->
  <section class="pending-reviews">
    <title>待審核內容 ({count})</title>
    <content-preview-list />
  </section>

  <!-- 4. 今日推薦 -->
  <section class="recommendations">
    <title>低成本商品推薦</title>
    <product-card-list />
  </section>

  <!-- 5. 導航選單 -->
  <nav class="sidebar">
    <nav-item href="/content/list">內容管理</nav-item>
    <nav-item href="/cost/products">成本管理</nav-item>
    <nav-item href="/settings/store">店舖設定</nav-item>
  </nav>
</page-structure>
```

### 6.2 內容生成頁 (Content Create)

#### 基本信息

| 屬性 | 值 |
|:-----|:---|
| **URL** | `/content/create` |
| **URL參數** | `product={productId}` (可選，指定推薦商品) |
| **頁面類型** | 功能頁 |
| **導航深度** | Level 2 |

#### 職責與目標

| 項目 | 內容 |
|:-----|:-----|
| **主要任務** | 生成 AI 行銷文案和圖片 |
| **次要任務** | 選擇生成參數（天氣/節日/趨勢） |
| **用戶目標** | 產出高品質行銷內容 |

#### 關鍵組件結構

```html
<page-structure>
  <!-- 1. 頁面標頭 -->
  <header class="page-header">
    <back-button href="/dashboard" />
    <title>生成行銷內容</title>
  </header>

  <!-- 2. 生成設定區 -->
  <section class="generation-settings">
    <!-- 自動帶入的資訊 -->
    <info-card>
      <label>今日天氣</label>
      <value>{天氣狀況} {溫度}°C</value>
    </info-card>
    <info-card>
      <label>近期熱門</label>
      <value>{趨勢關鍵字}</value>
    </info-card>

    <!-- 商品選擇 -->
    <product-selector>
      <label>推薦商品</label>
      <select>{低成本商品列表}</select>
    </product-selector>
  </section>

  <!-- 3. 生成按鈕 -->
  <section class="generate-action">
    <button primary large>生成文案和圖片</button>
    <progress-indicator hidden />
  </section>

  <!-- 4. 生成結果預覽 -->
  <section class="generation-result" hidden>
    <copy-preview>
      <label>文案預覽</label>
      <text>{生成的文案}</text>
    </copy-preview>
    <image-preview>
      <label>圖片預覽</label>
      <image src="{生成的圖片}" />
    </image-preview>
    <button primary>前往審核</button>
  </section>
</page-structure>
```

### 6.3 內容審核頁 (Content Review)

#### 基本信息

| 屬性 | 值 |
|:-----|:---|
| **URL** | `/content/review` |
| **URL參數** | `id={contentId}` (必須) |
| **頁面類型** | 表單頁 |
| **導航深度** | Level 2 |

#### 職責與目標

| 項目 | 內容 |
|:-----|:-----|
| **主要任務** | 審核、編輯並發佈內容 |
| **次要任務** | IG 預覽效果 |
| **用戶目標** | 確認品質並發佈到 IG |

#### 關鍵組件結構

```html
<page-structure>
  <!-- 1. 頁面標頭 -->
  <header class="page-header">
    <back-button href="/content/list" />
    <title>審核內容</title>
    <status-badge>{審核中/已發佈}</status-badge>
  </header>

  <!-- 2. 內容編輯區 -->
  <section class="content-editor">
    <textarea-field>
      <label>文案內容</label>
      <textarea>{可編輯的文案}</textarea>
      <char-count>{字數}/2200</char-count>
    </textarea-field>

    <image-editor>
      <label>行銷圖片</label>
      <image src="{圖片}" />
      <button secondary>重新生成圖片</button>
    </image-editor>
  </section>

  <!-- 3. IG 預覽 -->
  <section class="ig-preview">
    <title>Instagram 預覽</title>
    <ig-post-mockup>
      <account-name>{店家帳號}</account-name>
      <image src="{圖片}" />
      <caption>{文案}</caption>
    </ig-post-mockup>
  </section>

  <!-- 4. 發佈操作 -->
  <section class="publish-actions">
    <button secondary>儲存草稿</button>
    <button primary>發佈到 Instagram</button>
  </section>
</page-structure>
```

---

## 7. URL 結構與路由規範

### 7.1 完整 URL 清單

```
站點根目錄: http://localhost:3000/

核心頁面 URL:
├── /login                              登入頁
├── /dashboard                          儀表板
├── /content/create                     內容生成
├── /content/create?product={id}        指定商品生成
├── /content/review?id={contentId}      內容審核 *id必須
├── /content/list                       內容列表
├── /cost/ingredients                   原物料管理
├── /cost/products                      飲品管理
└── /settings/store                     店舖設定

API 端點:
├── POST /api/auth/login                登入
├── POST /api/content/generate          生成內容
├── PUT  /api/content/{id}/review       審核內容
├── POST /api/content/{id}/publish      發佈到 IG
├── GET  /api/content                   內容列表
├── CRUD /api/ingredients               原物料 CRUD
└── CRUD /api/products                  飲品 CRUD
```

---

## 8. 實施檢查清單

### Phase 1: 核心功能（Week 1-3）

| 任務 | 狀態 | 驗收標準 |
|:-----|:-----|:---------|
| **登入頁** | ⬜ | - [ ] JWT 認證<br/>- [ ] 錯誤提示 |
| **儀表板** | ⬜ | - [ ] 顯示天氣<br/>- [ ] 快速操作按鈕 |
| **內容生成頁** | ⬜ | - [ ] 串接 LangChain<br/>- [ ] 串接 NanoBanana<br/>- [ ] 進度顯示 |
| **內容審核頁** | ⬜ | - [ ] 文案編輯<br/>- [ ] IG 預覽<br/>- [ ] 發佈功能 |

### Phase 2: 成本管理（Week 4-5）

| 任務 | 狀態 | 驗收標準 |
|:-----|:-----|:---------|
| **原物料管理** | ⬜ | - [ ] CRUD 操作<br/>- [ ] 單價設定 |
| **飲品管理** | ⬜ | - [ ] 配方設定<br/>- [ ] 成本計算<br/>- [ ] 低成本排序 |

### Phase 3: 整合優化（Week 6）

| 任務 | 狀態 | 驗收標準 |
|:-----|:-----|:---------|
| **整合測試** | ⬜ | - [ ] 端到端流程通過 |
| **響應式優化** | ⬜ | - [ ] Mobile 可用 |
| **錯誤處理** | ⬜ | - [ ] 友善錯誤提示 |

---

## 9. 附錄

### 9.1 術語表

| 術語 | 說明 |
|:-----|:-----|
| **內容** | AI 生成的行銷文案和圖片組合 |
| **審核** | 人工確認 AI 生成內容的流程 |
| **發佈** | 將內容推送到 Instagram 的動作 |
| **低成本推薦** | 根據原物料成本計算，推薦利潤較高的飲品 |
