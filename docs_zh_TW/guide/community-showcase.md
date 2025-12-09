# 🌟 社群展示

歡迎來到 Agent Starter Pack 社群展示！本頁面重點介紹我們社群使用 Agent Starter Pack 的精彩專案、實作和創意用途。

## 🔍 探索社群專案

**[在 GitHub 上瀏覽所有社群 agent →](https://github.com/search?q=Agent+generated+with+%5B%60googleCloudPlatform%2Fagent-starter-pack%60%5D&type=code)**

了解開發人員如何在實際應用程式中使用我們的範本。

## 精選專案

### Sherlock by [Devoteam](https://devoteam.com/)
**儲存庫：** [jasonquekavalon/agentic-era-hack](https://github.com/jasonquekavalon/agentic-era-hack)
**影片：** [在 Agentic Era Hackathon 建立用於錯誤日誌檢測和修復的 AI Agent](https://www.youtube.com/watch?v=i_nb9EpTVF0)

一個智慧日誌分析 agent，適用於擁有大型應用程式景觀並生成大量日誌條目的企業。Sherlock 調查具有不同警告等級和訊息的日誌條目，根據嚴重性自動建立 Jira 票證，甚至可以在微服務版本推出期間檢測問題並在 Cloud Run 上觸發自動回滾。

### Smart Learning Platform by [tensr](https://tensr.be/)
**儲存庫：** [jossehuybrechts/smart-learning](https://github.com/jossehuybrechts/smart-learning)
**部落格文章：** [使用 Google 的 Agent Starter Pack 建立智慧學習平台](https://medium.com/@tensr/9f75876bc618)

一個適應個人學習風格並提供個人化教育內容的智慧學習平台。此專案展示如何使用 Agent Starter Pack 的範本和部署基礎設施建立生產就緒的教育 AI agent。

### Production Monitoring Assistant by [norma](https://norma.dev/)
**儲存庫：** [adilmoumni/prod-monitoring-assistant](https://github.com/adilmoumni/prod-monitoring-assistant)
**部落格文章：** [在 Agentic Era Hackathon 建立用於生產監控的 AI Agent](https://medium.com/norma-dev/building-an-ai-agent-for-production-monitoring-at-the-agentic-era-hackathon-ffa283dd391d)

為 Agentic Era Hackathon 建立的 AI 驅動生產監控助理。此 agent 協助 DevOps 團隊監控系統健康狀況、檢測異常，並提供用於維護生產環境的智慧見解。

### Bob's Brain
**儲存庫：** [jeremylongshore/bobs-brain](https://github.com/jeremylongshore/bobs-brain)

完全使用 Google 的 Agent Development Kit (ADK) 和 Vertex AI Agent Engine 建立的生產級多 agent 系統。Bob's Brain 展示進階 ADK 模式，包括 agent-to-agent (A2A) 協定、具有 ARV 閘道的全面 CI/CD，以及 Terraform 優先的基礎設施。

**主要功能：**
- **多 Agent 架構：** Orchestrator (bob) + foreman (iam-senior-adk-devops-lead) + 8 個專業 agent
- **A2A 協定：** 具有 foreman-worker 模式的完整 AgentCard 實作
- **困難模式規則：** R1-R8 合規執行（僅 ADK、漂移檢測、WIF 驗證）
- **CI/CD 卓越：** 8 個 GitHub Actions 工作流程，具有 ARV 驗證閘道和多階段核准
- **文件：** 141 個組織的文件，包括 20 多個可跨儲存庫重複使用的規範標準（6767 系列）
- **生產模式：** 內聯來源部署、煙霧測試、全面的錯誤處理

**技術：** ADK、Vertex AI Agent Engine、Cloud Run、Terraform、GitHub Actions (WIF)、Firestore
**部署：** Agent Engine（內聯來源）+ Cloud Run（A2A 閘道 + Slack webhook）

此專案是具有企業 CI/CD 實務的生產級 ADK agent 部門的參考實作。

---

*本部分將定期更新，因為我們會審查並展示傑出的社群提交。*

## 📝 提交您的專案

使用 Agent Starter Pack 建立了精彩的東西嗎？**[建立展示 issue](https://github.com/GoogleCloudPlatform/agent-starter-pack/issues/new?labels=showcase)**，並提供您的儲存庫 URL、專案說明和獨特功能。
