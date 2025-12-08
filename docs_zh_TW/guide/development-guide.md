# 開發指南

本指南將引導您完成建立、開發、部署和監控您的 agent 專案的整個生命週期。

::: tip 我們的理念：「自備 Agent」
此入門套件提供了 UI、基礎設施、部署和監控的鷹架。您專注於建立您獨特的 agent 邏輯，其餘的由我們處理。
:::

::: details 建立您的專案
您可以使用 `pip` 工作流程進行傳統設定，或使用 `uvx` 在單一指令中建立專案，無需永久安裝。

::: code-group
```bash [pip]
# 1. 建立並啟用虛擬環境
python -m venv .venv
source .venv/bin/activate

# 2. 安裝套件
pip install agent-starter-pack

# 3. 執行 create 指令
agent-starter-pack create my-awesome-agent
```

```bash [⚡ uvx]
# 這個單一指令會下載並執行最新版本
uvx agent-starter-pack create my-awesome-agent
```
:::

## 1. 本地開發與迭代

進入您的新專案以開始開發。

```bash
cd my-awesome-agent
```

在裡面，您會找到一個完整的專案結構：

*   `app/`: 後端 agent 程式碼（提示、工具、業務邏輯）。目錄名稱可透過 `--agent-directory` 參數設定。
*   `.cloudbuild/`: Google Cloud Build 的 CI/CD 管線設定（如果您選擇 Cloud Build 作為 CI/CD 執行器）。
*   `.github/`: GitHub Actions 的 CI/CD 管線設定（如果您選擇 GitHub Actions 作為 CI/CD 執行器）。
*   `deployment/`: Terraform 基礎設施即程式碼檔案。
*   `tests/`: 單元、整合和負載測試。
*   `notebooks/`: 用於原型設計和評估的 Jupyter notebooks。
*   `frontend/`: (如果適用) 用於與您的 agent 互動的 Web UI。
*   `README.md`: **針對您所選範本的專案特定說明。**
*   `GEMINI.md`: 將此檔案與 AI 工具（如 [Gemini CLI](https://github.com/google-gemini/gemini-cli)）一起使用，以詢問有關範本、ADK 概念或專案結構的問題。

您的開發循環將如下所示：

1.  **原型設計：** 使用 `notebooks/` 中的 notebooks 快速實驗您的 agent 核心邏輯。這非常適合在整合之前嘗試新的提示或工具。
2.  **整合：** 編輯 `app/agent.py` 和 agent 目錄（通常是 `app/`，但可設定）中的其他檔案，將您的新邏輯整合到主應用程式中。
3.  **測試：** 執行互動式 UI 遊樂場以測試您的變更。它具有熱重載、聊天記錄和使用者回饋功能。

```bash
# 安裝依賴項並啟動本地遊樂場
make install && make playground
```

::: tip 使用 uv 進行套件管理
使用 `uv add <package>` 新增新的依賴項，並使用 `uv remove <package>` 移除它們。
:::
> 注意：`make playground` 啟動的特定 UI 遊樂場取決於您在建立時選擇的 agent 範本。

## 2. 部署到雲端

一旦您對本地測試感到滿意，就可以將您的 agent 部署到 Google Cloud。該過程涉及兩個主要階段：首先，部署到一個動手開發環境以進行快速迭代；其次，為 staging 和 production 設定一個正式的 CI/CD 管線。

*所有 `make` 指令都應從您的 agent 專案的根目錄（`my-awesome-agent`）執行。*

### 階段 1：部署到雲端開發環境

此初始階段用於在雲端中佈建一個非生產環境，以進行遠端測試和迭代。

**i. 設定 Google Cloud 專案**

設定 `gcloud` 以您的開發專案為目標。
```bash
# 將 YOUR_DEV_PROJECT_ID 替換為您實際的 Google Cloud 專案 ID
gcloud config set project YOUR_DEV_PROJECT_ID
```

**ii. 佈建雲端資源**

此指令使用 Terraform 為您的開發環境設定必要的雲端資源。

::: tip 可選步驟
建議執行此步驟以建立一個與生產環境非常相似的開發環境（包括專用的服務帳戶和 IAM 權限）。但是，對於簡單的部署，如果您有足夠的權限，可以將此步驟視為可選，並直接部署後端。
:::

```bash
make setup-dev-env
```

**iii. 部署 Agent 後端**

建置並將您的 agent 後端部署到開發環境。
```bash
make deploy
```

### 階段 2：使用 CI/CD 設定通往生產的路徑

一旦您在開發環境中完善了您的 agent，下一階段就是設定一個完全自動化的 CI/CD 管線，以便無縫地通過 staging 部署到 production。

#### 選項 1：自動化 CI/CD 設定

從您的 agent 專案的根目錄（`my-awesome-agent`）執行：
```bash
agent-starter-pack setup-cicd
```
這個單一指令處理所有事情：
- 建立一個 GitHub 儲存庫。
- 將其連接到您選擇的 CI/CD 提供者（Google Cloud Build 或 GitHub Actions）。
- 使用 Terraform 為您的 **staging 和 production 環境** 佈建所有必要的基礎設施。
- 設定部署觸發器。

有關詳細的逐步解說，請參閱 [**`setup-cicd` CLI 參考**](../cli/setup_cicd)。

#### 選項 2：手動 CI/CD 設定

若要完全控制或與其他 Git 提供者一起使用，請參閱[手動部署設定指南](./deployment.md)。

#### 觸發您的第一次部署

CI/CD 設定完成後，提交並推送您的程式碼以觸發管線。這將首先將您的 agent 部署到 staging 環境。
```bash
git add -A
git config --global user.email "you@example.com" # 如果尚未設定
git config --global user.name "Your Name"     # 如果尚未設定
git commit -m "Initial commit of agent code"
git push --set-upstream origin main
```


## 3. 監控您已部署的 Agent

使用整合的可觀測性工具追蹤您的 agent 的效能。OpenTelemetry GenAI 檢測會自動擷取遙測資料並將其匯出到 Google Cloud 服務。

*   **BigQuery**：查詢遙測資料，包括權杖使用量、模型互動和效能指標。資料可透過外部表格和連結的資料集自動取得。
*   **Cloud Logging**：在專用的 Cloud Logging 儲存貯體中檢視 GenAI 操作日誌和使用者回饋，保留期限為 10 年。
*   **Cloud Trace**：在以下位置檢查請求流程並分析 GenAI 操作的延遲：`https://console.cloud.google.com/traces/list?project=YOUR_PROJECT_ID`
*   **視覺化** (可選)：將您的 BigQuery 資料連接到 BI 工具以建立自訂儀表板。

➡️ 有關完整的設定說明、範例查詢和在開發中進行測試，請參閱[可觀測性指南](./observability.md)。

## 4. 進階客製化

進一步客製化入門套件以滿足您的特定需求。

*   **RAG 資料擷取**：對於檢索增強生成 (RAG) agents，設定資料管線以處理您的資訊並將嵌入載入到 Vertex AI Search 或 Vector Search 中。
    ➡️ 請參閱[資料擷取指南](./data-ingestion.md)。
*   **自訂 Terraform**：修改 `deployment/terraform/` 中的 Terraform 設定以滿足獨特的基礎設施需求。
    ➡️ 請參閱[部署指南](./deployment.md)。
*   **CI/CD 管線**：CI/CD 工作流程定義位於 `.github/workflows` 或 `.cloudbuild` 目錄中。您可以客製化這些 YAML 檔案以新增新步驟、變更觸發器或修改部署邏輯。
