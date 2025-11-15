# System Architecture

## Executive Summary
This document outlines the technical architecture for a decentralized cloud infrastructure platform that aggregates resources from distributed contributors and provides AWS/Azure-compatible cloud services to end users.

## Architecture Principles

### Design Goals
1. **Scalability**: Support thousands of contributors and millions of users
2. **Reliability**: 99.9% uptime through redundancy and failover
3. **Security**: Multi-tenant isolation, encryption, and access control
4. **Performance**: Low-latency routing and resource allocation
5. **Transparency**: Real-time monitoring and contributor scoring
6. **Compliance**: Payment regulations (PCI-DSS, AML/KYC for USDT)

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         END USERS                                │
│              (Pay via Credit Card / PayPal)                      │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY LAYER                           │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐      │
│  │ Compute  │ Storage  │   GPU    │ Network  │ Payment  │      │
│  │   API    │   API    │   API    │   API    │   API    │      │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘      │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CONTROL PLANE (Central)                       │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  Orchestrator  │  Scheduler  │  Resource Manager        │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  Load Balancer │  Health Monitor │  Metrics Collector   │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  Contributor Manager │  Scoring Engine │  Payments      │    │
│  └────────────────────────────────────────────────────────┘    │
└────────────────┬────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DATA PLANE (Distributed)                      │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ Contributor  │  │ Contributor  │  │ Contributor  │         │
│  │   Node 1     │  │   Node 2     │  │   Node N     │         │
│  │              │  │              │  │              │         │
│  │ - Storage    │  │ - Compute    │  │ - GPU        │         │
│  │ - Compute    │  │ - Storage    │  │ - Storage    │         │
│  │ - Metrics    │  │ - Metrics    │  │ - Metrics    │         │
│  └──────────────┘  │──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                   PAYMENT & SETTLEMENT LAYER                     │
│  ┌─────────────────────┐      ┌──────────────────────┐         │
│  │  Fiat Payments      │      │  USDT Disbursement   │         │
│  │  (Stripe/PayPal)    │      │  (Smart Contracts)   │         │
│  └─────────────────────┘      └──────────────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. API Gateway Layer

**Purpose**: User-facing interface for all cloud services

**Components**:
- **Compute API**: EC2-like instance management
  - Launch/terminate instances
  - Instance types (CPU/GPU configurations)
  - Auto-scaling groups

- **Storage API**: S3-compatible object storage
  - Bucket management
  - Object upload/download
  - Lifecycle policies

- **GPU API**: Specialized GPU instance management
  - ML/AI workload optimization
  - CUDA/ROCm support
  - Jupyter notebook integration

- **Network API**: VPC, load balancers, DNS
  - Virtual private networks
  - Security groups
  - Elastic IPs

- **Payment API**: Billing and subscription management
  - Usage tracking
  - Invoice generation
  - Payment method management

**Technology Stack**:
- FastAPI (Python) for REST APIs
- gRPC for internal communication
- JWT authentication
- Rate limiting (Redis-based)
- API documentation (OpenAPI/Swagger)

### 2. Control Plane

**Purpose**: Central orchestration and management of entire infrastructure

#### 2.1 Orchestrator
- **Function**: Coordinates resource allocation and workload placement
- **Responsibilities**:
  - Match user requests to available contributor resources
  - Enforce placement constraints (region, GPU type, etc.)
  - Handle multi-region deployments
  - Manage container/VM lifecycle

#### 2.2 Scheduler
- **Function**: Intelligent workload scheduling based on contributor scores
- **Algorithm**:
  ```
  Priority Score = (
    Resource Score * 0.4 +
    Performance Score * 0.3 +
    Reliability Score * 0.2 +
    Cost Efficiency * 0.1
  )
  ```
- **Constraints**:
  - Availability zone distribution
  - Resource requirements (CPU, RAM, GPU)
  - Network latency requirements
  - Compliance/data residency

#### 2.3 Resource Manager
- **Function**: Track and manage all contributor resources
- **Database Schema**:
  ```sql
  contributors:
    - id (uuid)
    - invitation_code (string)
    - status (invited|testing|active|suspended)
    - joined_at (timestamp)
    - testing_end_date (timestamp)

  resources:
    - id (uuid)
    - contributor_id (fk)
    - type (storage|compute|gpu)
    - capacity (json: {cpu, ram, storage, gpu_model})
    - status (available|in_use|maintenance|failed)
    - region (string)

  allocations:
    - id (uuid)
    - resource_id (fk)
    - user_id (fk)
    - workload_id (fk)
    - allocated_at (timestamp)
    - released_at (timestamp)
  ```

#### 2.4 Load Balancer
- **Function**: Distribute user traffic across contributor nodes
- **Strategies**:
  - Round-robin (default)
  - Least connections
  - Weighted (based on contributor scores)
  - Geographic proximity
  - Custom (user-defined rules)

#### 2.5 Health Monitor
- **Function**: Continuous health checking of contributor nodes
- **Checks**:
  - Node heartbeat (every 30s)
  - Resource availability
  - Network connectivity
  - Storage integrity
  - GPU functionality
- **Actions on Failure**:
  - Automatic failover to backup nodes
  - Alert contributor and platform admin
  - Update contributor score
  - Migrate workloads

#### 2.6 Metrics Collector
- **Function**: Gather performance metrics for scoring and billing
- **Metrics Collected**:
  - **Performance**: CPU usage, memory usage, disk I/O, network throughput
  - **Reliability**: Uptime %, failed requests, error rates
  - **Latency**: Response times, network latency
  - **Capacity**: Available vs. total resources
- **Storage**: TimescaleDB (time-series database)
- **Retention**:
  - Raw metrics: 30 days
  - Hourly aggregates: 1 year
  - Daily aggregates: 5 years

#### 2.7 Contributor Manager
- **Function**: Onboarding, testing, and lifecycle management
- **Workflows**:
  1. **Invitation**: Generate unique invitation codes
  2. **Onboarding**:
     - Contributor accepts invitation
     - Installs node software
     - Registers resources
  3. **Testing Phase (1 month)**:
     - Deploy synthetic workloads
     - Monitor all metrics
     - Calculate baseline scores
  4. **Activation**:
     - Review test results
     - Approve/reject contributor
     - Activate for production traffic
  5. **Ongoing Management**:
     - Monthly score updates
     - Payment processing
     - Suspension/reactivation

#### 2.8 Scoring Engine
- **Function**: Calculate contributor quality scores
- **See [CONTRIBUTOR_SCORING.md](./CONTRIBUTOR_SCORING.md) for details**

#### 2.9 Payment Processor
- **Function**: Handle dual-currency payment flows
- **See [PAYMENT_SYSTEM.md](./PAYMENT_SYSTEM.md) for details**

### 3. Data Plane (Contributor Nodes)

**Purpose**: Execute user workloads on distributed contributor hardware

**Node Software Stack**:
```
┌─────────────────────────────────────┐
│     Node Agent (Go/Python)          │
│  - Heartbeat & Registration         │
│  - Metric Reporting                 │
│  - Command Receiver                 │
└─────────────────┬───────────────────┘
                  │
┌─────────────────┴───────────────────┐
│   Container/VM Runtime              │
│  - Docker / containerd              │
│  - KVM / QEMU (for VMs)             │
│  - NVIDIA Container Runtime (GPU)   │
└─────────────────┬───────────────────┘
                  │
┌─────────────────┴───────────────────┐
│   Storage Backend                   │
│  - Local storage (SSD/HDD)          │
│  - Network storage (NFS/Ceph)       │
│  - Object storage (MinIO)           │
└─────────────────┬───────────────────┘
                  │
┌─────────────────┴───────────────────┐
│   Networking                        │
│  - WireGuard VPN (mesh network)     │
│  - iptables/nftables (firewall)     │
│  - Traffic shaping (QoS)            │
└─────────────────────────────────────┘
```

**Node Agent Responsibilities**:
1. **Registration**: Connect to control plane and register resources
2. **Heartbeat**: Send status updates every 30 seconds
3. **Metrics**: Collect and report performance data
4. **Workload Execution**:
   - Pull container images
   - Start/stop containers or VMs
   - Monitor resource usage
   - Enforce resource limits
5. **Security**:
   - Isolate user workloads
   - Encrypt data at rest and in transit
   - Implement network policies

### 4. Monitoring & Observability

**Components**:
- **Prometheus**: Metrics collection and alerting
- **Grafana**: Dashboards and visualization
- **ELK Stack**: Centralized logging
  - Elasticsearch: Log storage and search
  - Logstash: Log processing and enrichment
  - Kibana: Log analysis and visualization
- **Jaeger**: Distributed tracing
- **AlertManager**: Alert routing and notification

**Dashboards**:
1. **Platform Overview**: Total resources, active users, revenue
2. **Contributor Health**: Node status, scores, issues
3. **User Workloads**: Active instances, resource usage
4. **Financial**: Revenue, costs, margins, pending payments
5. **Security**: Failed logins, suspicious activity, vulnerabilities

### 5. Database Architecture

**Primary Database (PostgreSQL)**:
- Users, authentication, profiles
- Contributors, invitations, scores
- Resources, allocations
- Billing, invoices, transactions
- Configuration, settings

**Time-Series Database (TimescaleDB)**:
- Performance metrics
- Resource utilization
- Billing meters (usage tracking)

**Cache Layer (Redis)**:
- Session management
- API rate limiting
- Hot data (frequently accessed)
- Real-time counters

**Message Queue (Kafka/RabbitMQ)**:
- Event streaming (resource events, user actions)
- Async task processing (payments, notifications)
- Audit logs

### 6. Security Architecture

**Network Security**:
- WireGuard VPN mesh for contributor nodes
- TLS 1.3 for all external communications
- DDoS protection (Cloudflare or similar)
- WAF (Web Application Firewall)

**Isolation**:
- Container-based isolation (Docker, containerd)
- VM-based isolation for sensitive workloads
- Network namespaces
- Resource quotas and limits

**Authentication & Authorization**:
- **Users**: OAuth 2.0 / OpenID Connect
- **Contributors**: mTLS certificates
- **APIs**: JWT tokens with short expiration
- **RBAC**: Role-based access control

**Data Protection**:
- Encryption at rest (AES-256)
- Encryption in transit (TLS 1.3)
- Key management (HashiCorp Vault)
- Regular security audits

**Compliance**:
- PCI-DSS for payment processing
- GDPR for EU users
- SOC 2 Type II
- AML/KYC for USDT payments

## Scalability Considerations

### Horizontal Scaling
- **API Gateway**: Stateless, scale with load balancer
- **Control Plane**: Shard by region or resource type
- **Database**: Read replicas, connection pooling
- **Cache**: Redis Cluster
- **Message Queue**: Kafka partitions

### Geographic Distribution
- **Multi-Region Control Plane**: Primary in US, secondary in EU/Asia
- **CDN**: Static assets and API responses
- **Edge Caching**: Reduce latency for global users

### Performance Optimization
- **Connection Pooling**: Reduce database connection overhead
- **Caching Strategy**:
  - L1: Application-level cache
  - L2: Redis cache
  - L3: CDN cache
- **Async Processing**: Queue heavy operations
- **Database Indexing**: Optimize frequent queries

## Disaster Recovery

**Backup Strategy**:
- Database: Daily full backup + continuous WAL archiving
- Configuration: Git-based version control
- Metrics: Retain in cold storage (S3/Glacier)

**Recovery Objectives**:
- RTO (Recovery Time Objective): 4 hours
- RPO (Recovery Point Objective): 1 hour

**Failover**:
- Automatic database failover (Patroni/Stolon)
- Multi-region control plane
- Contributor redundancy (3x replication minimum)

## Technology Decisions

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| API Framework | FastAPI | High performance, async, auto-documentation |
| Node Agent | Go | Low overhead, efficient, cross-platform |
| Database | PostgreSQL | ACID, mature, rich features |
| Time-Series DB | TimescaleDB | PostgreSQL-compatible, excellent performance |
| Cache | Redis | Fast, versatile, battle-tested |
| Orchestration | Kubernetes | Industry standard, rich ecosystem |
| Monitoring | Prometheus/Grafana | Open source, powerful, flexible |
| Message Queue | Kafka | High throughput, persistent, scalable |
| VPN | WireGuard | Modern, fast, secure |
| Container Runtime | containerd | Lightweight, OCI-compliant |

## Next Steps
1. Implement MVP (see [ROADMAP.md](./ROADMAP.md))
2. Set up development environment
3. Build core control plane components
4. Develop node agent software
5. Create contributor onboarding flow
6. Integrate payment systems
