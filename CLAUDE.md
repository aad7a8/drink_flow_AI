# CLAUDE.md - 手搖飲行銷助手

## 專案概述

**手搖飲行銷助手** 是一個 AI 驅動的行銷內容生成與發佈系統，幫助手搖飲店家：
- 自動生成結合天氣、節日、熱門趨勢的行銷文案和圖片
- 人工審核後一鍵發佈到 Instagram
- 追蹤原物料成本，推薦低成本高利潤飲品

## 技術架構

```
Frontend: React
Backend: Flask (Python)
Database: PostgreSQL
Storage: MinIO (圖片)
AI: LangChain (文案) + NanoBanana (圖片)
Deployment: Docker Compose (本地)
```

## 專案結構

```
/
├── docs/                    # 專案文檔
│   ├── 01_PRD.md           # 產品需求文件
│   ├── 02_Architecture.md  # 架構設計
│   ├── 03_UX_Design.md     # UX/前端架構
│   ├── 04_WBS.md           # 工作分解結構
│   └── 05_API_Spec.md      # API 規格
├── backend/                 # Flask 後端 (待建立)
├── frontend/                # React 前端 (待建立)
├── docker-compose.yml       # Docker 配置 (待建立)
└── .claude/                 # TaskMaster 資料
    └── taskmaster-data/
        └── project.json     # 專案配置
```

## 開發指南

### 啟動開發環境

```bash
docker-compose up -d
```

### 服務端口

- Frontend: http://localhost:3000
- API: http://localhost:5000
- MinIO Console: http://localhost:9001
- PostgreSQL: localhost:5432

## TaskMaster 工作流程

### 當前狀態

- **專案階段**: 規劃中
- **MVP 時程**: 6 週 (2026-01-29 ~ 2026-03-12)
- **進度**: 0%

### 可用命令

- `/task-status` - 查看專案狀態
- `/task-next` - 獲取下一個任務建議
- `/hub-delegate` - Hub 協調智能體委派

### 里程碑

| 里程碑 | 目標日期 | 狀態 |
|--------|----------|------|
| M1: 專案啟動 | 2026-02-04 | 進行中 |
| M2: 認證完成 | 2026-02-11 | 待開始 |
| M3: 內容生成 | 2026-02-18 | 待開始 |
| M4: IG發佈 | 2026-03-04 | 待開始 |
| M5: MVP交付 | 2026-03-12 | 待開始 |

## 開發原則

### Linus Torvalds 心法

1. **品味 (Taste)**: 追求簡潔優雅的解決方案
2. **數據驅動**: 決策基於事實和測量結果
3. **漸進式改進**: 小步快跑，持續重構
4. **程式碼說話**: 好的程式碼是最好的文檔

### 程式碼風格

- Python: 遵循 PEP 8
- JavaScript/React: 遵循 ESLint 配置
- 提交訊息: 遵循 Conventional Commits

## 核心功能模組

### 1. 內容生成引擎

```
ContentGenerationService
├── WeatherAnalyzer      # 天氣資料分析
├── TrendAnalyzer        # 趨勢分析
├── MenuRAG              # 菜單知識庫
└── CopyGenerator        # 文案生成
```

### 2. 圖片生成服務

```
ImageGenerationService
├── PromptBuilder        # Prompt 建構
├── NanoBananaClient     # API 客戶端
└── ImageStorage         # MinIO 儲存
```

### 3. 發佈服務

```
PublishingService
├── ContentReview        # 內容審核
├── InstagramClient      # IG API 整合
└── PublishOrchestrator  # 發佈協調
```

### 4. 成本管理

```
CostManagementService
├── IngredientManager    # 原物料管理
├── ProductCostCalculator # 成本計算
└── LowCostRecommender   # 低成本推薦
```

## 環境變數

```env
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/bubble_marketing

# JWT
JWT_SECRET=your-secret-key

# MinIO
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin

# AI Services
NANOBANANA_API_KEY=your-api-key
OPENAI_API_KEY=your-api-key

# Instagram
IG_CLIENT_ID=your-client-id
IG_CLIENT_SECRET=your-client-secret

# Weather
WEATHER_API_KEY=your-api-key
```

## 下一步行動

1. 審核已生成的專案文檔
2. 初始化 Git 儲存庫
3. 建立 GitHub 儲存庫
4. 開始 Flask 專案建置
5. 開始 React 專案建置

---

*此專案由 TaskMaster 系統管理，遵循 VibeCoding 開發流程。*
