# API 設計規範 - 手搖飲行銷助手

---

**文件版本 (Document Version):** `v1.0`
**最後更新 (Last Updated):** `2026-01-29`
**主要作者 (Lead Author):** `TaskMaster Hub`
**審核者 (Reviewers):** `技術負責人, 後端開發團隊`
**狀態 (Status):** `草稿 (Draft)`

---

## 1. 引言 (Introduction)

### 1.1 目的 (Purpose)

為「手搖飲行銷助手」的 REST API 提供統一的設計規範和接口契約。

### 1.2 基本 URL (Base URL)

- **本地開發**: `http://localhost:5000/api/v1`
- **生產環境**: `https://api.bubble-marketing.local/v1`

### 1.3 請求與回應格式

- **格式**: `application/json` (UTF-8)
- **認證**: Bearer Token (JWT)

---

## 2. 認證與授權 (Authentication)

### 2.1 認證機制

使用 JWT (JSON Web Token) 進行認證。

**Token 獲取流程:**
1. 使用 `/auth/login` 取得 access_token
2. 在後續請求的 Header 中加入 `Authorization: Bearer {token}`

### 2.2 Token 結構

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 86400,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "store_id": "uuid",
    "role": "manager"
  }
}
```

---

## 3. 錯誤處理 (Error Handling)

### 3.1 標準錯誤回應格式

```json
{
  "error": {
    "code": "error_code",
    "message": "錯誤描述訊息",
    "details": {}
  }
}
```

### 3.2 HTTP 狀態碼

| 狀態碼 | 說明 |
|:-------|:-----|
| 200 | 成功 |
| 201 | 建立成功 |
| 400 | 請求參數錯誤 |
| 401 | 未認證 |
| 403 | 無權限 |
| 404 | 資源不存在 |
| 422 | 資料驗證失敗 |
| 500 | 伺服器錯誤 |

### 3.3 錯誤碼字典

| 錯誤碼 | HTTP 狀態碼 | 說明 |
|:-------|:-----------|:-----|
| `auth_failed` | 401 | 認證失敗 |
| `token_expired` | 401 | Token 已過期 |
| `permission_denied` | 403 | 權限不足 |
| `resource_not_found` | 404 | 資源不存在 |
| `validation_error` | 422 | 資料驗證失敗 |
| `generation_failed` | 500 | AI 生成失敗 |
| `ig_publish_failed` | 500 | IG 發佈失敗 |

---

## 4. API 端點詳述

### 4.1 認證模組 (Authentication)

#### `POST /auth/login`

**描述:** 使用者登入

**請求體:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**成功回應 (200):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 86400,
  "user": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "store_id": "550e8400-e29b-41d4-a716-446655440001",
    "store_name": "珍珠奶茶店",
    "role": "manager"
  }
}
```

#### `POST /auth/register`

**描述:** 店家註冊

**請求體:**
```json
{
  "email": "owner@example.com",
  "password": "password123",
  "store_name": "珍珠奶茶店",
  "tenant_name": "奶茶品牌"
}
```

**成功回應 (201):**
```json
{
  "message": "註冊成功",
  "user": {
    "id": "uuid",
    "email": "owner@example.com",
    "store_id": "uuid",
    "role": "owner"
  }
}
```

---

### 4.2 內容生成模組 (Content)

#### `POST /content/generate`

**描述:** 生成 AI 行銷內容（文案 + 圖片）

**請求體:**
```json
{
  "product_id": "550e8400-e29b-41d4-a716-446655440002",
  "include_weather": true,
  "include_trend": true,
  "custom_prompt": "強調清爽消暑"
}
```

**成功回應 (200):**
```json
{
  "content": {
    "id": "550e8400-e29b-41d4-a716-446655440003",
    "generated_text": "炎炎夏日，來杯清涼消暑的珍珠綠茶...",
    "weather_context": "晴天 32°C",
    "trend_context": "夏日消暑",
    "product": {
      "id": "uuid",
      "name": "珍珠綠茶"
    },
    "status": "draft",
    "created_at": "2026-01-29T10:00:00Z"
  },
  "images": [
    {
      "id": "uuid",
      "url": "http://minio:9000/images/content-001.png",
      "prompt_used": "A refreshing bubble green tea..."
    }
  ]
}
```

#### `GET /content`

**描述:** 取得內容列表

**查詢參數:**
| 參數 | 類型 | 必填 | 說明 |
|:-----|:-----|:-----|:-----|
| `status` | string | 否 | draft/pending/published |
| `page` | int | 否 | 頁碼，預設 1 |
| `limit` | int | 否 | 每頁數量，預設 20 |

**成功回應 (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "generated_text": "炎炎夏日...",
      "status": "draft",
      "product_name": "珍珠綠茶",
      "created_at": "2026-01-29T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 50,
    "total_pages": 3
  }
}
```

#### `GET /content/{id}`

**描述:** 取得單一內容詳情

**成功回應 (200):**
```json
{
  "content": {
    "id": "uuid",
    "generated_text": "炎炎夏日...",
    "weather_context": "晴天 32°C",
    "trend_context": "夏日消暑",
    "status": "draft",
    "product": {
      "id": "uuid",
      "name": "珍珠綠茶"
    },
    "images": [
      {
        "id": "uuid",
        "url": "http://minio:9000/images/content-001.png"
      }
    ],
    "created_at": "2026-01-29T10:00:00Z",
    "updated_at": "2026-01-29T10:00:00Z"
  }
}
```

#### `PUT /content/{id}`

**描述:** 更新內容（編輯文案）

**請求體:**
```json
{
  "generated_text": "修改後的文案內容..."
}
```

**成功回應 (200):**
```json
{
  "content": {
    "id": "uuid",
    "generated_text": "修改後的文案內容...",
    "status": "draft",
    "updated_at": "2026-01-29T11:00:00Z"
  }
}
```

#### `POST /content/{id}/publish`

**描述:** 發佈內容到 Instagram

**請求體:**
```json
{
  "caption": "最終發佈的文案（可選，預設使用 generated_text）"
}
```

**成功回應 (200):**
```json
{
  "message": "發佈成功",
  "content": {
    "id": "uuid",
    "status": "published",
    "published_at": "2026-01-29T12:00:00Z"
  },
  "instagram": {
    "post_id": "ig_post_id",
    "permalink": "https://instagram.com/p/xxx"
  }
}
```

---

### 4.3 成本管理模組 (Cost)

#### `GET /ingredients`

**描述:** 取得原物料列表

**成功回應 (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "珍珠",
      "unit": "kg",
      "unit_cost": 150.00
    },
    {
      "id": "uuid",
      "name": "綠茶",
      "unit": "kg",
      "unit_cost": 200.00
    }
  ]
}
```

#### `POST /ingredients`

**描述:** 新增原物料

**請求體:**
```json
{
  "name": "芋圓",
  "unit": "kg",
  "unit_cost": 180.00
}
```

**成功回應 (201):**
```json
{
  "ingredient": {
    "id": "uuid",
    "name": "芋圓",
    "unit": "kg",
    "unit_cost": 180.00,
    "created_at": "2026-01-29T10:00:00Z"
  }
}
```

#### `PUT /ingredients/{id}`

**描述:** 更新原物料

**請求體:**
```json
{
  "unit_cost": 190.00
}
```

#### `DELETE /ingredients/{id}`

**描述:** 刪除原物料

**成功回應 (204):** No Content

---

#### `GET /products`

**描述:** 取得飲品列表

**查詢參數:**
| 參數 | 類型 | 必填 | 說明 |
|:-----|:-----|:-----|:-----|
| `sort_by` | string | 否 | cost/name |
| `order` | string | 否 | asc/desc |

**成功回應 (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "珍珠綠茶",
      "category": "茶類",
      "price": 50.00,
      "cost": 15.50,
      "profit_margin": 0.69,
      "is_active": true
    }
  ]
}
```

#### `POST /products`

**描述:** 新增飲品

**請求體:**
```json
{
  "name": "珍珠紅茶",
  "category": "茶類",
  "price": 45.00,
  "ingredients": [
    { "ingredient_id": "uuid", "quantity": 0.03 },
    { "ingredient_id": "uuid", "quantity": 0.05 }
  ]
}
```

#### `GET /products/low-cost`

**描述:** 取得低成本飲品推薦

**查詢參數:**
| 參數 | 類型 | 必填 | 說明 |
|:-----|:-----|:-----|:-----|
| `limit` | int | 否 | 推薦數量，預設 5 |

**成功回應 (200):**
```json
{
  "recommendations": [
    {
      "id": "uuid",
      "name": "茉莉綠茶",
      "cost": 8.50,
      "price": 35.00,
      "profit_margin": 0.76,
      "reason": "成本最低，利潤率 76%"
    },
    {
      "id": "uuid",
      "name": "檸檬紅茶",
      "cost": 10.00,
      "price": 40.00,
      "profit_margin": 0.75,
      "reason": "夏季熱銷，利潤率 75%"
    }
  ]
}
```

---

### 4.4 店舖設定模組 (Settings)

#### `GET /settings/store`

**描述:** 取得店舖設定

**成功回應 (200):**
```json
{
  "store": {
    "id": "uuid",
    "name": "珍珠奶茶店",
    "ig_account": "@bubble_tea_shop",
    "ig_connected": true,
    "created_at": "2026-01-01T00:00:00Z"
  }
}
```

#### `PUT /settings/store`

**描述:** 更新店舖設定

**請求體:**
```json
{
  "name": "新店名"
}
```

#### `POST /settings/store/ig-connect`

**描述:** 連接 Instagram 帳號

**請求體:**
```json
{
  "auth_code": "ig_oauth_authorization_code"
}
```

**成功回應 (200):**
```json
{
  "message": "Instagram 帳號連接成功",
  "ig_account": "@bubble_tea_shop"
}
```

---

### 4.5 輔助 API

#### `GET /weather`

**描述:** 取得當前天氣資訊

**成功回應 (200):**
```json
{
  "weather": {
    "condition": "晴天",
    "temperature": 32,
    "humidity": 65,
    "description": "炎熱的夏日，適合推薦冰涼飲品"
  }
}
```

#### `GET /trends`

**描述:** 取得當前熱門趨勢

**成功回應 (200):**
```json
{
  "trends": [
    {
      "keyword": "夏日消暑",
      "relevance": 0.95,
      "suggestion": "推薦冰品、清爽飲料"
    },
    {
      "keyword": "世足賽",
      "relevance": 0.80,
      "suggestion": "可搭配運動主題行銷"
    }
  ]
}
```

---

## 5. 資料模型 (Data Models)

### 5.1 User

```json
{
  "id": "string (uuid)",
  "email": "string (email)",
  "store_id": "string (uuid)",
  "role": "string (owner|manager|staff)",
  "created_at": "string (datetime)"
}
```

### 5.2 Store

```json
{
  "id": "string (uuid)",
  "tenant_id": "string (uuid)",
  "name": "string",
  "ig_account": "string (nullable)",
  "ig_access_token": "string (nullable)",
  "created_at": "string (datetime)"
}
```

### 5.3 MarketingContent

```json
{
  "id": "string (uuid)",
  "store_id": "string (uuid)",
  "generated_text": "string",
  "weather_context": "string (nullable)",
  "trend_context": "string (nullable)",
  "status": "string (draft|pending|published)",
  "published_at": "string (datetime, nullable)",
  "created_at": "string (datetime)",
  "updated_at": "string (datetime)"
}
```

### 5.4 Product

```json
{
  "id": "string (uuid)",
  "store_id": "string (uuid)",
  "name": "string",
  "category": "string",
  "price": "number (decimal)",
  "cost": "number (decimal, computed)",
  "is_active": "boolean",
  "created_at": "string (datetime)"
}
```

### 5.5 Ingredient

```json
{
  "id": "string (uuid)",
  "store_id": "string (uuid)",
  "name": "string",
  "unit": "string",
  "unit_cost": "number (decimal)",
  "created_at": "string (datetime)"
}
```

---

## 6. 分頁規範

所有列表 API 採用統一的分頁格式：

**請求參數:**
- `page`: 頁碼（從 1 開始）
- `limit`: 每頁數量（預設 20，最大 100）

**回應結構:**
```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

---

## 附錄

### A. 環境變數

| 變數名稱 | 說明 |
|:---------|:-----|
| `DATABASE_URL` | PostgreSQL 連接字串 |
| `JWT_SECRET` | JWT 簽名密鑰 |
| `MINIO_ENDPOINT` | MinIO 伺服器地址 |
| `NANOBANANA_API_KEY` | NanoBanana API 金鑰 |
| `IG_CLIENT_ID` | Instagram App ID |
| `IG_CLIENT_SECRET` | Instagram App Secret |
| `WEATHER_API_KEY` | 天氣 API 金鑰 |
