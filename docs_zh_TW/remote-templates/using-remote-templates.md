# 使用遠端範本

遠端範本可讓您立即從 Git 儲存庫建立可用於生產環境的 AI agents。任何 Git 儲存庫都可以用作範本——系統會自動處理擷取、設定和產生您完整的 agent 專案。

## 運作方式

當您使用遠端範本時，系統會：

1. **擷取**來自 Git 的範本儲存庫
2. **檢查版本鎖定** - 如果範本在 `uv.lock` 中指定了入門套件版本，則自動使用該版本以確保相容性
3. **套用智慧預設值**，基於儲存庫結構
4. **合併**範本檔案與基礎 agent 基礎設施
5. **產生**一個完整、可用於生產環境的 agent 專案

檔案合併遵循此優先順序：
1. 基礎範本檔案 (基礎)
2. 部署目標檔案 (Cloud Run、Agent Engine 等)
3. 前端檔案 (如果指定)
4. 內建 agent 檔案 (adk_base 等)
5. **遠端範本檔案 (最高優先級)**

## 快速入門

使用遠端範本很簡單——只需提供任何 Git 儲存庫 URL：

```bash
# 使用任何 GitHub 儲存庫作為範本
uvx agent-starter-pack create my-agent -a https://github.com/user/my-template

# 使用簡寫表示法
uvx agent-starter-pack create my-agent -a github.com/user/my-template@main

# 使用官方 ADK 範例
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack

# 使用您現有的專案
uvx agent-starter-pack create my-agent -a local@./path/to/project
```

系統會自動處理其餘部分——擷取範本、套用智慧預設值，以及產生您可用於生產環境的 agent。

## 範本 URL 格式

### 完整的 GitHub URL
```bash
# 完整的 GitHub URL (從瀏覽器複製)
uvx agent-starter-pack create my-agent -a https://github.com/my-org/my-repo/tree/main/path-to-template
```

### 簡寫 URL
```bash
# GitHub 簡寫
uvx agent-starter-pack create my-agent -a github.com/my-org/my-repo/path-to-template

# 使用 @ 指定分支或標籤
uvx agent-starter-pack create my-agent -a github.com/my-org/my-repo/path-to-template@develop

# 也適用於 GitLab、Bitbucket 等。
uvx agent-starter-pack create my-agent -a gitlab.com/my-org/my-repo/template@v1.0
```

### ADK 範例捷徑
一個方便的別名，用於來自 [google/adk-samples](https://github.com/google/adk-samples) 儲存庫的官方 Google agent 範例：

```bash
# 從 adk-samples 中的 'gemini-fullstack' 範本建立一個 agent
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack

# 其他熱門的 ADK 範例
uvx agent-starter-pack create my-agent -a adk@data-science
uvx agent-starter-pack create my-agent -a adk@chat-agent
```

### 您現有的專案
```bash
# 使用您現有的專案作為來源
uvx agent-starter-pack create my-test-agent -a local@./path/to/your/project
uvx agent-starter-pack create my-test-agent -a local@/absolute/path/to/project
```

## 進階用法

### 在資料夾內建立
直接在您目前的目錄中建立 agent 檔案，而不是建立一個新的子目錄：

```bash
# 標準：建立 ./my-agent/ 目錄
uvx agent-starter-pack create my-agent -a template-url

# 在資料夾內：在目前目錄中建立檔案
uvx agent-starter-pack create my-agent -a template-url --in-folder
```

有關 `--in-folder` 旗標的完整詳細資訊，請參閱 [create CLI 文件](../cli/create.md)。

### 增強現有專案
使用 `enhance` 指令將 agent 功能新增到現有專案：

```bash
# 將 agent 功能新增到目前專案
uvx agent-starter-pack enhance adk@gemini-fullstack
```

有關完整用法詳細資訊，請參閱 [enhance CLI 文件](../cli/enhance.md)。

### 範本選項
所有 `create` 指令選項都適用於遠端範本：

```bash
# 指定部署目標
uvx agent-starter-pack create my-agent -a template-url --deployment-target cloud_run

# 包含資料擷取
uvx agent-starter-pack create my-agent -a template-url --include-data-ingestion --datastore cloud_sql

# 自訂會話儲存
uvx agent-starter-pack create my-agent -a template-url --session-type cloud_sql

# 覆寫基礎範本
uvx agent-starter-pack create my-agent -a template-url --base-template adk_live

# 略過驗證檢查
uvx agent-starter-pack create my-agent -a template-url --skip-checks
```

### 覆寫基礎範本

遠端範本可以在其 `pyproject.toml` 設定中指定一個基礎範本。您可以使用 `--base-template` 旗標覆寫此設定，以使用不同的基礎 agent：

```bash
# 使用 adk_a2a_base 作為基礎，而不是範本指定的基礎
uvx agent-starter-pack create my-agent -a adk@data-science --base-template adk_a2a_base

✓ 基礎範本覆寫：使用 'adk_a2a_base' 作為基礎
  這需要新增以下依賴項：
    • google-adk>=1.16.0,<2.0.0
    • a2a-sdk~=0.3.9

? 是否自動新增這些依賴項？ [Y/n] y

✓ 正在執行：uv add 'google-adk>=1.16.0,<2.0.0' 'a2a-sdk~=0.3.9'
  在 1.2 秒內解析了 111 個套件
✓ 依賴項新增成功
```

#### 互動式依賴項管理

當您覆寫基礎範本時，CLI 會：
1. **顯示必要的依賴項** - 列出新的基礎範本所需的所有依賴項
2. **提示確認** - 詢問您是否要自動新增它們
3. **執行 `uv add`** - 使用標準的 `uv` 指令來新增依賴項，並進行適當的版本解析
4. **處理衝突** - `uv` 會自動解析遠端範本和基礎依賴項之間的任何版本衝突

**略過依賴項安裝：**
```bash
? 是否自動新增這些依賴項？ [Y/n] n

⚠️  已略過依賴項安裝。
   若要稍後手動新增，請執行：
       cd my-agent
       uv add 'google-adk>=1.16.0,<2.0.0' 'a2a-sdk~=0.3.9'
```

**使用 `--auto-approve` 自動安裝：**
```bash
uvx agent-starter-pack create my-agent -a template --base-template adk_a2a_base --auto-approve

✓ 基礎範本覆寫：使用 'adk_a2a_base' 作為基礎
✓ 自動安裝依賴項：google-adk>=1.16.0,<2.0.0, a2a-sdk~=0.3.9
  在 1.2 秒內解析了 111 個套件
✓ 依賴項新增成功
```

#### 使用案例

在以下情況下，覆寫基礎範本很有用：
- 您希望將遠端範本的邏輯與不同的基礎 agent 一起使用
- 範本的預設基礎與您的部署需求不符 (例如，從 Cloud Run 切換到 Agent Engine)
- 您正在為相同的自訂邏輯實驗不同的基礎 agents
- 您需要來自不同基礎的功能 (例如，透過 `adk_a2a_base` 支援 A2A 協定)

## 發現範本

### 列出可用的範本

**內建 agents：**
```bash
uvx agent-starter-pack list
```

**官方 ADK 範例：**
```bash
uvx agent-starter-pack list --adk
```

**特定儲存庫中的範本：**
```bash
uvx agent-starter-pack list --source https://github.com/my-org/my-templates
```

**注意：** 只有具有適當設定的範本才會出現在 `list` 結果中。沒有明確設定的範本仍然可以運作，但無法透過 `list` 指令發現。

### 互動式瀏覽 ADK 範例
```bash
# 啟動 ADK 範例的互動式瀏覽器
uvx agent-starter-pack create my-agent
# (在提示時選擇瀏覽 ADK 範例)
```

## 疑難排解

### 常見問題

**「找不到遠端範本或存取被拒」**
- 確認儲存庫 URL 是否正確且可公開存取
- 對於私有儲存庫，請確保您已設定適當的 Git 憑證
- 嘗試使用完整的 GitHub URL 格式：`https://github.com/user/repo`

**「範本產生但缺少依賴項」**
- 範本可能沒有適當的 `pyproject.toml` - 請聯繫範本作者
- 作為解決方法，手動將缺少的依賴項新增到產生的專案中

**「指令因 Git 錯誤而失敗」**
- 確保已安裝並設定 Git
- 檢查您的網路連線
- 對於私有儲存庫，請驗證您的 SSH 金鑰或存取權杖

**「產生的專案無法執行」**
- 在產生的專案中執行 `make install` 以安裝依賴項
- 檢查專案的 README 以取得特定的設定說明
- 確保您具有必要的 Python 版本 (檢查 `pyproject.toml`)

### 取得協助

如果您遇到特定範本的問題：
1. 檢查範本儲存庫的 README 以取得用法說明
2. 在範本的儲存庫中尋找問題或討論
3. 透過儲存庫的問題追蹤器聯繫範本作者

對於一般的 Agent Starter Pack 問題：
- 造訪 [Agent Starter Pack 儲存庫](https://github.com/GoogleCloudPlatform/agent-starter-pack)
- 檢查[疑難排解指南](../guide/troubleshooting.md)

## 後續步驟

- **使用範本**：從 `adk@gemini-fullstack` 開始，以取得功能齊全的範例
- **建立您自己的範本**：請參閱[建立遠- 端範本](./creating-remote-templates.md)
- **CLI 參考**：在 [create](../cli/create.md) 和 [enhance](../cli/enhance.md) 指令中探索所有選項
