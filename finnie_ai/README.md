# Finnie AI

**An agentic financial research and decision-support assistant powered by hybrid intent routing, specialized agents, external financial data, and retrieval-augmented generation (RAG).**

Finnie AI identifies what a user is asking, selects an appropriate financial capability, and generates a response using the selected agent and its tools.

**Author:** Abhinav Anand  
**Repository:** [Finnie AI source code](https://github.com/abhinav221294/agentic-ai-projects/tree/main/finnie_ai)

## Evaluation highlights

| Metric | Reported result |
| --- | ---: |
| Router classification accuracy | 100% (71/71) |
| Router consistency | 100% (8/8) |
| Router precision / recall | 1.00 / 1.00 |
| RAG retrieval accuracy | 95% |
| Grounded answer rate | 100% |

These are project-reported results on the existing evaluation datasets and configuration. They are not guarantees of accuracy on unseen financial questions, real-time market feeds, or investment outcomes. See [Testing and evaluation](#testing-and-evaluation) for the detailed results.

## Table of contents

- [Problem statement](#problem-statement)
- [Project overview](#project-overview)
- [Architecture and agent workflow](#architecture-and-agent-workflow)
- [Technology stack](#technology-stack)
- [Local setup](#local-setup)
- [Usage examples](#usage-examples)
- [Testing and evaluation](#testing-and-evaluation)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Limitations and future improvements](#limitations-and-future-improvements)

## Problem statement

Financial information is distributed across market-data providers, news sources, financial documents, and other research tools. A single natural-language question can require a current stock quote, an explanation of a financial concept, recent news, a risk assessment, or general investment education.

A conventional chatbot that relies only on an LLM may select the wrong tool, answer from outdated knowledge, or conflate distinct user intents. A purely rule-based system can also struggle with ambiguous wording, paraphrases and mixed-intent requests.

Finnie AI addresses this orchestration problem by combining lightweight deterministic signals with LLM-based intent classification and modular domain agents. Its central objective is to route each financial query to the relevant capability before generating a response.

## Project overview

### Objectives

- Identify user intent across multiple financial query categories.
- Route high-confidence requests using rules and use an LLM for ambiguous cases.
- Integrate financial market data, external news and document-based knowledge.
- Separate financial reasoning, risk analysis, market retrieval and knowledge retrieval into modular agents.
- Filter non-financial queries rather than treating every prompt as an investment question.
- Evaluate routing behavior independently of downstream content quality and latency.
- Provide a simple conversational interface for local experimentation and demonstration.

### Core capabilities

| Capability | Description |
| --- | --- |
| Hybrid query router | Combines rule-based signals and LLM fallback for intent classification. |
| Market information | Retrieves available stock prices and market information through external data integrations. |
| Financial news | Retrieves relevant external news and updates. |
| Risk analysis | Discusses financial risks and safety considerations. |
| Advisory | Generates informational investment and portfolio-related guidance. |
| Knowledge retrieval | Uses ChromaDB-backed RAG to answer financial definitions and document-grounded questions. |
| Non-finance filtering | Detects requests outside the intended domain. |
| Interactive UI | Streamlit interface for submitting natural-language queries. |

### Intended users

Individuals learning financial concepts, analysts exploring public market information, and developers studying tool-based financial AI workflows.

**Scope:** Finnie AI is an educational and research-oriented software project, not a licensed financial advisory service, securities trading system, or guarantee of investment performance.

## Architecture and agent workflow

### Architecture diagram

![Finnie AI architecture](agent_workflow.png)

### High-level routing workflow

```mermaid
flowchart TD
    U[User query] --> P[Preprocessing]
    P --> R[Hybrid router]
    R --> D{Rule signals sufficient?}
    D -->|Yes| C[Selected intent]
    D -->|No or ambiguous| L[LLM classification]
    L --> C
    C -->|Market| M[Market agent]
    C -->|News| N[News agent]
    C -->|Advisor| A[Advisor agent]
    C -->|Knowledge| K[RAG agent]
    C -->|Risk| S[Risk agent]
    C -->|Non-finance| X[Out-of-domain response]
    M --> O[Final response]
    N --> O
    A --> O
    K --> O
    S --> O
    X --> O
```

This diagram illustrates the documented conceptual flow; the source implementation determines exact execution paths and agent state transitions.

### Hybrid router

The router uses intent signals from the query to determine which specialized capability is appropriate.

| Intent | Example signals | Intended route |
| --- | --- | --- |
| Market | Price, stock quote, market value | Market |
| News | Latest, updates, headlines | News |
| Advisory | Should, suggest, best, portfolio | Advisor |
| Knowledge | What is, explain, definition | RAG |
| Risk | Risky, safe, exposure | Risk |
| Non-financial | Irrelevant topics | Non-finance filter |

These examples are signals, not exhaustive rules. The original routing design documents the following priority order for overlapping signals:

```text
Market > News > Advisor > RAG > Risk
```

When lightweight rules do not resolve the intent, LLM-based classification provides a fallback for complex or ambiguous phrasing. The router should be evaluated against mixed-intent queries to ensure that priority handling does not mask a user's primary request.

### Agent responsibilities

The following input/output descriptions are conceptual interfaces; they do not imply separate HTTP endpoints, exact Python signatures, or that every capability is invoked in a single execution.

| Agent | Input | Responsibility | Expected output |
| --- | --- | --- | --- |
| Router | User query and available context | Classify financial intent and select a route | Agent category or out-of-domain classification |
| Market | Market-related query, instrument or ticker | Obtain available market information using financial data integrations | Market facts and data-oriented explanation |
| News | Request for financial updates | Obtain relevant news and search results | Summary of relevant financial developments |
| Advisor | Investment or portfolio question | Generate informational decision-support context and discuss trade-offs | Educational considerations, not an executable investment order |
| Risk | Risk or safety question | Assess relevant dimensions of financial risk | Risk-focused explanation and caveats |
| RAG | Financial concept or knowledge question | Retrieve relevant knowledge from the vector store and use it as context | Document-informed explanation |

### Knowledge retrieval

The documented RAG architecture uses ChromaDB to store and retrieve relevant knowledge. PDF processing dependencies enable document ingestion, and LangChain provides retrieval and model-integration support.

```mermaid
flowchart LR
    D[Financial documents] --> P[Load and process]
    P --> E[Embedding and indexing]
    E --> V[(ChromaDB)]
    Q[Knowledge query] --> R[Retrieve relevant context]
    V --> R
    R --> L[LLM with retrieved context]
    L --> A[Grounded response]
```

The diagram describes the retrieval pattern. The actual embedding model, collection name, persistence path, ingestion command, and source-document requirements should be checked in the repository configuration before rebuilding its index.

## Technology stack

### AI orchestration and knowledge retrieval

| Technology | Documented version | Purpose |
| --- | --- | --- |
| Python | 3.12 | Runtime for the agents, tools, evaluations and UI. |
| LangGraph | 0.2.45 | Stateful orchestration framework included for agent workflows. |
| LangChain | 0.2.17 | LLM application abstractions, tools, prompts and retrieval integrations. |
| LangChain Community | 0.2.17 | Community integrations and document/tool utilities. |
| LangChain OpenAI | 0.1.23 | Connects LangChain to OpenAI models. |
| OpenAI SDK | 1.43.0 | LLM integration for classification and generation. |
| LangChain Chroma | 0.1.4 | Integrates the retrieval pipeline with ChromaDB. |
| ChromaDB | 0.5.3 | Vector storage and similarity-based retrieval. |
| PyPDF | 4.3.1 | PDF document loading and text processing support. |
| tiktoken | 0.7.0 | Tokenization utilities. |

### External data and search

| Technology | Documented version | Purpose |
| --- | --- | --- |
| Yahoo Finance via yfinance | 1.3.0 | Retrieval of available financial instrument and market data. |
| Finnhub API | 2.4.18 (Python SDK) | External financial market and news data integration. |
| Tavily API | 0.3.3 (Python SDK) | Web search and retrieval for current financial information. |
| SerpApi client (`google-search-results`) | 2.4.2 | Search integration dependency; configuration is optional in the original README. |
| Alpha Vantage | Optional configuration | Additional market-data provider hook listed in the original setup; active use is not established by the supplied README. |

### Application and supporting libraries

| Technology | Documented version | Purpose |
| --- | --- | --- |
| Streamlit | 1.37.1 | Conversational UI and local web application. |
| pandas / NumPy | 2.2.2 / 1.26.4 | Financial data processing and numerical operations. |
| Matplotlib / Graphviz | 3.8.4 / 0.20.3 | Visualization and workflow-diagram support. |
| python-dotenv | 1.0.1 | Load local environment configuration without embedding credentials in code. |
| Pydantic | 2.8.2 | Structured data validation. |
| typing-extensions | 4.12.2 | Python typing compatibility. |
| httpx | 0.27.0 | HTTP client utilities. |
| cryptography | 42.0.8 | Cryptographic utilities included in the dependency set. |
| Unidecode | 1.3.8 | Text normalization utilities. |

Versions reflect the original project README, not a fresh dependency audit. Use the repository's own [requirements.txt](requirements.txt) as the installation source of truth. A listed dependency does not by itself verify that every associated feature is active.

### Architectural decisions and trade-offs

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Rule-first hybrid routing | Makes straightforward classifications inexpensive and explainable. | Rules may become brittle, especially when words match several intents. |
| LLM fallback | Handles ambiguity and phrasing variation beyond deterministic signals. | Adds potential latency, API costs and non-deterministic classification behavior. |
| Specialized financial agents | Separates responsibilities and makes individual capabilities testable. | Higher orchestration and integration complexity than a single chatbot. |
| External financial APIs | Enables access to market and news information beyond the model's training data. | Provider availability, coverage, freshness and usage limits vary. |
| ChromaDB-backed RAG | Grounds knowledge answers in indexed documents. | Quality depends on the source corpus, chunking, embeddings and retrieval relevance. |
| Streamlit UI | Supports rapid iteration and a simple Python-based demo. | Less control over custom frontend architecture than a separate frontend and API. |

These choices explain the design rationale; they are not measured provider-to-provider cost or performance comparisons.

## Local setup

The following setup uses the repository location and the application command documented in the original README. Run commands from the Finnie AI project directory unless stated otherwise.

### 1. Prerequisites

- Git
- Python 3.12
- OpenAI API credentials
- Finnhub and Tavily credentials for workflows that use those providers
- Internet access for external API requests
- Any local financial documents or existing ChromaDB index required by the RAG workflow

Graphviz system binaries may additionally be needed if regenerating diagrams with the Graphviz package.

### 2. Clone the repository

```bash
git clone https://github.com/abhinav221294/agentic-ai-projects.git
cd agentic-ai-projects/finnie_ai
```

### 3. Create a virtual environment

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Check the active Python interpreter:

```bash
python --version
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The dependency set is pinned in the project requirements. Do not blindly upgrade individual libraries, since the LangChain, OpenAI and ChromaDB integrations may have compatibility constraints.

### 5. Configure environment variables

Create a private `.env` file in the Finnie AI project directory.

```dotenv
# LLM provider
OPENAI_API_KEY=your_openai_api_key

# Market data
FINNHUB_API_KEY=your_finnhub_api_key

# Web search
TAVILY_API_KEY=your_tavily_api_key

# Optional integrations documented in the original configuration
# ALPHA_VANTAGE_API_KEY=your_alpha_vantage_key
# SERPAPI_API_KEY=your_serpapi_key

# Optional access-control configuration
# APP_USERS=local_test_user
# API_KEYS=replace_with_a_private_test_key
```

| Variable | Purpose |
| --- | --- |
| `OPENAI_API_KEY` | Authorizes OpenAI classification and generation requests. |
| `FINNHUB_API_KEY` | Authorizes Finnhub financial data requests. |
| `TAVILY_API_KEY` | Authorizes Tavily search requests. |
| `ALPHA_VANTAGE_API_KEY` | Optional market-data provider configuration. |
| `SERPAPI_API_KEY` | Optional search provider configuration. |
| `APP_USERS`, `API_KEYS` | Optional access-control settings; confirm how these are interpreted in the current implementation. |

Verify the current OpenAI model configuration and provider availability before running the application. Never commit the `.env` file, API keys or credentials. Optional variables can remain unset unless a selected integration requires them.

### 6. Prepare RAG data

Before testing the knowledge route:

1. Confirm the expected financial document source and ChromaDB persistence directory in the source configuration.
2. Use the existing index if the repository includes one and it is compatible with the configured embeddings.
3. If rebuilding is necessary, identify the repository's ingestion/indexing script and supply the intended documents.
4. Ensure the index was built with the same embedding model and collection configuration used during retrieval.

The original README does not identify the exact ingestion command or index location. Avoid guessing a CLI command or treating an empty ChromaDB collection as a successful setup.

### 7. Start the Streamlit application

```bash
python -m streamlit run app.py
```

Open the URL printed in the terminal, normally [http://localhost:8501](http://localhost:8501).

The startup command assumes `app.py` is at the project root, as documented in the original README. If the repository has moved the entry point, use the actual Streamlit script rather than creating a new one.

### 8. Verify application behavior

- Open the Streamlit application.
- Submit one request for each route using the examples below.
- Confirm that the selected agent matches the primary intent.
- Verify market and news requests against their source and timestamps.
- Confirm that the knowledge route retrieves relevant indexed documents.
- Check that an unrelated query is handled by the non-finance filter.
- Review API errors, logs and quota before executing larger test batches.

Stop the local application with Ctrl+C.

## Usage examples

The examples below are illustrative smoke tests. The expected output describes intended behavior, not independently recorded model responses or financial recommendations.

| Test query | Expected route | Expected behavior |
| --- | --- | --- |
| "What is the latest available price of MSFT?" | Market | Retrieve available instrument data and identify timing or availability limitations. |
| "Summarize recent news about the semiconductor industry." | News | Retrieve and summarize relevant news, noting sources and publication dates where available. |
| "What is compound interest?" | RAG | Retrieve relevant financial knowledge and produce an accessible explanation. |
| "What risks are associated with holding a concentrated stock portfolio?" | Risk | Explain relevant risk factors and uncertainties. |
| "What factors should someone consider when choosing between an index fund and an individual stock?" | Advisor | Explain financial considerations and trade-offs without presenting a guaranteed outcome. |
| "Write me a poem about the ocean." | Non-finance | Identify an unsupported non-financial request. |
| "Explain what market volatility means in simple words." | RAG (verify classifier behavior) | Distinguish a definition request from live market-data retrieval. |

For mixed-intent cases, compare the selected route to the routing policy and the test case's expected intent rather than assuming all requested capabilities are executed.

## Testing and evaluation

### Run router tests

From the Finnie AI directory with the virtual environment active, the original README documents:

```bash
python -m tests.test_router
```

Review the test script and its requirements before running it. Tests that trigger the LLM fallback or external integrations may incur API charges. The exact RAG evaluation entry point was not included in the original README.

### Router performance

| Metric | Reported result |
| --- | ---: |
| Overall router accuracy | 100% (71/71) |
| Router consistency | 100% (8/8) |
| Precision | 1.00 |
| Recall | 1.00 |

### Routing breakdown

| Route | Correct cases / total | Reported accuracy |
| --- | ---: | ---: |
| Advisor | 31/31 | 100% |
| RAG | 18/18 | 100% |
| Risk | 7/7 | 100% |
| Market | 6/6 | 100% |
| News | 5/5 | 100% |
| Non-finance filtering | 4/4 | 100% |
| **Total** | **71/71** | **100%** |

### Latency

| Metric | Reported result |
| --- | ---: |
| Router average latency (reported range) | ~50–150 ms |
| Router maximum latency | ~200 ms |

These are previously reported router measurements, not end-to-end response times. The original README does not specify benchmarking hardware, test repetitions or whether live API fallback calls were included.

### Retrieval and grounding

| Metric | Reported result |
| --- | ---: |
| Retrieval accuracy | 95% |
| Grounded answer rate | 100% |
| Context relevance score | 1.00 |
| Average confidence (reported range) | 0.55–0.70 |

The supplied README does not identify the RAG evaluation dataset size or metric definitions. These figures should be interpreted within their original unknown evaluation scope, not as universal accuracy guarantees.

### Robustness

The original evaluation reports 100% paraphrase stability, noise handling and edge-case handling. It also describes coverage of:

- Mixed-intent questions
- Weak-signal questions
- Ambiguous phrasing
- Noisy user input

Sample sizes and methodology for these categories were not separately documented. Retain the test inputs, expected route, actual route, model ID, date, latency and errors for future benchmark reproducibility.

### Evaluation principles

1. Evaluate the router separately from individual agents.
2. Evaluate external data correctness and freshness separately from routing.
3. Use distinct test datasets for ambiguous, out-of-domain and previously unseen queries.
4. Assess RAG retrieval quality and answer grounding separately.
5. Avoid optimizing rules solely for the existing 71 cases; expand coverage with independent tests.

## Deployment

### Local development

Local Streamlit execution is the recommended way to review the project without paying for continuously running cloud infrastructure. Provider calls can still incur API charges.

### Cloud deployment considerations

For deployment to a hosted environment, package the application, install the pinned requirements, supply secrets securely, make the RAG corpus/index available, configure authentication, and verify that the public UI can access all required services.

An AWS-hosted deployment is possible as a separate infrastructure task, but no current public deployment URL or deployment configuration was verified while preparing this document. The README does not claim that a live cloud instance is available.

Before making the application public:

- Protect credentials and avoid placing provider API keys in browser-facing code.
- Apply suitable authentication, request limits and usage budgets.
- Confirm the market/news and RAG integrations work in the deployed environment.
- Configure HTTPS, error logging and appropriate persistent storage.
- Validate all supported routes in an unauthenticated browser session or using an authorized test account.

## Troubleshooting

| Symptom | Checks and resolution |
| --- | --- |
| Python module not found | Confirm that the virtual environment is active and the full requirements installation succeeded. |
| Streamlit command fails or file is missing | Run from `finnie_ai/`; confirm the actual application entry point. |
| Model authentication error | Check that the correct OpenAI API key is available to the application's process. |
| Provider rate limit or missing market data | Check quota, ticker formatting, market coverage and provider availability. |
| News retrieval returns no results | Check the search API key, query specificity and provider limits. |
| RAG returns irrelevant or empty content | Confirm the expected vector index exists and uses compatible embeddings; inspect the indexed corpus. |
| Wrong agent is selected | Compare the query to the routing priority, inspect rule matches and LLM fallback behavior, and add a regression test. |
| Router tests fail to import | Run the documented module command from the project root and check the test module path. |
| Dependency installation conflict | Use a clean Python 3.12 environment; verify the actual pinned requirements before modifying versions. |

## Security and cost management

- Keep OpenAI and search/financial API credentials in private environment configuration.
- Do not submit private portfolio details or other sensitive financial information to external models unless their data-handling terms are suitable.
- Treat external web content and retrieved documents as untrusted; guard against misleading or adversarial inputs.
- Review source timestamps, instrument identifiers and the provenance of financial data.
- Prefer lightweight deterministic routing when sufficient; use LLM calls for ambiguity.
- Limit evaluation batches, retries and search requests to avoid unnecessary costs.
- Review provider usage and set budgets or quotas where supported.
- Keep the system informational; require appropriate human review before relying on generated financial guidance.

## Limitations and future improvements

### Current limitations

- Reported routing accuracy is measured on a finite evaluation dataset. Correct routing does not establish that an agent's response is factually correct or financially suitable.
- Financial data can be delayed, incomplete, incorrect or unavailable through external providers.
- RAG answers depend on indexed source quality and coverage; grounding does not automatically eliminate hallucinations.
- Mixed-intent requests can be difficult for a priority-based single-route architecture.
- Evaluation reproducibility requires explicit corpus details, model IDs, metric definitions and rerun logs.
- Current public deployment availability has not been verified.

### Planned improvements

- Confidence-based routing with calibrated thresholds and explicit abstention.
- Embedding-based intent classification and comparison against rule/LLM baselines.
- Fine-tuned intent classification and feedback-driven evaluation.
- More independent, adversarial and multi-intent regression tests.
- Multi-turn memory optimization.
- Reproducible RAG ingestion and benchmark documentation.
- Improved response provenance, data freshness indicators and operational observability.

## Author

**Abhinav Anand** — [GitHub profile](https://github.com/abhinav221294)

## License

The original project README identifies the MIT License. Refer to the repository's LICENSE file, if present, for the applicable legal terms.
