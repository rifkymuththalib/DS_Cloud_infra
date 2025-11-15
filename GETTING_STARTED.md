# Getting Started

## Prerequisites

### Required Software
- **Docker** (20.10+): https://docs.docker.com/get-docker/
- **Docker Compose** (2.0+): Usually included with Docker Desktop
- **Git**: https://git-scm.com/downloads
- **Python** (3.11+): https://www.python.org/downloads/
- **Go** (1.21+): https://go.dev/dl/ (for node agent development)
- **Node.js** (18+): https://nodejs.org/ (for frontend development)

### Recommended Tools
- **VS Code**: https://code.visualstudio.com/
- **Postman** or **Insomnia**: API testing
- **DBeaver** or **pgAdmin**: Database management

## Quick Start (Local Development)

### 1. Clone Repository

```bash
git clone https://github.com/your-org/DS_Cloud_infra.git
cd DS_Cloud_infra
```

### 2. Start Development Environment

```bash
# Start all services (PostgreSQL, Redis, API, etc.)
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f
```

### 3. Initialize Database

```bash
# Wait for PostgreSQL to be ready
sleep 10

# Run migrations (if available)
# cd api-gateway && alembic upgrade head
```

### 4. Access Services

| Service | URL | Credentials |
|---------|-----|-------------|
| API Gateway | http://localhost:8000 | N/A |
| API Docs (Swagger) | http://localhost:8000/docs | N/A |
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | N/A |
| PostgreSQL | localhost:5432 | cloudplatform / dev_password_change_in_production |
| Redis | localhost:6379 | (no auth) |

### 5. Test API

```bash
# Health check
curl http://localhost:8000/health

# Expected response:
# {"status": "healthy"}
```

## Development Setup

### API Gateway (Python)

```bash
cd api-gateway

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run development server
uvicorn main:app --reload --port 8000
```

### Control Plane (Python)

```bash
cd control-plane

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run control plane
python main.py
```

### Node Agent (Go)

```bash
cd node-agent

# Install dependencies
go mod download

# Build
make build

# Run (requires configuration)
./bin/node-agent --config config.yaml
```

### Frontend (React/Vue)

```bash
cd frontend/web-app

# Install dependencies
npm install

# Run development server
npm run dev

# Access at http://localhost:3001
```

## Project Structure Overview

```
DS_Cloud_infra/
├── api-gateway/         # User-facing REST API
├── control-plane/       # Central orchestration
├── node-agent/          # Contributor node software
├── frontend/            # Web interfaces
├── infrastructure/      # Docker, K8s, Terraform
├── scripts/             # Utility scripts
├── tests/               # Test suite
└── docs/                # Documentation
```

See [docs/PROJECT_STRUCTURE.md](./docs/PROJECT_STRUCTURE.md) for detailed breakdown.

## Common Tasks

### Run Tests

```bash
# All tests
pytest

# Specific test file
pytest tests/unit/test_scheduler.py

# With coverage
pytest --cov=api-gateway --cov-report=html
```

### Database Management

```bash
# Connect to PostgreSQL
docker exec -it cloud_platform_db psql -U cloudplatform -d cloudplatform

# Create migration (Alembic)
cd api-gateway
alembic revision --autogenerate -m "Add new table"

# Apply migrations
alembic upgrade head

# Rollback migration
alembic downgrade -1
```

### View Logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f api-gateway

# Control plane logs
docker-compose logs -f control-plane
```

### Reset Environment

```bash
# Stop all services
docker-compose down

# Remove volumes (WARNING: deletes all data)
docker-compose down -v

# Start fresh
docker-compose up -d
```

## Environment Variables

### API Gateway

Create `.env` file in `api-gateway/`:

```env
# Database
DATABASE_URL=postgresql://cloudplatform:dev_password@localhost:5432/cloudplatform

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-secret-key-change-in-production
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# Stripe (for payments)
STRIPE_API_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# PayPal
PAYPAL_CLIENT_ID=...
PAYPAL_CLIENT_SECRET=...

# USDT (Polygon)
WEB3_PROVIDER_URL=https://polygon-rpc.com
USDT_CONTRACT_ADDRESS=0xc2132D05D31c914a87C6611C10748AEb04B58e8F
PLATFORM_WALLET_PRIVATE_KEY=0x... (KEEP SECRET!)
```

### Control Plane

Create `.env` file in `control-plane/`:

```env
# Database
DATABASE_URL=postgresql://cloudplatform:dev_password@localhost:5432/cloudplatform
METRICS_DB_URL=postgresql://metrics:dev_password@localhost:5433/metrics

# Redis
REDIS_URL=redis://localhost:6379

# WireGuard (VPN)
WIREGUARD_PRIVATE_KEY=...
WIREGUARD_LISTEN_PORT=51820
```

## Troubleshooting

### PostgreSQL connection failed

```bash
# Check if PostgreSQL is running
docker-compose ps postgres

# View logs
docker-compose logs postgres

# Restart PostgreSQL
docker-compose restart postgres
```

### API not responding

```bash
# Check if API is running
docker-compose ps api-gateway

# View logs
docker-compose logs api-gateway

# Restart API
docker-compose restart api-gateway
```

### Port already in use

```bash
# Find process using port 8000
lsof -i :8000

# Kill process
kill -9 <PID>

# Or change port in docker-compose.yml
```

## Next Steps

1. **Read Documentation**:
   - [Architecture](./docs/ARCHITECTURE.md): System design
   - [Roadmap](./docs/ROADMAP.md): Implementation phases
   - [API Documentation](./docs/API.md): API endpoints

2. **Implement MVP**:
   - Follow [ROADMAP.md](./docs/ROADMAP.md) Phase 1
   - Start with basic API and database setup

3. **Join Development**:
   - Pick a task from the roadmap
   - Create a feature branch
   - Submit pull request

## Resources

- **Documentation**: [docs/](./docs/)
- **API Docs (Swagger)**: http://localhost:8000/docs
- **Monitoring (Grafana)**: http://localhost:3000

## Support

For questions or issues:
- Create GitHub issue
- Check existing documentation
- Review code comments

---

Happy coding! 🚀
