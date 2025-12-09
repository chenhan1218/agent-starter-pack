# Agent 範本

Agent Starter Pack 遵循「自帶 agent」的方法。它提供數個生產就緒的 agent 範本，旨在加速您的開發，同時提供使用您偏好的 agent 框架或模式的彈性。

## 可用範本


| Agent 名稱 | 說明 | 使用案例 |
|------------|-------------|----------|
| `adk_base` | 使用 Google 的 [Agent Development Kit](https://github.com/google/adk-python) 實作的基礎 ReAct agent | 通用對話式 agent |
| `adk_a2a_base` | 支援 [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/) 的 ADK agent | 分散式 agent 通訊以及跨框架互操作性 |
| `agentic_rag` | 用於文件檢索和問答的 RAG agent | 文件搜尋和問答 |
| `langgraph_base` | 使用 LangChain 的 [LangGraph](https://github.com/langchain-ai/langgraph) 實作的基礎 ReAct agent | 基於圖形的對話式 agent |
| `adk_live` | 即時多模態 RAG agent | 音訊/視訊/文字聊天與知識庫 |

## 選擇正確的範本

選擇範本時，請考慮以下因素：

1.  **主要目標**：您是要建立對話機器人、文件問答系統、任務自動化網路，還是其他項目？
2.  **核心模式/框架**：您對 Google 的 ADK、LangChain/LangGraph 或直接實作 RAG 等模式有偏好嗎？Starter Pack 支援各種方法。
3.  **推理複雜度**：您的 agent 是否需要複雜的規劃和工具使用（如 ReAct），還是更專注於檢索和合成（如基本 RAG）？
4.  **協作需求**：您是否需要多個專業 agent 協同工作？
5.  **模態**：您的 agent 是否需要處理或回應音訊、視訊，還是僅處理文字？

## 範本詳細資訊

### ADK Base (`adk_base`)

此範本提供使用 Google 的 [Agent Development Kit (ADK)](https://github.com/google/adk-python) 建立的 ReAct agent 最小範例。它展示核心 ADK 概念，如 agent 建立和工具整合，實現推理和工具選擇。適用於：

*   在 Google Cloud 上開始 agent 開發。
*   建立通用對話式 agent。
*   學習 ADK 框架和 ReAct 模式。

### ADK A2A Base (`adk_a2a_base`)

此範本整合 Google 的 [Agent Development Kit (ADK)](https://github.com/google/adk-python) 與 [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/)，實現分散式 agent 通訊和跨不同框架與語言的互操作性。它展示核心 ADK 概念，同時提供建立分散式 agent 系統的標準化介面。適用於：

*   探索 A2A 協定和 agent 互操作性模式。
*   建立跨框架通訊的分散式多 agent 系統。
*   實作基於微服務的 agent 架構。

### Agentic RAG (`agentic_rag`)

基於 ADK 建立，此範本實作 [Retrieval-Augmented Generation (RAG)](https://cloud.google.com/use-cases/retrieval-augmented-generation?hl=en)，並配備用於基於文件問答的生產就緒資料擷取管道。它允許您擷取、處理和嵌入自訂資料以增強回應相關性。功能包括：

*   自訂資料的自動化資料擷取管道。
*   靈活的資料儲存選項：[Vertex AI Search](https://cloud.google.com/vertex-ai-search-and-conversation) 和 [Vertex AI Vector Search](https://cloud.google.com/vertex-ai/docs/vector-search/overview)。
*   生成自訂嵌入以增強語義搜尋。
*   從檢索的上下文合成答案。
*   透過 Terraform 部署基礎設施，並可選擇 CI/CD 執行器（Google Cloud Build 或 GitHub Actions）。

### LangGraph Base (`langgraph_base`)

此範本提供使用 [LangGraph](https://langchain-ai.github.io/langgraph/) 建立的 ReAct agent 最小範例。它支援 [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/) 整合，實現分散式 agent 通訊和跨框架互操作性。它是開發具有基於圖形結構的 agent 的絕佳起點，提供：

*   使用明確狀態管理和複雜推理流程建立 agent。
*   對 agent 行為和工具編排的精細控制。
*   支援 A2A 協定的分散式多 agent 系統。

### Live API (`adk_live`)

由 Google Gemini 提供支援，此範本展示使用 [Vertex AI Live API](https://cloud.google.com/vertex-ai/generative-ai/docs/live-api) 的即時多模態對話式 RAG agent。功能包括：

*   處理音訊、視訊和文字互動。
*   利用工具呼叫。
*   透過 WebSocket 進行即時雙向通訊，實現低延遲聊天。
*   生產就緒的 Python 後端（FastAPI）和 React 前端。
*   包含意見回饋收集功能。

## 自訂範本

所有範本都作為起點提供，並設計為可自訂：

1.  選擇最接近您需求的範本。
2.  根據所選範本建立新的 agent 實例。
3.  熟悉程式碼結構，重點關注 agent 邏輯、工具定義和任何 UI 元件。
4.  修改和擴充程式碼：調整提示、新增或移除工具、整合不同的資料來源、變更推理邏輯，或根據需要更新框架版本。

祝您建立 agent 愉快！
