# RAG 的資料擷取管道

Agent Starter Pack 簡化了將資料擷取整合到您的 agent 專案中。這對於需要文件處理和檢索的 agent 特別有用，例如檢索增強生成（RAG）應用程式。

## 概述

資料擷取自動化：

-   從各種來源載入資料。
-   處理和分塊文件。
-   使用 Vertex AI 生成嵌入。
-   將處理後的資料和嵌入儲存在 **Vertex AI Search** 或 **Vertex AI Vector Search** 中。
-   排程定期資料更新。

## 何時包含資料擷取

如果有以下情況，請考慮資料擷取：

-   您的 agent 需要搜尋或參考大量文件。
-   您正在開發基於 RAG 的應用程式。
-   您的 agent 的知識庫需要定期更新。
-   您希望保持 agent 的內容新鮮且可搜尋。

## 使用方式

### 專案建立

在專案建立期間透過兩種方式包含資料擷取：

1.  **自動包含**：某些 agent（例如為 RAG 設計的 `agentic_rag`）由於其性質會自動包含它。如果未指定，系統會提示您選擇資料儲存（`vertex_ai_search` 或 `vertex_ai_vector_search`）。

2.  **可選包含**：對於其他 agent，使用 `--include-data-ingestion` 旗標新增它，並使用 `--datastore`（或 `-ds`）指定所需的資料儲存：

    ```bash
    # 使用 Vertex AI Search
    agent-starter-pack create my-agent-project --include-data-ingestion -ds vertex_ai_search

    # 使用 Vertex AI Vector Search
    agent-starter-pack create my-agent-project --include-data-ingestion -ds vertex_ai_vector_search
    ```
    如果在使用 `--include-data-ingestion` 時省略 `--datastore`，系統會提示您選擇一個。

### 基礎設施設定

Terraform IaC 根據您選擇的資料儲存設定必要的基礎設施：

-   **Vertex AI Search**：資料儲存。
-   **Vertex AI Vector Search**：索引、索引端點和用於暫存資料的儲存桶。
-   必要的服務帳戶和權限。
-   管道成品的儲存桶。
-   BigQuery 資料集（如適用）。

## 開始使用

1.  建立您的專案並包含資料擷取，指定您的資料儲存：

    ```bash
    # 使用 Vertex AI Search 的範例
    agent-starter-pack create my-project -ds vertex_ai_search

    # 使用 Vertex AI Vector Search 的範例
    agent-starter-pack create my-project -ds vertex_ai_vector_search
    ```

2.  按照生成的 `data_ingestion/README.md` 中的設定說明進行操作。在執行資料管道之前，部署 Terraform 基礎設施（至少在您的開發專案中）。

## 深入了解

-   [Vertex AI Pipelines](https://cloud.google.com/vertex-ai/docs/pipelines/introduction) 用於管道管理。
-   [Vertex AI Search 文件](https://cloud.google.com/generative-ai-app-builder/docs/enterprise-search-introduction)用於搜尋功能。
-   [Vertex AI Vector Search 文件](https://cloud.google.com/vertex-ai/docs/vector-search/overview)用於向量資料庫功能。
