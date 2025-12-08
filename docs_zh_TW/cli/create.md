# create

從內建的 agents 或遠端範本建立新的 GCP AI agent 專案。

## 用法

```bash
uvx agent-starter-pack create [PROJECT_NAME] [OPTIONS]
```

## 引數

- `PROJECT_NAME` (可選): 您的新 agent 專案目錄名稱，以及資源命名的基礎。
  如果省略，將會以互動方式提示您 (或在使用 `--auto-approve` 時預設為 `my-agent`)。
  *注意：此名稱將被轉換為小寫，且長度必須小於或等於 26 個字元。*

## 範本選擇

### `--agent`, `-a` TEMPLATE
指定要用於您的 agent 的範本：

**內建 agents:**
```bash
uvx agent-starter-pack create my-agent -a adk_base
uvx agent-starter-pack create my-agent -a chat_agent
```

**遠端範本:**
```bash
# 完整的 GitHub URL
uvx agent-starter-pack create my-agent -a https://github.com/user/repo

# 簡寫表示法
uvx agent-starter-pack create my-agent -a github.com/user/repo@main

# ADK 範例捷徑
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack

# 使用您現有的專案作為來源
uvx agent-starter-pack create my-agent -a local@./path/to/project
```

如果省略，您將會看到一個可用的 agents 的互動式列表。

## 部署選項

### `--deployment-target`, `-d` TARGET
您的 agent 的部署目標：
- `cloud_run` - 部署到 Google Cloud Run
- `agent_engine` - 部署到 Google Cloud Agent Engine

### `--cicd-runner` RUNNER
要使用的 CI/CD 執行器：
- `google_cloud_build` - 使用 Google Cloud Build
- `github_actions` - 使用 GitHub Actions
- `skip` - 無 CI/CD (最小專案，與 `--prototype` 相同)

### `--prototype`, `-p`
建立一個沒有 CI/CD 或 Terraform 基礎設施的最小專案。適用於：
- 快速原型設計和實驗
- 學習和教學
- 擁有自訂部署管線的團隊

**會跳過什麼：**
- `.github/workflows/` 或 `.cloudbuild/`
- `deployment/` (Terraform)
- `tests/load_test/`
- Makefile `setup-dev-env` 目標

**升級路徑：** 稍後執行 `uvx agent-starter-pack enhance` 以新增 CI/CD 支架。

### `--region` REGION
部署的 GCP 區域 (預設：`us-central1`)

## 資料與儲存選項

### `--include-data-ingestion`, `-i`
在專案中包含資料擷取管線元件。

### `--datastore`, `-ds` DATASTORE
資料擷取的資料儲存類型 (需要 `--include-data-ingestion`)：
- `vertex_ai_search`
- `vertex_ai_vector_search`
- `vertex_ai_vector_search`
- `cloud_sql`

### `--session-type` TYPE
會話儲存類型 (適用於 Cloud Run 部署)：
- `in_memory` - 將會話儲存在記憶體中
- `cloud_sql` - 將會話儲存在 Cloud SQL (PostgreSQL) 中
- `agent_engine` - 使用 Agent Engine 會話管理

## 專案建立選項

### `--output-dir`, `-o` DIRECTORY
專案的輸出目錄 (預設：目前目錄)

### `--agent-directory`, `-dir` DIRECTORY
agent 目錄的名稱 (覆寫範本預設值，通常是 `app`)。這決定了您的 agent 程式碼檔案在專案結構中的位置。

### `--base-template`, `-bt` TEMPLATE
覆寫遠端範本設定中指定的基礎範本。僅適用於使用帶有 `--agent` 旗標的遠端範本時。這允許您使用不同的內建 agent 作為基礎，而不是遠端範本的 `pyproject.toml` 中指定的那個。

**互動式依賴管理：**
當覆寫基礎範本時，系統會提示您使用 `uv add` 新增必要的依賴項：

```bash
# 使用 adk_a2a_base 作為基礎，而不是遠端範本的預設值
uvx agent-starter-pack create my-agent -a github.com/user/template --base-template adk_a2a_base

✓ 基礎範本覆寫：使用 'adk_a2a_base' 作為基礎
  這需要新增以下依賴項：
    • google-adk>=1.16.0,<2.0.0
    • a2a-sdk~=0.3.9

? 自動新增這些依賴項嗎？ [Y/n]
```

使用 `--auto-approve`，依賴項會自動新增而不會提示：
```bash
uvx agent-starter-pack create my-agent -a template --base-template adk_a2a_base --auto-approve
# 依賴項會自動新增
```

### `--in-folder`
直接在目前目錄中建立 agent 檔案，而不是建立一個新的專案子目錄。

**標準行為：**
```bash
uvx agent-starter-pack create my-agent -a template
# 建立： ./my-agent/[project files]
```

**In-folder 行為：**
```bash
uvx agent-starter-pack create my-agent -a template --in-folder
# 建立： ./[project files] (在目前目錄中)
```

**使用案例：**
- 將 agent 功能新增到現有專案中
- 在已建立的儲存庫結構中工作
- 容器化的開發環境

**自動備份：** 當使用 `--in-folder` 時，在進行任何變更之前，會自動將您的目錄完整備份為 `.backup_[dirname]_[timestamp]`。

## 自動化選項

### `--auto-approve`, `--yes`, `-y`
跳過互動式確認提示並使用合理的預設值：
- 專案名稱預設為 `my-agent`
- Agent 預設為第一個可用的 (通常是 `adk_base`)
- 部署目標預設為 `agent_engine`
- CI/CD 執行器預設為 `google_cloud_build`

### `--google-api-key`, `--api-key`, `-k` [KEY]
使用 Google AI Studio API 金鑰而不是 Vertex AI。如果提供時沒有值，則會產生一個帶有 `YOUR_API_KEY` 預留位置的 `.env` 檔案。

### `--skip-checks`
跳過 GCP 身份驗證和 Vertex AI 連線的驗證檢查。

### `--debug`
啟用偵錯記錄以進行疑難排解。

## 範例

### 快速入門

```bash
# 使用所有預設值建立 (專案：my-agent，agent：adk_base，目標：agent_engine)
uvx agent-starter-pack create -y

# 完全互動模式
uvx agent-starter-pack create

# 快速原型 (無 CI/CD，無 Terraform)
uvx agent-starter-pack create my-prototype -p -d agent_engine
```

### 基本用法

```bash
# 使用特定名稱建立新專案
uvx agent-starter-pack create my-agent-project

# 使用特定的內建 agent 建立
uvx agent-starter-pack create my-agent -a adk_base -d cloud_run
```

### 遠端範本

```bash
# 使用 ADK 範例
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack

# 使用 GitHub 儲存庫
uvx agent-starter-pack create my-agent -a https://github.com/user/my-template

# 使用帶有分支的簡寫表示法
uvx agent-starter-pack create my-agent -a github.com/user/template@develop

# 使用您現有的專案
uvx agent-starter-pack create my-agent -a local@./my-project

# 覆寫遠端範本的基礎範本
uvx agent-starter-pack create my-agent -a adk@data-science --base-template adk_live
```

### 進階設定

```bash
# 包含具有特定資料儲存的資料擷取
uvx agent-starter-pack create my-rag-agent -a adk_base -i -ds cloud_sql -d cloud_run

# 使用自訂區域和 CI/CD 建立
uvx agent-starter-pack create my-agent -a template-url --region europe-west1 --cicd-runner github_actions

# In-folder 建立 (新增到現有專案)
uvx agent-starter-pack create my-agent -a adk@data-science --in-folder

# 自訂 agent 目錄名稱
uvx agent-starter-pack create my-agent -a adk_base --agent-directory chatbot

# 跳過所有提示以進行自動化
uvx agent-starter-pack create my-agent -a template-url -y --skip-checks
```

### 輸出目錄

```bash
# 在特定目錄中建立
uvx agent-starter-pack create my-agent -o ./projects/

# 在目前目錄中使用 in-folder 建立
uvx agent-starter-pack create existing-project -a template-url --in-folder
```

## 相關指令

- [`enhance`](./enhance.md) - 將 agent 功能新增到現有專案 (自動使用 `--in-folder`)
- [`list`](./list.md) - 列出可用的範本和 agents

## 另請參閱

- [使用遠端範本](../remote-templates/using-remote-templates.md) - 使用遠端範本的完整指南
- [建立遠端範本](../remote-templates/creating-remote-templates.md) - 建立您自己的範本的指南
