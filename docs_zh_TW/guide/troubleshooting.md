# 疑難排解

本指南協助解決 Agent Starter Pack 的常見問題。

## 驗證問題

如需有關 Vertex AI 驗證的詳細資訊，請造訪[官方文件](https://cloud.google.com/vertex-ai/docs/authentication)。

### "找不到憑證" 或 "找不到專案" 錯誤

**問題**：Vertex AI 缺少憑證錯誤。

**解決方案**：

1.  登入 Google Cloud：`gcloud auth login --update-adc`
2.  設定正確的專案：
    ```bash
    gcloud config set project YOUR_PROJECT_ID
    gcloud auth application-default set-quota-project YOUR_PROJECT_ID
    ```

### Vertex AI API 未啟用

**問題**：因為專案中未啟用 Vertex AI API，操作失敗。

**解決方案**：

1. 啟用 Vertex AI API：
   ```bash
   gcloud services enable aiplatform.googleapis.com
   ```

2. 驗證 API 是否已啟用：
   ```bash
   gcloud services list --filter=aiplatform.googleapis.com
   ```

### 權限拒絕錯誤
**問題**：Google Cloud API 出現「權限拒絕」錯誤。

**解決方案**：確保您的使用者或服務帳戶具有必要的 IAM 角色。例如，對於 Vertex AI，您通常需要 `roles/aiplatform.user`。使用 `gcloud projects add-iam-policy-binding` 指令或 Cloud Console 授予角色。

### 找不到指令：agent-starter-pack

**問題**：安裝後出現「找不到指令」錯誤。

**解決方案**：

1. 驗證安裝：
   ```bash
   pip list | grep agent-starter-pack
   ```
2. 檢查 PATH：
   ```bash
   echo $PATH
   ```
3. 如有需要，重新安裝：
   ```bash
   pip install --user agent-starter-pack
   ```
4. 對於 pipx：
   ```bash
   pipx ensurepath
   source ~/.bashrc  # 或 ~/.zshrc
   ```

## 專案建立問題

### 專案建立失敗

**問題**：`agent-starter-pack create` 失敗。

**解決方案**：

1.  **檢查錯誤訊息**：檢查輸出以尋找線索。
2.  **寫入權限**：確保對目錄有寫入權限。
3.  **專案名稱**：僅使用小寫字母、數字和連字號。
4.  **除錯模式**：考慮使用除錯模式以取得更詳細的錯誤資訊：
    ```bash
    agent-starter-pack create my-project-name --debug
    ```

### Agent Engine 問題

請考慮利用[公開產品文件](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/troubleshooting/set-up)

## 取得更多協助

如果問題持續存在：

1.  **檢查 GitHub Issues**：在 `agent-starter-pack` Github 儲存庫中搜尋現有的 Github issues。
2.  **提交新 Issue**：提供：

    *   問題說明。
    *   重現步驟。
    *   錯誤訊息（最好使用 `--debug` 旗標執行以取得詳細日誌）。
    *   環境：作業系統、Python 版本、`agent-starter-pack` 版本、安裝方法、shell。
