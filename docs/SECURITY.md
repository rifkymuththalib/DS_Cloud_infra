# Security Model

## Overview
Security is paramount in a multi-tenant decentralized cloud infrastructure. This document outlines the security architecture, threat model, and mitigation strategies.

## Security Principles

1. **Defense in Depth**: Multiple layers of security
2. **Least Privilege**: Minimal access rights by default
3. **Zero Trust**: Verify everything, trust nothing
4. **Encryption Everywhere**: Data at rest and in transit
5. **Isolation**: Strict separation between tenants
6. **Monitoring**: Continuous security monitoring and alerting
7. **Compliance**: Meet industry standards (SOC 2, PCI-DSS, GDPR)

---

## Threat Model

### Threat Actors

1. **Malicious Users**:
   - Goal: Access other users' data, abuse resources
   - Vectors: API exploitation, container escape

2. **Malicious Contributors**:
   - Goal: Steal user data, inject malware
   - Vectors: Compromised node agent, resource tampering

3. **External Attackers**:
   - Goal: DDoS, data breach, ransomware
   - Vectors: Network attacks, zero-days, social engineering

4. **Insider Threats**:
   - Goal: Data exfiltration, sabotage
   - Vectors: Privileged access abuse

### Threat Scenarios

| Threat | Impact | Likelihood | Mitigation |
|--------|--------|------------|------------|
| Container escape to host | High | Medium | Strong isolation (gVisor, Kata) |
| Data theft from storage | High | Medium | Encryption, access control |
| DDoS attack | Medium | High | DDoS protection (Cloudflare) |
| Payment fraud | Medium | Medium | Fraud detection, manual review |
| Insider data breach | High | Low | Access logging, least privilege |
| Contributor node compromise | High | Medium | Node monitoring, isolation |

---

## Network Security

### Architecture

```
Internet
   │
   ▼
┌─────────────────────────────────────┐
│  DDoS Protection (Cloudflare)       │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  Web Application Firewall (WAF)     │
│  - SQL injection prevention         │
│  - XSS prevention                   │
│  - Rate limiting                    │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  Load Balancer (TLS Termination)    │
│  - TLS 1.3 only                     │
│  - Strong cipher suites             │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  API Gateway (Authentication)       │
│  - JWT validation                   │
│  - API key verification             │
│  - Rate limiting (per key)          │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  Control Plane (Internal Network)   │
│  - No direct internet access        │
│  - Private IP range                 │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  WireGuard VPN Mesh                 │
│  - Encrypted contributor network    │
└─────────────┬───────────────────────┘
              │
              ▼
┌─────────────────────────────────────┐
│  Contributor Nodes                  │
│  - Isolated workloads               │
└─────────────────────────────────────┘
```

### Firewall Rules

#### Control Plane
```
Inbound:
  - Allow: HTTPS (443) from Load Balancer
  - Allow: WireGuard (51820) from Contributor Nodes
  - Deny: All other traffic

Outbound:
  - Allow: HTTPS (443) to external services (Stripe, etc.)
  - Allow: WireGuard (51820) to Contributor Nodes
  - Allow: Database (5432) to DB servers
  - Deny: All other traffic
```

#### Contributor Nodes
```
Inbound:
  - Allow: WireGuard (51820) from Control Plane
  - Allow: User traffic on assigned ports (ephemeral)
  - Deny: All other traffic

Outbound:
  - Allow: WireGuard (51820) to Control Plane
  - Allow: HTTPS (443) for updates, container pulls
  - Deny: Direct communication with other nodes (prevent lateral movement)
```

### DDoS Protection

**Layer 3/4 (Network/Transport)**:
- Cloudflare or AWS Shield
- SYN flood protection
- UDP amplification protection

**Layer 7 (Application)**:
- Rate limiting (per IP, per API key)
- Challenge-response for suspicious traffic
- Geographic blocking (if applicable)

```python
# Rate limiting example
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.post("/v1/instances")
@limiter.limit("10/minute")  # Max 10 instance creations per minute
async def create_instance(request: Request):
    pass
```

### VPN Mesh (WireGuard)

**Purpose**: Secure communication between control plane and contributor nodes

**Configuration**:
```ini
[Interface]
PrivateKey = <control_plane_private_key>
Address = 10.100.0.1/24
ListenPort = 51820

[Peer]
# Contributor Node 1
PublicKey = <contributor_1_public_key>
AllowedIPs = 10.100.0.10/32

[Peer]
# Contributor Node 2
PublicKey = <contributor_2_public_key>
AllowedIPs = 10.100.0.11/32
```

**Benefits**:
- End-to-end encryption
- No need for public IPs on contributor nodes
- NAT traversal
- Minimal overhead

---

## Authentication & Authorization

### User Authentication

#### JWT Tokens
```python
from jose import jwt
from datetime import datetime, timedelta

SECRET_KEY = "your-256-bit-secret"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 60

def create_access_token(user_id: str):
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode = {
        "sub": user_id,
        "exp": expire,
        "iat": datetime.utcnow(),
        "type": "access"
    }
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

def verify_token(token: str):
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("sub")
        if user_id is None:
            raise InvalidTokenError()
        return user_id
    except jwt.JWTError:
        raise InvalidTokenError()
```

#### Multi-Factor Authentication (MFA)
- TOTP (Time-based One-Time Password) using authenticator apps
- SMS backup codes
- Required for high-value accounts or admin access

```python
import pyotp

def setup_mfa(user_id):
    """Generate MFA secret for user"""
    secret = pyotp.random_base32()
    user.mfa_secret = secret
    user.save()

    # Generate QR code for user to scan
    totp_uri = pyotp.totp.TOTP(secret).provisioning_uri(
        name=user.email,
        issuer_name="CloudPlatform"
    )
    return totp_uri

def verify_mfa_code(user_id, code):
    """Verify MFA code"""
    user = User.get(user_id)
    totp = pyotp.TOTP(user.mfa_secret)
    return totp.verify(code, valid_window=1)
```

### Contributor Authentication

#### mTLS (Mutual TLS)
- Contributors authenticate using client certificates
- Certificates issued during onboarding
- Automatic rotation every 90 days

```python
def issue_contributor_certificate(contributor_id):
    """
    Issue client certificate for contributor node
    """
    # Generate private key
    private_key = generate_private_key()

    # Create certificate signing request (CSR)
    csr = generate_csr(
        private_key=private_key,
        common_name=f"contributor-{contributor_id}",
        organization="CloudPlatform Contributors"
    )

    # Sign with platform CA
    certificate = sign_certificate(csr, validity_days=90)

    return {
        'private_key': private_key,
        'certificate': certificate,
        'ca_certificate': platform_ca_cert
    }
```

### Role-Based Access Control (RBAC)

**Roles**:
```python
class Role(Enum):
    USER = "user"                  # Normal user
    PREMIUM_USER = "premium_user"  # Premium features
    CONTRIBUTOR = "contributor"    # Resource provider
    SUPPORT = "support"            # Customer support
    ADMIN = "admin"                # Platform administrator

# Permissions per role
PERMISSIONS = {
    Role.USER: [
        "instances.create",
        "instances.read",
        "instances.update",
        "instances.delete",
        "storage.read",
        "storage.write"
    ],
    Role.CONTRIBUTOR: [
        "contributor.dashboard",
        "contributor.resources",
        "contributor.payments"
    ],
    Role.ADMIN: [
        "*"  # All permissions
    ]
}

def has_permission(user, permission):
    """Check if user has permission"""
    user_permissions = PERMISSIONS.get(user.role, [])
    return permission in user_permissions or "*" in user_permissions
```

---

## Workload Isolation

### Multi-Tenant Isolation

#### Container Isolation (Basic)
```yaml
# Docker container with security constraints
docker run \
  --security-opt=no-new-privileges \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  --read-only \
  --tmpfs /tmp \
  --memory=2g \
  --cpus=2 \
  --pids-limit=100 \
  --network=custom_network \
  user-container
```

#### Enhanced Isolation (gVisor or Kata Containers)

**gVisor**: Application kernel in userspace
```yaml
# Using gVisor runtime
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

**Kata Containers**: Lightweight VMs
```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: kata
handler: kata
```

**Comparison**:
| Feature | Docker (default) | gVisor | Kata Containers |
|---------|------------------|--------|-----------------|
| Isolation | Namespace-based | Syscall interception | Full VM |
| Performance | Best | Good | Good |
| Security | Good | Better | Best |
| Overhead | Minimal | Low | Medium |

**Recommendation**: gVisor for most workloads, Kata for high-security needs

### Network Isolation

#### Per-User VPC
```python
def create_user_vpc(user_id):
    """
    Create isolated VPC for user
    """
    vpc = VPC.create(
        user_id=user_id,
        cidr_block=allocate_cidr_block(),  # e.g., 10.x.0.0/16
        isolated=True
    )

    # Create default security group (deny all by default)
    SecurityGroup.create(
        vpc_id=vpc.id,
        name="default",
        ingress_rules=[],
        egress_rules=[]
    )

    return vpc
```

#### Network Policies (iptables/nftables)
```bash
# Example: Isolate user workloads
iptables -A FORWARD -s 10.1.0.0/16 -d 10.2.0.0/16 -j DROP
iptables -A FORWARD -s 10.2.0.0/16 -d 10.1.0.0/16 -j DROP
```

### Resource Quotas

```python
# Enforce resource limits per user
USER_QUOTAS = {
    'free_tier': {
        'max_instances': 2,
        'max_vcpus': 4,
        'max_memory_gb': 8,
        'max_storage_gb': 50
    },
    'pro_tier': {
        'max_instances': 20,
        'max_vcpus': 40,
        'max_memory_gb': 128,
        'max_storage_gb': 1000
    },
    'enterprise': {
        'max_instances': None,  # Unlimited
        'max_vcpus': None,
        'max_memory_gb': None,
        'max_storage_gb': None
    }
}

def check_quota(user_id, resource_type, requested_amount):
    """Check if user has quota for resource"""
    user = User.get(user_id)
    quota = USER_QUOTAS[user.tier]

    current_usage = get_current_usage(user_id, resource_type)
    max_allowed = quota.get(f'max_{resource_type}')

    if max_allowed is None:
        return True  # Unlimited

    return (current_usage + requested_amount) <= max_allowed
```

---

## Data Security

### Encryption at Rest

#### Storage Encryption
```python
from cryptography.fernet import Fernet

# Encrypt data before storing
def encrypt_data(data: bytes, user_key: bytes) -> bytes:
    """
    Encrypt data using user-specific key
    """
    cipher = Fernet(user_key)
    encrypted_data = cipher.encrypt(data)
    return encrypted_data

def decrypt_data(encrypted_data: bytes, user_key: bytes) -> bytes:
    """
    Decrypt data
    """
    cipher = Fernet(user_key)
    decrypted_data = cipher.decrypt(encrypted_data)
    return decrypted_data

# Key management: Store user keys in HashiCorp Vault
def get_user_encryption_key(user_id):
    """Retrieve user's encryption key from Vault"""
    vault_client = hvac.Client(url=VAULT_URL, token=VAULT_TOKEN)
    secret = vault_client.secrets.kv.v2.read_secret_version(
        path=f'user-keys/{user_id}'
    )
    return secret['data']['data']['encryption_key']
```

#### Database Encryption
- **PostgreSQL**: Transparent Data Encryption (TDE) at database level
- **Disk-level**: LUKS encryption on all storage volumes
- **Backup Encryption**: Encrypted backups (AES-256)

### Encryption in Transit

#### TLS Configuration
```nginx
# Nginx TLS configuration
ssl_protocols TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384';
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:50m;
ssl_stapling on;
ssl_stapling_verify on;

# HSTS (HTTP Strict Transport Security)
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

#### Internal Communication
- Control Plane ↔ Contributor Nodes: WireGuard VPN
- API Gateway ↔ Control Plane: mTLS
- Database connections: SSL/TLS

---

## Secrets Management

### HashiCorp Vault

**Architecture**:
```
┌──────────────────┐
│   Application    │
│   (FastAPI)      │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  HashiCorp Vault │
│  ┌────────────┐  │
│  │  Secrets   │  │
│  │  - API keys│  │
│  │  - DB creds│  │
│  │  - Enc keys│  │
│  └────────────┘  │
└──────────────────┘
```

**Usage**:
```python
import hvac

def get_database_credentials():
    """
    Retrieve database credentials from Vault
    """
    client = hvac.Client(url='https://vault.internal', token=VAULT_TOKEN)

    # Read secret
    secret = client.secrets.kv.v2.read_secret_version(
        path='database/credentials'
    )

    return {
        'username': secret['data']['data']['username'],
        'password': secret['data']['data']['password']
    }

# Dynamic secrets (auto-rotating)
def get_dynamic_db_credentials():
    """
    Get temporary database credentials (auto-expire)
    """
    client = hvac.Client(url='https://vault.internal', token=VAULT_TOKEN)

    # Generate dynamic credentials (valid for 1 hour)
    creds = client.secrets.database.generate_credentials(
        name='postgresql',
        ttl='1h'
    )

    return creds['data']
```

### API Key Management

```python
import secrets

def generate_api_key():
    """Generate secure API key"""
    prefix = "sk_live_"  # or sk_test_ for test keys
    random_part = secrets.token_urlsafe(32)
    return prefix + random_part

def hash_api_key(api_key):
    """Hash API key for storage"""
    import hashlib
    return hashlib.sha256(api_key.encode()).hexdigest()

# Store only hashed version in database
def create_api_key(user_id):
    api_key = generate_api_key()
    api_key_hash = hash_api_key(api_key)

    APIKey.create(
        user_id=user_id,
        key_hash=api_key_hash,
        created_at=datetime.utcnow()
    )

    # Return unhashed key to user (only shown once)
    return api_key
```

---

## Monitoring & Incident Response

### Security Monitoring

#### Logging
```python
import structlog

logger = structlog.get_logger()

def log_security_event(event_type, user_id=None, details=None):
    """
    Log security-relevant events
    """
    logger.info(
        "security_event",
        event_type=event_type,
        user_id=user_id,
        details=details,
        timestamp=datetime.utcnow().isoformat(),
        source_ip=get_request_ip()
    )

# Examples
log_security_event("login_success", user_id="usr-123")
log_security_event("login_failure", details={"reason": "invalid_password"})
log_security_event("api_key_created", user_id="usr-123")
log_security_event("suspicious_activity", details={"reason": "unusual_usage_spike"})
```

#### Intrusion Detection
```python
def detect_suspicious_activity(user_id):
    """
    Detect potentially malicious activity
    """
    alerts = []

    # Check for brute force attempts
    recent_failed_logins = LoginAttempt.filter(
        user_id=user_id,
        success=False,
        timestamp__gt=datetime.utcnow() - timedelta(minutes=10)
    ).count()

    if recent_failed_logins > 5:
        alerts.append("Possible brute force attack")

    # Check for unusual API usage
    recent_api_calls = APICall.filter(
        user_id=user_id,
        timestamp__gt=datetime.utcnow() - timedelta(hours=1)
    ).count()

    avg_api_calls = get_average_api_calls(user_id)
    if recent_api_calls > avg_api_calls * 10:
        alerts.append("Unusual API usage spike")

    # Check for access from new location
    current_ip = get_request_ip()
    known_ips = get_user_known_ips(user_id)
    if current_ip not in known_ips:
        alerts.append("Access from new IP address")

    if alerts:
        trigger_security_alert(user_id, alerts)

    return alerts
```

### Incident Response Plan

**Phases**:
1. **Detection**: Automated monitoring alerts on security event
2. **Analysis**: Determine scope and impact
3. **Containment**: Isolate affected systems
4. **Eradication**: Remove threat
5. **Recovery**: Restore normal operations
6. **Post-Incident**: Review and improve

**Example Incident: Contributor Node Compromise**
```
1. Detection:
   - Monitoring detects unusual outbound traffic from contributor node
   - Alert triggered to on-call engineer

2. Analysis:
   - Review logs, identify compromised node
   - Check if user data was accessed
   - Determine blast radius

3. Containment:
   - Immediately suspend contributor node
   - Migrate user workloads to other nodes
   - Isolate node from network (firewall rules)

4. Eradication:
   - Wipe contributor node
   - Revoke certificates
   - Remove from contributor pool

5. Recovery:
   - Allow contributor to re-onboard (after investigation)
   - Monitor closely during testing period

6. Post-Incident:
   - Document what happened
   - Update detection rules
   - Improve contributor vetting process
```

---

## Compliance

### SOC 2 Type II

**Requirements**:
- Security policies and procedures
- Access controls
- Encryption
- Monitoring and logging
- Incident response plan
- Regular security assessments
- Third-party audits

**Timeline**: 12-18 months to achieve

### PCI-DSS (Payment Card Data Security)

**Requirements**:
- Use Stripe/PayPal (they handle PCI compliance)
- Never store card data
- Secure network
- Regular security testing

**Status**: Compliant by using Stripe/PayPal

### GDPR (General Data Protection Regulation)

**Requirements**:
- Data minimization
- Right to access / deletion / portability
- Consent for data processing
- Data breach notification (72 hours)
- Data Protection Officer (DPO)

**Implementation**:
- User data export/deletion APIs
- Cookie consent
- Privacy policy
- DPO appointed

---

## Security Best Practices

### For Development Team

1. **Code Reviews**: All code reviewed before merge
2. **SAST/DAST**: Static and dynamic security testing
3. **Dependency Scanning**: Check for vulnerable dependencies
4. **Secrets Scanning**: Never commit secrets to Git
5. **Security Training**: Annual security training for all engineers

### For Operations Team

1. **Principle of Least Privilege**: Minimal access rights
2. **MFA Required**: All admin access requires MFA
3. **Audit Logging**: Log all administrative actions
4. **Regular Updates**: Patch systems within 7 days of critical vulnerabilities
5. **Backups**: Daily encrypted backups, tested monthly

### For Contributors

1. **Keep Systems Updated**: Auto-update node agent
2. **Firewall**: Only allow necessary ports
3. **Strong Passwords**: Enforce strong passwords for contributor accounts
4. **Report Suspicious Activity**: Encourage reporting

---

## Summary

Security is built into every layer:

1. **Network**: DDoS protection, WAF, VPN mesh, firewalls
2. **Authentication**: JWT, MFA, mTLS for contributors
3. **Authorization**: RBAC, API key management
4. **Isolation**: Container/VM isolation, network segmentation
5. **Encryption**: TLS everywhere, data at rest encryption
6. **Monitoring**: Comprehensive logging, intrusion detection
7. **Compliance**: SOC 2, PCI-DSS, GDPR
8. **Incident Response**: Defined processes, regular testing

This multi-layered approach ensures the platform can withstand various attacks and protect user data.
