# 整合性架構與設計文件 - 手搖飲行銷助手

---

**文件版本 (Document Version):** `v1.0`
**最後更新 (Last Updated):** `2026-01-29`
**主要作者 (Lead Author):** `TaskMaster Hub`
**審核者 (Reviewers):** `架構委員會, 核心開發團隊`
**狀態 (Status):** `草稿 (Draft)`

---

## 目錄 (Table of Contents)

- [1. 架構總覽](#1-架構總覽)
- [2. 技術選型](#2-技術選型)
- [3. 系統架構圖](#3-系統架構圖)
- [4. 資料架構](#4-資料架構)
- [5. 核心模組設計](#5-核心模組設計)
- [6. 部署架構](#6-部署架構)
- [7. 非功能性需求設計](#7-非功能性需求設計)

---

## 1. 架構總覽

### 1.1 架構模式

本系統採用 **Clean Architecture** 分層設計，結合 **微服務化模組** 思維：

- **Domain Layer**: 核心業務邏輯（文案生成、成本計算）
- **Application Layer**: 應用服務（審核流程、發佈流程）
- **Infrastructure Layer**: 外部整合（IG API、NanoBanana、天氣 API）

### 1.2 C4 模型 - 系統情境圖

```mermaid
graph TB
    subgraph "使用者"
        U1[飲料店店長]
        U2[飲料店店員]
    end

    subgraph "手搖飲行銷助手"
        SYS[行銷助手系統]
    end

    subgraph "外部系統"
        IG[Instagram Graph API]
        NB[NanoBanana API]
        WEATHER[天氣 API]
        NEWS[新聞趨勢 API]
    end

    U1 --> SYS
    U2 --> SYS
    SYS --> IG
    SYS --> NB
    SYS --> WEATHER
    SYS --> NEWS
```

### 1.3 C4 模型 - 容器圖

```mermaid
graph TB
    subgraph "前端"
        WebApp[React Web App<br/>使用者介面]
    end

    subgraph "後端服務"
        API[Flask API Server<br/>REST API]
        LangChain[LangChain Service<br/>文案生成引擎]
        RAG[RAG Service<br/>菜單知識庫]
    end

    subgraph "資料儲存"
        PG[(PostgreSQL<br/>主資料庫)]
        MinIO[(MinIO<br/>圖片儲存)]
    end

    subgraph "外部 API"
        IG[Instagram API]
        NB[NanoBanana]
        Weather[天氣 API]
    end

    WebApp --> API
    API --> LangChain
    API --> RAG
    API --> PG
    API --> MinIO
    LangChain --> NB
    LangChain --> Weather
    API --> IG
```

---

## 2. 技術選型

### 2.1 技術選型原則

- **團隊熟悉度優先**: 選擇團隊有經驗的技術棧
- **快速開發**: MVP 六週時程，需快速迭代
- **本地部署**: 使用 Docker 簡化部署流程

### 2.2 技術棧詳情

| 分類 | 選用技術 | 選擇理由 |
| :--- | :--- | :--- |
| **前端框架** | React | 生態完整，適合快速開發管理後台介面 |
| **後端框架** | Flask (Python) | 輕量快速，與 LangChain 整合便利 |
| **資料庫** | PostgreSQL | 穩定可靠，支援 JSON 欄位適合彈性資料結構 |
| **圖片儲存** | MinIO | S3 相容的開源方案，適合本地部署 |
| **AI 文案生成** | LangChain | 強大的 LLM 應用框架，支援 RAG 和 Agent |
| **AI 圖片生成** | NanoBanana API | 指定的外部圖片生成服務 |
| **容器化** | Docker / Docker Compose | 簡化本地開發和部署 |

---

## 3. 系統架構圖

### 3.1 整體架構

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Web Browser]
    end

    subgraph "Presentation Layer"
        React[React SPA<br/>Port: 3000]
    end

    subgraph "API Layer"
        Flask[Flask API<br/>Port: 5000]
        subgraph "API Modules"
            AuthAPI[認證模組]
            ContentAPI[內容生成模組]
            CostAPI[成本管理模組]
            PublishAPI[發佈模組]
        end
    end

    subgraph "Service Layer"
        LangChainSvc[LangChain 服務<br/>文案生成/趨勢分析]
        RAGSvc[RAG 服務<br/>菜單知識庫]
        ImageSvc[圖片服務<br/>NanoBanana 整合]
        IGSvc[Instagram 服務<br/>發佈整合]
        WeatherSvc[天氣服務<br/>天氣資料取得]
    end

    subgraph "Data Layer"
        PG[(PostgreSQL<br/>Port: 5432)]
        MinIO[(MinIO<br/>Port: 9000)]
    end

    Browser --> React
    React --> Flask
    Flask --> AuthAPI
    Flask --> ContentAPI
    Flask --> CostAPI
    Flask --> PublishAPI

    ContentAPI --> LangChainSvc
    ContentAPI --> RAGSvc
    ContentAPI --> ImageSvc
    ContentAPI --> WeatherSvc
    PublishAPI --> IGSvc

    AuthAPI --> PG
    ContentAPI --> PG
    CostAPI --> PG
    ImageSvc --> MinIO
```

---

## 4. 資料架構

### 4.1 ER 圖

```mermaid
erDiagram
    TENANT ||--o{ STORE : has
    STORE ||--o{ USER : has
    STORE ||--o{ PRODUCT : has
    STORE ||--o{ INGREDIENT : has
    PRODUCT ||--o{ PRODUCT_INGREDIENT : contains
    INGREDIENT ||--o{ PRODUCT_INGREDIENT : used_in
    STORE ||--o{ MARKETING_CONTENT : creates
    USER ||--o{ MARKETING_CONTENT : reviews
    MARKETING_CONTENT ||--o{ CONTENT_IMAGE : has

    TENANT {
        uuid id PK
        string name
        string plan
        timestamp created_at
    }

    STORE {
        uuid id PK
        uuid tenant_id FK
        string name
        string ig_account
        string ig_access_token
        timestamp created_at
    }

    USER {
        uuid id PK
        uuid store_id FK
        string email
        string password_hash
        string role
        timestamp created_at
    }

    PRODUCT {
        uuid id PK
        uuid store_id FK
        string name
        string category
        decimal price
        decimal cost
        boolean is_active
    }

    INGREDIENT {
        uuid id PK
        uuid store_id FK
        string name
        string unit
        decimal unit_cost
    }

    PRODUCT_INGREDIENT {
        uuid id PK
        uuid product_id FK
        uuid ingredient_id FK
        decimal quantity
    }

    MARKETING_CONTENT {
        uuid id PK
        uuid store_id FK
        uuid reviewed_by FK
        text ai_prompt
        text generated_text
        string weather_context
        string trend_context
        string status
        timestamp published_at
        timestamp created_at
    }

    CONTENT_IMAGE {
        uuid id PK
        uuid content_id FK
        string image_url
        string prompt_used
        timestamp created_at
    }
```

### 4.2 主要資料表說明

| 資料表 | 說明 |
| :--- | :--- |
| `tenant` | 品牌/租戶資訊，支援多租戶架構 |
| `store` | 分店資訊，包含 IG 帳號綁定 |
| `user` | 使用者帳號（店長、店員） |
| `product` | 飲品資訊，包含售價和成本 |
| `ingredient` | 原物料資訊，包含單位成本 |
| `product_ingredient` | 飲品原物料組成關聯表 |
| `marketing_content` | AI 生成的行銷內容 |
| `content_image` | AI 生成的圖片 |

---

## 5. 核心模組設計

### 5.1 文案生成模組 (LangChain Service)

```
ContentGenerationService
├── WeatherAnalyzer          # 天氣資料分析
│   └── get_weather_context()
├── TrendAnalyzer            # 趨勢分析 (新聞/節日)
│   └── analyze_trend_relevance()
├── MenuRAG                  # 菜單知識庫 RAG
│   └── get_relevant_products()
├── CopyGenerator            # 文案生成器
│   └── generate_marketing_copy()
└── ContentOrchestrator      # 流程協調器
    └── generate_content()
```

### 5.2 圖片生成模組 (Image Service)

```
ImageGenerationService
├── PromptBuilder            # 圖片 Prompt 建構
│   └── build_image_prompt()
├── NanoBananaClient         # NanoBanana API 客戶端
│   └── generate_image()
├── ImageStorage             # MinIO 儲存服務
│   └── upload_image()
└── ImageOrchestrator        # 流程協調器
    └── generate_and_store_image()
```

### 5.3 發佈模組 (Publishing Service)

```
PublishingService
├── ContentReview            # 內容審核
│   └── update_review_status()
├── InstagramClient          # IG API 客戶端
│   └── publish_to_ig()
└── PublishOrchestrator      # 發佈協調器
    └── review_and_publish()
```

### 5.4 成本管理模組 (Cost Service)

```
CostManagementService
├── IngredientManager        # 原物料管理
│   └── CRUD operations
├── ProductCostCalculator    # 成本計算器
│   └── calculate_product_cost()
├── LowCostRecommender       # 低成本推薦
│   └── get_low_cost_products()
└── CostAnalyzer             # 成本分析
    └── get_cost_report()
```

---

## 6. 部署架構

### 6.1 Docker Compose 架構

```yaml
services:
  # 前端
  frontend:
    build: ./frontend
    ports: ["3000:3000"]
    depends_on: [api]

  # 後端 API
  api:
    build: ./backend
    ports: ["5000:5000"]
    depends_on: [db, minio]
    environment:
      - DATABASE_URL=postgresql://...
      - MINIO_ENDPOINT=minio:9000

  # 資料庫
  db:
    image: postgres:15
    ports: ["5432:5432"]
    volumes: [pg_data:/var/lib/postgresql/data]

  # 圖片儲存
  minio:
    image: minio/minio
    ports: ["9000:9000", "9001:9001"]
    volumes: [minio_data:/data]

volumes:
  pg_data:
  minio_data:
```

### 6.2 本地開發環境

```
docker-compose up -d
```

- Frontend: http://localhost:3000
- API: http://localhost:5000
- MinIO Console: http://localhost:9001
- PostgreSQL: localhost:5432

---

## 7. 非功能性需求設計

### 7.1 性能需求

| 功能 | 目標 | 實現方式 |
| :--- | :--- | :--- |
| 文案生成 | < 30 秒 | LangChain 串流輸出 |
| 圖片生成 | < 60 秒 | 非同步任務 + 輪詢 |
| API 響應 | < 500ms | 資料庫索引優化 |

### 7.2 安全性設計

| 需求 | 實現方式 |
| :--- | :--- |
| 認證 | JWT Token 驗證 |
| 密碼儲存 | bcrypt 加密 |
| API 保護 | Rate Limiting |
| 資料隔離 | 多租戶 Row Level Security |

### 7.3 可觀測性

| 需求 | 實現方式 |
| :--- | :--- |
| 日誌 | Python logging + 結構化日誌 |
| 監控 | 基本健康檢查端點 |
| 錯誤追蹤 | 錯誤日誌記錄 |

---

## 附錄

### A. API 端點概覽

| 模組 | 端點 | 方法 | 說明 |
| :--- | :--- | :--- | :--- |
| 認證 | `/api/auth/login` | POST | 使用者登入 |
| 認證 | `/api/auth/register` | POST | 店家註冊 |
| 內容 | `/api/content/generate` | POST | 生成行銷內容 |
| 內容 | `/api/content/{id}/review` | PUT | 審核內容 |
| 內容 | `/api/content/{id}/publish` | POST | 發佈到 IG |
| 成本 | `/api/ingredients` | CRUD | 原物料管理 |
| 成本 | `/api/products` | CRUD | 飲品管理 |
| 成本 | `/api/products/low-cost` | GET | 低成本推薦 |
