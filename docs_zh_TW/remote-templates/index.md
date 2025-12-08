# 遠端範本

遠端範本可將您的 agent 原型轉變為可用於生產的入門套件。遠端範本是一個 Git 儲存庫，其中包含您的自訂 agent 邏輯、依賴項和基礎設施定義 (Terraform)。`agent-starter-pack` CLI 使用它來產生一個完整、可部署的應用程式，方法是自動為測試和多目標部署 (例如 Cloud Run、Agent Engine) 新增生產級的樣板程式碼。

## 選擇您的路徑

### 🚀 使用遠端範本
**適用於想要使用現有範本的開發人員**

使用任何 Git 儲存庫作為範本，立即建立可用於生產的 agents。非常適合快速入門或使用社群建立的範本。

**[👉 前往使用遠端範本指南](./using-remote-templates.md)**

快速範例：
```bash
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack
```

---

### 🛠️ 建立遠端範本
**適用於想要分享自己範本的開發人員**

將您的自訂 agent 邏輯、依賴項和基礎設施打包成可重複使用的範本，供他人使用。非常適合分享最佳實踐和建立標準化的 agent 模式。

**[👉 前往建立遠端範本指南](./creating-remote-templates.md)**

快速範例：
```bash
# 建立您的範本儲存庫後
uvx agent-starter-pack create test-agent -a https://github.com/you/your-template
```

---

## 總覽

遠端範本的運作方式如下：
1. **擷取**來自 Git 的範本儲存庫
2. **版本鎖定** - 自動使用範本指定的確切入門套件版本，以確保相容性
3. **套用**基於儲存庫結構的智慧預設值
4. **合併**範本檔案與基礎 agent 基礎設施
5. **產生**完整、可用於生產的 agent 專案

任何 Git 儲存庫都可以成為範本 - 系統會自動處理複雜性。

## 相關文件

- **[使用遠端範本](./using-remote-templates.md)** - 範本使用者的完整指南
- **[建立遠端範本](./creating-remote-templates.md)** - 範本作者的完整指南
- **[範本設定參考](../guide/template-config-reference.md)** - 所有可用的設定選項
- **[create CLI](../cli/create.md)** - 建立 agents 的命令列參考
- **[enhance CLI](../cli/enhance.md)** - 增強專案的命令列參考
