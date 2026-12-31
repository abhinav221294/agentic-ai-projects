
# Content Blitz AI — Deployment Guide

## 1. Deployment Overview

Content Blitz AI is a full-stack agentic AI application
with a React frontend, FastAPI backend, PostgreSQL
with pgvector, and Redis.

The repository supports local execution and
Docker-based backend deployment.

An AWS cloud deployment architecture is also documented.

## 2. Prerequisites

- Python 3.12
- Git
- Node.js and npm
- Docker and Docker Compose
- PostgreSQL with pgvector
- Redis
- Anthropic API key
- Google Gemini API key
- OpenAI API key
- Tavily API key

PostgreSQL and Redis can be started through Docker Compose.

## 3. Clone the Repository

```bash
git clone https://github.com/abhinav221294/agentic-ai-projects.git
cd agentic-ai-projects/content_blitz_ai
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

## 5. Install Backend Dependencies

From the project root:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For development and evaluation:

```bash
python -m pip install -r requirements-dev.txt
```

## 6. Environment Configuration

Create a `.env` file in the project root, alongside
`docker-compose.yml`.

```env
OPENAI_API_KEY=
GOOGLE_API_KEY=
ANTHROPIC_API_KEY=
TAVILY_API_KEY=

CLAUDE_MODEL=claude-3-5-haiku-latest
GEMINI_MODEL=gemini-2.5-flash
IMAGE_MODEL=gpt-image-1
EMBEDDING_MODEL=gemini-embedding-001

POSTGRES_USER=content_blitz_user
POSTGRES_PASSWORD=replace_with_password
POSTGRES_DB=content_blitz
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

REDIS_HOST=localhost
REDIS_PORT=6379

SECRET_KEY=replace_with_random_secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

APP_BASE_URL=http://127.0.0.1:8000
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Model identifiers must be available to the corresponding
provider account.

Generate a secure local authentication secret:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Never commit the populated `.env` file.

## 7. Start PostgreSQL and Redis

From the project root:

```bash
docker compose up -d postgres redis
docker compose ps
```

Verify the database:

```bash
docker compose exec postgres pg_isready -U content_blitz_user -d content_blitz
```

Verify Redis:

```bash
docker compose exec redis redis-cli ping
```

Redis should return:

```text
PONG
```

The FastAPI startup lifecycle automatically initializes
the database schema and enables the pgvector extension.

The configured PostgreSQL user must have the necessary
database permissions.

## 8. Start the Backend

From the project root with the virtual environment active:

```bash
cd backend
python -m uvicorn src.web_app.api.app:app --reload --host 127.0.0.1 --port 8000
```

Backend URL:

http://127.0.0.1:8000

Swagger Documentation:

http://127.0.0.1:8000/docs

OpenAPI Specification:

http://127.0.0.1:8000/openapi.json

## 9. Start the Frontend

Open a second terminal and navigate to the frontend
directory.

```bash
cd agentic-ai-projects/content_blitz_ai/frontend
npm ci
npm run dev
```

Open:

http://localhost:5173

Verify that the frontend API client is configured
to communicate with the local FastAPI backend.

## 10. Frontend Production Build

```bash
npm run build
```

The generated production assets can be deployed using
static website hosting or an appropriate web server.

## 11. Docker-Based Backend Deployment

The current Docker Compose configuration defines:

- PostgreSQL
- Redis
- FastAPI backend

The React frontend is started separately.

For container-based backend execution, update the
database and cache hosts in `.env`:

```env
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
REDIS_HOST=redis
REDIS_PORT=6379
```

Start the infrastructure:

```bash
docker compose up -d postgres redis
docker compose ps
```

After PostgreSQL becomes healthy:

```bash
docker compose up -d --build backend
```

Verify the deployment:

```bash
docker compose ps
docker compose logs -f backend
```

Access the backend:

http://localhost:8000/docs

Start the frontend separately using the frontend
instructions above.

Stop the containerized services:

```bash
docker compose down
```

The PostgreSQL named volume is retained.

Do not delete Docker volumes unless removal of persistent
application data is intentional.

## 12. AWS Deployment Architecture

![Content Blitz AI AWS Architecture](../Content%20Blitz%20AI%20AWS%20Architecture.png)

## 13. AWS Deployment Components

The following table describes a cloud deployment design
suitable for the application architecture.

| AWS Service | Purpose |
| --- | --- |
| Amazon ECR | Backend container image registry |
| Amazon ECS | Container orchestration |
| AWS Fargate | Managed container compute |
| Application Load Balancer | Backend request routing |
| Amazon S3 | Frontend static asset hosting |
| Amazon CloudFront | Frontend content delivery |
| Amazon RDS PostgreSQL | Managed persistent database |
| pgvector on PostgreSQL | Semantic memory storage |
| Amazon ElastiCache | Managed Redis-compatible cache |
| AWS Secrets Manager | Application credentials |
| Amazon CloudWatch | Logs and monitoring |
| AWS IAM | Access and permissions |

These services describe a deployment option, not a
confirmation that every resource is currently provisioned.

## 14. AWS Deployment Procedure

### Step 1: Build the Backend Container

- Verify the existing backend Dockerfile.
- Build and test the container locally.
- Confirm that the FastAPI health endpoint responds.

### Step 2: Push the Backend Image

- Create an Amazon ECR repository.
- Authenticate Docker with ECR.
- Tag the backend image.
- Push the image to ECR.

### Step 3: Configure Database and Cache

- Create a PostgreSQL database with pgvector support.
- Configure a Redis-compatible cache.
- Configure private network connectivity.
- Store connection credentials securely.
- Verify database initialization permissions.

### Step 4: Configure ECS

- Create an ECS cluster.
- Create a Fargate task definition.
- Reference the container image in ECR.
- Configure container port 8000.
- Configure CPU and memory resources.
- Configure environment variables and secrets.
- Configure CloudWatch logging.

### Step 5: Configure the Backend Load Balancer

- Create an Application Load Balancer.
- Configure a target group for the backend.
- Configure the health check.
- Configure security groups and network access.
- Configure HTTPS for public access.

### Step 6: Deploy the Frontend

Build the production React application:

```bash
npm ci
npm run build
```

- Configure the frontend to use the deployed backend URL.
- Upload production assets to the frontend hosting
  location.
- Configure CloudFront or another suitable delivery layer.
- Configure HTTPS and application routing.

### Step 7: Configure Application URLs

- Configure the backend application URL.
- Update allowed CORS origins.
- Verify frontend-to-backend communication.
- Verify authentication and streaming responses.
- Confirm generated image URLs are accessible.

Generated images and other files require an appropriate
persistent or shared storage strategy when running
multiple backend instances.

### Step 8: Monitoring

- Monitor backend logs in CloudWatch.
- Review application health checks.
- Monitor database and cache connectivity.
- Review AI API usage and infrastructure costs.

## 15. Deployment Verification Checklist

- [ ] Frontend is accessible
- [ ] Backend health check succeeds
- [ ] Swagger documentation loads
- [ ] Authentication works
- [ ] Conversation creation works
- [ ] Blog generation works
- [ ] LinkedIn generation works
- [ ] Research-assisted generation works
- [ ] Image generation works
- [ ] Streaming text responses work
- [ ] Redis memory works
- [ ] PostgreSQL persistence works
- [ ] Semantic memory retrieval works
- [ ] Credentials are not publicly exposed
- [ ] Public deployment works in a private browser window,
      if a public deployment is enabled

## 16. Troubleshooting

| Issue | Possible Resolution |
| --- | --- |
| Backend import error | Run the Uvicorn command from backend/ |
| Database connection error | Check credentials, host and port |
| pgvector initialization error | Verify extension support and database permissions |
| Redis connection error | Check Redis service and hostname |
| Frontend CORS error | Configure the allowed frontend origin |
| Invalid LLM API key | Verify provider credentials |
| Model unavailable | Verify model identifier and account access |
| Image fails to load | Check static storage and APP_BASE_URL |
| Streaming fails | Review backend logs and proxy configuration |
| Docker service unhealthy | Run docker compose ps and inspect logs |
| AWS endpoint unavailable | Check ECS task status, target group and security groups |

## 17. Cost Management

Local development avoids continuously running AWS
hosting resources, although external AI APIs may
still incur usage charges.

For cloud deployments:

- Use conditional research to limit search API calls.
- Monitor LLM and image-generation usage.
- Avoid unnecessarily large evaluation batches.
- Configure AWS budget alerts.
- Stop unused ECS services.
- Review continuing RDS, cache, load balancer,
  networking and storage charges.
- Remove unused infrastructure when appropriate.

Stopping an ECS service alone does not guarantee
that all AWS infrastructure charges will stop.

## 18. Deployment Status

Local execution and Docker-based backend deployment
are documented in this repository.

The AWS architecture illustrates a cloud deployment
design. A currently accessible public deployment URL
has not been verified.

## 19. Related Documentation

- [Project README](../README.md)
- [System Architecture](ARCHITECTURE.md)
