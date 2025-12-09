# 部署

此 starter pack 使用強大、生產就緒的部署策略，結合 **Terraform** 用於基礎設施即程式碼，以及 CI/CD 管道用於自動化建置、測試和部署。您可以在 **Google Cloud Build** 和 **GitHub Actions** 之間選擇作為您的 CI/CD 執行器。

建議使用 `agent-starter-pack setup-cicd` 指令來部署您的 agent，它會自動化整個過程。

## 部署工作流程

CI/CD 管道是根據安全可靠地部署應用程式的最佳實務設計的。

![Deployment Workflow](https://storage.googleapis.com/github-repo/generative-ai/sample-apps/e2e-gen-ai-app-starter-pack/deployment_workflow.png)

**說明：**

1. **CI 管道**（例如 `.github/workflows/pr_checks.yaml` 或 `.cloudbuild/pr_checks.yaml`）：
   - 在 pull request 建立/更新時觸發。
   - 執行單元和整合測試以確保程式碼品質。

2. **Staging CD 管道**（例如 `.github/workflows/staging.yaml` 或 `.cloudbuild/staging.yaml`）：
   - 在合併到 `main` 分支時觸發。
   - 建置應用程式容器並推送到 Artifact Registry。
   - 將新版本部署到 **staging 環境**。
   - 對 staging 環境執行自動化負載測試。

3. **生產部署**（例如 `.github/workflows/deploy-to-prod.yaml` 或 `.cloudbuild/deploy-to-prod.yaml`）：
   - 在成功的 staging 部署後觸發。
   - 在進入生產環境之前需要**手動核准**。
   - 將在 staging 中測試過的相同容器映像部署到**生產環境**。

## 開發環境部署

如果您想在不設定完整 CI/CD 管道的情況下部署獨立的開發環境，可以使用 `make setup-dev-env` 指令。

1. **設定您的 Dev 專案：**
   ```bash
   gcloud config set project <your-dev-project-id>
   ```

2. **部署 Dev 基礎設施：**
   此指令會執行 `deployment/terraform/dev` 中的 Terraform 設定以配置開發環境。
   ```bash
   make setup-dev-env
   ```

3. **部署應用程式：**
   一旦基礎設施準備就緒，將您的 agent 部署到 dev 環境。
   ```bash
   make deploy
   ```

## 使用 `setup-cicd` 自動化部署

要使用單一指令簡化整個 CI/CD 管道和基礎設施的部署，請從您生成的專案根目錄使用 `setup-cicd` 指令。

```bash
uvx agent-starter-pack setup-cicd
```

此指令處理所有必要的步驟：
- **基礎設施配置**：使用 Terraform 在您的 staging 和生產 Google Cloud 專案中建立和設定必要的資源。
- **CI/CD 設定**：使用您選擇的執行器（Google Cloud Build 或 GitHub Actions）設定完整的 CI/CD 管道，包括 pull request 和合併到 main 分支的觸發器。
- **儲存庫連接**：將您的 GitHub 儲存庫連接到 CI/CD 提供者。

如需指令及其選項的完整指南，請參閱 [**`setup-cicd` CLI 參考**](../cli/setup_cicd.html)。

## 必要變數

部署使用需要為您的環境設定的 Terraform 變數。這些定義在 `agent-starter-pack/base_template/deployment/terraform/variables.tf` 中：

### 核心設定
- **`project_name`**：資源命名的基本名稱（預設：從 cookiecutter 自動生成）
- **`prod_project_id`**：用於生產部署的 Google Cloud Project ID
- **`staging_project_id`**：用於 staging 部署的 Google Cloud Project ID
- **`cicd_runner_project_id`**：執行 CI/CD 管道的 Google Cloud Project ID
- **`region`**：資源的 Google Cloud 區域（預設：`us-central1`）

### 儲存庫連接
- **`repository_name`**：您的 GitHub 儲存庫名稱
- **`repository_owner`**：GitHub 使用者名稱或組織名稱
- **`host_connection_name`**：Cloud Build 連接名稱（預設：自動生成）

### 服務帳戶權限
- **`cloud_run_app_roles`** / **`agentengine_sa_roles`**：應用程式服務帳戶的角色
- **`cicd_roles`**：CI/CD 執行器服務帳戶的角色
- **`cicd_sa_deployment_required_roles`**：staging/prod 專案的部署角色

### CI/CD 提供者特定
對於 **Cloud Build**：
- **`github_app_installation_id`**：GitHub App Installation ID
- **`github_pat`** / **`github_pat_secret_id`**：GitHub Personal Access Token
- **`create_cb_connection`**：是否建立新的 Cloud Build 連接

對於 **GitHub Actions**：
- **`create_repository`**：儲存庫是否已存在

### 資料擷取（可選）
如果啟用資料擷取：
- **`pipeline_cron_schedule`**：自動擷取的 Cron 排程（預設：每週）
- **`pipelines_roles`**：Vertex AI Pipelines 服務帳戶的角色

### Vector Search 設定（可選）
如果使用 Vertex AI Vector Search：
- **`vector_search_embedding_size`**：嵌入維度（預設：768）
- **`vector_search_approximate_neighbors_count`**：要回傳的鄰居數（預設：150）
- **`vector_search_min/max_replica_count`**：擴展設定
- **`vector_search_shard_size`**：分片大小（預設：SHARD_SIZE_SMALL）
- **`vector_search_machine_type`**：實例類型（預設：e2-standard-2）

### 日誌記錄設定
- **`telemetry_logs_filter`**：遙測資料的日誌篩選器
- **`feedback_logs_filter`**：意見回饋資料的日誌篩選器

### 端到端示範影片

<a href="https://storage.googleapis.com/github-repo/generative-ai/sample-apps/e2e-gen-ai-app-starter-pack/template_deployment_demo.mp4">
  <img src="https://storage.googleapis.com/github-repo/generative-ai/sample-apps/e2e-gen-ai-app-starter-pack/preview_video.png" alt="Watch the video" width="300"/>
</a>
