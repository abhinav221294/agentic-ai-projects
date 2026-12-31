
# Content Blitz AI — System Architecture

## 1. Architecture Overview

Content Blitz AI is a full-stack, multi-agent AI content
marketing assistant designed to generate research-informed
blogs, LinkedIn posts and visual content.

The system combines specialized AI agents, conditional
research, persistent memory, multiple LLM providers and
independent evaluation pipelines.

## 2. System Design

![Content Blitz AI Architecture](../content_blitz_architecture.png)

## 3. Application Architecture

```mermaid
flowchart TD
    A[User] --> B[React and TypeScript Frontend]
    B --> C[FastAPI Backend]
    C --> D[LangGraph Orchestration]
    D --> E[Specialized Agents]
    E --> F[Anthropic Claude]
    E --> G[Google Gemini]
    E --> H[OpenAI]
    E --> I[Tavily Search]
    C <--> J[(Redis)]
    C <--> K[(PostgreSQL and pgvector)]
    E --> L[Content Response]
    L --> C
    C --> B
```

## 4. Agentic Workflow

```mermaid
flowchart TD
    A[User Query] --> B[Query Handler]
    B --> C{Intent Classification}
    C -->|Blog or LinkedIn| D[Research Decision Agent]
    C -->|Image| E[Image Generation Agent]
    C -->|Unsupported| F[Fallback Agent]
    D --> G{Research Required?}
    G -->|Yes| H[Research Agent]
    G -->|No| I[Strategist Agent]
    H --> I
    I --> J[Content Dispatcher]
    J -->|Blog| K[Blog Writer Agent]
    J -->|LinkedIn| L[LinkedIn Writer Agent]
    K --> M[Final Response]
    L --> M
    E --> M
    F --> M
```

Research is conditionally executed for blog and LinkedIn
generation. It provides relevant information to the
downstream content creation workflow.

## 5. Agent Responsibilities

| Agent | Responsibility | Expected Output |
| --- | --- | --- |
| Query Handler | Classifies user intent | Routing decision |
| Research Decision | Determines whether research is necessary | Research decision |
| Research Agent | Retrieves and synthesizes external information | Research context |
| Strategist | Prepares content strategy | Content structure and strategy |
| Blog Writer | Generates long-form blog content | Structured blog |
| LinkedIn Writer | Generates professional social content | LinkedIn post |
| Image Agent | Executes AI image generation | Generated image |
| Fallback Agent | Handles unsupported requests | Fallback response |

## 6. Multi-Provider AI Integration

| Provider | Purpose |
| --- | --- |
| Anthropic Claude | Content generation and LLM workflows |
| Google Gemini | Research-related and LLM tasks |
| Google Gemini Embeddings | Semantic memory embeddings |
| OpenAI | AI image generation |
| Tavily | External web research |

Multiple provider integrations allow the system to use
different AI capabilities for different tasks.

Automatic cross-provider failover is not implied by
the presence of multiple integrations.

## 7. Memory Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Memory Manager]
    B --> C[(Redis Short-Term Memory)]
    B --> D[(PostgreSQL Persistent Memory)]
    B --> E[Gemini Embeddings]
    E --> F[(pgvector Semantic Memory)]
    C --> G[Conversation Context]
    D --> G
    F --> G
    G --> H[Agent Workflow]
    H --> I[Generated Response]
    I --> B
```

### Short-Term Memory

Redis supports recent conversation context and fast
access to short-term messages.

### Persistent Memory

PostgreSQL stores application records, including users,
conversations, messages and memories.

### Semantic Memory

pgvector supports semantic similarity search over
stored embeddings.

Gemini embeddings are used for configured semantic memory
retrieval, with a vector dimension of 3072.

## 8. Research and Content Generation

```mermaid
flowchart LR
    A[Content Request] --> B[Research Decision]
    B -->|Research Required| C[Web Retrieval]
    C --> D[Research Synthesis]
    D --> E[Content Strategy]
    B -->|No Research| E
    E --> F[Content Writer]
    F --> G[Generated Content]
```

Conditional research reduces unnecessary search calls
for requests that do not require external information.

Research findings provide additional context to the
content-generation agents.

## 9. Backend API Architecture

FastAPI provides the API layer connecting the frontend,
authentication, memory management and agent workflows.

| Method | Endpoint | Responsibility |
| --- | --- | --- |
| GET | / | Application health check |
| POST | /conversation | Create a conversation |
| POST | /generate | Execute the generation workflow |
| POST | /generate/stream | Stream supported text output |
| GET | /docs | Swagger API documentation |
| GET | /openapi.json | OpenAPI schema |

Content generation endpoints require authentication.

Blog and LinkedIn workflows support streaming output.
Image generation returns a non-streamed JSON response.

## 10. Evaluation Architecture

```mermaid
flowchart TD
    A[Evaluation Dataset] --> B[Intent Evaluation]
    A --> C[Research Decision Evaluation]
    A --> D[Tool Calling Evaluation]
    A --> E[Research Quality Evaluation]
    A --> F[LLM Output Validation]
    A --> G[Final Output Evaluation]
    E --> H[RAGAS Metrics]
    G --> I[LLM-as-a-Judge]
    B --> J[Evaluation Results]
    C --> J
    D --> J
    F --> J
    H --> J
    I --> J
```

| Evaluation Component | Purpose |
| --- | --- |
| Intent Evaluation | Validates intent classification |
| Research Decision | Evaluates research selection |
| Tool Calling | Validates tool selection and invocation |
| Research Quality | Evaluates retrieval and synthesis |
| LLM Output Validation | Checks expected output formats |
| LLM-as-a-Judge | Evaluates generated content quality |

## 11. Reported Evaluation Results

| Metric | Reported Result |
| --- | --- |
| Tool Calling Accuracy | 100% |
| Research Quality | 6/6 |
| LLM Output Validation | 12/12 |
| Final Output Quality | 4.02/5 |

These results correspond to the existing project
evaluation datasets and configuration.

They do not represent guaranteed production performance.

## 12. Project Structure

```text
content_blitz_ai/
├── backend/
│   ├── src/
│   │   ├── agents/
│   │   ├── auth/
│   │   ├── core/
│   │   ├── embeddings/
│   │   ├── integrations/
│   │   ├── memory/
│   │   ├── prompts/
│   │   ├── tools/
│   │   ├── web_app/
│   │   └── workflows/
│   ├── evaluation/
│   ├── static/
│   └── Dockerfile
├── frontend/
│   ├── src/
│   ├── public/
│   └── Dockerfile
├── tests/
├── docs/
├── docker-compose.yml
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## 13. Architectural Design Decisions

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| LangGraph | Explicit conditional agent orchestration | Workflow complexity |
| Specialized agents | Separation of responsibilities | Integration overhead |
| Multi-provider AI | Task-specific AI capabilities | Multiple API dependencies |
| Conditional research | Reduces unnecessary API calls | Research decision accuracy |
| React and FastAPI | Separation of frontend and backend | Additional deployment complexity |
| PostgreSQL and pgvector | Persistent and semantic memory | Database maintenance |
| Redis | Fast short-term memory | Additional infrastructure |
| Independent evaluation | Component-level quality assessment | Evaluation costs |

## 14. Security and Observability

- JWT-based authentication
- Environment-based credential management
- Configurable CORS origins
- Workflow trace information
- Request-cost metadata
- Separation of application layers
- Persistent conversation storage

Further production hardening should include access
control reviews, rate limiting, monitoring and HTTPS.

## 15. Future Improvements

- Standalone research-report workflow
- Broader evaluation datasets
- Automated regression testing
- Enhanced cost optimization
- Provider fallback mechanisms
- Improved observability and monitoring

## 16. Related Documentation

- [Project README](../README.md)
- [Deployment Guide](DEPLOYMENT.md)
