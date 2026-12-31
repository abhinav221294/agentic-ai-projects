# Content Blitz AI

**A full-stack, multi-agent AI content marketing assistant that transforms natural-language requests into research-informed blogs, LinkedIn posts and generated visuals.**

Developed as the capstone for the Applied Agentic AI program (Arizona State University × Thunderbird School of Global Management).

**Author:** Abhinav Anand

**Source code:** [Content Blitz AI on GitHub](https://github.com/abhinav221294/agentic-ai-projects/tree/main/content_blitz_ai)

**Deployment:** Local development and Docker-based backend deployment are supported by the repository. An AWS deployment architecture is included; a publicly accessible instance is not currently verified. No continuously running AWS infrastructure is needed to review the code or follow the local setup.

## Table of contents

- [Problem statement](#problem-statement)
- [Project overview](#project-overview)
- [Architecture and agent workflow](#architecture-and-agent-workflow)
- [Technology stack](#technology-stack)
- [Local setup](#local-setup)
- [Usage examples](#usage-examples)
- [API reference](#api-reference)
- [Project structure](#project-structure)
- [Testing and evaluation](#testing-and-evaluation)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Security and cost management](#security-and-cost-management)
- [Limitations and future improvements](#limitations-and-future-improvements)

## Problem statement

Content marketers, small businesses and independent creators often need to produce credible, engaging content across multiple channels with limited time and resources. Research, fact-checking, writing, adapting material to different formats and creating visuals involve separate tools and repetitive manual effort. Generic single-prompt writing assistants can produce text quickly, but may lack current research, context continuity, format-specific structure or systematic quality evaluation.

Content Blitz AI addresses this problem through an orchestrated multi-agent workflow that classifies a user's request, determines whether external research is needed, synthesizes relevant information, and delegates content creation to specialized agents. It brings these capabilities into a conversational web application with persistent context and measurable evaluation stages.

## Project overview

### Objectives

- Automate common content creation tasks through specialized agents rather than a single monolithic prompt.
- Generate blogs and professional social media posts with research when the request requires it.
- Generate accompanying visual content from natural-language descriptions.
- Preserve conversation history and retrieve relevant prior context for subsequent requests.
- Integrate multiple AI providers behind a modular workflow.
- Evaluate routing, tool selection, research quality and final content quality separately.
- Provide a reproducible local development workflow and a containerized backend architecture.

### Core capabilities

| Capability | Description |
| --- | --- |
| Intent classification | Determines the content type requested and routes the workflow. |
| Research decision | Determines whether blog or LinkedIn content requires external research. |
| Web research and synthesis | Retrieves information using Tavily and synthesizes relevant findings for downstream agents. |
| Blog generation | Produces structured long-form content. |
| LinkedIn post generation | Produces professional, platform-oriented content. |
| Image generation | Creates visual content using an OpenAI image model. |
| Conversational memory | Retrieves recent messages and relevant semantic memories; persists conversation data. |
| Streaming responses | Streams supported text-generation workflows through FastAPI; image requests return a non-streamed response. |
| Authentication | Provides an authenticated API workflow, with JWT and password-hashing dependencies. |
| Evaluation | Includes dedicated evaluators for intent, research decisions, tool calls, research quality, LLM outputs and final content. |
| Observability | Captures workflow trace information, execution details and request-cost metadata in the backend. |

### Intended users

Content creators, digital marketing teams, founders and professionals who want a unified interface for research-informed content creation and iterative refinement.

### Evaluation highlights

| Metric | Reported result |
| --- | ---: |
| Tool calling accuracy | 100% |
| Research quality | 6/6 |
| LLM output validation | 12/12 |
| Final output quality | 4.02/5 |

These are the project's previously reported results on its evaluation datasets and configuration, not independently validated production guarantees. See [Testing and evaluation](#testing-and-evaluation) for scope and reproduction instructions.

## Architecture and agent workflow

### System architecture

![Content Blitz AI agentic architecture](content_blitz_architecture.png)

The application uses a React frontend, FastAPI API layer, LangGraph orchestration, specialized agents and external AI services. PostgreSQL and Redis support persistent and short-term memory; pgvector enables semantic memory retrieval.

### Workflow execution

The following diagram summarizes routing implemented in [content_workflow.py](backend/src/workflows/content_workflow.py). Research is conditional for blog and LinkedIn creation, not a separate final-output route in the current graph.

```mermaid
flowchart TD
    A[User request] --> B[FastAPI and conversation context]
    B --> C[Query handler]
    C -->|Blog or LinkedIn| D[Research decision agent]
    C -->|Image| I[Image generation agent]
    C -->|Other or unsupported| F[Fallback agent]
    D -->|Research required| E[Research agent: retrieve and synthesize]
    D -->|Research not required| G[Strategist agent]
    E --> G
    G --> H[Content dispatcher]
    H -->|Blog| J[Blog writer]
    H -->|LinkedIn| K[LinkedIn writer]
    J --> L[Response]
    K --> L
    I --> L
    F --> L
    B -.-> M[(Redis and PostgreSQL / pgvector)]
    M -.-> B
```

The authenticated API initializes workflow state and retrieves conversation history and semantically relevant memories. The query handler determines intent, then conditional routing selects the next agent. Supported text requests can use a streaming execution path; image generation uses the regular workflow and returns JSON.

### Agent responsibilities

The following are conceptual input/output descriptions, not separate HTTP endpoints or exact Python signatures. Source modules are linked for implementation details.

| Agent / module | Responsibility | Input | Output |
| --- | --- | --- | --- |
| [Query handler](backend/src/agents/query_handler.py) | Classifies request and supports routing. | User query and workflow state | Intent and related routing state |
| [Research decision](backend/src/agents/research_decision_agent.py) | Determines whether external research is needed. | Query and classified intent | Research-required decision |
| [Research](backend/src/agents/research_agent.py) | Retrieves and synthesizes information. | Research query and state | Research findings/context for content creation |
| [Strategist](backend/src/agents/strategist_agent.py) | Prepares the content strategy for the selected format. | Request and available research | Content strategy |
| [Blog writer](backend/src/agents/blog_writer_agent.py) | Generates long-form content. | Query, strategy and available context | Blog content |
| [LinkedIn writer](backend/src/agents/linkedin_writer_agent.py) | Generates professional social content. | Query, strategy and available context | LinkedIn post |
| [Image agent](backend/src/agents/image_agent.py) | Executes image generation. | Visual request and workflow state | Generated image response / URL |
| [Fallback](backend/src/agents/fallback_agent.py) | Handles unsupported or unrecognized requests. | Query and state | Guidance or fallback response |

### Memory design

- **Redis:** supports short-term conversation state and recent messages.
- **PostgreSQL:** stores users, conversations, messages and persistent memories.
- **pgvector:** enables similarity search over vector embeddings for relevant contextual recall.
- **Gemini embeddings:** configured for semantic memory retrieval; vector dimension is set to 3,072 in the backend configuration.

The [memory manager](backend/src/memory/memory_manager.py) coordinates short-term and persistent storage. The API retrieves conversation history and semantic memories before running the content workflow.

## Technology stack

### AI, orchestration and research

| Technology | Version / configuration | Purpose |
| --- | --- | --- |
| LangGraph | 0.6.6 | Stateful graph orchestration, named agent nodes and conditional edges. |
| LangChain | 0.3.27 | Integrations and LLM application abstractions. |
| LangChain Core / Community | 0.3.75 / 0.3.29 | Core model, message and tool abstractions plus community integrations. |
| Anthropic Claude | Configured default: `claude-3-5-haiku-latest` | Text-generation integration, including content-writing workflows. |
| Google Gemini | Configured default: `gemini-2.5-flash` | Text-model integration for research-related and other LLM tasks. |
| Google Gemini embeddings | `gemini-embedding-001`, configured dimension 3,072 | Semantic vector representation and memory retrieval. |
| OpenAI | `gpt-image-1` (configured default) | Image generation and OpenAI integration. |
| Tavily API | `tavily-python==0.7.11` | External web research and information retrieval. |
| RAG | Architectural pattern | Retrieval-augmented generation for grounding content in retrieved context. |
| RAGAS | 0.2.15 (development requirements) | Research / RAG quality evaluation. |
| LLM-as-a-Judge | Evaluation approach | Qualitative scoring of generated content against evaluation criteria. |
| LangSmith | 0.4.14 | Optional tracing and observability integration. |

The provider SDKs and LangChain provider adapters are pinned in [requirements.txt](requirements.txt). Model identifiers are configuration defaults, not a guarantee that a provider will continue serving a particular model. Use supported models available to your account, preserving compatibility with prompts and embedding dimensions. Perplexity has an environment-variable hook in configuration; it is not required for the documented Tavily workflow, and active use has not been established here.

### Backend, data and security

| Technology | Version / configuration | Purpose |
| --- | --- | --- |
| Python | 3.12 (development baseline) | Backend, agent orchestration and evaluation runtime. |
| FastAPI | 0.116.1 | HTTP API, authenticated content endpoints and Swagger documentation. |
| Uvicorn | 0.35.0 | Runs the ASGI application locally and in the backend container. |
| Pydantic / pydantic-settings | 2.11.7 / 2.10.1 | Data validation and configuration support. |
| PostgreSQL | 17 in Compose | Persistent relational storage. |
| pgvector | PostgreSQL extension; Python client 0.4.1 | Vector embedding storage and similarity queries. |
| SQLAlchemy | 2.0.43 | ORM/database access and schema initialization. |
| psycopg2-binary | 2.9.10 | PostgreSQL driver. |
| Redis | Compose service; client 5.2.1 | Short-term memory and fast message access. |
| python-jose / Passlib / bcrypt | 3.5.0 / 1.7.4 / 4.1.3 | JWT and password-hashing support. |
| python-dotenv | 1.1.1 | Environment-based secret and settings loading. |
| Pillow | 11.3.0 | Image-processing utilities. |
| httpx / requests | 0.28.1 / 2.32.5 | HTTP integrations. |
| Tenacity / Loguru / python-json-logger | 9.1.2 / 0.7.3 / 2.0.7 | Retry and logging utilities included in the dependency set. |
| NumPy / pandas / tqdm | 2.3.2 / 2.3.1 / 4.67.1 | Numerical, tabular and progress utilities. |
| pytest / pytest-asyncio | 8.4.1 / 1.1.0 | Automated and asynchronous testing. |
| scikit-learn / Sentence Transformers | 1.7.1 / 5.1.0 (development requirements) | Evaluation metrics and embedding experimentation/support. |

### Frontend and infrastructure

| Technology | Version / configuration | Purpose |
| --- | --- | --- |
| React / React DOM | 19.x | Interactive conversational user interface. |
| TypeScript | 6.x | Typed frontend application code. |
| Vite | 8.x | Frontend development server and production build. |
| React Router DOM | 7.x | Client-side application routing. |
| Axios | 1.x | HTTP communication with the backend. |
| React Markdown / remark-gfm / rehype-highlight | 10.x / 4.x / 7.x | Markdown rendering, GitHub-flavored Markdown and code highlighting. |
| Oxlint | 1.x | Frontend linting. |
| Node.js / npm | Node 22.12+ recommended for current dependency set | JavaScript tooling and dependency installation. |
| Docker / Docker Compose | Backend Dockerfile and Compose configuration | Repeatable backend, database and cache deployment. |
| Nginx | Frontend configuration in repository | Static frontend serving / web-server configuration for deployment. |
| AWS | Architecture documented below | Cloud deployment design for separate application layers. |

The authoritative dependency manifests are [requirements.txt](requirements.txt), [requirements-dev.txt](requirements-dev.txt), and [frontend/package.json](frontend/package.json). Python Streamlit is listed in the requirements but the documented frontend is React, not Streamlit. A dependency's presence alone does not establish that every part of the application actively uses it.

### Design choices and trade-offs

| Decision | Reasoning | Trade-off / alternative |
| --- | --- | --- |
| LangGraph instead of a single prompt | Makes routing, conditional research and agent responsibilities explicit. | More state and orchestration complexity than a single chain; CrewAI is an alternative. |
| Multiple AI providers | Allows different types of tasks to use suitable model integrations. | More credentials, rate limits, costs and model compatibility considerations. Does not imply automatic provider failover. |
| Tavily instead of manually aggregating generic search results | Provides an AI-oriented web-search integration. | External service dependency and usage limits; a general search API is an alternative. |
| React + FastAPI instead of Streamlit alone | Separates UI concerns from backend APIs and supports a custom interactive frontend. | Separate build, configuration, CORS and deployment steps. |
| PostgreSQL + pgvector instead of a dedicated vector database | Keeps relational records and vector search in the same database ecosystem. | Vector indexing and database tuning may become important at larger scale. |
| Redis alongside PostgreSQL | Separates fast short-term state from durable relational storage. | An additional service must be configured and monitored. |
| Conditional research | Avoids unnecessary external search for requests where it is not required. | Quality depends on accuracy of research decisions. |
| Independent evaluators | Makes it easier to diagnose routing, retrieval and generation quality separately. | Evaluation coverage and LLM judgments require ongoing validation. |

## Local setup

The steps below assume a fresh clone. Commands are run from the `content_blitz_ai/` project directory unless specified otherwise. Local hosting avoids AWS infrastructure charges, but external AI/search APIs may incur usage charges.

### 1. Prerequisites

- Git
- Python 3.12
- Node.js 22.12+ and npm
- Docker Engine/Desktop with Compose v2 (recommended for local PostgreSQL and Redis), or equivalent locally installed services
- API credentials for Anthropic, Google Gemini, OpenAI and Tavily for the corresponding workflows

Check installations:

```bash
git --version
python --version
node --version
npm --version
docker compose version
```

### 2. Clone the repository

```bash
git clone https://github.com/abhinav221294/agentic-ai-projects.git
cd agentic-ai-projects/content_blitz_ai
```

### 3. Configure environment variables

Create a new `.env` file in the **project root** (alongside `docker-compose.yml`). This location is required by Compose and is discoverable by the backend's dotenv-based configuration. Use your own credentials; the following values are examples.

```dotenv
# External services
OPENAI_API_KEY=your_openai_api_key
GOOGLE_API_KEY=your_google_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
TAVILY_API_KEY=your_tavily_api_key

# Model configuration (verify availability with your provider)
CLAUDE_MODEL=claude-3-5-haiku-latest
GEMINI_MODEL=gemini-2.5-flash
IMAGE_MODEL=gpt-image-1
EMBEDDING_MODEL=gemini-embedding-001

# PostgreSQL (native backend + locally exposed database)
POSTGRES_USER=content_blitz_user
POSTGRES_PASSWORD=replace_with_a_strong_local_password
POSTGRES_DB=content_blitz
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Authentication
SECRET_KEY=replace_with_a_random_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Local application URLs
APP_BASE_URL=http://127.0.0.1:8000
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

# Optional administration configuration
# ADMIN_EMAIL=your_admin_email
# ADMIN_PASSWORD=your_admin_password
```

Generate a random secret locally, for example:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Copy the resulting value into your private `.env`. Never commit the file, actual API keys or passwords.

| Setting | Purpose |
| --- | --- |
| `*_API_KEY` | Authenticates the relevant external API calls. |
| `CLAUDE_MODEL`, `GEMINI_MODEL`, `IMAGE_MODEL` | Selects the requested provider's model. |
| `EMBEDDING_MODEL` | Selects the semantic-memory embedding model. |
| `POSTGRES_*` | Database name, credentials, host and port. |
| `REDIS_*` | Short-term memory service connection. |
| `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES` | JWT token configuration. |
| `APP_BASE_URL` | Backend URL used by the application, including generated URLs. |
| `CORS_ORIGINS` | Comma-separated origins allowed to access the API from a browser. |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Optional admin configuration if using administration features. |

Configuration source: [backend/src/core/config.py](backend/src/core/config.py). The evaluation configuration has separate model settings in that file; check those before executing evaluators.

### 4. Start PostgreSQL and Redis

From the project root, confirm Docker is running and start the two support services:

```bash
docker compose up -d postgres redis
docker compose ps
```

The Compose file uses `pgvector/pgvector:pg17` and a Redis image, with ports mapped according to `.env`. Wait for PostgreSQL to become healthy.

Check database and cache availability (replace the user/database if you changed them):

```bash
docker compose exec postgres pg_isready -U content_blitz_user -d content_blitz
docker compose exec redis redis-cli ping
```

Redis should respond with `PONG`. If using native database/cache installations instead, create the PostgreSQL user and database using your configured credentials, install pgvector, and ensure the configured ports are reachable.

The FastAPI lifespan automatically calls [init_database()](backend/src/memory/init_db.py), which executes `CREATE EXTENSION IF NOT EXISTS vector` and creates the application tables. The database user must have sufficient permissions.

### 5. Install backend dependencies

From the project root:

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**Linux / macOS**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For testing and evaluation development, also install:

```bash
python -m pip install -r requirements-dev.txt
```

### 6. Start the FastAPI backend

In the activated environment:

```bash
cd backend
python -m uvicorn src.web_app.api.app:app --reload --host 127.0.0.1 --port 8000
```

Check:

- [Health check](http://127.0.0.1:8000/) — returns application name, running status and version.
- [Swagger UI](http://127.0.0.1:8000/docs) — interactive API schema.
- [OpenAPI JSON](http://127.0.0.1:8000/openapi.json) — machine-readable API definition.

If schema initialization fails, confirm PostgreSQL credentials, database permissions and pgvector availability before proceeding.

### 7. Start the frontend

Open a second terminal, navigate to `content_blitz_ai/frontend`, then run:

```bash
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) (or the URL printed by Vite).

The frontend needs to target the running API at `http://127.0.0.1:8000` for local development. Check the frontend API client configuration if it points to a previously deployed backend. Keep the frontend origin in `CORS_ORIGINS`; restart the API after configuration changes.

To check the frontend production build:

```bash
npm run build
npm run lint
```

### 8. Verify the end-to-end flow

1. Confirm the FastAPI health check returns `status: running`.
2. Open the frontend and authenticate with a local test account.
3. Start a conversation and submit a blog or LinkedIn request.
4. Submit a follow-up prompt and check that relevant context is maintained.
5. Submit a text request requiring current information to exercise conditional web research.
6. Submit an image request and verify the returned image is displayed.
7. Review backend logs and browser network errors if any flow fails.

### 9. Stop local services

Stop the frontend/backend with Ctrl+C. From the project root:

```bash
docker compose down
```

The PostgreSQL named volume is retained by this command. Do not use `docker compose down -v` unless you intentionally want to delete local database data.

## Usage examples

These prompts are illustrative acceptance checks. Expected outputs describe the intended behavior, not recorded results or proof of successful execution.

| Workflow | Example prompt | Expected behavior |
| --- | --- | --- |
| Blog | "Write a beginner-friendly 800-word blog about retrieval-augmented generation, with clear headings and practical examples." | Blog intent is routed to the appropriate writer after strategy preparation. |
| Research-informed blog | "Write a blog about recent developments in AI-assisted software engineering using current sources." | Research decision should select retrieval when fresh evidence is necessary; findings inform the blog. |
| LinkedIn | "Create a professional LinkedIn post explaining why monitoring is important for AI agents. Include a strong opening and call to action." | Generates a LinkedIn-style post tailored to the requested topic. |
| Image | "Generate a clean illustration of a multi-agent AI system for a technology article, with blue and teal accents." | Returns a generated visual or image URL. |
| Follow-up | "Make the previous LinkedIn post more concise and suitable for engineering leaders." | Uses relevant conversation context to produce a revised response. |
| Unsupported input | "Help me with something unrelated to content creation." | Routes to fallback guidance rather than a supported content-generation flow. |

Always review AI-generated content for factual accuracy, appropriate tone and suitability before publishing.

## API reference

The API is implemented in [app.py](backend/src/web_app/api/app.py) and [routes.py](backend/src/web_app/api/routes.py). Authentication routes are implemented separately under [backend/src/auth/](backend/src/auth/). Swagger provides the exact authentication schemas as well as the content endpoint contracts.

### Content endpoints

| Method | Endpoint | Authentication | Input | Response |
| --- | --- | --- | --- | --- |
| GET | `/` | No | None | Application health, status and version |
| POST | `/conversation` | Required | None | New `conversation_id` |
| POST | `/generate` | Required | `query`, `conversation_id` | Structured content response |
| POST | `/generate/stream` | Required | `query`, `conversation_id` | Streaming text for supported text intents; JSON for image requests |
| GET | `/docs` | No (local API docs) | None | Swagger interface |
| GET | `/openapi.json` | No (local API schema) | None | OpenAPI JSON specification |

### Example authenticated request

Authenticate using the routes shown in Swagger and obtain a valid access token. Create a conversation before generating content.

```bash
curl -X POST http://127.0.0.1:8000/conversation \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Use the returned conversation ID in the next request (replace `1` with the actual ID):

```bash
curl -X POST http://127.0.0.1:8000/generate \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"Write a LinkedIn post about agentic AI.","conversation_id":1}'
```

PowerShell users can use `curl.exe` or the Swagger UI instead. The response schema includes `intent`, `response`, `workflow_step`, `status`, `active_agent`, `confidence`, `execution_time`, `image_url` and `trace`. Some fields are optional or depend on the selected workflow.

The streaming endpoint uses `text/event-stream` for supported blog/LinkedIn workflows; image generation returns JSON and is not token-streamed. Authentication and API keys must remain server-side.

## Project structure

```text
content_blitz_ai/
├── backend/
│   ├── src/
│   │   ├── admin/              # Administration modules
│   │   ├── agents/             # Specialized agent implementations
│   │   ├── auth/               # Authentication and dependencies
│   │   ├── config/             # Configuration modules
│   │   ├── core/               # Settings, routing, initialization, LLM services
│   │   ├── embeddings/         # Embedding-related implementation
│   │   ├── integrations/       # External service integrations
│   │   ├── memory/             # PostgreSQL, Redis and memory management
│   │   ├── prompts/            # Agent prompt definitions
│   │   ├── tools/              # Tool implementations
│   │   ├── utils/              # Shared utilities
│   │   ├── visualization/      # Visualization-related modules
│   │   ├── web_app/api/        # FastAPI app and routes
│   │   └── workflows/          # LangGraph orchestration and states
│   ├── evaluation/            # Evaluation datasets and evaluator scripts
│   ├── static/images/         # Generated image assets
│   └── Dockerfile
├── frontend/
│   ├── src/                   # React + TypeScript application
│   ├── public/
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   ├── nginx.conf
│   └── Dockerfile
├── tests/
├── docker-compose.yml
├── pytest.ini
├── requirements.txt
├── requirements-dev.txt
├── requirements-backup.txt
├── content_blitz_architecture.png
├── Content Blitz AI AWS Architecture.png
└── README.md
```

## Testing and evaluation

### Automated tests

Activate the Python virtual environment, install development dependencies and run from the project root (where `pytest.ini` and `tests/` reside):

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

Tests and integration evaluators may require the database, Redis, external API access or configured test data. Review their dependencies before execution.

### Evaluation framework

The project separates component-level evaluation from final content-quality evaluation.

| Evaluation stage | What is measured |
| --- | --- |
| Intent | Accuracy of classifying incoming requests. |
| Research decision | Whether the workflow correctly chooses to perform research. |
| Tool calling | Whether appropriate tools are selected and invoked. |
| Research quality | Retrieval success, synthesis success and relevant freshness/quality checks. |
| LLM output validation | Required format and validation-rule adherence. |
| Final output | Relevance, structure, accuracy, completeness, instruction following and format-specific content quality. |

### Run evaluators

From the `backend/` directory with the virtual environment active:

```bash
python evaluation/evaluators/intent_evaluator.py
python evaluation/evaluators/research_decision_evaluator.py
python evaluation/evaluators/tool_calling_evaluator.py
python evaluation/evaluators/research_quality_evaluator.py
python evaluation/evaluators/llm_output_evaluator.py
python evaluation/evaluators/final_output_evaluator.py
```

Run only the evaluators you need; LLM-based evaluations can incur API charges. If imports do not resolve when invoking a script directly, run it with `python -m evaluation.evaluators.<module_name>` from `backend/`, or configure the backend directory on the Python path.

The content-quality dataset is documented at:

```text
backend/evaluation/datasets/content/content_quality_cases.json
```

### Research and content scoring

RAGAS (0.2.15) supports research-quality evaluation, including faithfulness and relevance-oriented measures. The LLM-as-a-Judge evaluator assesses aspects such as technical depth, structure, beginner readability, professional tone, hooks, calls to action and instruction adherence, depending on the content format.

| Stage | Previously reported result | Interpretation |
| --- | ---: | --- |
| Tool calling | 100% | All assessed tool calls were reported correct. Total number of cases was not recorded in the previous README. |
| Research quality | 6/6 | Six assessed cases were reported successful. |
| LLM output validation | 12/12 | Twelve assessed outputs were reported to pass the validation criteria. |
| Final output quality | 4.02/5 | Reported aggregate content-quality score. |

Scores depend on the test cases, prompts, model configuration and evaluation criteria. These are not production SLAs or comparative provider benchmarks. Re-run with the current configuration before publishing updated results, and retain the date, model IDs, counts and logs for reproducibility.

## Deployment

### Local containerized backend

The current [docker-compose.yml](docker-compose.yml) defines three services: `postgres`, `redis` and `backend`. It does not include a frontend service.

To run the backend in Docker instead of using native Python, change the service hosts in the root `.env`:

```dotenv
POSTGRES_HOST=postgres
REDIS_HOST=redis
POSTGRES_PORT=5432
REDIS_PORT=6379
```

These names resolve on the Compose network. Keep the ports at their internal defaults for this configuration. Do not also run the native backend on port 8000.

```bash
docker compose up -d postgres redis
docker compose ps
# Once the database is healthy:
docker compose up -d --build backend
docker compose logs -f backend
```

The backend publishes port 8000; verify the health and Swagger endpoints. Start the frontend separately using the frontend instructions in [Local setup](#local-setup). For a native backend, restore `POSTGRES_HOST=localhost` and `REDIS_HOST=localhost`.

The Compose configuration persists PostgreSQL using a named volume and maps the backend static-image directory onto the host. Store local generated images outside version control if they are not intended as example assets.

### AWS architecture

![Content Blitz AI AWS deployment architecture](Content%20Blitz%20AI%20AWS%20Architecture.png)

The AWS diagram documents a cloud deployment design that separates the frontend, backend, container infrastructure, database, vector storage, cache, configuration and monitoring concerns.

A cloud deployment should configure the backend URL, allowed origins, secure secrets, persistent data and HTTPS, and verify all core flows from a clean browser session. This document does not represent the AWS architecture diagram as proof of a currently available public deployment.

**Reviewer's option:** run locally using the steps above rather than requiring an always-on cloud instance.

## Troubleshooting

| Symptom | Possible cause and resolution |
| --- | --- |
| `ModuleNotFoundError: src` | Run Uvicorn from `backend/` using `src.web_app.api.app:app`; ensure the correct virtual environment is active. |
| Database connection refused | Verify Compose services, database port and host. Native backend uses `localhost`; containerized backend uses `postgres`. |
| Vector extension or table initialization fails | Use a PostgreSQL instance with pgvector installed and ensure the configured database user can create the extension and tables. |
| Redis connection fails | Check `docker compose ps`, Redis host/port and `redis-cli ping`. |
| API returns 401 | Authenticate and send a valid bearer token; verify the secret and token expiration settings. |
| Browser shows CORS errors | Set `CORS_ORIGINS` to the exact frontend origin, including scheme and port; restart the backend. |
| Frontend connects to the wrong backend | Inspect the frontend API client configuration and browser requests; use the local API base URL for local testing. |
| Provider authentication, rate limit or model error | Check the corresponding API key, account quota and configured model identifier. A model may be unavailable to your account. |
| Embedding dimension mismatch | Confirm the embedding model and database vector dimensions agree (3072 in the current configuration). Do not change dimensions without planning a migration. |
| Generated image fails to load | Check the static URL, `APP_BASE_URL`, backend logs and image directory. |
| Frontend dependency or build failure | Check Node/npm versions; install from the lockfile using `npm ci` and review `npm run build` output. |
| Evaluation imports or model errors | Install development dependencies, run from `backend/`, and validate the evaluation model and embedding model identifiers independently. |

## Security and cost management

### Security considerations

- Do not publish API keys, database credentials, JWT secrets or private `.env` configuration.
- Keep all AI API credentials in the backend, not in browser-side variables.
- Use a random JWT secret, strong database passwords and HTTPS for a production deployment.
- Restrict CORS to trusted frontend origins and limit database/cache network exposure.
- Review authorization rules, rate limiting, generated-file access and input validation before making an instance publicly available.
- Treat generated text, external research results and retrieved context as untrusted data. Do not execute instructions from retrieved content without validation.

### Cost management

The workflow's conditional research can avoid unnecessary retrieval requests. The backend also records request-cost and trace metadata for observability. These measurements should be reviewed against actual provider billing.

Recommended operational practices (not a claim that every optimization is already implemented):

- Use local instances for development and demonstrations.
- Choose models appropriate to each task and set practical output limits.
- Perform web research and image generation only when needed.
- Limit retries and cap automated evaluation batches.
- Monitor provider usage, configure available spending limits, and review per-request costs.
- When using temporary cloud infrastructure, stop or remove unused compute and review continuing charges from databases, load balancers, storage and networking before assuming the cost is zero.

Local deployment removes the need for paid hosting, but API calls can still be billable.

## Limitations and future improvements

- The current graph uses research as an intermediate step for blogs and LinkedIn content, not a dedicated standalone research-report output.
- Evaluation scores represent limited project datasets and do not establish production reliability.
- Text and image generation depend on external model availability, connectivity, rate limits and usage budgets.
- Verify provider model identifiers and evaluation configuration before running the full suite.
- A publicly accessible deployment URL is not currently verified.
- Future enhancements may include a standalone research-report route, broader regression datasets, more reproducible benchmark reports, provider fallback testing, richer cost monitoring, and production hardening.

## License

No license is asserted here. Refer to the repository's applicable license terms, if provided.


## Additional Documentation

- [System Architecture](docs/ARCHITECTURE.md)
- [Deployment Guide](docs/DEPLOYMENT.md)

