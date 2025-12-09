# `register-gemini-enterprise`

將已部署的 agent 註冊到 Gemini Enterprise，使其在 Gemini Enterprise 中作為工具可用。

支援：
- 部署到 Agent Engine 的 **ADK agent**
- 部署到 Cloud Run 的 **A2A agent**

> **注意**：部署到 Agent Engine 的 A2A agent 目前不支援 Gemini Enterprise 註冊。此功能將在未來版本中提供。

## 使用方式

```bash
# 透過 Makefile（建議）- 互動模式
make register-gemini-enterprise

# 直接指令（已安裝）
agent-starter-pack register-gemini-enterprise [OPTIONS]

# 或使用 uvx（無需安裝）
uvx agent-starter-pack@latest register-gemini-enterprise [OPTIONS]
```

## 快速開始

### 對於 ADK Agent

將您的 ADK agent 部署到 Agent Engine 後：

```bash
make deploy
make register-gemini-enterprise  # 互動提示引導您
```

此指令會自動：
- 從 `deployment_metadata.json` 檢測 Agent Engine ID
- 使用您目前已驗證的專案 ID
- 列出可用的 Gemini Enterprise 應用程式以便於選擇
- 從已部署的 Agent Engine 取得顯示名稱和說明
- 建構完整的 Gemini Enterprise 資源名稱
- 在 Gemini Enterprise 中建立或更新註冊
- 提供直接的控制台連結以查看您已註冊的 agent

### 對於 A2A Agent

對於部署到 Cloud Run 的 A2A agent：

```bash
make deploy
make register-gemini-enterprise  # 自動檢測 A2A agent 和 Cloud Run URL
```

**自動檢測**：Makefile 會自動從您的 Cloud Run 服務建構 agent card URL。

**手動指定：**
```bash
AGENT_CARD_URL="https://your-service.run.app/a2a/app/.well-known/agent-card.json" \
  make register-gemini-enterprise
```

### 互動提示


#### 對於 ADK Agent：
1. **Agent Engine ID** - 從 `deployment_metadata.json` 自動檢測
2. **專案 ID** - 使用您目前已驗證的專案（來自 `gcloud auth`）
   - 在幕後自動轉換為專案編號
3. **Gemini Enterprise 應用程式** - 列出所有區域（global、us、eu）的所有可用應用程式
   - 從列表中選擇或輸入自訂 ID

#### 對於 A2A Agent：
1. **Agent card URL** - 從您的 Cloud Run 服務 URL 自動建構
2. **專案 ID** - 與 ADK agent 相同（使用目前已驗證的專案）
3. **Gemini Enterprise 應用程式** - 列出所有可用的應用程式以供選擇

## 先決條件

**對於 ADK Agent：**
- 已部署的 Agent Engine（建立 `deployment_metadata.json`）
- 在 Google Cloud 中設定的 Gemini Enterprise 應用程式
- 驗證：`gcloud auth application-default login`

**對於 A2A Agent：**
- 具有可存取 agent card 端點的已部署 agent
- 在 Google Cloud 中設定的 Gemini Enterprise 應用程式
- **（可選）** 設定 OAuth 2.0 授權以代表使用者存取 Google Cloud 資源
- 驗證：`gcloud auth login`（用於身分 token）

## 非互動模式

對於 CI/CD 或指令碼，您可以透過環境變數或命令列選項提供所有參數：

```bash
# 使用環境變數
ID="projects/123456/locations/global/collections/default_collection/engines/my-engine" \
  make register-gemini-enterprise

# 或提供完整的 Gemini Enterprise 應用程式 ID
GEMINI_ENTERPRISE_APP_ID="projects/123456/locations/global/collections/default_collection/engines/my-engine" \
  agent-starter-pack register-gemini-enterprise
```

## 參數

### 可選

**`--gemini-enterprise-app-id`**（環境變數：`ID`、`GEMINI_ENTERPRISE_APP_ID`）

Gemini Enterprise 應用程式資源名稱。如果未提供，此指令會以互動模式執行並列出可用的應用程式。

格式：`projects/{project_number}/locations/{location}/collections/{collection}/engines/{engine_id}`

注意：互動模式使用您目前已驗證的**專案 ID**，並自動將其轉換為所需的專案編號。

尋找可用的應用程式：Cloud Console > Gemini Enterprise > Apps，或使用互動式列表功能

### 其他選項

| 參數 | 環境變數 | 預設 | 說明 |
|-----------|---------------------|---------|-------------|
| `--agent-card-url` | `AGENT_CARD_URL` | None | A2A agent 的 Agent card URL。如果提供，則註冊為 A2A agent |
| `--deployment-target` | `DEPLOYMENT_TARGET` | 自動檢測 | 部署目標：`agent_engine` 或 `cloud_run` |
| `--project-number` | `PROJECT_NUMBER` | 自動檢測 | GCP 專案編號（用於非互動模式）。互動模式使用目前已驗證的專案 ID |
| `--agent-engine-id` | `AGENT_ENGINE_ID` | 來自 `deployment_metadata.json` | Agent Engine 資源名稱（僅限 ADK agent）|
| `--metadata-file` | - | `deployment_metadata.json` | 部署元資料檔案的路徑 |
| `--display-name` | `GEMINI_DISPLAY_NAME` | 來自 agent 或「My Agent」| Gemini Enterprise 中的顯示名稱 |
| `--description` | `GEMINI_DESCRIPTION` | 來自 agent 或「AI Agent」| Agent 說明 |
| `--tool-description` | `GEMINI_TOOL_DESCRIPTION` | 與 `--description` 相同 | 工具說明（僅限 ADK agent）|
| `--project-id` | `GOOGLE_CLOUD_PROJECT` | 從上下文提取 | 用於計費的 GCP 專案 ID |
| `--authorization-id` | `GEMINI_AUTHORIZATION_ID` | None | 可選：預先設定的 OAuth 授權資源名稱（例如 projects/{project_number}/locations/global/authorizations/{auth_id}）|

## 範例

### ADK Agent 範例

**互動模式（建議）：**
```bash
make register-gemini-enterprise
# 此指令將：
# 1. 自動檢測您的 Agent Engine ID
# 2. 使用您目前已驗證的專案 ID
# 3. 搜尋並列出所有區域（global、us、eu）的所有 Gemini Enterprise 應用程式
# 4. 讓您從列表中選擇或輸入自訂 ID
# 5. 提供直接連結以在 Google Cloud Console 中查看您的 agent
```

**使用環境變數的非互動模式：**
```bash
ID="projects/123456789/locations/global/collections/default_collection/engines/my-engine" \
  make register-gemini-enterprise
```

**使用自訂元資料：**
```bash
ID="projects/123456789/locations/global/collections/default_collection/engines/my-engine" \
  GEMINI_DISPLAY_NAME="Support Agent" \
  GEMINI_DESCRIPTION="Customer support assistant" \
  make register-gemini-enterprise
```

### A2A Agent 範例

**互動模式（建議）：**
```bash
make register-gemini-enterprise
# Makefile 從 Cloud Run 服務自動建構 agent card URL
# 按照提示進行 Gemini Enterprise 設定
```

**非互動模式：**
```bash
AGENT_CARD_URL="https://my-agent-abc123-uc.a.run.app/a2a/app/.well-known/agent-card.json" \
  ID="projects/123456789/locations/global/collections/default_collection/engines/my-engine" \
  make register-gemini-enterprise
```

## 疑難排解

### 一般問題

**互動提示未顯示**
- 確保您在未提供所有參數的情況下執行指令
- 如果您設定了 `GEMINI_ENTERPRISE_APP_ID` 或 `ID` 環境變數，指令會跳過某些提示

**找不到 Gemini Enterprise ID**
- 前往：Cloud Console > Gemini Enterprise > Apps
- 從 **ID** 欄複製值（例如 `gemini-enterprise-123456_1234567890`）

### ADK 特定問題

**「無效的 Agent Engine ID 格式」**
- 確保格式：`projects/{project_number}/locations/{location}/reasoningEngines/{engine_id}`
- 檢查您使用的是來自 `deployment_metadata.json` 或 Agent Builder Console 的正確資源名稱

**驗證錯誤（ADK）**
- 執行：`gcloud auth application-default login`

### A2A 特定問題

**「無法取得 agent card」**
- 驗證 agent card URL 是否正確且可存取
- 確保 Cloud Run 服務已部署並正在執行

**驗證錯誤**
- 執行：`gcloud auth login`
- 確保您有權限呼叫 Cloud Run 服務

## 另請參閱

- [Agent Engine 部署指南](../guide/deployment.md)
- [Gemini Enterprise 整合](https://cloud.google.com/discovery-engine/docs)
- [CLI 參考](index.md)
