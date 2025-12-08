# 🌟 社群展示

歡迎來到 Agent Starter Pack 社群展示！此頁面重點介紹由我們社群所創造的驚人專案、實作和 Agent Starter Pack 的創意用法。

## 🔍 探索社群專案

**[在 GitHub 上瀏覽所有社群 agents →](https://github.com/search?q=Agent+generated+with+%5B%60googleCloudPlatform%2Fagent-starter-pack%60%5D&type=code)**

探索開發人員如何在真實世界的應用程式中使用我們的範本。

## 特色專案

### Sherlock by [Devoteam](https://devoteam.com/)
**儲存庫：** [jasonquekavalon/agentic-era-hack](https://github.com/jasonquekavalon/agentic-era-hack)
**影片：** [在 Agentic Era Hackathon 上建立一個用於錯誤日誌偵測和修復的 AI Agent](https://www.youtube.com/watch?v=i_nb9EpTVF0)

一個智慧日誌分析 agent，適用於擁有大型應用程式環境且產生大量日誌條目的企業。Sherlock 會調查具有不同警告等級和訊息的日誌條目，自動建立按嚴重性優先排序的 Jira 工單，甚至可以在微服務版本推出期間偵測問題並觸發 Cloud Run 上的自動回復。

### Smart Learning Platform by [tensr](https://tensr.be/)
**儲存庫：** [jossehuybrechts/smart-learning](https://github.com/jossehuybrechts/smart-learning)
**部落格文章：** [使用 Google 的 Agent Starter Pack 建立一個智慧學習平台](https://medium.com/@tensr/9f75876bc618)

一個智慧學習平台，可適應個人學習風格並提供個人化的教育內容。此專案展示了如何使用 Agent Starter Pack 的範本和部署基礎設施來建立一個可用於生產環境的教育 AI agent。

### Production Monitoring Assistant by [norma](https://norma.dev/)
**儲存庫：** [adilmoumni/prod-monitoring-assistant](https://github.com/adilmoumni/prod-monitoring-assistant)
**部落格文章：** [在 Agentic Era Hackathon 上建立一個用於生產監控的 AI Agent](https://medium.com/norma-dev/building-an-ai-agent-for-production-monitoring-at-the-agentic-era-hackathon-ffa283dd391d)

一個為 Agentic Era Hackathon 建立的 AI 驅動的生產監控助理。此 agent 可協助 DevOps 團隊監控系統健康狀況、偵測異常並提供智慧見解以維護生產環境。

### Bob's Brain
**儲存庫：** [jeremylongshore/bobs-brain](https://github.com/jeremylongshore/bobs-brain)

一個完全使用 Google 的 Agent Development Kit (ADK) 和 Vertex AI Agent Engine 建立的生產級多 agent 系統。Bob's Brain 展示了進階的 ADK 模式，包括 agent-to-agent (A2A) 協定、帶有 ARV 閘道的全面 CI/CD，以及 Terraform-first 的基礎設施。

**主要功能：**
- **多 Agent 架構：** 協調器 (bob) + 工頭 (iam-senior-adk-devops-lead) + 8 個專家 agents
- **A2A 協定：** 具有工頭-工人模式的完整 AgentCard 實作
- **困難模式規則：** R1-R8 合規性強制執行 (僅限 ADK、漂移偵測、WIF 驗證)
- **卓越的 CI/CD：** 8 個帶有 ARV 驗證閘道和多階段核准的 GitHub Actions 工作流程
- **文件：** 141 份有組織的文件，包括 20 多個可在儲存庫之間重複使用的規範標準 (6767 系列)
- **生產模式：** 內嵌原始碼部署、冒煙測試、全面的錯誤處理

**技術：** ADK、Vertex AI Agent Engine、Cloud Run、Terraform、GitHub Actions (WIF)、Firestore
**部署：** Agent Engine (內嵌原始碼) + Cloud Run (A2A 閘道 + Slack webhook)

此專案可作為具有企業級 CI/CD 實踐的生產級 ADK agent 部門的參考實作。

---

*本節將定期更新，因為我們會審查並展示傑出的社群提交內容。*

## 📝 提交您的專案

使用 Agent Starter Pack 創造了驚人的東西嗎？ **[建立一個展示議題](https://github.com/GoogleCloudPlatform/agent-starter-pack/issues/new?labels=showcase)**，附上您的儲存庫 URL、專案描述和獨特功能。
