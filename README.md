<img src="frontend/public/logo.png" alt="ARIA logo" width="90">

# ARIA

[![CI](https://github.com/Syrinemaj/ariaa/actions/workflows/ci.yml/badge.svg)](https://github.com/Syrinemaj/ariaa/actions/workflows/ci.yml)

**Turn recorded browser traffic into documented APIs and governed automations.**

Many business applications have APIs that nobody has documented, so automating them means hours of manual investigation. ARIA starts from a HAR file, the network recording any browser can export. It finds the API behind the application, documents it, then turns a plain-language request such as *"Create an employee and assign them to a department"* into a reviewable execution plan.

Final-year engineering project by **Syrine Majdoub** (ESPRIT), completed during an internship at Sopra HR Software, February to August 2026.

## Features

- **API discovery:** removes noise, normalises URLs, merges duplicates and infers request and response schemas
- **Documentation:** searchable endpoint catalogue and OpenAPI export
- **Workflow detection:** groups related endpoints into business processes
- **Semantic search:** finds endpoints from questions in French or English
- **Plan generation:** builds ordered steps, dependencies and field mappings from an instruction
- **Bulk operations:** CSV or Excel upload, column mapping, validation and dry run
- **Governance:** risk scoring, admin approval, forbidden endpoints and audit log
- **Monitoring:** token usage and estimated cost per model, with Prometheus and Grafana

## How it works

```mermaid
flowchart LR
    A["HAR file"] --> B["Clean and filter"]
    B --> C["Normalise endpoints"]
    C --> D["Infer schemas"]
    D --> E["Group workflows"]
    E --> F[("API catalogue<br/>PostgreSQL + pgvector")]
    G["Plain-language<br/>instruction"] --> H["Search and plan"]
    F --> H
    H --> I{"Governance"}
    I -->|Allowed| J["Dry run or execution"]
    I -->|Needs approval| K["Admin review"]
    I -->|Blocked| L["Stopped"]
    K -->|Approved| J
```

ARIA is **rules first**: deterministic code does most of the analysis, and the language model is called for ambiguous cases, enrichment and planning. This keeps cost low and results easier to explain.

## Tech stack

| Layer | Tools |
| --- | --- |
| **API** | Python 3.11, FastAPI, SQLAlchemy, Alembic |
| **Background jobs** | Celery, Redis |
| **Database** | PostgreSQL 16, pgvector |
| **AI** | Amazon Bedrock: Nova Lite for text, Cohere Embed Multilingual v3 for embeddings |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS |
| **Operations** | Docker Compose, GitHub Actions, Prometheus, Grafana |

## Measured results

Measured in November 2026 on one development machine. The samples are small, so read these as indicative figures, not production benchmarks.

| Test | Result |
| --- | --- |
| Large HAR file | 728 recorded requests reduced to 84 endpoints, in about 66 seconds |
| Semantic search, 25 queries | Correct endpoint ranked first in 95.8% of cases with an expected answer, and always in the top 5 |
| Traffic filtering, 30 cases | Recall 1.00, precision 0.67: no API call missed, some noise kept |
| Plan generation, 8 scenarios | 6 handled as expected, 1 correctly refused, 1 misleading substitution |

## Getting started

### Prerequisites

- Docker with Docker Compose v2
- An AWS account with access to the two Bedrock models above

### 1. Clone and configure

```bash
git clone https://github.com/Syrinemaj/ariaa.git
cd ariaa
cp .env.example .env
```

Edit these values in `.env`:

| Variable | Value |
| --- | --- |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` | Your Bedrock credentials and region |
| `POSTGRES_PASSWORD` | A password of your choice |
| `JWT_SECRET_KEY` | A random string of at least 32 characters |
| `CONNECTION_ENCRYPTION_KEY` | A Fernet key (command below) |
| `ALLOWED_TARGET_DOMAINS` | The API domains ARIA may call |

```bash
python -c "import base64, os; print(base64.urlsafe_b64encode(os.urandom(32)).decode())"
```

### 2. Start the services

```bash
docker compose up -d --build
```

Database migrations run when the API starts. If the API stops because PostgreSQL wasn't ready yet, run `docker compose up -d` again.

### 3. Create the demo accounts

```bash
docker compose exec api python -m scripts.seed_users
```

This creates one admin and one operator. Their credentials are in [`scripts/seed_users.py`](scripts/seed_users.py). They are for local use only, so change them before exposing ARIA to a network.

### 4. Open ARIA

| Service | Address |
| --- | --- |
| Web app | http://localhost:5173 |
| Interactive API docs | http://localhost:8000/docs |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |

To try it with fictional data, upload [`tests/fixtures/aria_demo_traffic.har`](tests/fixtures/aria_demo_traffic.har).

## Security

- Two roles, admin and operator, with JWT authentication
- Encrypted connection secrets
- Allow-list of target domains and protection against server-side request forgery
- Policy blocks that an admin approval cannot override

HAR files can contain passwords, cookies and personal data, and parts of the traffic may be sent to Amazon Bedrock during analysis. Only upload recordings you are allowed to process.

## Tests

```bash
pip install -r requirements.txt -r requirements-test.txt
pytest tests/unit         # no external service needed
pytest tests/integration  # needs PostgreSQL with pgvector, and Redis
```

Both suites need the environment variables listed in [`ci.yml`](.github/workflows/ci.yml). On each push to `main`, GitHub Actions runs them, checks the frontend and builds the Docker images. The AI evaluation method is described in [`evaluation/README.md`](evaluation/README.md).

## Project structure

```text
app/              FastAPI backend, one package per domain
  ingestion/        HAR parsing and noise filtering
  normalization/    Endpoint normalisation
  schema_inference/ Request and response schemas
  workflows/        Business process detection
  rag/              Semantic search
  planner/          Plan generation
  governance/       Policies and risk scoring
frontend/         React application
evaluation/       AI evaluation datasets and results
alembic/          Database migrations
infrastructure/   Prometheus and Grafana configuration
tests/            Unit and integration tests
```

## Status and limitations

ARIA is a working prototype that runs locally. It has not been deployed to production.

- Bulk operations were tested up to the dry run. Real bulk execution against a live API still needs an end-to-end test.
- When an action doesn't exist in the catalogue, the planner can suggest a similar but different one, so plans need a human review.
- Some model calls made during traffic filtering are missing from the cost dashboard.

## Author

**Syrine Majdoub**, AI and full-stack engineer · [GitHub profile](https://github.com/Syrinemaj)
