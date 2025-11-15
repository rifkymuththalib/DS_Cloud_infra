# Quick Reference Guide

## Project Overview

**Mission**: Build a decentralized cloud infrastructure platform to compete with AWS/Azure

**Key Innovation**:
- Aggregate resources from distributed contributors
- Pay contributors in USDT cryptocurrency
- Charge users via traditional payment methods
- Quality-based contributor scoring system

## Core Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| API Gateway | Python/FastAPI | User-facing REST API |
| Control Plane | Python | Central orchestration & management |
| Node Agent | Go | Software on contributor nodes |
| Frontend | React/Vue | Web dashboards |
| Database | PostgreSQL | Primary data store |
| Cache | Redis | Session & API rate limiting |
| Monitoring | Prometheus/Grafana | Metrics & dashboards |

## Key Features

### For Users
- Compute instances (EC2-like)
- Object storage (S3-compatible)
- GPU instances for AI/ML
- Traditional payment (credit card, PayPal)

### For Contributors
- Earn USDT by sharing resources
- Invitation-only access
- 1-month testing period
- Score-based compensation (up to 20% bonus)
- Tiers: Bronze, Silver, Gold

### For Platform
- 30-40% gross margin target
- Multi-tenant isolation
- Automated scoring and payments
- Enterprise-grade security

## Important Documents

| Document | Purpose |
|----------|---------|
| [README.md](../README.md) | Project overview |
| [GETTING_STARTED.md](../GETTING_STARTED.md) | Setup instructions |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System design |
| [ROADMAP.md](./ROADMAP.md) | Implementation plan (6 phases, 18-24 months) |
| [CONTRIBUTOR_SCORING.md](./CONTRIBUTOR_SCORING.md) | Scoring algorithm details |
| [PAYMENT_SYSTEM.md](./PAYMENT_SYSTEM.md) | Dual-currency payment flows |
| [API.md](./API.md) | API endpoints reference |
| [SECURITY.md](./SECURITY.md) | Security architecture |
| [BUSINESS_MODEL.md](./BUSINESS_MODEL.md) | Economics & financials |

## Quick Commands

### Start Development Environment
```bash
docker-compose up -d
```

### Stop All Services
```bash
docker-compose down
```

### View Logs
```bash
docker-compose logs -f
```

### Access Services
```bash
# API
open http://localhost:8000/docs

# Grafana
open http://localhost:3000

# Database
psql postgresql://cloudplatform:dev_password@localhost:5432/cloudplatform
```

## Contributor Scoring Formula

```
Overall Score = (
    Performance × 40% +
    Reliability × 30% +
    Availability × 20% +
    Cost Efficiency × 10%
)

Minimum to activate: 70 points
```

## Payment Flow

```
Users Pay (Fiat)
    ↓
  Stripe / PayPal
    ↓
Platform Account (USD)
    ↓
Convert to USDT
    ↓
Contributors (USDT via Polygon)
```

## Pricing Quick Reference

### Compute (User-Facing)
```
Small (1 CPU, 2GB):   $0.02/hour
Medium (2 CPU, 4GB):  $0.04/hour
Large (4 CPU, 8GB):   $0.08/hour
GPU T4:               $0.35/hour
GPU V100:             $1.20/hour
```

### Contributor Earnings (Base Rate)
```
Medium Instance:      $0.028/hour (~70% of user price)
GPU T4:               $0.24/hour (~68%)
Storage:              $0.0008/GB-hour
```

**Note**: Actual earnings vary by score and tier

## Implementation Phases

| Phase | Duration | Goal |
|-------|----------|------|
| Phase 1 | Months 1-4 | MVP: Basic compute, 10 contributors |
| Phase 2 | Months 5-7 | Scoring system, 50 contributors |
| Phase 3 | Months 8-10 | Payment integration (fiat + USDT) |
| Phase 4 | Months 11-14 | Storage + GPU, 200 contributors |
| Phase 5 | Months 15-18 | Multi-region, enterprise features |
| Phase 6 | Months 19-24 | Public launch, scale to 5,000 users |

## Technology Stack

**Backend**: Python 3.11+ (FastAPI), Go 1.21+
**Frontend**: React 18 or Vue 3
**Database**: PostgreSQL 15, TimescaleDB, Redis 7
**Blockchain**: Web3.py, Polygon (for USDT)
**Monitoring**: Prometheus, Grafana
**Infrastructure**: Docker, Kubernetes, Terraform

## Security Highlights

- **Network**: DDoS protection, WAF, WireGuard VPN
- **Authentication**: JWT + MFA for users, mTLS for contributors
- **Isolation**: gVisor or Kata Containers
- **Encryption**: TLS 1.3, AES-256 at rest
- **Compliance**: SOC 2, PCI-DSS, GDPR

## Key Metrics

**Target at Scale**:
- Active users: 5,000+
- Contributors: 1,000+
- MRR: $500K+
- Gross margin: 35-40%
- Contributor utilization: 85%+
- Platform uptime: 99.9%

## Success Factors

1. ✓ High contributor quality (scoring system)
2. ✓ Competitive pricing (vs AWS/Azure)
3. ✓ Security & compliance (multi-tenant isolation)
4. ✓ Operational efficiency (high utilization)
5. ✓ Differentiation (unique features, better UX)
6. ✓ Scale (profitability requires 5K+ users)

## Next Actions

**Immediate** (Week 1):
- [ ] Set up development environment
- [ ] Define database schemas
- [ ] Create basic API scaffolding

**Short-term** (Month 1):
- [ ] Implement authentication
- [ ] Build resource manager
- [ ] Develop node agent prototype

**Medium-term** (Months 2-4):
- [ ] Complete MVP
- [ ] Onboard first contributors
- [ ] Launch internal testing

## Contact & Resources

- **Documentation**: `/docs` directory
- **Issues**: GitHub Issues
- **Monitoring**: http://localhost:3000 (Grafana)
- **API Docs**: http://localhost:8000/docs

---

**Last Updated**: 2025-01-15
