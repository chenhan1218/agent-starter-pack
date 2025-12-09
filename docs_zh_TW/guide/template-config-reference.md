# 範本設定參考

本文件提供範本設定選項的詳細參考。

## 設定檔

- **內建範本**：使用 `templateconfig.yaml` 檔案
- **遠端範本**：在 `pyproject.toml` 的 `[tool.agent-starter-pack.settings]` 部分設定

兩種類型的範本的設定欄位相同。

## 頂層欄位

| 欄位               | 類型   | 必要 | 說明                                                                                             |
| ------------------- | ------ | -------- | ------------------------------------------------------------------------------------------------------- |
| `base_template`     | string | 是（僅適用於遠端 agent）      | 遠端範本將繼承的內建 agent 名稱（例如 `adk_base`、`agentic_rag`）。 |
| `name`              | string | 是      | 您的範本顯示名稱，顯示在 `list` 指令中。                                         |
| `description`       | string | 是      | 您的範本的簡要說明，也顯示在 `list` 指令中。                                 |
| `example_question`  | string | 否       | 將包含在生成的專案 `README.md` 中的範例問題或提示。             |
| `settings`          | object | 否       | 包含範本詳細設定的巢狀物件。請參閱下面的 `settings` 部分。       |

## `settings` 物件

此物件包含控制生成專案功能和行為的欄位。

| 欄位                       | 類型           | 說明                                                                                                                                 |
| --------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `deployment_targets`        | list(string)   | 您的範本支援的部署目標清單。選項：`agent_engine`、`cloud_run`。                                                  |
| `tags`                      | list(string)   | 用於分類的標籤清單。`adk` 標籤啟用與 Agent Development Kit 的特殊整合。                                 |
| `frontend_type`             | string         | 指定要使用的前端。範例：`adk_live_react`、`inspector`。預設為 `None`（無前端）。                                    |
| `agent_directory`           | string         | agent 程式碼放置的目錄名稱。預設為 `app`。可以被 CLI `--agent-directory` 參數覆寫。    |
| `requires_data_ingestion`   | boolean        | 如果為 `true`，將提示使用者設定資料儲存。                                                                              |
| `requires_session`          | boolean        | 如果為 `true`，將在使用 `cloud_run` 目標時提示使用者選擇 session 儲存類型（例如 `cloud_sql`）。                    |
| `interactive_command`       | string         | 建立 agent 程式碼後要執行的 `make` 指令（例如 `make playground`、`make dev`）。預設為 `playground`。 |
| `extra_dependencies`        | list(string)   | **注意**：遠端範本會忽略此欄位。它由 starter pack 的內建範本在內部使用。您的 `pyproject.toml` 是相依性的唯一真實來源。 |
