# 建立遠端範本

本指南適用於希望建立和分享自己的遠端範本的開發人員。遠端範本可讓您將自訂的 agent 邏輯、依賴項和基礎設施定義打包到一個可重複使用的 Git 儲存庫中，其他人可以使用它來產生可用於生產環境的 agents。

## 範本建立者的要求

建立遠端範本時，您需要考慮：

### 依賴項 (`pyproject.toml`)
**自訂依賴項的必要條件：** 如果您的 agent 有自訂的 Python 依賴項，您**必須**在範本根目錄中包含一個 `pyproject.toml` 檔案，並在其中列出這些依賴項。

有關 `pyproject.toml` 的結構和內容的指導，您可以參考[基礎範本 pyproject.toml](https://github.com/GoogleCloudPlatform/agent-starter-pack/blob/main/agent-starter-pack/base_template/pyproject.toml) 作為預期格式和常見依賴項的範例。

### 設定 (`[tool.agent-starter-pack]`)
**可選但建議：** 將此部分新增到您的 `pyproject.toml` 中以：
- **可發現性：** 具有此部分的範本會出現在 `uvx agent-starter-pack list` 指令中
- **客製化：** 覆寫預設行為，例如基礎範本、部署目標等。
- **中繼資料：** 為您的範本提供清晰的名稱和描述

### 智慧預設值
即使沒有明確的設定，範本也能正常運作，這要歸功於基於您儲存庫結構的智慧預設值。

## 快速入門：建立您的第一個範本

讓我們建立一個簡單的遠端範本，來自訂內建的 `adk_base` agent。

### 步驟 1：建立範本結構

遠端範本反映了一個標準的 agent 程式碼庫：

```
my-first-remote-template/
├── pyproject.toml           # 依賴項和設定
├── app/
│   └── agent.py             # 您的自訂 agent 邏輯
└── README.md                # 範本文件
```

### 步驟 2：設定依賴項和設定

建立一個 `pyproject.toml` 檔案：

```toml
[project]
name = "my-first-remote-template"
version = "0.1.0"
description = "一個簡單的問候範本"
dependencies = [
    "google-adk>=1.8.0",
]

[tool.agent-starter-pack]
# 作為基礎的內建 agent
base_template = "adk_base"

# 範本中繼資料 (可選 - 會退回到 [project] 部分)
name = "我的第一個遠端範本"
description = "一個展示自訂問候語的簡單範本"

# 覆寫基礎範本的設定
[tool.agent-starter-pack.settings]
# 此範本僅支援 'agent_engine' 部署目標
deployment_targets = ["agent_engine"]
# 可選：自訂 agent 檔案的目錄名稱 (預設："app")
agent_directory = "app"

```

### 步驟 3：建立您的自訂 Agent 邏輯

在 `app/agent.py` 中建立您的自訂 agent 邏輯：

```python
from google.adk.agents import Agent

def get_greeting(name: str = "World") -> str:
    """從遠端範本傳回友善的問候。"""
    return f"你好，{name}！這個問候來自一個遠端範本。"

root_agent = Agent(
    name="root_agent",
    model="gemini-3-pro-preview",
    instruction="你是一個樂於助人的 AI 助理。使用你的工具來回答問題。",
    tools=[get_greeting],
)
```

### 步驟 4：在本機測試

在發布之前在本機測試您的範本：

```bash
# 從 'my-first-remote-template' 的父目錄執行
uvx agent-starter-pack create my-test-agent -a local@./my-first-remote-template
```

### 步驟 5：發布和分享

初始化一個 Git 儲存庫並推送到 GitHub：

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

## 範本結構詳情

### 必要檔案

**pyproject.toml (自訂依賴項的必要條件)：**
- 必須位於您儲存庫的根目錄
- 定義您的 agent 的 Python 依賴項
- 包含可選的 `[tool.agent-starter-pack]` 設定

### 建議結構

```
my-awesome-template/
├── pyproject.toml           # 依賴項和設定
├── uv.lock                  # (建議) 鎖定的依賴項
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
description = "一個很棒的 AI agent 範本"
dependencies = ["google-adk>=1.8.0", "custom-lib"]

[tool.agent-starter-pack]
# 要繼承的基礎範本 - 使用者可以使用 --base-template 旗標覆寫
base_template = "adk_base"
name = "我的很棒的範本"  # 可選：會退回到 [project].name
description = "自訂描述"  # 可選：會退回到 [project].description

[tool.agent-starter-pack.settings]
deployment_targets = ["cloud_run", "agent_engine"]
frontend_type = "None"
# 可選：自訂 agent 檔案的目錄名稱 (預設："app")
agent_directory = "app"
```

**注意：** 使用者可以在從您的範本建立時使用 `--base-template` 覆寫 `base_template`。當他們這樣做時，CLI 會自動提示他們使用 `uv add` 新增新的基礎範本所需的任何其他依賴項。

## 設定參考

### 設定退回行為

系統會智慧地在設定來源之間退回：

1. **`[tool.agent-starter-pack]` 部分** (最高優先級)
2. **`[project]` 部分** (`name` 和 `description` 的退回選項)
3. **智慧預設值** (基於儲存庫結構)

**具有退回選項的範例：**
```toml
[project]
name = "my-agent-template"
description = "一個用於建立聊天機器人的範本"

# 此部分是可選的 - 如果沒有，則會退回到 [project] + 預設值
[tool.agent-starter-pack]
base_template = "adk_base"  # 覆寫預設值
# name 和 description 將使用 [project] 的值
```

### Agent 目錄設定

預設情況下，agent 檔案應位於 `app/` 目錄中。您可以使用 `agent_directory` 設定來自訂此項：

```toml
[tool.agent-starter-pack.settings]
agent_directory = "my_agent"  # 自訂目錄名稱
```

這在以下情況下很有用：
- 您希望使用不同的目錄名稱以與您的專案結構保持一致
- 您正在建立具有特定領域命名的專業範本 (例如 `chatbot/`, `assistant/`, `agent/`)
- 您需要避免與將 `app/` 用於其他目的的現有程式碼庫發生衝突

**重要提示：** 使用自訂 `agent_directory` 時，請確保您的 Python 匯入和 Docker 設定與新的目錄名稱相符。

有關完整的設定選項，請參閱[範本設定參考](../guide/template-config-reference.md)。


## 檔案合併如何運作

當有人使用您的範本時，檔案會按此順序複製和覆蓋 (後面的步驟會覆寫前面的步驟)：

1. **基礎範本檔案**：入門套件的基礎檔案
2. **部署目標檔案**：所選部署目標的檔案 (例如 `cloud_run`)
3. **前端檔案** (可選)：如果指定了 `frontend_type`
4. **基礎 Agent 檔案**：`base_template` 的應用程式邏輯 (例如 `adk_base`)
5. **遠端範本檔案** (最高優先級)：您儲存庫根目錄中的所有檔案

這意味著您的範本檔案將覆寫來自基礎系統的任何衝突檔案。

## 管理依賴項

### Python 依賴項

**pyproject.toml (自訂依賴項的必要條件)：**
```toml
[project]
dependencies = [
    "google-adk>=1.8.0",
    "your-custom-package>=1.0.0",
    "another-dependency",
]
```

**uv.lock (強烈建議)：**
- 變更依賴項後執行 `uv lock`
- 提交產生的 `uv.lock` 檔案以確保可重複性
- 如果存在，它將為使用者保證確切的依賴項版本

**最佳實踐：** 始終包含一個 `uv.lock` 檔案以實現可重複的建置。

### 版本鎖定以確保相容性

為了獲得最大的相容性和穩定性，您可以將您的遠端範本鎖定到特定版本的 Agent Starter Pack。這可確保您的範本將始終使用其設計時的確切版本進行處理，從而防止潛在的重大變更影響您的使用者。

**若要啟用版本鎖定：**

1. **在您的 `pyproject.toml` 中將 agent-starter-pack 新增為開發依賴項**：
   ```toml
   [dependency-groups]
   dev = [
       "agent-starter-pack==0.14.1",  # 鎖定到特定版本
       # ... 您的其他開發依賴項
   ]
   ```

2. **產生鎖定檔案：**
   ```bash
   uv lock
   ```

3. **提交這兩個檔案：**
   ```bash
   git add pyproject.toml uv.lock
   git commit -m "Lock agent-starter-pack version for compatibility"
   ```

**運作方式：**
- 當使用者擷取您的遠端範本時，入門套件會自動偵測 `uv.lock` 中的鎖定版本
- 然後它會使用鎖定版本執行 `uvx agent-starter-pack==VERSION` (需要安裝 `uv`)
- 這可確保您的範本使用您測試時的確切版本進行處理

**要求：**
- 使用者必須安裝 `uv` 才能使用版本鎖定的範本
- 如果 `uv` 不可用，指令將失敗並顯示安裝說明

**何時使用版本鎖定：**
- ✅ 您的範本使用可能會變更的特定入門套件功能
- ✅ 您希望為您的使用者保證長期穩定性
- ✅ 您的範本是需要可預測行為的關鍵基礎設施
- ❌ 您總是想要最新的入門套件功能 (權衡：潛在的重大變更)

**使用者體驗範例：**
```bash
uvx agent-starter-pack create my-project -a github.com/you/your-template

# 輸出：
# 🔒 遠端範本在 uv.lock 中指定 agent-starter-pack 版本 0.14.1
# 📦 執行巢狀指令：uvx agent-starter-pack==0.14.1
# [繼續使用鎖定版本]
```

### Makefile 客製化

如果您的範本包含 `Makefile`，它將被智慧地合併：
- **您的指令優先**：如果指令同時存在於兩個 makefile 中，則保留您的指令
- **新增新指令**：您 Makefile 中的任何唯一指令都會被包含進來
- **保留基礎指令**：基礎 Makefile 中的基本指令會被附加

這讓您可以在保留入門套件功能的同時客製化建置過程。

## 客製化基礎設施

### Terraform 覆寫

您可以透過新增或取代 Terraform 檔案來自訂產生的 agent 的基礎設施：

- **新增新檔案**：將新的 `.tf` 檔案放置在適當的目錄中
- **覆寫基礎檔案**：建立同名檔案以完全取代基礎檔案

### 特定環境的設定

**生產/Staging 設定：**
```
deployment/terraform/
├── service.tf      # 取代 'staging' 和 'prod' 的基礎 service.tf
└── variables.tf    # 自訂變數
```

**開發設定：**
```
deployment/terraform/dev/
├── service.tf      # 僅取代 'dev' 的基礎 service.tf
└── variables.tf    # 特定於開發的變數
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

有關完整的基礎設施客製化選項，請參閱[部署指南](../guide/deployment.md)。

## 測試您的範本

### 在本機測試
```bash
# 從父目錄測試
uvx agent-starter-pack create test-project -a local@./your-template

# 使用不同選項測試
uvx agent-starter-pack create test-project -a local@./your-template --deployment-target cloud_run
```

### 驗證檢查清單

在發布之前，請驗證：
- [ ] `pyproject.toml` 具有所有必要的依賴項
- [ ] Agent 程式碼位於適當的目錄結構中 (通常是 `/app` 或設定的 `agent_directory`)
- [ ] `uv lock` 產生時沒有錯誤
- [ ] 在本機測試會建立可運作的 agent
- [ ] README 文件記錄了用法和要求
- [ ] 設定部分啟用了可發現性

## 發布最佳實踐

### 儲存庫組織
- 使用清晰、描述性的儲存庫名稱
- 包含帶有用法範例的完整 README
- 為穩定版本標記發行版
- 記錄任何特殊要求或設定

### 版本控制
```bash
# 標記穩定發行版
git tag v1.0.0
git push origin v1.0.0

# 使用者可以參考特定版本
uvx agent-starter-pack create my-agent -a github.com/user/template@v1.0.0
```

### 文件
在您的範本的 README 中包含：
- 範本的用途和使用案例
- 用法範例
- 設定選項
- 先決條件或特殊要求
- 更新的變更日誌

## 範本作者的疑難排解

### 「範本可以運作，但未顯示在 `list` 中」
- 將 `[tool.agent-starter-pack]` 部分新增到您的 `pyproject.toml`
- `list` 指令僅顯示具有明確設定的範本

### 「範本因依賴項錯誤而失敗」
- 確保您的 `pyproject.toml` 包含所有必要的依賴項
- 執行 `uv lock` 以產生 `uv.lock` 檔案以確保可重複性
- 在本機測試：`uvx agent-starter-pack create test -a local@./your-template`

### 「範本使用錯誤的基礎或缺少功能」
- 檢查您的 `[tool.agent-starter-pack]` 設定
- 驗證 `base_template` 是否設定正確 (預設為 "adk_base")
- 在[範本設定參考](../guide/template-config-reference.md)中檢閱可用的設定

### 「使用者回報缺少依賴項」
- 您的 `pyproject.toml` 可能不完整
- 考慮提供更全面的依賴項清單
- 在您的 README 中包含用法說明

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
- 瀏覽 [google/adk-samples](https://github.com/google/adk-samples) 以取得可用於生產環境的範例
- 使用 `uvx agent-starter-pack list --adk` 查看可用的官方範本

## 後續步驟

- **從簡單開始**：從基本的 agent 邏輯開始，逐步增加複雜性
- **研究範例**：檢查 adk-samples 中的成功範本
- **取得回饋**：與社群分享並根據使用情況進行迭代
- **保持更新**：關注入門套件的更新以取得新功能和最佳實踐
