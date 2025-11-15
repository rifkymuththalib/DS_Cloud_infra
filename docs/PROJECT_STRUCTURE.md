# Project Structure

## Overview
This document describes the organization of the codebase and the purpose of each directory.

## Directory Structure

```
DS_Cloud_infra/
│
├── README.md                    # Project overview and quick start
├── docker-compose.yml           # Local development environment
├── .gitignore                   # Git ignore rules
│
├── docs/                        # Documentation
│   ├── ARCHITECTURE.md          # System architecture
│   ├── ROADMAP.md               # Implementation roadmap
│   ├── CONTRIBUTOR_SCORING.md   # Contributor scoring system
│   ├── PAYMENT_SYSTEM.md        # Payment flows (fiat & USDT)
│   ├── API.md                   # API documentation
│   ├── SECURITY.md              # Security model
│   └── PROJECT_STRUCTURE.md     # This file
│
├── api-gateway/                 # User-facing API (FastAPI)
│   ├── routes/                  # API route handlers
│   │   ├── auth.py             # Authentication endpoints
│   │   ├── instances.py        # Compute instance endpoints
│   │   ├── storage.py          # Storage (S3-like) endpoints
│   │   ├── gpu.py              # GPU instance endpoints
│   │   ├── billing.py          # Billing & payment endpoints
│   │   └── contributor.py      # Contributor-facing endpoints
│   ├── middleware/              # API middleware
│   │   ├── auth.py             # JWT/API key authentication
│   │   ├── rate_limit.py       # Rate limiting
│   │   └── logging.py          # Request/response logging
│   ├── models/                  # Pydantic models
│   │   ├── user.py
│   │   ├── instance.py
│   │   ├── storage.py
│   │   └── billing.py
│   ├── main.py                  # FastAPI app entry point
│   ├── config.py                # Configuration
│   ├── requirements.txt         # Python dependencies
│   └── Dockerfile               # Docker image
│
├── control-plane/               # Central orchestration & management
│   ├── orchestrator/            # Workload orchestration
│   │   ├── scheduler.py        # Resource scheduling algorithm
│   │   ├── allocator.py        # Resource allocation
│   │   └── placer.py           # Workload placement decisions
│   ├── resource-manager/        # Resource tracking
│   │   ├── contributor.py      # Contributor management
│   │   ├── resources.py        # Resource inventory
│   │   └── health.py           # Health monitoring
│   ├── scoring/                 # Contributor scoring engine
│   │   ├── calculator.py       # Score calculation
│   │   ├── metrics.py          # Metric collection & aggregation
│   │   └── tiers.py            # Tier assignment logic
│   ├── payments/                # Payment processing
│   │   ├── fiat.py             # Stripe/PayPal integration
│   │   ├── usdt.py             # USDT disbursement
│   │   └── billing.py          # Usage metering & invoicing
│   ├── monitoring/              # Platform monitoring
│   │   ├── metrics.py          # Metric collection
│   │   ├── alerts.py           # Alert generation
│   │   └── dashboards.py       # Dashboard data aggregation
│   ├── main.py                  # Control plane entry point
│   ├── config.py                # Configuration
│   ├── requirements.txt         # Python dependencies
│   └── Dockerfile               # Docker image
│
├── node-agent/                  # Contributor node software (Go)
│   ├── agent/                   # Main agent logic
│   │   ├── main.go             # Entry point
│   │   ├── registration.go     # Node registration
│   │   ├── heartbeat.go        # Heartbeat sender
│   │   ├── workload.go         # Workload executor
│   │   └── config.go           # Configuration
│   ├── metrics/                 # Metrics collection
│   │   ├── collector.go        # Metric collector
│   │   ├── cpu.go              # CPU metrics
│   │   ├── memory.go           # Memory metrics
│   │   ├── disk.go             # Disk I/O metrics
│   │   ├── network.go          # Network metrics
│   │   └── gpu.go              # GPU metrics (if available)
│   ├── container-runtime/       # Container management
│   │   ├── docker.go           # Docker integration
│   │   └── containerd.go       # containerd integration
│   ├── go.mod                   # Go module definition
│   ├── go.sum                   # Go dependencies checksum
│   ├── Makefile                 # Build automation
│   └── README.md                # Node agent documentation
│
├── frontend/                    # Frontend applications
│   ├── web-app/                 # User-facing web app (React/Vue)
│   │   ├── src/
│   │   │   ├── components/     # React components
│   │   │   ├── pages/          # Page components
│   │   │   ├── services/       # API client
│   │   │   └── utils/          # Utilities
│   │   ├── public/             # Static assets
│   │   ├── package.json        # NPM dependencies
│   │   └── Dockerfile          # Docker image
│   ├── admin-dashboard/         # Admin dashboard
│   │   └── (similar structure to web-app)
│   └── contributor-dashboard/   # Contributor dashboard
│       └── (similar structure to web-app)
│
├── infrastructure/              # Infrastructure as Code
│   ├── docker/                  # Docker configurations
│   │   ├── api-gateway.Dockerfile
│   │   ├── control-plane.Dockerfile
│   │   └── node-agent.Dockerfile
│   ├── kubernetes/              # Kubernetes manifests
│   │   ├── api-gateway.yaml
│   │   ├── control-plane.yaml
│   │   └── ingress.yaml
│   ├── terraform/               # Terraform configs
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── modules/
│   │       ├── database/
│   │       ├── networking/
│   │       └── monitoring/
│   └── monitoring/              # Monitoring configs
│       ├── prometheus.yml
│       └── grafana/
│           └── dashboards/
│
├── scripts/                     # Utility scripts
│   ├── deployment/              # Deployment scripts
│   │   ├── deploy.sh
│   │   └── rollback.sh
│   ├── testing/                 # Testing scripts
│   │   ├── load-test.sh
│   │   └── integration-test.sh
│   ├── migrations/              # Database migrations
│   │   └── (alembic migrations)
│   └── init-db.sql              # Initial database schema
│
└── tests/                       # Test suite
    ├── unit/                    # Unit tests
    │   ├── test_scheduler.py
    │   ├── test_scoring.py
    │   └── test_api.py
    ├── integration/             # Integration tests
    │   ├── test_instance_lifecycle.py
    │   └── test_payment_flow.py
    ├── e2e/                     # End-to-end tests
    │   └── test_user_journey.py
    └── fixtures/                # Test fixtures
        └── sample_data.json
```

## Component Responsibilities

### API Gateway
- **Purpose**: User-facing API for all cloud services
- **Technology**: Python (FastAPI)
- **Responsibilities**:
  - Handle user authentication (JWT, API keys)
  - Expose REST APIs (compute, storage, GPU, billing)
  - Rate limiting and request validation
  - Forward requests to control plane

### Control Plane
- **Purpose**: Central orchestration and management
- **Technology**: Python (FastAPI, background workers)
- **Responsibilities**:
  - Orchestrate workloads across contributor nodes
  - Track resources and health
  - Calculate contributor scores
  - Process payments (fiat → USDT)
  - Aggregate metrics and monitoring data

### Node Agent
- **Purpose**: Software running on contributor nodes
- **Technology**: Go (for performance and efficiency)
- **Responsibilities**:
  - Register node with control plane
  - Send heartbeat and metrics
  - Execute workloads (containers/VMs)
  - Monitor local resources
  - Report failures

### Frontend
- **Purpose**: Web interfaces for users, admins, contributors
- **Technology**: React or Vue.js
- **Responsibilities**:
  - User dashboard (manage instances, storage, billing)
  - Admin dashboard (platform monitoring, user management)
  - Contributor dashboard (scores, resources, earnings)

### Infrastructure
- **Purpose**: Deployment and infrastructure management
- **Technology**: Docker, Kubernetes, Terraform
- **Responsibilities**:
  - Container definitions
  - Kubernetes orchestration
  - Cloud infrastructure provisioning
  - Monitoring setup (Prometheus, Grafana)

## Technology Stack

### Backend
- **Python 3.11+**: API Gateway, Control Plane
- **Go 1.21+**: Node Agent
- **FastAPI**: REST API framework
- **SQLAlchemy**: ORM for PostgreSQL
- **Alembic**: Database migrations

### Databases
- **PostgreSQL 15**: Primary database (users, resources, billing)
- **TimescaleDB**: Time-series metrics
- **Redis 7**: Caching and session storage

### Message Queue (Future)
- **Apache Kafka** or **RabbitMQ**: Event streaming

### Frontend
- **React 18** or **Vue 3**: Web framework
- **TypeScript**: Type-safe JavaScript
- **Ant Design** or **Material UI**: UI components

### Monitoring
- **Prometheus**: Metrics collection
- **Grafana**: Dashboards and visualization
- **ELK Stack**: Centralized logging (Elasticsearch, Logstash, Kibana)

### Blockchain
- **Web3.py**: Ethereum/Polygon interaction
- **Solidity**: Smart contracts (optional)

### DevOps
- **Docker**: Containerization
- **Kubernetes**: Orchestration
- **Terraform**: Infrastructure as Code
- **GitHub Actions**: CI/CD

## Development Workflow

### Local Development

1. **Start infrastructure**:
   ```bash
   docker-compose up -d
   ```

2. **Run database migrations**:
   ```bash
   cd api-gateway
   alembic upgrade head
   ```

3. **Start API server**:
   ```bash
   cd api-gateway
   uvicorn main:app --reload
   ```

4. **Access services**:
   - API: http://localhost:8000
   - Grafana: http://localhost:3000
   - Prometheus: http://localhost:9090

### Testing

```bash
# Unit tests
pytest tests/unit/

# Integration tests
pytest tests/integration/

# End-to-end tests
pytest tests/e2e/

# Coverage report
pytest --cov=api-gateway --cov-report=html
```

### Deployment

```bash
# Deploy to staging
./scripts/deployment/deploy.sh staging

# Deploy to production
./scripts/deployment/deploy.sh production
```

## Next Steps

1. Implement MVP (see [ROADMAP.md](./ROADMAP.md))
2. Set up CI/CD pipeline
3. Deploy development environment
4. Onboard first contributors
5. Launch beta program
