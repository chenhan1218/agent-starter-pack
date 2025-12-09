# 使用遠端範本

遠端範本讓您可以從 Git 儲存庫立即建立生產就緒的 AI agent。任何 Git 儲存庫都可以用作範本 - 系統會自動處理取得、設定和生成完整 agent 專案。

## 運作方式

當您使用遠端範本時，系統會：

1. **取得**來自 Git 的範本儲存庫
2. **檢查版本鎖定** - 如果範本在 `uv.lock` 中指定 starter pack 版本，則自動使用該版本以保證相容性
3. **套用智慧預設值**基於儲存庫結構
4. **合併**範本檔案與基礎 agent 基礎設施
5. **生成**完整的、生產就緒的 agent 專案

檔案合併遵循此優先順序：
1. 基礎範本檔案（基礎）
2. 部署目標檔案（Cloud Run、Agent Engine 等）
3. 前端檔案（如果指定）
4. 內建 agent 檔案（adk_base 等）
5. **遠端範本檔案（最高優先級）**

## 快速開始

使用遠端範本很簡單 - 只需提供任何 Git 儲存庫 URL：

```bash
# 使用任何 GitHub 儲存庫作為範本
uvx agent-starter-pack create my-agent -a https://github.com/user/my-template

# 使用簡寫表示法
uvx agent-starter-pack create my-agent -a github.com/user/my-template@main

# 使用官方 ADK 範例
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack

# 使用您的現有專案
uvx agent-starter-pack create my-agent -a local@./path/to/project
```

系統會自動處理其餘部分 - 取得範本、套用智慧預設值，並生成您的生產就緒 agent。

## 範本 URL 格式

### 完整 GitHub URL
```bash
# 完整 GitHub URL（從瀏覽器複製）
uvx agent-starter-pack create my-agent -a https://github.com/my-org/my-repo/tree/main/path-to-template
```

### 簡寫 URL
```bash
# GitHub 簡寫
uvx agent-starter-pack create my-agent -a github.com/my-org/my-repo/path-to-template

# 使用 @ 指定分支或標籤
uvx agent-starter-pack create my-agent -a github.com/my-org/my-repo/path-to-template@develop

# 適用於 GitLab、Bitbucket 等
uvx agent-starter-pack create my-agent -a gitlab.com/my-org/my-repo/template@v1.0
```

### ADK 範例快捷方式
[google/adk-samples](https://github.com/google/adk-samples) 儲存庫中官方 Google agent 範例的便捷別名：

```bash
# 從 adk-samples 中的 'gemini-fullstack' 範本建立 agent
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack

# 其他熱門 ADK 範例
uvx agent-starter-pack create my-agent -a adk@data-science
uvx agent-starter-pack create my-agent -a adk@chat-agent
```

### 您的現有專案
```bash
# 使用您的現有專案作為來源
uvx agent-starter-pack create my-test-agent -a local@./path/to/your/project
uvx agent-starter-pack create my-test-agent -a local@/absolute/path/to/project
```

## 進階使用

### In-Folder 建立
直接在目前目錄中建立 agent 檔案，而不是建立新的子目錄：

```bash
# 標準：建立 ./my-agent/ 目錄
uvx agent-starter-pack create my-agent -a template-url

# in-folder：在目前目錄中建立檔案
uvx agent-starter-pack create my-agent -a template-url --in-folder
```

如需 `--in-folder` 旗標的完整詳細資訊，請參閱 [create CLI 文件](../cli/create.md)。

### 增強現有專案
使用 `enhance` 指令將 agent 功能新增到現有專案：

```bash
# 將 agent 功能新增到目前專案
uvx agent-starter-pack enhance adk@gemini-fullstack
```

如需完整的使用詳細資訊，請參閱 [enhance CLI 文件](../cli/enhance.md)。

### 範本選項
所有 `create` 指令選項都適用於遠端範本：

```bash
# 指定部署目標
uvx agent-starter-pack create my-agent -a template-url --deployment-target cloud_run

# 包含資料擷取
uvx agent-starter-pack create my-agent -a template-url --include-data-ingestion --datastore cloud_sql

# 自訂 session 儲存
uvx agent-starter-pack create my-agent -a template-url --session-type cloud_sql

# 覆寫基礎範本
uvx agent-starter-pack create my-agent -a template-url --base-template adk_live

# 跳過驗證檢查
uvx agent-starter-pack create my-agent -a template-url --skip-checks
```

### 覆寫基礎範本

遠端範本可以在其 `pyproject.toml` 設定中指定基礎範本。您可以使用 `--base-template` 旗標覆寫此設定，以使用不同的基礎 agent：

```bash
# 使用 adk_a2a_base 作為基礎，而不是範本指定的基礎
uvx agent-starter-pack create my-agent -a adk@data-science --base-template adk_a2a_base

✓ 基礎範本覆寫：使用 'adk_a2a_base' 作為基礎
  這需要新增以下相依性：
    • google-adk>=1.16.0,<2.0.0
    • a2a-sdk~=0.3.9

? 自動新增這些相依性嗎？[Y/n] y

✓ 執行：uv add 'google-adk>=1.16.0,<2.0.0' 'a2a-sdk~=0.3.9'
  在 1.2 秒內解析了 111 個套件
✓ 相依性已成功新增
```

#### 互動式相依性管理

當您覆寫基礎範本時，CLI 會：
1. **顯示所需相依性** - 列出新基礎範本所需的所有相依性
2. **提示確認** - 詢問您是否要自動新增它們
3. **執行 `uv add`** - 使用標準 `uv` 指令新增具有適當版本解析的相依性
4. **處理衝突** - `uv` 自動解析遠端範本和基礎相依性之間的任何版本衝突

**跳過相依性安裝：**
```bash
? 自動新增這些相依性嗎？[Y/n] n

⚠️  已跳過相依性安裝。
   要稍後手動新增它們，請執行：
       cd my-agent
       uv add 'google-adk>=1.16.0,<2.0.0' 'a2a-sdk~=0.3.9'
```

**使用 `--auto-approve` 自動安裝：**
```bash
uvx agent-starter-pack create my-agent -a template --base-template adk_a2a_base --auto-approve

✓ 基礎範本覆寫：使用 'adk_a2a_base' 作為基礎
✓ 自動安裝相依性：google-adk>=1.16.0,<2.0.0、a2a-sdk~=0.3.9
  在 1.2 秒內解析了 111 個套件
✓ 相依性已成功新增
```

#### 使用案例

基礎範本覆寫在以下情況下很有用：
- 您想要使用遠端範本的邏輯與不同的基礎 agent
- 範本的預設基礎不符合您的部署需求（例如從 Cloud Run 切換到 Agent Engine）
- 您正在為相同的自訂邏輯試驗不同的基礎 agent
- 您需要來自不同基礎的功能（例如透過 `adk_a2a_base` 的 A2A 協定支援）

## 發現範本

### 列出可用範本

**內建 agent：**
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

**注意：** 只有具有適當設定的範本才會出現在 `list` 結果中。沒有明確設定的範本仍然可以運作，但無法透過 `list` 指令被發現。

### 互動式瀏覽 ADK 範例
```bash
# 啟動 ADK 範例的互動式瀏覽器
uvx agent-starter-pack create my-agent
#（在提示時選擇瀏覽 ADK 範例）
```

## 疑難排解

### 常見問題

**「找不到遠端範本或存取被拒絕」**
- 驗證儲存庫 URL 是否正確且可公開存取
- 對於私有儲存庫，確保您已設定適當的 Git 憑證
- 嘗試完整 GitHub URL 格式：`https://github.com/user/repo`

**「範本生成但有缺少的相依性」**
- 範本可能沒有適當的 `pyproject.toml` - 聯絡範本作者
- 作為解決方法，手動將缺少的相依性新增到生成的專案

**「指令因 Git 錯誤而失敗」**
- 確保已安裝並設定 Git
- 檢查您的網路連接
- 對於私有儲存庫，驗證您的 SSH 金鑰或存取 token

**「生成的專案無法執行」**
- 在生成的專案中執行 `make install` 以安裝相依性
- 檢查專案的 README 以獲取特定的設定說明
- 確保您擁有所需的 Python 版本（檢查 `pyproject.toml`）

### 取得協助

如果您遇到特定範本的問題：
1. 檢查範本儲存庫的 README 以獲取使用說明
2. 在範本的儲存庫中尋找 issue 或討論
3. 透過儲存庫的 issue 追蹤器聯絡範本作者

對於一般 Agent Starter Pack 問題：
- 造訪 [Agent Starter Pack 儲存庫](https://github.com/GoogleCloudPlatform/agent-starter-pack)
- 檢查[疑難排解指南](../guide/troubleshooting.md)

## 下一步

- **使用範本**：從 `adk@gemini-fullstack` 開始以獲得功能齊全的範例
- **建立您自己的**：請參閱[建立遠端範本](./creating-remote-templates.md)
- **CLI 參考**：在 [create](../cli/create.md) 和 [enhance](../cli/enhance.md) 指令中探索所有選項
