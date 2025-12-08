# Agent 範本

Agent Starter Pack 遵循「自備 Agent」的理念。它提供了數個可用於生產環境的 Agent 範本，旨在加速您的開發過程，同時提供使用您偏好的 Agent 框架或模式的靈活性。

## 可用範本


| Agent 名稱 | 描述 | 使用案例 |
|------------|-------------|----------|
| `adk_base` | 使用 Google 的 [Agent Development Kit](https://github.com/google/adk-python) 實作的基礎 ReAct Agent | 通用型對話 Agent |
| `adk_a2a_base` | 支援 [Agent2Agent (A2A) 協定](https://a2a-protocol.org/) 的 ADK Agent | 跨框架的分散式 Agent 通訊與互通性 |
| `agentic_rag` | 用於文件檢索與問答的 RAG Agent | 文件搜尋與問答 |
| `langgraph_base` | 使用 LangChain 的 [LangGraph](https://github.com/langchain-ai/langgraph) 實作的基礎 ReAct Agent | 基於圖形的對話 Agent |
| `adk_live` | 即時多模態 RAG Agent | 具備知識庫的音訊/視訊/文字聊天 |

## 選擇正確的範本

選擇範本時，請考量以下因素：

1.  **主要目標**：您是要建立一個對話機器人、一個基於文件的問答系統、一個任務自動化網路，還是其他東西？
2.  **核心模式/框架**：您是否偏好使用 Google 的 ADK、LangChain/LangGraph，或是直接實作像 RAG 這樣的模式？Starter Pack 支援多種方法。
3.  **推理複雜度**：您的 Agent 是否需要複雜的規劃與工具使用（如 ReAct），或者更著重於檢索與綜合（如基本的 RAG）？
4.  **協作需求**：您是否需要多個專業的 Agent 協同工作？
5.  **模態**：您的 Agent 是否需要處理或回應音訊、視訊，或者僅限文字？

## 範本詳情

### ADK 基礎 (`adk_base`)

此範本提供了一個使用 Google 的 [Agent Development Kit (ADK)](https://github.com/google/adk-python) 建構的 ReAct Agent 的最小範例。它展示了 ADK 的核心概念，如 Agent 建立和工具整合，從而實現推理和工具選擇。適用於：

*   在 Google Cloud 上開始進行 Agent 開發。
*   建構通用型對話 Agent。
*   學習 ADK 框架和 ReAct 模式。

### ADK A2A 基礎 (`adk_a2a_base`)

此範本將 Google 的 [Agent Development Kit (ADK)](https://github.com/google/adk-python) 與 [Agent2Agent (A2A) 協定](https://a2a-protocol.org/) 整合，實現了跨不同框架和語言的分散式 Agent 通訊與互通性。它展示了 ADK 的核心概念，同時為建構分散式 Agent 系統提供了標準化介面。適用於：

*   探索 A2A 協定和 Agent 互通性模式。
*   建構跨框架通訊的分散式、多 Agent 系統。
*   實作基於微服務的 Agent 架構。

### Agentic RAG (`agentic_rag`)

此範本基於 ADK，實作了[檢索增強生成 (Retrieval-Augmented Generation, RAG)](https://cloud.google.com/use-cases/retrieval-augmented-generation?hl=en)，並帶有一個可用於生產環境的資料擷取管線，用於基於文件的問答。它讓您可以擷取、處理和嵌入自訂資料，以提高回應的相關性。功能包括：

*   用於自訂資料的自動化資料擷取管線。
*   靈活的資料儲存選項：[Vertex AI Search](https://cloud.google.com/vertex-ai-search-and-conversation) 和 [Vertex AI Vector Search](https://cloud.google.com/vertex-ai/docs/vector-search/overview)。
*   生成自訂嵌入以增強語意搜尋。
*   從檢索到的上下文中合成答案。
*   透過 Terraform 進行基礎架構部署，並可選擇 CI/CD 執行器（Google Cloud Build 或 GitHub Actions）。

### LangGraph 基礎 (`langgraph_base`)

此範本提供了一個使用 [LangGraph](https://langchain-ai.github.io/langgraph/) 建構的 ReAct Agent 的最小範例。它支援 [Agent2Agent (A2A) 協定](https://a2a-protocol.org/) 整合，實現了跨框架的分散式 Agent 通訊與互通性。它為開發具有圖形結構的 Agent 提供了一個絕佳的起點，提供：

*   建構具有明確狀態管理和複雜推理流程的 Agent。
*   對 Agent 行為和工具協調進行細粒度控制。
*   支援 A2A 協定的分散式、多 Agent 系統。

### Live API (`adk_live`)

此範本由 Google Gemini 提供支援，展示了一個使用 [Vertex AI Live API](https://cloud.google.com/vertex-ai/generative-ai/docs/live-api) 的即時、多模態對話式 RAG Agent。功能包括：

*   處理音訊、視訊和文字互動。
*   利用工具呼叫。
*   透過 WebSockets 進行即時雙向通訊，實現低延遲聊天。
*   可用於生產環境的 Python 後端 (FastAPI) 和 React 前端。
*   包含意見回饋收集功能。

## 自訂範本

所有範本都是作為起點提供的，並設計用於自訂：

1.  選擇最符合您需求的範本。
2.  基於所選範本建立一個新的 Agent 實例。
3.  熟悉程式碼結構，重點關注 Agent 邏輯、工具定義和任何 UI 元件。
4.  修改和擴充程式碼：根據需要調整提示、新增或移除工具、整合不同的資料來源、變更推理邏輯或更新框架版本。

祝您建構 Agent 愉快！
