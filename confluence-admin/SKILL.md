---
name: confluence-admin
description: |
  Confluence 管理工具，用於查詢和管理 Confluence Cloud spaces、權限和使用者。
  **觸發時機：**
  - 查詢 Confluence spaces 列表
  - 查詢 Space 的使用者/群組權限
  - 列出 Space 與 User/Group 的權限對應表
  - 管理 Confluence 空間權限
  **關鍵字：** Confluence, Space, 權限, permissions, users, groups, 空間管理
---

# Confluence Admin Skill

透過 Confluence REST API v2 查詢和管理 Spaces 及權限。

## 前置需求

1. 已連接 Atlassian 帳號（透過 MCP 或瀏覽器認證）
2. 具有 `read:space:confluence` 權限

## 快速開始

### 1. 取得 Cloud ID

```
使用 MCP 工具: getAccessibleAtlassianResources
```

回傳範例：
```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "url": "https://your-site.atlassian.net",
  "name": "your-site"
}
```

### 2. 查詢所有 Spaces

```
GET /wiki/api/v2/spaces?limit=50
```

使用 MCP 工具：`getConfluenceSpaces`，參數：
- `cloudId`: 從步驟 1 取得
- `limit`: 每頁數量（最大 250）

### 3. 查詢 Space 權限

```
GET /wiki/api/v2/spaces/{spaceId}/permissions
```

透過瀏覽器訪問 API URL，取得 JSON 回應。

**重要：** 需完整分頁查詢！檢查回應中的 `_links.next`，繼續查詢直到沒有更多分頁。

## 核心工作流程

### 工作流程 A：列出所有 Spaces

1. 取得 Cloud ID
2. 呼叫 `getConfluenceSpaces` API
3. 整理成表格：Space 名稱、Key、類型、狀態

### 工作流程 B：查詢 Space 權限（完整）

1. 取得目標 Space 的 ID
2. 訪問權限 API：`/wiki/api/v2/spaces/{spaceId}/permissions`
3. 解析 JSON，提取所有 principals（user/group）
4. **檢查分頁**：若有 `_links.next`，繼續查詢
5. 去重並整理成表格

### 工作流程 C：批次查詢多個 Space 權限

1. 取得所有 Space IDs
2. 對每個 Space 執行工作流程 B
3. 查詢 Group 名稱對應：`GET /wiki/rest/api/group?limit=50`
4. 整合所有資料，產出完整權限表格

## API 參考

### Spaces API

| 方法 | 端點 | 說明 |
|------|------|------|
| GET | `/wiki/api/v2/spaces` | 取得所有 spaces |
| GET | `/wiki/api/v2/spaces/{id}` | 取得特定 space |
| GET | `/wiki/api/v2/spaces/{id}/permissions` | 取得 space 權限 |

### Groups API

| 方法 | 端點 | 說明 |
|------|------|------|
| GET | `/wiki/rest/api/group` | 取得所有 groups |

## 輸出格式

### Space 列表表格

```markdown
| Space 名稱 | Key | 類型 | 狀態 |
|-----------|-----|------|------|
| Team A | TEAMA | global | current |
```

### Space/User(Group) 權限表格

```markdown
| Space 名稱 | Users / Groups |
|-----------|----------------|
| Team A | admin-group (Group), user1 (User) |
```

## 已知限制

1. **API 不返回 App 類型權限**：Chat Notifications、Microsoft Teams 等 App 權限需從 Confluence UI 查看
2. **分頁**：預設每頁 25 筆，需處理 `_links.next` 取得完整資料
3. **Group 名稱**：權限 API 只返回 Group ID，需額外查詢 `/wiki/rest/api/group` 取得名稱對應

## 常見 Group ID 對應

查詢 Group 名稱：
```
GET https://{site}.atlassian.net/wiki/rest/api/group?limit=50
```

常見系統群組：
- `confluence-admins-{site}` - Confluence 管理員
- `confluence-users-{site}` - Confluence 使用者
- `org-admins` - 組織管理員

## 故障排除

### 錯誤：Cloud ID 未授權
重新執行 `getAccessibleAtlassianResources` 取得最新的 Cloud ID。

### 權限資料不完整
確保完整分頁查詢，檢查所有 `_links.next` 直到沒有更多分頁。

### 無法取得 Group 名稱
使用 `/wiki/rest/api/group` API 建立 Group ID 與名稱的對應表。
