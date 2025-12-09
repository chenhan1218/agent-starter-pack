# 遠端範本

遠端範本將您的 agent 原型轉變為生產就緒的 starter pack。遠端範本是一個 Git 儲存庫，包含您的自訂 agent 邏輯、相依性和基礎設施定義（Terraform）。`agent-starter-pack` CLI 使用它透過自動新增用於測試和多目標部署（例如 Cloud Run、Agent Engine）的生產級樣板來生成完整的、可部署的應用程式。

## 選擇您的路徑

### 🚀 使用遠端範本
**適用於想要使用現有範本的開發人員**

使用任何 Git 儲存庫作為範本，立即建立生產就緒的 agent。非常適合快速開始或使用社群建立的範本。

**[👉 前往使用遠端範本指南](./using-remote-templates.md)**

快速範例：
```bash
uvx agent-starter-pack create my-agent -a adk@gemini-fullstack
```

---

### 🛠️ 建立遠端範本
**適用於想要分享自己範本的開發人員**

將您的自訂 agent 邏輯、相依性和基礎設施打包成可重複使用的範本，供其他人使用。非常適合分享最佳實務和建立標準化的 agent 模式。

**[👉 前往建立遠端範本指南](./creating-remote-templates.md)**

快速範例：
```bash
# 建立範本儲存庫後
uvx agent-starter-pack create test-agent -a https://github.com/you/your-template
```

---

## 概述

遠端範本透過以下方式運作：
1. **取得**來自 Git 的範本儲存庫
2. **版本鎖定** - 自動使用範本指定的確切 starter pack 版本以保證相容性
3. **套用**基於儲存庫結構的智慧預設值
4. **合併**範本檔案與基礎 agent 基礎設施
5. **生成**完整的、生產就緒的 agent 專案

任何 Git 儲存庫都可以成為範本 - 系統會自動處理複雜性。

## 相關文件

- **[使用遠端範本](./using-remote-templates.md)** - 範本使用者的完整指南
- **[建立遠端範本](./creating-remote-templates.md)** - 範本作者的完整指南
- **[範本設定參考](../guide/template-config-reference.md)** - 所有可用的設定選項
- **[create CLI](../cli/create.md)** - 建立 agent 的命令列參考
- **[enhance CLI](../cli/enhance.md)** - 增強專案的命令列參考
