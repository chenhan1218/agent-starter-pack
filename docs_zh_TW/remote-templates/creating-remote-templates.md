# 建立遠端範本

本指南適用於想要建立和分享自己的遠端範本的開發人員。遠端範本讓您可以將自訂 agent 邏輯、相依性和基礎設施定義打包到可重複使用的 Git 儲存庫中，供其他人用來生成生產就緒的 agent。

## 範本建立者的要求

建立遠端範本時，您需要考慮：

### 相依性（`pyproject.toml`）
**自訂相依性必要：** 如果您的 agent 有自訂 Python 相依性，您**必須**在範本根目錄包含 `pyproject.toml` 檔案，並列出這些相依性。

如需 `pyproject.toml` 的結構和內容指導，您可以參考[基礎範本 pyproject.toml](https://github.com/GoogleCloudPlatform/agent-starter-pack/blob/main/agent-starter-pack/base_template/pyproject.toml) 作為預期格式和常見相依性的範例。

### 設定（`[tool.agent-starter-pack]`）
**可選但建議：** 將此部分新增到您的 `pyproject.toml` 以：
- **可發現性：** 具有此部分的範本會出現在 `uvx agent-starter-pack list` 指令中
- **自訂：** 覆寫預設行為，如基礎範本、部署目標等
- **元資料：** 為您的範本提供清晰的名稱和說明

### 智慧預設值
即使沒有明確設定，範本也能運作，這要歸功於基於您儲存庫結構的智慧預設值。

## 快速開始：建立您的第一個範本

讓我們建立一個簡單的遠端範本，自訂內建的 `adk_base` agent。

### 步驟 1：建立範本結構

遠端範本反映標準 agent 程式碼庫：

```
my-first-remote-template/
├── pyproject.toml           # 相依性和設定
├── app/
│   └── agent.py             # 您的自訂 agent 邏輯
└── README.md                # 範本文件
```

### 步驟 2：設定相依性和設定

建立 `pyproject.toml` 檔案：

```toml
[project]
name = "my-first-remote-template"
version = "0.1.0"
description = "A simple template that says hello"
dependencies = [
    "google-adk>=1.8.0",
]

[tool.agent-starter-pack]
# 用作基礎的內建 agent
base_template = "adk_base"

# 範本元資料（可選 - 回退到 [project] 部分）
name = "My First Remote Template"
description = "A simple template that demonstrates custom greetings"

# 覆寫基礎範本的設定
[tool.agent-starter-pack.settings]
# 此範本僅支援 'agent_engine' 部署目標
deployment_targets = ["agent_engine"]
# 可選：自訂 agent 檔案的目錄名稱（預設："app"）
agent_directory = "app"

```

### 步驟 3：建立您的自訂 Agent 邏輯

在 `app/agent.py` 中建立您的自訂 agent 邏輯：

```python
from google.adk.agents import Agent

def get_greeting(name: str = "World") -> str:
    """Returns a friendly greeting from the remote template."""
    return f"Hello, {name}! This greeting comes from a remote template."

root_agent = Agent(
    name="root_agent",
    model="gemini-3-pro-preview",
    instruction="You are a helpful AI assistant. Use your tools to answer questions.",
    tools=[get_greeting],
)
```

### 步驟 4：本地測試

在發佈之前本地測試您的範本：

```bash
# 從 'my-first-remote-template' 的父目錄執行
uvx agent-starter-pack create my-test-agent -a local@./my-first-remote-template
```

### 步驟 5：發佈和分享

初始化 Git 儲存庫並推送到 GitHub：

```bash
cd my-first-remote-template
git init
git add .
git commit -m "Initial remote template"
git remote add origin https://github.com/your-username/my-first-remote-template
git push -u origin main
```

現在任何人都可以使用您的範本：
```bash
uvx agent-starter-pack create my-remote-agent -a https://github.com/your-username/my-first-remote-template
```

## 範本結構詳細資訊

### 必要檔案

**pyproject.toml（自訂相依性必要）：**
- 必須位於儲存庫的根目錄
- 定義 agent 的 Python 相依性
- 包含可選的 `[tool.agent-starter-pack]` 設定

### 建議結構

```
my-awesome-template/
├── pyproject.toml           # 相依性和設定
├── uv.lock                  #（建議）鎖定的相依性
├── app/
│   └── agent.py             # 您的自訂 agent 邏輯
├── tests/
│   └── test_agent.py        # 您的自訂測試
├── deployment/
│   └── terraform/
│       └── custom.tf        # 自訂基礎設施
└── README.md                # 範本文件
```

### 設定格式

```toml
[project]
name = "my-awesome-template"
description = "An awesome AI agent template"
dependencies = ["google-adk>=1.8.0", "custom-lib"]

[tool.agent-starter-pack]
# 要繼承的基礎範本 - 使用者可以使用 --base-template 旗標覆寫
base_template = "adk_base"
name = "My Awesome Template"  # 可選：回退到 [project].name
description = "Custom description"  # 可選：回退到 [project].description

[tool.agent-starter-pack.settings]
deployment_targets = ["cloud_run", "agent_engine"]
frontend_type = "None"
# 可選：自訂 agent 檔案的目錄名稱（預設："app"）
agent_directory = "app"
```

**注意：** 使用者可以在從您的範本建立時使用 `--base-template` 覆寫 `base_template`。當他們這樣做時，CLI 會自動提示他們使用 `uv add` 新增新基礎範本所需的任何額外相依性。

## 設定參考

### 設定回退行為

系統智慧地在設定來源之間回退：

1. **`[tool.agent-starter-pack]` 部分**（最高優先級）
2. **`[project]` 部分**（`name` 和 `description` 的回退）
3. **智慧預設值**（基於儲存庫結構）

**回退範例：**
```toml
[project]
name = "my-agent-template"
description = "A template for building chatbots"

# 此部分是可選的 - 沒有它，回退到 [project] + 預設值
[tool.agent-starter-pack]
base_template = "adk_base"  # 覆寫預設值
# name 和 description 將使用 [project] 值
```

### Agent 目錄設定

預設情況下，agent 檔案預期在 `app/` 目錄中。您可以使用 `agent_directory` 設定自訂此設定：

```toml
[tool.agent-starter-pack.settings]
agent_directory = "my_agent"  # 自訂目錄名稱
```

這在以下情況下很有用：
- 您想要使用不同的目錄名稱以與專案結構保持一致
- 您正在建立具有特定領域命名的專業範本（例如 `chatbot/`、`assistant/`、`agent/`）
- 您需要避免與使用 `app/` 用於其他目的的現有程式碼庫衝突

**重要：** 使用自訂 `agent_directory` 時，確保您的 Python 匯入和 Docker 設定與新目錄名稱相符。

如需完整的設定選項，請參閱[範本設定參考](../guide/template-config-reference.md)。


## 檔案合併的運作方式

當有人使用您的範本時,檔案會按此順序複製和覆蓋（較後的步驟會覆寫較早的步驟）：

1. **基礎範本檔案**：來自 starter pack 的基礎檔案
2. **部署目標檔案**：所選部署目標的檔案（例如 `cloud_run`）
3. **前端檔案**（可選）：如果指定了 `frontend_type`
4. **基礎 Agent 檔案**：來自 `base_template` 的應用程式邏輯（例如 `adk_base`）
5. **遠端範本檔案**（最高優先級）：來自您儲存庫根目錄的所有檔案

這意味著您的範本檔案將覆寫基礎系統中任何衝突的檔案。

## 管理相依性

### Python 相依性

**pyproject.toml（自訂相依性必要）：**
```toml
[project]
dependencies = [
    "google-adk>=1.8.0",
    "your-custom-package>=1.0.0",
    "another-dependency",
]
```

**uv.lock（強烈建議）：**
- 變更相依性後執行 `uv lock`
- 提交產生的 `uv.lock` 檔案以實現可重現性
- 如果存在，它保證使用者的確切相依性版本

**最佳實務：** 始終包含 `uv.lock` 檔案以實現可重現的建置。

### 版本鎖定以保證相容性

為了獲得最大的相容性和穩定性，您可以將遠端範本鎖定到特定版本的 Agent Starter Pack。這確保您的範本始終使用它設計的確切版本進行處理，防止潛在的破壞性變更影響您的使用者。

**要啟用版本鎖定：**

1. **在您的 `pyproject.toml` 中將 agent-starter-pack 新增為開發相依性**：
   ```toml
   [dependency-groups]
   dev = [
       "agent-starter-pack==0.14.1",  # 鎖定到特定版本
       # ... 您的其他開發相依性
   ]
   ```

2. **生成鎖定檔案：**
   ```bash
   uv lock
   ```

3. **提交兩個檔案：**
   ```bash
   git add pyproject.toml uv.lock
   git commit -m "Lock agent-starter-pack version for compatibility"
   ```

**運作方式：**
- 當使用者取得您的遠端範本時，starter pack 會自動檢測 `uv.lock` 中的鎖定版本
- 然後它使用鎖定的版本執行 `uvx agent-starter-pack==VERSION`（需要安裝 `uv`）
- 這保證您的範本使用您測試過的確切版本進行處理

**要求：**
- 使用者必須安裝 `uv` 才能使用版本鎖定的範本
- 如果 `uv` 不可用，指令將失敗並顯示安裝說明

**何時使用版本鎖定：**
- ✅ 您的範本使用可能會變更的特定 starter pack 功能
- ✅ 您想要為使用者保證長期穩定性
- ✅ 您的範本是需要可預測行為的關鍵基礎設施
- ❌ 您始終想要最新的 starter pack 功能（權衡：潛在的破壞性變更）

**使用者體驗範例：**
```bash
uvx agent-starter-pack create my-project -a github.com/you/your-template

# 輸出：
# 🔒 遠端範本在 uv.lock 中指定 agent-starter-pack 版本 0.14.1
# 📦 執行巢狀指令：uvx agent-starter-pack==0.14.1
# [使用鎖定版本繼續]
```

### Makefile 自訂

如果您的範本包含 `Makefile`，它將被智慧地合併：
- **您的指令優先**：如果兩個 makefile 中都存在指令，則保留您的指令
- **新增新指令**：您的 Makefile 中的任何唯一指令都會包含在內
- **保留基礎指令**：來自基礎 Makefile 的基本指令會附加

這讓您可以自訂建置過程，同時保留 starter pack 功能。

## 自訂基礎設施

### Terraform 覆寫

您可以透過新增或替換 Terraform 檔案來自訂生成的 agent 的基礎設施：

- **新增新檔案**：將新的 `.tf` 檔案放在適當的目錄中
- **覆寫基礎檔案**：建立具有相同名稱的檔案以完全替換基礎檔案

### 環境特定設定

**生產/Staging 設定：**
```
deployment/terraform/
├── service.tf      # 為 'staging' 和 'prod' 替換基礎 service.tf
└── variables.tf    # 自訂變數
```

**開發設定：**
```
deployment/terraform/dev/
├── service.tf      # 僅為 'dev' 替換基礎 service.tf
└── variables.tf    # 開發特定變數
```

**範例結構：**
```
my-terraform-template/
├── pyproject.toml
└── deployment/
    └── terraform/
        ├── service.tf      # 生產/staging 覆寫
        └── dev/
            └── service.tf  # 開發覆寫
```

如需完整的基礎設施自訂選項，請參閱[部署指南](../guide/deployment.md)。

## 測試您的範本

### 本地測試
```bash
# 從父目錄測試
uvx agent-starter-pack create test-project -a local@./your-template

# 使用不同選項測試
uvx agent-starter-pack create test-project -a local@./your-template --deployment-target cloud_run
```

### 驗證檢查清單

發佈之前，請驗證：
- [ ] `pyproject.toml` 具有所有必要的相依性
- [ ] Agent 程式碼位於適當的目錄結構中（通常是 `/app` 或設定的 `agent_directory`）
- [ ] `uv lock` 生成時沒有錯誤
- [ ] 本地測試建立可運作的 agent
- [ ] README 記錄使用方式和要求
- [ ] 設定部分啟用可發現性

## 發佈最佳實務

### 儲存庫組織
- 使用清晰、描述性的儲存庫名稱
- 包含具有使用範例的全面 README
- 為穩定版本標記發布
- 記錄任何特殊要求或設定

### 版本控制
```bash
# 標記穩定發布
git tag v1.0.0
git push origin v1.0.0

# 使用者可以參考特定版本
uvx agent-starter-pack create my-agent -a github.com/user/template@v1.0.0
```

### 文件
在範本的 README 中包含：
- 範本的目的和使用案例
- 使用範例
- 設定選項
- 先決條件或特殊要求
- 更新的變更日誌

## 範本作者的疑難排解

### 「範本可運作但未出現在 `list` 中」
- 將 `[tool.agent-starter-pack]` 部分新增到您的 `pyproject.toml`
- `list` 指令僅顯示具有明確設定的範本

### 「範本因相依性錯誤而失敗」
- 確保您的 `pyproject.toml` 包含所有必要的相依性
- 執行 `uv lock` 以生成 `uv.lock` 檔案以實現可重現性
- 本地測試：`uvx agent-starter-pack create test -a local@./your-template`

### 「範本使用錯誤的基礎或缺少功能」
- 檢查您的 `[tool.agent-starter-pack]` 設定
- 驗證 `base_template` 是否正確設定（預設為「adk_base」）
- 檢查[範本設定參考](../guide/template-config-reference.md)中的可用設定

### 「使用者報告缺少相依性」
- 您的 `pyproject.toml` 可能不完整
- 考慮提供更全面的相依性清單
- 在 README 中包含使用說明

## 範例和靈感

### 熱門範本模式

**資料科學 Agent：**
```toml
[tool.agent-starter-pack]
base_template = "adk_base"
[tool.agent-starter-pack.settings]
deployment_targets = ["cloud_run"]
extra_dependencies = ["pandas", "numpy", "scikit-learn"]
```

**聊天機器人範本：**
```toml
[tool.agent-starter-pack]
base_template = "adk_base"
[tool.agent-starter-pack.settings]
frontend_type = "None"
deployment_targets = ["agent_engine", "cloud_run"]
```

**企業範本：**
```toml
[tool.agent-starter-pack]
base_template = "adk_base"
[tool.agent-starter-pack.settings]
session_type = "cloud_sql"
deployment_targets = ["cloud_run"]
include_data_ingestion = true
```

### 官方範例
- 瀏覽 [google/adk-samples](https://github.com/google/adk-samples) 以獲取生產就緒的範例
- 使用 `uvx agent-starter-pack list --adk` 查看可用的官方範本

## 下一步

- **從簡單開始**：從基本 agent 邏輯開始，逐步增加複雜性
- **研究範例**：檢查 adk-samples 中成功的範本
- **獲得意見回饋**：與社群分享並根據使用情況進行迭代
- **保持更新**：關注 starter pack 更新以獲取新功能和最佳實務
