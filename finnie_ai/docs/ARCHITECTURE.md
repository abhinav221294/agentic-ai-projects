

# Finnie AI — System Architecture

## 1. Architecture Overview

Finnie AI is a modular agentic financial assistant designed
to understand natural-language financial queries and route
them to specialized agents.

The system combines:

- Hybrid rule-based and LLM-based intent classification
- Agent-specific tool execution
- External financial data and search APIs
- Retrieval-Augmented Generation (RAG)
- Conversational interaction through Streamlit

## 2. System Architecture Diagram

![Finnie AI Architecture](../agent_workflow.png)

## 3. Agentic Workflow

```mermaid
flowchart TD
    A[User Query] --> B[Streamlit UI]
    B --> C[Query Preprocessing]
    C --> D[Hybrid Router Agent]
    D --> E{Sufficient Rule Signals?}
    E -->|Yes| F[Intent Classification]
    E -->|No| G[LLM Fallback]
    G --> F
    F --> H[Market Agent]
    F --> I[News Agent]
    F --> J[Advisor Agent]
    F --> K[Risk Agent]
    F --> L[RAG Agent]
    F --> M[Non-Finance Filter]
    H --> N[Final Response]
    I --> N
    J --> N
    K --> N
    L --> N
    M --> N
```

## 4. Agent Responsibilities

| Agent | Responsibility | Expected Output |
| --- | --- | --- |
| Router | Classifies user intent | Selected agent |
| Market | Retrieves financial market data | Market information |
| News | Retrieves relevant financial news | News summary |
| Advisor | Generates informational financial guidance | Financial considerations |
| Risk | Evaluates financial risk factors | Risk assessment |
| RAG | Retrieves relevant financial knowledge | Context-grounded explanation |

## 5. Hybrid Routing Strategy

The routing system combines deterministic rules and
LLM-based classification.

### Rule-Based Classification

High-confidence intent signals are used to identify
straightforward financial queries.

### LLM-Based Classification

Ambiguous or complex queries are classified using an LLM
when rule-based signals are insufficient.

### Routing Priority

The documented priority for overlapping intent signals is:

Market > News > Advisor > RAG > Risk

This approach aims to balance classification accuracy,
latency, explainability and API usage.

## 6. RAG Architecture

```mermaid
flowchart TD
    A[Financial Knowledge Documents] --> B[Document Processing]
    B --> C[Text Chunking]
    C --> D[Embedding Generation]
    D --> E[(ChromaDB)]
    F[User Query] --> G[Semantic Retrieval]
    E --> G
    G --> H[Retrieved Context]
    H --> I[LLM Generation]
    I --> J[Grounded Response]
```

The knowledge base contains financial text documents
prepared for domain-specific retrieval.

ChromaDB provides vector storage and semantic retrieval.

The original knowledge documents and generated vector
database are maintained privately and are not distributed
with the public repository.

## 7. External Service Integrations

| Service | Purpose |
| --- | --- |
| OpenAI | Intent classification and response generation |
| Yahoo Finance | Financial market data |
| Finnhub | Financial data integration |
| Tavily | External web search |
| ChromaDB | Vector storage and knowledge retrieval |

## 8. Project Structure

```text
finnie_ai/
├── agents/
├── graph/
├── tests/
├── tools/
├── ui/
├── utils/
├── docs/
├── app.py
├── image_extract.py
├── agent_workflow.png
├── requirements.txt
├── requirements_dev.txt
├── Dockerfile
└── README.md
```

## 9. Architectural Design Decisions

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Hybrid routing | Balances efficiency and flexibility | Rule maintenance and LLM dependency |
| Specialized agents | Separation of responsibilities | Orchestration complexity |
| ChromaDB | Semantic knowledge retrieval | Index maintenance |
| External APIs | Access to financial information | Rate limits and service availability |
| Streamlit | Rapid application development | Limited frontend customization |
| LangGraph | Modular agent orchestration | Workflow and state complexity |

## 10. Evaluation Results

| Metric | Reported Result |
| --- | --- |
| Router Accuracy | 100% (71/71) |
| Router Consistency | 100% (8/8) |
| Precision | 1.00 |
| Recall | 1.00 |
| RAG Retrieval Accuracy | 95% |
| Grounded Answer Rate | 100% |

These results represent the existing project evaluation
datasets and do not guarantee performance on unseen queries.

## 11. Security and Privacy

- API credentials are managed through environment variables.
- Actual credentials are excluded from version control.
- The original knowledge base is maintained privately.
- Generated vector database files are excluded from Git.
- External API responses require appropriate validation.

## 12. Future Improvements

- Confidence-based routing
- Multi-intent orchestration
- Feedback-driven classification
- Multi-turn memory optimization
- Expanded RAG evaluation
- Improved observability and cost monitoring

## 13. Related Documentation

- [Project README](../README.md)
- [Deployment Guide](DEPLOYMENT.md)
