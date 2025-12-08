# 範本設定參考

本文件提供範本設定選項的詳細參考。

## 設定檔

- **內建範本**：使用 `templateconfig.yaml` 檔案
- **遠端範本**：在 `pyproject.toml` 的 `[tool.agent-starter-pack.settings]` 區段下進行設定

兩種範本的設定欄位是相同的。

## 頂層欄位

| 欄位 | 類型 | 必要 | 描述 |
| --- | --- | --- | --- |
| `base_template` | string | 是 (僅適用於遠端 agents) | 遠端範本將繼承的內建 agent 名稱 (例如 `adk_base`, `agentic_rag`)。 |
| `name` | string | 是 | 您的範本顯示名稱，會顯示在 `list` 指令中。 |
| `description` | string | 是 | 您的範本簡短描述，也會顯示在 `list` 指令中。 |
| `example_question` | string | 否 | 將包含在產生的專案 `README.md` 中的範例問題或提示。 |
| `settings` | object | 否 | 包含範本詳細設定的巢狀物件。請參閱下方的 `settings` 區段。 |

## `settings` 物件

此物件包含控制產生的專案功能和行為的欄位。

| 欄位 | 類型 | 描述 |
| --- | --- | --- |
| `deployment_targets` | list(string) | 您的範本支援的部署目標清單。選項：`agent_engine`, `cloud_run`。 |
| `tags` | list(string) | 用於分類的標籤清單。`adk` 標籤可啟用與 Agent Development Kit 的特殊整合。 |
| `frontend_type` | string | 指定要使用的前端。範例：`adk_live_react`, `inspector`。預設為 `None` (無前端)。 |
| `agent_directory` | string | 將放置 agent 程式碼的目錄名稱。預設為 `app`。可由 CLI `--agent-directory` 參數覆寫。 |
| `requires_data_ingestion` | boolean | 如果為 `true`，將提示使用者設定資料儲存。 |
| `requires_session` | boolean | 如果為 `true`，當使用 `cloud_run` 目標時，將提示使用者選擇會話儲存類型 (例如 `cloud_sql`)。 |
| `interactive_command` | string | 在建立 agent 程式碼後，用於啟動 agent 的 `make` 指令 (例如 `make playground`, `make dev`)。預設為 `playground`。 |
| `extra_dependencies` | list(string) | **注意：** 遠端範本會忽略此欄位。它由入門套件的內建範本在內部使用。您的 `pyproject.toml` 是依賴項的唯一真實來源。 |
