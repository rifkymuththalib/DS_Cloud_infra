# API Documentation

## Overview
This document outlines the API design for the decentralized cloud infrastructure platform. The API is designed to be AWS/Azure-compatible where possible to ease migration for existing users.

## API Principles

1. **RESTful Design**: Standard HTTP methods (GET, POST, PUT, DELETE)
2. **AWS Compatibility**: Mimic AWS EC2, S3 APIs where feasible
3. **Versioning**: API versioned in URL path (/v1/, /v2/)
4. **Authentication**: JWT tokens, API keys
5. **Rate Limiting**: Prevent abuse
6. **Pagination**: Large result sets use cursor-based pagination
7. **Error Handling**: Consistent error response format

## Base URL

```
Production:  https://api.cloudplatform.com/v1
Staging:     https://api-staging.cloudplatform.com/v1
Development: http://localhost:8000/v1
```

---

## Authentication

### JWT Token Authentication (Users)

```http
POST /v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password"
}

Response:
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**Using Token**:
```http
GET /v1/instances
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### API Key Authentication (Programmatic Access)

```http
GET /v1/instances
X-API-Key: sk_live_abc123def456...
```

---

## API Endpoints

### 1. Compute API (EC2-like)

#### List Instances

```http
GET /v1/instances
Authorization: Bearer {token}

Query Parameters:
  - status: (running|stopped|terminated)
  - region: (us-east-1|us-west-1|eu-west-1)
  - page: (pagination)
  - limit: (default: 50, max: 100)

Response:
{
  "instances": [
    {
      "id": "i-abc123def456",
      "name": "web-server-01",
      "type": "medium",
      "status": "running",
      "public_ip": "203.0.113.42",
      "private_ip": "10.0.1.15",
      "region": "us-east-1",
      "created_at": "2025-01-15T10:30:00Z",
      "cpu": 2,
      "memory_gb": 4,
      "disk_gb": 50,
      "cost_per_hour": 0.04
    }
  ],
  "total": 10,
  "page": 1,
  "pages": 1
}
```

#### Create Instance

```http
POST /v1/instances
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "my-server",
  "type": "medium",
  "image": "ubuntu-22.04",
  "region": "us-east-1",
  "ssh_key": "ssh-rsa AAAAB3NzaC1yc2...",
  "security_group": "sg-default",
  "user_data": "#!/bin/bash\napt update && apt install -y nginx"
}

Response:
{
  "id": "i-abc123def456",
  "status": "pending",
  "message": "Instance creation initiated",
  "estimated_ready_time": "2025-01-15T10:35:00Z"
}
```

#### Start/Stop/Terminate Instance

```http
POST /v1/instances/{instance_id}/start
POST /v1/instances/{instance_id}/stop
POST /v1/instances/{instance_id}/terminate

Response:
{
  "id": "i-abc123def456",
  "status": "stopping",
  "message": "Instance stop initiated"
}
```

#### Get Instance Details

```http
GET /v1/instances/{instance_id}

Response:
{
  "id": "i-abc123def456",
  "name": "web-server-01",
  "type": "medium",
  "status": "running",
  "public_ip": "203.0.113.42",
  "private_ip": "10.0.1.15",
  "region": "us-east-1",
  "created_at": "2025-01-15T10:30:00Z",
  "uptime_hours": 48,
  "cpu_usage": 25.5,
  "memory_usage": 60.2,
  "disk_usage": 35.0,
  "network_in_mb": 1024,
  "network_out_mb": 2048
}
```

#### Instance Types

```http
GET /v1/instance-types

Response:
{
  "instance_types": [
    {
      "name": "small",
      "cpu": 1,
      "memory_gb": 2,
      "disk_gb": 30,
      "price_per_hour": 0.02
    },
    {
      "name": "medium",
      "cpu": 2,
      "memory_gb": 4,
      "disk_gb": 50,
      "price_per_hour": 0.04
    },
    {
      "name": "large",
      "cpu": 4,
      "memory_gb": 8,
      "disk_gb": 100,
      "price_per_hour": 0.08
    },
    {
      "name": "gpu-t4",
      "cpu": 4,
      "memory_gb": 16,
      "gpu": "NVIDIA T4",
      "gpu_memory_gb": 16,
      "disk_gb": 100,
      "price_per_hour": 0.35
    }
  ]
}
```

---

### 2. Storage API (S3-compatible)

#### List Buckets

```http
GET /v1/storage/buckets
Authorization: Bearer {token}

Response:
{
  "buckets": [
    {
      "name": "my-data-bucket",
      "region": "us-east-1",
      "created_at": "2025-01-10T09:00:00Z",
      "size_gb": 125.5,
      "object_count": 1024
    }
  ]
}
```

#### Create Bucket

```http
POST /v1/storage/buckets
Content-Type: application/json

{
  "name": "my-new-bucket",
  "region": "us-east-1",
  "acl": "private"
}

Response:
{
  "name": "my-new-bucket",
  "status": "created",
  "endpoint": "https://my-new-bucket.s3.cloudplatform.com"
}
```

#### Upload Object

```http
PUT /v1/storage/buckets/{bucket_name}/objects/{object_key}
Content-Type: application/octet-stream
X-Content-Length: 1048576

{binary data}

Response:
{
  "bucket": "my-bucket",
  "key": "images/photo.jpg",
  "size": 1048576,
  "etag": "686897696a7c876b7e",
  "url": "https://my-bucket.s3.cloudplatform.com/images/photo.jpg"
}
```

#### Download Object

```http
GET /v1/storage/buckets/{bucket_name}/objects/{object_key}

Response: Binary data with appropriate Content-Type header
```

#### List Objects

```http
GET /v1/storage/buckets/{bucket_name}/objects
Query Parameters:
  - prefix: filter by prefix
  - delimiter: delimiter for grouping (e.g., '/')
  - max_keys: max results (default 1000)
  - marker: pagination marker

Response:
{
  "bucket": "my-bucket",
  "prefix": "images/",
  "objects": [
    {
      "key": "images/photo1.jpg",
      "size": 1048576,
      "last_modified": "2025-01-15T10:30:00Z",
      "etag": "686897696a7c876b7e"
    }
  ],
  "is_truncated": false,
  "next_marker": null
}
```

---

### 3. GPU API

#### List GPU Instances

```http
GET /v1/gpu/instances

Response:
{
  "instances": [
    {
      "id": "gpu-abc123",
      "type": "gpu-v100",
      "status": "running",
      "gpu_model": "NVIDIA V100",
      "gpu_memory_gb": 16,
      "cuda_version": "12.0",
      "price_per_hour": 1.20
    }
  ]
}
```

#### Create GPU Instance with Jupyter

```http
POST /v1/gpu/instances
Content-Type: application/json

{
  "type": "gpu-t4",
  "image": "pytorch-jupyter",
  "jupyter_password": "secure_password",
  "region": "us-east-1"
}

Response:
{
  "id": "gpu-abc123",
  "status": "pending",
  "jupyter_url": "https://gpu-abc123.jupyter.cloudplatform.com",
  "jupyter_token": "1234567890abcdef"
}
```

---

### 4. Networking API

#### Create VPC

```http
POST /v1/network/vpcs
Content-Type: application/json

{
  "name": "my-vpc",
  "cidr_block": "10.0.0.0/16",
  "region": "us-east-1"
}
```

#### Create Security Group

```http
POST /v1/network/security-groups
Content-Type: application/json

{
  "name": "web-sg",
  "description": "Security group for web servers",
  "vpc_id": "vpc-abc123",
  "ingress_rules": [
    {
      "protocol": "tcp",
      "port": 80,
      "source": "0.0.0.0/0"
    },
    {
      "protocol": "tcp",
      "port": 443,
      "source": "0.0.0.0/0"
    }
  ]
}
```

---

### 5. Billing API

#### Get Current Usage

```http
GET /v1/billing/usage/current
Authorization: Bearer {token}

Response:
{
  "period": "2025-01",
  "compute_hours": 500,
  "storage_gb_hours": 360000,
  "gpu_hours": 24,
  "data_transfer_gb": 150,
  "estimated_cost": 425.50,
  "breakdown": {
    "compute": 20.00,
    "storage": 288.00,
    "gpu": 28.80,
    "data_transfer": 13.50
  }
}
```

#### Get Invoices

```http
GET /v1/billing/invoices

Response:
{
  "invoices": [
    {
      "id": "inv-123456",
      "period": "2024-12",
      "subtotal": 308.00,
      "discounts": 0.00,
      "total": 308.00,
      "status": "paid",
      "due_date": "2025-01-15",
      "paid_at": "2025-01-10T14:30:00Z",
      "download_url": "https://api.cloudplatform.com/v1/billing/invoices/inv-123456/download"
    }
  ]
}
```

#### Get Payment Methods

```http
GET /v1/billing/payment-methods

Response:
{
  "payment_methods": [
    {
      "id": "pm-abc123",
      "type": "card",
      "card_brand": "Visa",
      "last4": "4242",
      "exp_month": 12,
      "exp_year": 2025,
      "is_default": true
    }
  ]
}
```

#### Add Payment Method

```http
POST /v1/billing/payment-methods
Content-Type: application/json

{
  "type": "card",
  "stripe_payment_method_id": "pm_1234567890abcdef"
}
```

---

### 6. User Management API

#### Get User Profile

```http
GET /v1/user/profile

Response:
{
  "id": "usr-abc123",
  "email": "user@example.com",
  "name": "John Doe",
  "created_at": "2024-06-15T10:00:00Z",
  "account_status": "active",
  "tier": "pro"
}
```

#### Update User Profile

```http
PUT /v1/user/profile
Content-Type: application/json

{
  "name": "John Doe Jr.",
  "company": "Acme Inc."
}
```

---

### 7. Contributor API

**Note**: These endpoints are for contributors to manage their resources and view earnings.

#### Register as Contributor (Invitation-Only)

```http
POST /v1/contributor/register
Content-Type: application/json

{
  "invitation_code": "INV-ABC123DEF456",
  "name": "Jane Smith",
  "email": "jane@example.com",
  "address": "123 Main St, City, Country",
  "date_of_birth": "1990-01-15"
}

Response:
{
  "contributor_id": "cont-xyz789",
  "status": "invited",
  "next_steps": "Download and install node agent",
  "agent_download_url": "https://downloads.cloudplatform.com/node-agent-linux-amd64"
}
```

#### Get Contributor Dashboard

```http
GET /v1/contributor/dashboard
Authorization: Bearer {contributor_token}

Response:
{
  "contributor_id": "cont-xyz789",
  "status": "active",
  "tier": "silver",
  "overall_score": 85,
  "scores": {
    "performance": 88,
    "reliability": 90,
    "availability": 78,
    "cost_efficiency": 82
  },
  "current_month_earnings": 359.98,
  "total_earnings": 4320.50,
  "resources": [
    {
      "id": "res-abc123",
      "type": "compute",
      "cpu": 4,
      "memory_gb": 16,
      "disk_gb": 500,
      "status": "in_use",
      "utilization": 75.5
    }
  ],
  "next_payment_date": "2025-02-03",
  "wallet_address": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb"
}
```

#### Register USDT Wallet

```http
POST /v1/contributor/wallet
Content-Type: application/json

{
  "wallet_address": "0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb",
  "network": "polygon"
}

Response:
{
  "status": "pending_verification",
  "verification_code": "VERIFY-123456",
  "instructions": "Sign a message with this code using your wallet to verify ownership"
}
```

#### Get Payment History

```http
GET /v1/contributor/payments

Response:
{
  "payments": [
    {
      "id": "pay-abc123",
      "period": "2025-01",
      "amount_usd": 359.98,
      "amount_usdt": 359.98,
      "status": "confirmed",
      "tx_hash": "0x1234567890abcdef...",
      "paid_at": "2025-02-03T10:00:00Z"
    }
  ]
}
```

---

## Error Handling

### Standard Error Response

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "Instance i-abc123 not found",
    "details": {
      "resource_type": "instance",
      "resource_id": "i-abc123"
    },
    "request_id": "req-xyz789"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Malformed request |
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `RESOURCE_NOT_FOUND` | 404 | Resource doesn't exist |
| `QUOTA_EXCEEDED` | 429 | Rate limit or quota exceeded |
| `INTERNAL_ERROR` | 500 | Server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

---

## Rate Limiting

```
Rate Limits (per API key):
  - 1000 requests per hour (normal)
  - 10000 requests per hour (premium)

Headers:
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 950
  X-RateLimit-Reset: 1642252800
```

If rate limit exceeded:
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Try again in 300 seconds.",
    "retry_after": 300
  }
}
```

---

## Webhooks

### Webhook Events

Subscribe to events via the dashboard or API:

```http
POST /v1/webhooks
Content-Type: application/json

{
  "url": "https://myapp.com/webhook",
  "events": ["instance.created", "instance.deleted", "payment.succeeded"]
}
```

### Webhook Payload

```json
{
  "event": "instance.created",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "instance_id": "i-abc123",
    "status": "running"
  },
  "signature": "sha256=abcdef123456..."
}
```

---

## SDKs

### Python SDK

```python
from cloudplatform import CloudPlatform

client = CloudPlatform(api_key='sk_live_abc123...')

# Create instance
instance = client.instances.create(
    name='my-server',
    type='medium',
    image='ubuntu-22.04'
)

# List instances
instances = client.instances.list(status='running')

# Upload file to storage
client.storage.upload(
    bucket='my-bucket',
    key='data.csv',
    file_path='/local/path/data.csv'
)
```

### JavaScript SDK

```javascript
const CloudPlatform = require('cloudplatform-sdk');

const client = new CloudPlatform({
  apiKey: 'sk_live_abc123...'
});

// Create instance
const instance = await client.instances.create({
  name: 'my-server',
  type: 'medium',
  image: 'ubuntu-22.04'
});

// List instances
const instances = await client.instances.list({
  status: 'running'
});
```

---

## API Versioning

- Current version: v1
- Deprecation policy: 12 months notice
- Version specified in URL: `/v1/`, `/v2/`
- Breaking changes require new version
- Non-breaking changes can be added to existing version

---

## Summary

The API provides:

1. **Compute Management**: EC2-like instance management
2. **Storage**: S3-compatible object storage
3. **GPU Resources**: Specialized GPU instances with Jupyter
4. **Networking**: VPC, security groups, load balancers
5. **Billing**: Usage tracking, invoicing, payment management
6. **Contributor Management**: Onboarding, scoring, payments

All APIs are RESTful, well-documented, and include SDKs for popular languages.
