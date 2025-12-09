# 開發指南

本指南引導您完成建立、開發、部署和監控 agent 專案的整個生命週期。

::: tip 我們的理念：「自帶 Agent」
此 starter pack 提供 UI、基礎設施、部署和監控的腳手架。您專注於建立獨特的 agent 邏輯，我們處理其餘部分。
:::

::: details 建立您的專案
您可以使用 `pip` 工作流程進行傳統設定，或使用 `uvx` 在單一指令中建立專案，無需永久安裝。

::: code-group
```bash [pip]
# 1. 建立並啟動虛擬環境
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

導航到您的新專案以開始開發。

```bash
cd my-awesome-agent
```

在其中，您會找到完整的專案結構：

*   `app/`：後端 agent 程式碼（提示、工具、商業邏輯）。目錄名稱可透過 `--agent-directory` 參數設定。
*   `.cloudbuild/`：Google Cloud Build 的 CI/CD 管道設定（如果您選擇 Cloud Build 作為 CI/CD 執行器）。
*   `.github/`：GitHub Actions 的 CI/CD 管道設定（如果您選擇 GitHub Actions 作為 CI/CD 執行器）。
*   `deployment/`：Terraform 基礎設施即程式碼檔案。
*   `tests/`：單元、整合和負載測試。
*   `notebooks/`：用於原型設計和評估的 Jupyter notebook。
*   `frontend/`：（如適用）與 agent 互動的 Web UI。
*   `README.md`：**您所選範本的專案特定說明。**
*   `GEMINI.md`：使用此檔案與 AI 工具（如 [Gemini CLI](https://github.com/google-gemini/gemini-cli)）來詢問有關範本、ADK 概念或專案結構的問題。

您的開發迴圈將如下所示：

1.  **原型設計**：使用 `notebooks/` 中的 notebook 快速試驗 agent 的核心邏輯。這非常適合在整合之前嘗試新提示或工具。
2.  **整合**：編輯 `app/agent.py` 和 agent 目錄（通常是 `app/`，但可設定）中的其他檔案，將您的新邏輯整合到主應用程式中。
3.  **測試**：執行互動式 UI playground 來測試您的變更。它具有熱重載、聊天歷史記錄和使用者意見回饋功能。

```bash
# 安裝相依性並啟動本地 playground
make install && make playground
```

::: tip 使用 uv 進行套件管理
使用 `uv add <package>` 新增相依性，使用 `uv remove <package>` 移除相依性。
:::
> 注意：`make playground` 啟動的特定 UI playground 取決於您在建立期間選擇的 agent 範本。

## 2. 部署到雲端

一旦您對本地測試感到滿意，就可以將 agent 部署到 Google Cloud。該過程涉及兩個主要階段：首先，部署到實際開發環境以進行快速迭代；其次，為 staging 和生產環境設定正式的 CI/CD 管道。

*所有 `make` 指令都應從 agent 專案的根目錄（`my-awesome-agent`）執行。*

### 階段 1：部署到雲端開發環境

此初始階段用於在雲端配置非生產環境以進行遠端測試和迭代。

**i. 設定 Google Cloud 專案**

設定 `gcloud` 以瞄準您的開發專案。
```bash
# 將 YOUR_DEV_PROJECT_ID 替換為您實際的 Google Cloud Project ID
gcloud config set project YOUR_DEV_PROJECT_ID
```

**ii. 配置雲端資源**

此指令使用 Terraform 為您的 dev 環境設定必要的雲端資源。

::: tip 可選步驟
建議執行此步驟以建立與生產環境緊密相似的開發環境（包括專用服務帳戶和 IAM 權限）。但是，對於簡單的部署，如果您擁有足夠的權限，則可以考慮此步驟為可選，並直接繼續部署後端。
:::

```bash
make setup-dev-env
```

**iii. 部署 Agent 後端**

建置並將 agent 的後端部署到 dev 環境。
```bash
make deploy
```

### 階段 2：使用 CI/CD 設定生產路徑

一旦您在開發環境中改進了 agent，下一階段是設定完全自動化的 CI/CD 管道，以透過 staging 無縫部署到生產環境。

#### 選項 1：自動化 CI/CD 設定

從 agent 專案的根目錄（`my-awesome-agent`）執行：
```bash
agent-starter-pack setup-cicd
```
這個單一指令處理所有事情：
- 建立 GitHub 儲存庫。
- 將其連接到您選擇的 CI/CD 提供者（Google Cloud Build 或 GitHub Actions）。
- 使用 Terraform 為您的 **staging 和生產環境**配置所有必要的基礎設施。
- 設定部署觸發器。

如需詳細的逐步說明，請參閱 [**`setup-cicd` CLI 參考**](../cli/setup_cicd)。

#### 選項 2：手動 CI/CD 設定

如需完全控制或與其他 Git 提供者一起使用，請參閱[手動部署設定指南](./deployment.md)。

#### 觸發您的第一次部署

CI/CD 設定完成後，提交並推送您的程式碼以觸發管道。這將首先將您的 agent 部署到 staging 環境。
```bash
git add -A
git config --global user.email "you@example.com" # 如果尚未設定
git config --global user.name "Your Name"     # 如果尚未設定
git commit -m "Initial commit of agent code"
git push --set-upstream origin main
```


## 3. 監控您已部署的 Agent

使用整合的可觀測性工具追蹤 agent 的效能。OpenTelemetry GenAI 工具會自動擷取遙測資料並將其匯出到 Google Cloud 服務。

*   **BigQuery**：查詢遙測資料，包括 token 使用量、模型互動和效能指標。資料透過外部表格和連結資料集自動提供。
*   **Cloud Logging**：在具有 10 年保留期的專用 Cloud Logging 儲存桶中查看 GenAI 操作日誌和使用者意見回饋。
*   **Cloud Trace**：檢查請求流程並分析 GenAI 操作的延遲：`https://console.cloud.google.com/traces/list?project=YOUR_PROJECT_ID`
*   **視覺化**（可選）：將您的 BigQuery 資料連接到 BI 工具以建立自訂儀表板。

➡️ 如需完整的設定說明、範例查詢和在 dev 中測試，請參閱[可觀測性指南](./observability.md)。

## 4. 進階自訂

進一步自訂 starter pack 以滿足您的特定需求。

*   **RAG 資料擷取**：對於檢索增強生成（RAG）agent，設定資料管道以處理您的資訊並將嵌入載入 Vertex AI Search 或 Vector Search。
    ➡️ 請參閱[資料擷取指南](./data-ingestion.md)。
*   **自訂 Terraform**：修改 `deployment/terraform/` 中的 Terraform 設定以滿足獨特的基礎設施需求。
    ➡️ 請參閱[部署指南](./deployment.md)。
*   **CI/CD 管道**：CI/CD 工作流程定義位於 `.github/workflows` 或 `.cloudbuild` 目錄中。您可以自訂這些 YAML 檔案以新增步驟、變更觸發器或修改部署邏輯。
