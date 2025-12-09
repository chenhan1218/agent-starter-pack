# enhance

`enhance` 指令將 agent-starter-pack 功能新增到現有專案，而不建立新目錄。它專為將原型就地升級到生產就緒的 agent 而設計。

## 使用方式

```bash
uvx agent-starter-pack enhance [TEMPLATE_PATH] [OPTIONS]
```

## 參數

- `TEMPLATE_PATH`（可選）：可以是：
  - `.`（預設）- 使用目前目錄作為範本
  - 本地目錄路徑 - 使用另一個本地目錄作為範本
  - Agent 名稱 - 使用內建 agent（例如 `adk_base`）
  - 遠端範本 - 使用遠端範本（例如 `adk@gemini-fullstack`）

## 選項

`enhance` 指令支援與 [`create`](./create.md) 相同的所有選項，包括 `--agent-directory`、`--deployment-target`、`--include-data-ingestion` 等，以及 enhance 特定的選項：

### Enhance 特定選項

#### `--base-template` TEMPLATE
在增強您的現有專案時覆寫用於繼承的基礎範本。可用的基礎範本包括：
- `adk_base` - 基本 agent 範本（預設）
- `langgraph_base` - 基於 LangGraph 的 ReAct agent
- `agentic_rag` - 啟用 RAG 的 agent 範本

### 主要共用選項

#### `--agent-directory`, `-dir` DIRECTORY
agent 目錄的名稱（覆寫範本預設值，通常是 `app`）。這決定 agent 程式碼檔案在專案結構中的位置。

**自動檢測：** 未指定時，enhance 指令會嘗試從您的 `pyproject.toml` 檔案透過檢查 `tool.hatch.build.targets.wheel.packages` 設定來自動檢測您的 agent 目錄。

### 其他共用選項
- `--name, -n` - 專案名稱（預設為目前目錄名稱）
- `--deployment-target, -d` - 部署目標（`agent_engine`、`cloud_run`）
- `--include-data-ingestion, -i` - 包含資料擷取管道
- `--session-type` - Session 儲存類型
- `--google-api-key, --api-key, -k` - 使用 Google AI Studio API 金鑰（或如果沒有提供值則為佔位符）
- `--auto-approve, --yes, -y` - 跳過確認提示並使用預設值
- 以及所有其他 `create` 指令選項

## 範例

### 基本增強

```bash
# 使用預設範本增強目前專案
uvx agent-starter-pack enhance

# 使用特定 agent 範本增強
uvx agent-starter-pack enhance adk@gemini-fullstack

# 使用自訂專案名稱增強
uvx agent-starter-pack enhance --name my-enhanced-agent
```

### 進階選項

```bash
# 使用自訂 agent 目錄增強
uvx agent-starter-pack enhance . --agent-directory chatbot

# 使用特定部署目標增強
uvx agent-starter-pack enhance adk@data-science --deployment-target cloud_run

# 使用資料擷取功能增強
uvx agent-starter-pack enhance --include-data-ingestion --datastore cloud_sql

# 使用自訂 session 儲存增強
uvx agent-starter-pack enhance --session-type cloud_sql
```

### 基礎範本繼承

```bash
# 使用 LangGraph 功能增強目前專案
uvx agent-starter-pack enhance . --base-template langgraph_base

# 使用啟用 RAG 的基礎範本增強
uvx agent-starter-pack enhance . --base-template agentic_rag
```

## 專案結構驗證

enhance 指令會驗證您的專案結構並提供指導：

**✅ 理想結構：**
```
your-project/
├── app/
│   └── agent.py         # 具有 root_agent 的 Python agent
│   └── root_agent.yaml  # 或 YAML 設定 agent（自動檢測）
├── tests/
└── README.md
```

**注意：** YAML 設定 agent（`root_agent.yaml`）會自動檢測。生成 `agent.py` shim 以載入 YAML 設定以實現部署相容性。

**⚠️ 缺少 Agent 資料夾：**
如果您的專案沒有 agent 目錄（預設：`/app`），指令將：
1. 顯示有關專案結構的警告
2. 說明預期的結構
3. 要求確認以繼續（除非使用 `--auto-approve`）

**💡 自訂 Agent 目錄：**
如果您的 agent 程式碼組織方式不同，請使用 `--agent-directory` 指定不同的目錄名稱：
```bash
uvx agent-starter-pack enhance . --agent-directory my_agent
```

## 運作方式

`enhance` 指令本質上是以下的別名：
```bash
uvx agent-starter-pack create PROJECT_NAME --agent TEMPLATE --in-folder
```

它會自動：
- 使用目前目錄名稱作為專案名稱（除非指定 `--name`）
- 啟用 `--in-folder` 模式以直接在目前目錄中進行範本化
- 驗證專案結構的相容性
- 套用與 `create` 指令相同的檔案合併邏輯

### 版本鎖定

增強使用 agent-starter-pack 建立的專案時，指令會自動使用生成專案的相同版本：

1. 從 `pyproject.toml` 中的 `[tool.agent-starter-pack]` 讀取 `asp_version`
2. 如果版本與目前 CLI 不同，透過 `uvx agent-starter-pack@{version}` 使用鎖定的版本重新執行
3. 使用儲存的 `create_params` 以確保相同的設定

這確保在向現有專案新增功能時的相容性和一致的行為。

**跳過版本鎖定：** 設定 `ASP_SKIP_VERSION_LOCK=1` 以使用目前的 CLI 版本。

### 基礎範本繼承

增強您的現有專案（使用 `local@.` 或 `local@/path/to/project`）時，enhance 指令將：

1. **顯示目前繼承：** 顯示您的專案繼承自哪個基礎範本
2. **提供指導：** 顯示可用的替代基礎範本以及如何使用它們
3. **支援 CLI 覆寫：** 使用 `--base-template` 覆寫 `pyproject.toml` 中指定的基礎範本

繼承層次結構如下：
```
您的現有專案
    ↓（繼承自）
基礎範本（adk_base、langgraph_base 等）
    ↓（提供）
核心基礎設施與功能
```

## 使用案例

**原型到生產：**
```bash
# 使用 --prototype 建立，現在準備新增 CI/CD
uvx agent-starter-pack enhance --cicd-runner google_cloud_build

# 或新增特定範本
uvx agent-starter-pack enhance adk@production-ready
```

**新增基礎設施：**
```bash
# 新增 Terraform 和部署功能
uvx agent-starter-pack enhance --deployment-target cloud_run
```

**新增資料管道：**
```bash
# 將資料擷取新增到現有 agent
uvx agent-starter-pack enhance --include-data-ingestion --datastore cloud_sql
```

**升級 Agent 基礎：**
```bash
# 從基本升級到進階 agent 範本
uvx agent-starter-pack enhance adk@gemini-fullstack

# 或變更基礎範本繼承
uvx agent-starter-pack enhance . --base-template langgraph_base
```

## 自動備份

`enhance` 指令在進行任何變更之前會自動建立專案的完整備份：

- **位置：** 父目錄中的 `.backup_[dirname]_[timestamp]`
- **內容：** 整個專案目錄的完整副本
- **時間：** 在套用任何範本檔案之前建立

## 最佳實務

1. **檢查備份：** 檢查是否已成功建立備份
2. **遵循結構：** 將您的 agent 程式碼組織在 `/app/agent.py` 中以獲得最佳相容性
3. **本地測試：** 在 CI/CD 中使用 `-y`，但先進行互動式測試
4. **檢查變更：** 增強後，檢查生成的檔案和設定

## 疑難排解

**「專案結構警告」**
- 將您的 agent 程式碼組織在 `/app` 資料夾中（或使用 `--agent-directory` 指定自訂目錄）
- 使用 `-y` 跳過確認提示

**「增強已取消」**
- 使用您的 `agent.py` 檔案建立 `/app` 資料夾
- 重新執行指令

**「相依性衝突」**
- 檢查並解決 `pyproject.toml` 中的衝突
- 考慮使用虛擬環境
