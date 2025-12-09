# `setup-cicd`

`setup-cicd` 指令是一個強大的實用程式，可在單一操作中自動化部署完整的 CI/CD 基礎設施，設定您的 Google Cloud 專案和 GitHub 儲存庫。它智慧地適應您的專案設定，支援 **Google Cloud Build** 和 **GitHub Actions** 作為 CI/CD 執行器。

**⚡️ 快速開始範例：**

開始使用很簡單。從您生成的 agent 專案的根目錄執行以下指令。工具將引導您完成該過程。

您可以使用 `pip` 工作流程進行傳統設定，或使用 `uvx` 在單一指令中建立專案，無需永久安裝。

```bash [uvx]
uvx agent-starter-pack setup-cicd
```

```bash [pip]
agent-starter-pack setup-cicd
```

*（系統會提示您輸入 Staging 和 Production 專案 ID）*

或者，您可以直接將專案 ID 和其他詳細資訊作為旗標提供：

```bash
uvx agent-starter-pack setup-cicd \
  --staging-project your-staging-project-id \
  --prod-project your-prod-project-id \
  --repository-name my-awesome-agent
```


**⚠️ 重要考量：**

*   **從專案根目錄執行：** 此指令必須從您生成的 agent 專案的根目錄（包含 `pyproject.toml` 的目錄）執行。
*   **生產使用：** 此指令旨在設定生產就緒的 CI/CD 管道。但是，對於高度自訂或複雜的生產環境，您可能希望在套用之前檢查 `deployment/terraform` 中生成的 Terraform 設定。

## 先決條件

1.  **必要工具：**
    *   **`uvx` 或 `agent-starter-pack`：** 此指令是 starter pack CLI 的一部分。
    *   **Terraform：** 用於基礎設施配置。
    *   **`gh` CLI（GitHub CLI）：** 工具使用 GitHub CLI 與您的儲存庫互動。
        *   **驗證：** 您必須已驗證。執行 `gh auth login`。
        *   **必要範圍：** 您的 GitHub token 需要 **`repo`** 和 **`workflow`** 範圍才能建立儲存庫和設定 CI/CD。如果缺少這些範圍，工具將檢查並引導您。
    *   **`gcloud` CLI（Google Cloud SDK）：** 用於與 Google Cloud 互動。
        *   **驗證：** 您必須已驗證。執行 `gcloud auth application-default login`。

2.  **Google Cloud 專案：** 您至少需要兩個 Google Cloud 專案：一個用於 `staging`，一個用於 `production`。您還需要一個專案來託管 CI/CD 資源（例如 Cloud Build、Artifact Registry、Terraform 狀態）。您可以使用 `--cicd-project` 指定這個。如果省略，生產專案將用於 CI/CD 資源。

3.  **權限：** 執行此指令的使用者或服務帳戶必須對指定的 Google Cloud 專案具有 `Owner` 角色。這對於建立資源和分配 IAM 角色是必要的。

## 運作方式

`setup-cicd` 指令會自動執行以下步驟：

1.  **CI/CD 執行器檢測：** 它會檢查專案的結構以自動檢測您使用的是 **Google Cloud Build** 還是 **GitHub Actions**。
2.  **GitHub 整合：** 它會提示您建立新的私有 GitHub 儲存庫或連接到現有儲存庫。
3.  **專案 ID 確認：** 如果未將 Staging 和 Production 專案 ID 作為旗標提供，它會提示您輸入。
4.  **基礎設施設定（Terraform）：**
    *   它會設定並套用位於 `deployment/terraform` 的 Terraform 指令碼。
    *   **對於 Google Cloud Build：** 它會設定與您的 GitHub 儲存庫的 Cloud Build 連接，以互動方式或以程式設計方式（如果提供 GitHub PAT）。
    *   **對於 GitHub Actions：** 它會設定 Workload Identity Federation (WIF)，允許 GitHub Actions 在沒有服務帳戶金鑰的情況下安全地與 Google Cloud 驗證。它還會在您的 GitHub 儲存庫中建立必要的 secret 和變數。
    *   預設情況下，它使用 Google Cloud Storage (GCS) 儲存桶設定遠端 Terraform 狀態管理。使用 `--local-state` 選擇退出。
5.  **資源部署：** 它會執行 `terraform apply` 在您的 Google Cloud 專案中建立所有必要的資源。
6.  **本地 Git 設定：** 它會在本地初始化 Git 儲存庫（如有需要），並將您的 GitHub 儲存庫新增為 `origin` 遠端。

## 執行指令

```bash
uvx agent-starter-pack setup-cicd \
    [--staging-project <YOUR_STAGING_PROJECT_ID>] \
    [--prod-project <YOUR_PROD_PROJECT_ID>] \
    [--cicd-project <YOUR_CICD_PROJECT_ID>] \
    [--dev-project <YOUR_DEV_PROJECT_ID>] \
    [--region <GCP_REGION>] \
    [--repository-name <GITHUB_REPO_NAME>] \
    [--repository-owner <GITHUB_USERNAME_OR_ORG>] \
    [--local-state] \
    [--auto-approve] \
    [--debug]
```

**主要選項：**

*   `--staging-project`、`--prod-project`：**必要資訊。** 您的 staging 和生產環境的 Google Cloud 專案 ID。如果省略旗標，指令將提示您輸入這些資訊。
*   `--cicd-project`：（可選）用於託管 CI/CD 資源的專案 ID。如果省略，預設為生產專案 ID。
*   `--dev-project`：（可選）專用開發環境的專案 ID。
*   `--region`：（可選）資源的 GCP 區域（預設：`us-central1`）。
*   `--repository-name`、`--repository-owner`：（可選）您的 GitHub 儲存庫的詳細資訊。如果省略，系統會提示您。
*   `--local-state`：（可選）使用本地檔案作為 Terraform 狀態，而不是預設的 GCS 後端。
*   `--auto-approve`：（可選）跳過所有互動提示。
*   `--debug`：（可選）啟用詳細日誌記錄以進行疑難排解。

*（對於使用 Google Cloud Build 的進階程式設計使用，請透過執行 `uvx agent-starter-pack setup-cicd --help` 查看選項，如 `--github-pat`、`--github-app-installation-id` 和 `--host-connection-name`）*

## 執行指令後

要觸發新的 CI/CD 管道，您需要提交並推送您的程式碼：

```bash
git add .
git commit -m "Initial commit of agent starter pack"
git push -u origin main
```

推送後，您可以在 GitHub 儲存庫和 Google Cloud 專案中驗證已建立的資源和正在執行的管道。
