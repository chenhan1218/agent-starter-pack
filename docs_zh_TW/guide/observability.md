# 監控與可觀測性

![monitoring_flow](../images/observability.png)

## 總覽

Agent Starter Pack 提供兩個層級的可觀測性：

1. **Agent 遙測事件** (始終啟用)：用於 agent 操作的 OpenTelemetry 追蹤和跨度，匯出至 **Cloud Trace**。這會追蹤 agent 的執行、延遲和系統指標。

2. **提示-回應記錄** (可設定)：擷取 LLM 互動 (提示、回應、權杖) 的 GenAI 檢測，並將其匯出至 **Google Cloud Storage** (JSONL)、**BigQuery** (外部表格) 和 **Cloud Logging** (專用儲存桶)。在**本機開發中預設為停用**，在**已部署的環境中預設為啟用**。

**LangGraph 使用者注意事項**：LangGraph 範本僅支援 agent 遙測事件 (Cloud Trace)。由於 SDK 對於串流回應的限制，提示-回應記錄功能無法使用。

## 運作方式

### Agent 遙測事件 (始終啟用)

所有 agent 範本都會自動將 OpenTelemetry 追蹤和跨度匯出至 **Cloud Trace**，以進行分散式追蹤、請求流程和延遲分析。

此層級的遙測始終處於啟用狀態，無需設定。

### 提示-回應記錄 (可設定)

僅對於 **基於 ADK 的 agents**，可以設定遙測設定 (`app/app_utils/telemetry.py`) 來擷取：

- **GenAI 事件擷取**：記錄模型互動、權杖使用量和效能指標
- **GCS 上傳**：自動將遙測資料以 JSONL 格式上傳至專用的 GCS 儲存桶
- **BigQuery 整合**：外部表格提供對遙測資料的 SQL 存取
- **Cloud Logging**：專用的記錄儲存桶，為 GenAI 操作日誌提供 10 年的保留期
- **資源歸因**：使用服務命名空間和版本標記事件以進行篩選

提示-回應記錄**預設保護隱私** - 僅記錄中繼資料 (權杖、模型名稱、時間)。不包含提示和回應 (`NO_CONTENT` 模式)。

### 各環境的提示-回應記錄行為

| 環境 | 預設狀態 | 設定方式 |
|-------------|---------------|---------------------|
| **本機開發** (`make playground`) | ❌ **停用** | 未設定 `LOGS_BUCKET_NAME` - 請參閱[在本機開發中啟用提示-回應記錄](#enabling-prompt-response-logging-in-local-development)以啟用 |
| **開發 (Terraform 部署)** | ✅ **啟用** | Terraform 設定 `LOGS_BUCKET_NAME` 和 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT` |
| **Staging (Terraform 部署)** | ✅ **啟用** | Terraform 設定 `LOGS_BUCKET_NAME` 和 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT` |
| **生產 (Terraform 部署)** | ✅ **啟用** | Terraform 設定 `LOGS_BUCKET_NAME` 和 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=NO_CONTENT` |

**重點：**
- 在所有透過 Terraform 部署的環境 (開發、staging、生產) 中，遙測功能**自動啟用**
- 使用 `make playground` 進行的本機開發，遙測功能**預設為停用**
- 所有環境都使用保護隱私的 `NO_CONTENT` 模式 - 僅擷取中繼資料
- 對於 Agent Engine 部署，平台在部署期間要求 `true`，但應用程式在執行階段會覆寫為 `NO_CONTENT` 以保護隱私

## 在開發中測試提示-回應記錄

部署到您的開發環境後，請驗證提示-回應記錄是否正常運作：

### 1. 部署並產生測試流量

```bash
# 部署到開發專案
gcloud config set project YOUR_DEV_PROJECT_ID
make deploy

# 向您的 agent 發出一些測試請求
# (使用您的 agent 端點 - Cloud Run URL 或 Agent Engine)
```

### 2. 驗證 GCS 上傳

檢查遙測資料是否已寫入 GCS：

```bash
# 設定您的專案變數
PROJECT_ID="your-dev-project-id"
PROJECT_NAME="your-project-name"

# 列出 GCS 中的遙測檔案
gsutil ls gs://${PROJECT_ID}-${PROJECT_NAME}-logs/completions/

# 檢視範例遙測檔案
gsutil cat gs://${PROJECT_ID}-${PROJECT_NAME}-logs/completions/$(gsutil ls gs://${PROJECT_ID}-${PROJECT_NAME}-logs/completions/ | head -1)
```

### 3. 驗證 Cloud Logging 儲存桶

檢查專用的 Cloud Logging 儲存桶是否已建立：

```bash
# 描述遙測記錄儲存桶
gcloud logging buckets describe ${PROJECT_NAME}-genai-telemetry \
  --location=us-central1 \
  --project=${PROJECT_ID}
```

### 4. 在 BigQuery 中查詢遙測資料

驗證 BigQuery 是否可以讀取遙測資料：

```bash
# 查詢最近的完成項目
bq query --use_legacy_sql=false \
  "SELECT * FROM `${PROJECT_ID}.${PROJECT_NAME}_telemetry.completions` LIMIT 10"

# 從 Cloud Logging 查詢 GenAI 操作日誌
bq query --use_legacy_sql=false \
  "SELECT timestamp, jsonPayload FROM `${PROJECT_ID}.${PROJECT_NAME}_genai_telemetry_logs._AllLogs` LIMIT 10"
```

### 疑難排解

如果未出現提示-回應記錄資料：

1. **檢查儲存桶權限**：確保服務帳戶在日誌儲存桶上具有 `storage.objectCreator` 角色
2. **驗證環境變數**：檢查您的部署中是否已設定 `LOGS_BUCKET_NAME`
3. **檢查應用程式日誌**：在 Cloud Logging 中尋找遙測設定警告
4. **確認 BigQuery 表格是否存在**：執行 `bq ls ${PROJECT_NAME}_telemetry` 以列出表格

### 儲存架構

遙測資料儲存在現有的日誌儲存桶中：
- **儲存桶**：`{project_id}-{project_name}-logs`
- **路徑**：`gs://{bucket}/genai-telemetry/`
- **格式**：換行符號分隔的 JSON (JSONL)，以便有效查詢

遙測設定會優雅地處理權限錯誤 - 如果儲存桶建立失敗，應用程式會繼續執行而不會被阻擋，而是記錄一則警告。

### 查詢遙測資料

遙測資料可透過 BigQuery 存取，該 BigQuery 是透過 `deployment/terraform/bigquery_external.tf` 中的 Terraform 設定的：

1. **遙測檢視**：`{project_name}_telemetry.genai_telemetry`
   - 扁平化檢視，包含擷取的 JSON 欄位，以便於查詢
   - 建構在直接讀取 GCS 的外部表格之上
   - 無資料重複 - 即時查詢 GCS
   - 預先擷取的欄位：`service_namespace`、`model`、`input_tokens`、`output_tokens` 等。

2. **原始外部表格**：`{project_name}_telemetry.genai_telemetry_raw`
   - 直接存取原始 JSONL 資料
   - 用於自訂查詢或架構探索

3. **回饋資料**：可以從 Cloud Logging 的 `_AllLogs` 中查詢回饋日誌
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

**依模型分析權杖使用量：**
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

對於需要視覺化儀表板的團隊，您可以將您的 BigQuery 遙測資料連接到視覺化工具，例如 [Looker Studio](https://lookerstudio.google.com/)、[Data Studio](https://datastudio.google.com/) 或其他支援 BigQuery 作為資料來源的 BI 工具。

**若要建立自訂儀表板：**

1. 將您的 BI 工具連接到 BigQuery
2. 指向您專案的 BigQuery 遙測表格：
   - `{project_id}.{project_name}_telemetry.completions` - 訊息內容和權杖資料
   - `{project_id}.{project_name}_genai_telemetry_logs._AllLogs` - GenAI 操作日誌
3. 為關鍵指標建立視覺化，例如權杖使用量、請求量、延遲和模型效能

**注意：** 對於大多數使用案例，直接在 BigQuery 中查詢遙測資料 (請參閱上述範例) 已提供足夠的分析功能。

## 設定

提示-回應記錄行為是透過環境變數控制的。以下各節說明如何在本機啟用提示-回應記錄，以及如何在已部署的環境中停用它。

**注意**：Agent 遙測事件 (Cloud Trace、Cloud Logging) 始終啟用，無需設定。

### 在本機開發中啟用提示-回應記錄

預設情況下，`make playground` 執行時**不進行提示-回應記錄**，因為未設定 GCS 儲存桶。若要在本機開發期間啟用它 (僅限 ADK agents)：

**選項 1：手動設定環境變數**

```bash
# 設定 GCS 儲存桶 (必須存在且可存取)
export LOGS_BUCKET_NAME="gs://your-dev-project-id-your-project-name-logs"

# 使用 NO_CONTENT 模式啟用遙測 (僅中繼資料)
export OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT="NO_CONTENT"

# 執行 playground
make playground
```

**選項 2：使用 Terraform 部署開發基礎設施**

部署開發環境基礎設施，這會自動建立日誌儲存桶並設定所有必要的資源：

```bash
cd deployment/terraform
terraform init
terraform apply -var-file=vars/dev.tfvars
```

然後執行 `make deploy` 以將啟用遙測功能的應用程式部署到您的開發專案。

**注意：** 提示-回應記錄需要：
1. 基於 ADK 的 agent 範本 (不適用於 LangGraph)
2. 一個有效的 GCS 儲存桶 (`LOGS_BUCKET_NAME`)
3. 服務帳戶具有寫入儲存桶的適當權限
4. `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` 設定為 `NO_CONTENT` 或 `true`

### 在已部署的環境中停用提示-回應記錄

透過 Terraform 部署時 (開發、staging、生產)，提示-回應記錄**預設為啟用**。若要停用它：

**對於 Cloud Run 部署**

更新 Terraform 設定以將環境變數設定為 `false`：

1. 編輯您部署的 `deployment/terraform/[dev/]service.tf`：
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

**或者**，直接透過 gcloud 更新 (暫時性變更，下次 Terraform 套用時會被還原)：
```bash
gcloud run services update YOUR_SERVICE_NAME \
  --update-env-vars OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=false \
  --region=YOUR_REGION \
  --project=YOUR_PROJECT_ID
```

**對於 Agent Engine 部署**

修改部署腳本或環境變數：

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

這些變數僅控制**提示-回應記錄** (ADK agents)。Agent 遙測事件始終啟用。

| 變數 | 值 | 用途 |
|----------|--------|---------|
| `LOGS_BUCKET_NAME` | GCS 儲存桶路徑 (例如 `gs://project-logs`) | 提示-回應記錄所需。如果未設定，則停用記錄。由 Terraform 自動設定。 |
| `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` | `false`, `NO_CONTENT`, `true` | 控制提示-回應記錄狀態和內容擷取：<br>• `false`：停用記錄<br>• `NO_CONTENT`：啟用，僅中繼資料 (預設)<br>• `true`：啟用並包含完整內容 (不建議) |
| `GENAI_TELEMETRY_PATH` | 儲存桶內的路徑 (預設：`completions`) | 可選：覆寫提示-回應日誌的上傳路徑 |

### 自動設定的變數

以下環境變數由遙測設定自動設定：

- `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY=true`
- `OTEL_INSTRUMENTATION_GENAI_UPLOAD_FORMAT=jsonl`
- `OTEL_INSTRUMENTATION_GENAI_COMPLETION_HOOK=upload`
- `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental`
- `OTEL_RESOURCE_ATTRIBUTES=service.namespace={project_name},service.version={commit_sha}`
- `OTEL_INSTRUMENTATION_GENAI_UPLOAD_BASE_PATH=gs://{bucket}/{path}`

## 免責聲明

**注意：** 範本化的 agents 旨在讓您能夠在您的 Google Cloud 專案中觀察*您的*使用案例。Google Cloud 不會記錄、監控或以其他方式存取從已部署資源產生的任何資料。有關更多詳細資訊，請參閱 [Google Cloud 服務條款](https://cloud.google.com/terms/service-terms)。
