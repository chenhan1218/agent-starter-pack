# 監控與可觀測性

![monitoring_flow](../images/observability.png)

## 概述

Agent Starter Pack 提供兩個層級的可觀測性：

1. **Agent 遙測事件**（始終啟用）：用於 agent 操作的 OpenTelemetry 追蹤和 span，匯出到 **Cloud Trace**。這追蹤 agent 執行、延遲和系統指標。

2. **提示-回應日誌記錄**（可設定）：擷取 LLM 互動（提示、回應、token）的 GenAI 工具，並將其匯出到 **Google Cloud Storage** (JSONL)、**BigQuery**（外部表格）和 **Cloud Logging**（專用儲存桶）。這在**本地開發中預設為停用**，在**已部署環境中預設為啟用**。

**LangGraph 使用者注意事項**：LangGraph 範本僅支援 agent 遙測事件 (Cloud Trace)。由於 SDK 限制與串流回應，提示-回應日誌記錄不可用。

## 運作方式

### Agent 遙測事件（始終啟用）

所有 agent 範本會自動將 OpenTelemetry 追蹤和 span 匯出到 **Cloud Trace**，用於分散式追蹤、請求流程和延遲分析。

此層級的遙測始終處於啟用狀態，不需要設定。

### 提示-回應日誌記錄（可設定）

僅對於**基於 ADK 的 agent**，可以設定遙測設定（`app/app_utils/telemetry.py`）以擷取：

- **GenAI 事件擷取**：記錄模型互動、token 使用量和效能指標
- **GCS 上傳**：自動以 JSONL 格式將遙測資料上傳到專用 GCS 儲存桶
- **BigQuery 整合**：外部表格提供對遙測資料的 SQL 存取
- **Cloud Logging**：專用日誌記錄儲存桶，用於 GenAI 操作日誌，保留期為 10 年
- **資源歸因**：使用服務命名空間和版本標記事件以進行篩選

提示-回應日誌記錄**預設為隱私保護** - 僅記錄元資料（token、模型名稱、時間）。提示和回應不包含在內（`NO_CONTENT` 模式）。

### 依環境的提示-回應日誌記錄行為

| 環境 | 預設狀態 | 如何設定 |
|-------------|---------------|---------------------|
| **本地開發**（`make playground`）| ❌ **停用** | 未設定 `LOGS_BUCKET_NAME` - 請參閱[在本地開發中啟用](#enabling-prompt-response-logging-in-local-development)以啟用 |
| **Dev（Terraform 部署）** | ✅ **啟用** | Terraform 設定 `LOGS_BUCKET_NAME` 和 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT` |
| **Staging（Terraform 部署）** | ✅ **啟用** | Terraform 設定 `LOGS_BUCKET_NAME` 和 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT` |
| **生產（Terraform 部署）** | ✅ **啟用** | Terraform 設定 `LOGS_BUCKET_NAME` 和 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT` |

**要點：**
- 遙測在所有 Terraform 部署的環境（dev、staging、prod）中**自動啟用**
- 使用 `make playground` 的本地開發**預設停用**遙測
- 所有環境使用隱私保護的 `NO_CONTENT` 模式 - 僅擷取元資料
- 對於 Agent Engine 部署，平台在部署期間需要 `true`，但應用程式在執行階段覆寫為 `NO_CONTENT` 以保護隱私

## 在開發中測試提示-回應日誌記錄

部署到開發環境後，驗證提示-回應日誌記錄是否正常運作：

### 1. 部署並生成測試流量

```bash
# 部署到 dev 專案
gcloud config set project YOUR_DEV_PROJECT_ID
make deploy

# 對您的 agent 發出幾個測試請求
#（使用您的 agent 的端點 - Cloud Run URL 或 Agent Engine）
```

### 2. 驗證 GCS 上傳

檢查遙測資料是否正在寫入 GCS：

```bash
# 設定專案變數
PROJECT_ID="your-dev-project-id"
PROJECT_NAME="your-project-name"

# 列出 GCS 中的遙測檔案
gsutil ls gs://${PROJECT_ID}-${PROJECT_NAME}-logs/completions/

# 查看範例遙測檔案
gsutil cat gs://${PROJECT_ID}-${PROJECT_NAME}-logs/completions/$(gsutil ls gs://${PROJECT_ID}-${PROJECT_NAME}-logs/completions/ | head -1)
```

### 3. 驗證 Cloud Logging 儲存桶

檢查是否已建立專用的 Cloud Logging 儲存桶：

```bash
# 描述遙測日誌記錄儲存桶
gcloud logging buckets describe ${PROJECT_NAME}-genai-telemetry \
  --location=us-central1 \
  --project=${PROJECT_ID}
```

### 4. 在 BigQuery 中查詢遙測

驗證 BigQuery 可以讀取遙測資料：

```bash
# 查詢最近的完成
bq query --use_legacy_sql=false \
  "SELECT * FROM \`${PROJECT_ID}.${PROJECT_NAME}_telemetry.completions\` LIMIT 10"

# 從 Cloud Logging 查詢 GenAI 操作日誌
bq query --use_legacy_sql=false \
  "SELECT timestamp, jsonPayload FROM \`${PROJECT_ID}.${PROJECT_NAME}_genai_telemetry_logs._AllLogs\` LIMIT 10"
```

### 疑難排解

如果提示-回應日誌記錄資料未出現：

1. **檢查儲存桶權限**：確保服務帳戶對日誌儲存桶具有 `storage.objectCreator` 角色
2. **驗證環境變數**：檢查部署中是否設定了 `LOGS_BUCKET_NAME`
3. **檢查應用程式日誌**：在 Cloud Logging 中尋找遙測設定警告
4. **確認 BigQuery 表格存在**：執行 `bq ls ${PROJECT_NAME}_telemetry` 列出表格

### 儲存架構

遙測資料儲存在現有的日誌儲存桶中：
- **儲存桶**：`{project_id}-{project_name}-logs`
- **路徑**：`gs://{bucket}/genai-telemetry/`
- **格式**：換行分隔的 JSON (JSONL) 以實現高效查詢

遙測設定優雅地處理權限錯誤 - 如果儲存桶建立失敗，應用程式會繼續執行而不會阻塞，而是記錄警告。

### 查詢遙測資料

遙測資料可透過 BigQuery 存取，透過 `deployment/terraform/bigquery_external.tf` 中的 Terraform 設定：

1. **遙測檢視表**：`{project_name}_telemetry.genai_telemetry`
   - 具有已提取 JSON 欄位的扁平化檢視表，用於更輕鬆的查詢
   - 建立在直接讀取 GCS 的外部表格之上
   - 無資料重複 - 即時查詢 GCS
   - 預先提取的欄位：`service_namespace`、`model`、`input_tokens`、`output_tokens` 等。

2. **原始外部表格**：`{project_name}_telemetry.genai_telemetry_raw`
   - 直接存取原始 JSONL 資料
   - 用於自訂查詢或架構探索

3. **意見回饋資料**：可以從 Cloud Logging 中的 `_AllLogs` 查詢意見回饋日誌
   - 篩選器：`jsonPayload.log_type="feedback"`

### 範例查詢

**查詢最近的遙測事件：**
```sql
SELECT
  timestamp,
  service_namespace,
  service_version,
  model,
  operation_name,
  input_tokens,
  output_tokens
FROM `{project_id}.{project_name}_telemetry.genai_telemetry`
WHERE timestamp > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
ORDER BY timestamp DESC
LIMIT 100;
```

**依模型分析 token 使用量：**
```sql
SELECT
  model,
  service_namespace,
  COUNT(*) as request_count,
  SUM(input_tokens) as total_input_tokens,
  SUM(output_tokens) as total_output_tokens,
  AVG(input_tokens) as avg_input_tokens,
  AVG(output_tokens) as avg_output_tokens
FROM `{project_id}.{project_name}_telemetry.genai_telemetry`
WHERE timestamp > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)
  AND input_tokens IS NOT NULL
GROUP BY model, service_namespace
ORDER BY total_input_tokens DESC;
```

**依版本追蹤請求：**
```sql
SELECT
  service_version,
  DATE(timestamp) as date,
  COUNT(*) as request_count,
  SUM(input_tokens + output_tokens) as total_tokens
FROM `{project_id}.{project_name}_telemetry.genai_telemetry`
WHERE timestamp > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
GROUP BY service_version, date
ORDER BY date DESC, service_version;
```

## 進階：自訂視覺化

對於需要視覺化儀表板的團隊，您可以將 BigQuery 遙測資料連接到視覺化工具，如 [Looker Studio](https://lookerstudio.google.com/)、[Data Studio](https://datastudio.google.com/) 或其他支援 BigQuery 作為資料來源的 BI 工具。

**建立自訂儀表板：**

1. 將您的 BI 工具連接到 BigQuery
2. 指向專案的 BigQuery 遙測表格：
   - `{project_id}.{project_name}_telemetry.completions` - 訊息內容和 token 資料
   - `{project_id}.{project_name}_genai_telemetry_logs._AllLogs` - GenAI 操作日誌
3. 為關鍵指標（如 token 使用量、請求量、延遲和模型效能）建立視覺化

**注意**：對於大多數使用案例，直接在 BigQuery 中查詢遙測資料（請參閱上面的範例）提供足夠的分析功能。

## 設定

提示-回應日誌記錄行為透過環境變數控制。以下部分說明如何在本地啟用提示-回應日誌記錄以及如何在已部署環境中停用它。

**注意**：Agent 遙測事件（Cloud Trace、Cloud Logging）始終啟用，不需要設定。

### 在本地開發中啟用提示-回應日誌記錄

預設情況下，`make playground` 在**沒有提示-回應日誌記錄**的情況下執行，因為未設定 GCS 儲存桶。要在本地開發期間啟用它（僅限 ADK agent）：

**選項 1：手動設定環境變數**

```bash
# 設定 GCS 儲存桶（必須存在且可存取）
export LOGS_BUCKET_NAME="gs://your-dev-project-id-your-project-name-logs"

# 使用 NO_CONTENT 模式啟用遙測（僅元資料）
export OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT="NO_CONTENT"

# 執行 playground
make playground
```

**選項 2：使用 Terraform 部署 Dev 基礎設施**

部署 dev 環境基礎設施，它會自動建立日誌儲存桶並設定所有必要的資源：

```bash
cd deployment/terraform
terraform init
terraform apply -var-file=vars/dev.tfvars
```

然後執行 `make deploy` 以部署到您的 dev 專案並啟用遙測。

**注意**：提示-回應日誌記錄需要：
1. 基於 ADK 的 agent 範本（不適用於 LangGraph）
2. 有效的 GCS 儲存桶（`LOGS_BUCKET_NAME`）
3. 服務帳戶寫入儲存桶的適當權限
4. `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` 設定為 `NO_CONTENT` 或 `true`

### 在已部署環境中停用提示-回應日誌記錄

透過 Terraform 部署時（dev、staging、prod），提示-回應日誌記錄**預設為啟用**。要停用它：

**對於 Cloud Run 部署**

更新 Terraform 設定以將環境變數設定為 `false`：

1. 編輯部署的 `deployment/terraform/[dev/]service.tf`：
   ```hcl
   env {
     name  = "OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT"
     value = "false"  # 從 "NO_CONTENT" 變更
   }
   ```

2. 套用變更：
   ```bash
   cd deployment/terraform
   terraform apply -var-file=vars/[dev/staging/prod].tfvars
   ```

**或者**，直接透過 gcloud 更新（暫時變更，在下次 Terraform apply 時恢復）：
```bash
gcloud run services update YOUR_SERVICE_NAME \
  --update-env-vars OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false \
  --region=YOUR_REGION \
  --project=YOUR_PROJECT_ID
```

**對於 Agent Engine 部署**

修改部署指令碼或環境變數：

1. 編輯 `app_utils/deploy.py` 以移除或修改遙測環境變數：
   ```python
   # 移除或設定為 "false"
   env_vars["OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT"] = "false"
   ```

2. 重新部署：
   ```bash
   make deploy
   ```

### 環境變數參考

這些變數**僅控制提示-回應日誌記錄**（ADK agent）。Agent 遙測事件始終啟用。

| 變數 | 值 | 目的 |
|----------|--------|---------|
| `LOGS_BUCKET_NAME` | GCS 儲存桶路徑（例如 `gs://project-logs`）| 提示-回應日誌記錄所需。如果未設定，則停用日誌記錄。由 Terraform 自動設定。|
| `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` | `false`、`NO_CONTENT`、`true` | 控制提示-回應日誌記錄狀態和內容擷取：<br>• `false`：日誌記錄停用<br>• `NO_CONTENT`：啟用，僅元資料（預設）<br>• `true`：啟用並包含完整內容（不建議）|
| `GENAI_TELEMETRY_PATH` | 儲存桶內的路徑（預設：`completions`）| 可選：覆寫提示-回應日誌的上傳路徑 |

### 自動設定的變數

以下環境變數由遙測設定自動設定：

- `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=true`
- `OTEL_INSTRUMENTATION_GENAI_UPLOAD_FORMAT=jsonl`
- `OTEL_INSTRUMENTATION_GENAI_COMPLETION_HOOK=upload`
- `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental`
- `OTEL_RESOURCE_ATTRIBUTES=service.namespace={project_name},service.version={commit_sha}`
- `OTEL_INSTRUMENTATION_GENAI_UPLOAD_BASE_PATH=gs://{bucket}/{path}`

## 免責聲明

**注意**：範本化的 agent 旨在在您的 Google Cloud 專案中啟用*您的*使用案例可觀測性。Google Cloud 不會記錄、監控或以其他方式存取從已部署資源生成的任何資料。如需更多詳細資訊，請參閱 [Google Cloud 服務條款](https://cloud.google.com/terms/service-terms)。
