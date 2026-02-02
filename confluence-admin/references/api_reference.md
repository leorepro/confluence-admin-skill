# Confluence REST API v2 參考文件

## 基本資訊

- **Base URL**: `https://{site}.atlassian.net/wiki/api/v2`
- **認證方式**: OAuth 2.0 或 Basic Auth
- **回應格式**: JSON
- **分頁方式**: Cursor-based（使用 `_links.next`）

## Spaces API

### 取得所有 Spaces

```http
GET /wiki/api/v2/spaces
```

**查詢參數：**
| 參數 | 類型 | 說明 |
|------|------|------|
| limit | integer | 每頁數量，最大 250 |
| cursor | string | 分頁游標 |
| status | string | 狀態過濾：current, archived |
| type | string | 類型過濾：global, personal, collaboration, knowledge_base |

**回應範例：**
```json
{
  "results": [
    {
      "id": "12345",
      "key": "TEAM",
      "name": "Team Space",
      "type": "global",
      "status": "current",
      "spaceOwnerId": "user-id-123",
      "homepageId": "page-id-456",
      "createdAt": "2024-01-01T00:00:00.000Z"
    }
  ],
  "_links": {
    "next": "/wiki/api/v2/spaces?cursor=xxx",
    "base": "https://site.atlassian.net/wiki"
  }
}
```

### 取得特定 Space

```http
GET /wiki/api/v2/spaces/{spaceId}
```

### 取得 Space 權限

```http
GET /wiki/api/v2/spaces/{spaceId}/permissions
```

**回應範例：**
```json
{
  "results": [
    {
      "id": "perm-123",
      "principal": {
        "type": "group",
        "id": "group-uuid-xxx"
      },
      "operation": {
        "key": "read",
        "targetType": "space"
      }
    },
    {
      "id": "perm-456",
      "principal": {
        "type": "user",
        "id": "user-account-id"
      },
      "operation": {
        "key": "administer",
        "targetType": "space"
      }
    }
  ],
  "_links": {
    "next": "/wiki/api/v2/spaces/12345/permissions?cursor=xxx"
  }
}
```

**Principal 類型：**
- `user` - 個人使用者
- `group` - 使用者群組

**Operation Keys：**
| Key | 說明 |
|-----|------|
| read | 讀取權限 |
| create | 建立內容 |
| update | 更新內容 |
| delete | 刪除內容 |
| administer | 管理權限 |
| archive_space | 封存空間 |
| delete_space | 刪除空間 |
| restrict_content | 限制內容 |
| export | 匯出 |
| manage_users | 管理使用者 |

## Groups API (REST API v1)

### 取得所有 Groups

```http
GET /wiki/rest/api/group
```

**查詢參數：**
| 參數 | 類型 | 說明 |
|------|------|------|
| limit | integer | 每頁數量 |
| start | integer | 起始位置 |

**回應範例：**
```json
{
  "results": [
    {
      "id": "group-uuid-xxx",
      "name": "confluence-admins-sitename",
      "type": "group",
      "managedBy": "ADMINS",
      "usageType": "USERBASE_GROUP"
    }
  ],
  "start": 0,
  "limit": 50,
  "size": 50,
  "_links": {
    "next": "/rest/api/group?start=50&limit=50"
  }
}
```

## 常見系統群組

| Group 名稱模式 | 說明 |
|---------------|------|
| `confluence-admins-{site}` | Confluence 管理員 |
| `confluence-users-{site}` | Confluence 一般使用者 |
| `confluence-guests-{site}` | Confluence 訪客 |
| `org-admins` | 組織管理員 |
| `system-administrators` | 系統管理員 |

## MCP 工具對應

若使用 Atlassian MCP 連接器，可用以下工具：

| API 端點 | MCP 工具 |
|---------|---------|
| GET /spaces | `getConfluenceSpaces` |
| GET /spaces/{id} | 需使用瀏覽器或直接 API 呼叫 |
| GET /spaces/{id}/permissions | 需使用瀏覽器或直接 API 呼叫 |
| GET /group | 需使用瀏覽器或直接 API 呼叫 |
| 取得 Cloud ID | `getAccessibleAtlassianResources` |

## 錯誤碼

| 狀態碼 | 說明 |
|-------|------|
| 401 | 未授權 - 需要認證 |
| 403 | 禁止存取 - 權限不足 |
| 404 | 找不到資源 |
| 429 | 請求過多 - 需要限流 |
