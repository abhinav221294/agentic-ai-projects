
# Finnie AI — Deployment Guide

## 1. Deployment Overview

Finnie AI is a Streamlit-based agentic financial assistant
that supports local execution and Docker-based deployment.

The application can also be deployed on AWS using
container-based infrastructure.

A continuously running cloud deployment is not required
for local development or demonstration.

## 2. Prerequisites

- Python 3.12
- Git
- Docker (optional for local execution)
- OpenAI API key
- Finnhub API key
- Tavily API key
- Other API credentials, depending on enabled integrations

## 3. Clone the Repository

```bash
git clone https://github.com/abhinav221294/agentic-ai-projects.git
cd agentic-ai-projects/finnie_ai
```

## 4. Create a Virtual Environment

### Windows

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Linux / macOS

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

## 5. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For development and testing dependencies:

```bash
python -m pip install -r requirements_dev.txt
```

## 6. Environment Configuration

Create a local `.env` file using `.env.example`.

### Windows

```powershell
Copy-Item .env.example .env
```

### Linux / macOS

```bash
cp .env.example .env
```

Configure the required variables:

```env
OPENAI_API_KEY=
ALPHA_VANTAGE_API_KEY=
FINNHUB_API_KEY=
SERPAPI_API_KEY=
TAVILY_API_KEY=
APP_USERS=
API_KEYS=
```

Populate the variables required by your selected workflows
with your own credentials.

Never commit the populated `.env` file to GitHub.

## 7. Knowledge Base Configuration

Finnie AI uses ChromaDB for retrieval-augmented generation.

The original financial knowledge documents and generated
vector database are maintained privately.

To configure an independent knowledge base:

1. Prepare your own financial knowledge documents.
2. Locate the document ingestion and embedding
   implementation in the repository.
3. Configure the appropriate document location.
4. Process the documents and generate embeddings.
5. Initialize the ChromaDB collection.
6. Verify that the RAG agent can retrieve relevant context.

Use compatible embedding and collection configurations
when building and querying the vector database.

The generated ChromaDB directory is excluded from
version control.

## 8. Run Locally

From the Finnie AI project directory:

```bash
python -m streamlit run app.py
```

Open:

http://localhost:8501

Use the URL printed by Streamlit if a different port
is assigned.

## 9. Docker Deployment

Build the container image using the existing Dockerfile.

```bash
docker build -t finnie-ai:latest .
```

Assuming the Dockerfile starts Streamlit on its default
port (8501), run:

```bash
docker run -d \
  --name finnie-ai \
  --env-file .env \
  -p 8501:8501 \
  finnie-ai:latest
```

Verify the container:

```bash
docker ps
docker logs finnie-ai
```

Open:

http://localhost:8501

If the Dockerfile uses a different internal port,
adjust the port mapping accordingly.

For RAG functionality, ensure the container has access
to the configured knowledge base and vector database.

Stop and remove the container:

```bash
docker stop finnie-ai
docker rm finnie-ai
```

## 10. AWS Deployment Architecture

The following diagram illustrates a container-based
AWS deployment option.

```mermaid
flowchart TD
    A[User Browser] --> B[Application Load Balancer]
    B --> C[ECS / Fargate]
    D[Amazon ECR] --> C
    E[Secrets Manager] --> C
    C --> F[OpenAI API]
    C --> G[Financial Data APIs]
    C --> H[Search APIs]
    C --> I[ChromaDB Storage]
    C --> J[CloudWatch Logs]
```

## 11. AWS Services

| Service | Purpose |
| --- | --- |
| Amazon ECR | Container image repository |
| Amazon ECS | Container orchestration |
| AWS Fargate | Managed container compute |
| Application Load Balancer | Application traffic routing |
| AWS Secrets Manager | Secure credential management |
| Amazon EFS | Optional persistent storage for ChromaDB |
| Amazon CloudWatch | Application logs and monitoring |
| AWS IAM | Access and permission management |

## 12. AWS Deployment Procedure

### Step 1: Container Preparation

- Build the Docker image locally.
- Verify that the application starts successfully.
- Test the required agent workflows.

### Step 2: Container Registry

- Create an Amazon ECR repository.
- Authenticate Docker with ECR.
- Tag the Finnie AI image.
- Push the tagged image to ECR.

### Step 3: ECS Configuration

- Create an ECS cluster.
- Configure a Fargate task definition.
- Reference the ECR container image.
- Configure CPU and memory resources.
- Configure the Streamlit container port.
- Configure logging and IAM permissions.

### Step 4: Secrets Configuration

Store the required API credentials in AWS Secrets Manager.

Configure the ECS task definition to inject the secrets
into the container as environment variables.

### Step 5: Persistent Storage

If the ChromaDB index must survive container restarts,
configure suitable persistent storage.

Amazon EFS is one possible option.

Ensure the application uses the correct mounted
storage location.

### Step 6: Application Networking

- Configure an Application Load Balancer.
- Configure a suitable target group.
- Configure security groups.
- Configure the ECS service.
- Verify application accessibility.
- Configure HTTPS for a public deployment.

### Step 7: Monitoring

- Review CloudWatch application logs.
- Monitor task failures and resource utilization.
- Check external API errors.
- Review infrastructure and API usage costs.

## 13. Deployment Verification

- [ ] Application starts successfully
- [ ] Streamlit interface is accessible
- [ ] Environment variables are configured
- [ ] Router selects the appropriate agent
- [ ] Market data retrieval works
- [ ] News retrieval works
- [ ] Risk agent produces a response
- [ ] Advisor agent produces a response
- [ ] RAG agent retrieves knowledge when configured
- [ ] Non-financial queries are handled appropriately
- [ ] Credentials are not exposed

## 14. Troubleshooting

| Issue | Possible Resolution |
| --- | --- |
| Application fails to start | Check dependencies and logs |
| Invalid API credentials | Verify environment variables |
| No market data | Check provider availability and ticker |
| RAG returns no results | Verify the ChromaDB collection |
| Docker container exits | Inspect container logs |
| Application is inaccessible on AWS | Check networking and load balancer configuration |
| Provider rate limit | Review API quota and request volume |

## 15. Cost Management

To avoid unnecessary cloud expenditure:

- Run the application locally during development.
- Deploy cloud resources only when required.
- Monitor external API usage.
- Configure AWS budget alerts.
- Stop unused ECS services.
- Review unused load balancers, storage and network resources.
- Remove resources that are no longer required.

Stopping an application does not necessarily eliminate
all associated AWS charges.

## 16. Deployment Status

Local execution and containerization are documented.

The AWS architecture represents a supported deployment
design. A currently accessible public deployment URL
has not been verified.

## 17. Related Documentation

- [Project README](../README.md)
- [System Architecture](ARCHITECTURE.md)

