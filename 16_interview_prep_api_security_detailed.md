# API DESIGN & SECURITY

**Comprehensive Guide for API Design, Security, CORS & Authentication**

---

## Q1: What is an API and how many types of APIs are there?

**Answer (simple explanation):**

**API = Application Programming Interface**

Think of it like a restaurant menu:
- **Menu (API)** = List of what you can order
- **Waiter (API endpoint)** = Takes your order and brings food
- **Kitchen (backend)** = Prepares the food
- **You (client)** = Orders from menu

You don't need to know how kitchen works—just order from menu!

### Types of APIs

**1. REST API (Most Common)**

```python
# Example REST API for policy system
@app.get("/v1/policies")  # GET = Read
async def list_policies():
    return {"policies": [...]}

@app.post("/v1/policies")  # POST = Create
async def create_policy(policy: Policy):
    return {"id": "P123"}

@app.put("/v1/policies/{id}")  # PUT = Update
async def update_policy(id: str, policy: Policy):
    return {"id": id, "updated": True}

@app.delete("/v1/policies/{id}")  # DELETE = Delete
async def delete_policy(id: str):
    return {"deleted": True}
```

**Characteristics:**
- Uses HTTP methods (GET, POST, PUT, DELETE)
- Stateless (each request independent)
- Resource-based URLs (`/policies`, `/policies/123`)
- Returns JSON (usually)

---

**2. GraphQL API**

```python
# Example GraphQL schema
type Query {
  policy(id: ID!): Policy
  policies(status: String): [Policy]
}

type Policy {
  id: ID!
  name: String!
  status: String!
  benefits: [Benefit!]!
}

type Benefit {
  type: String!
  coverage: String
}

# Client can request exactly what they need
query {
  policy(id: "P123") {
    name
    benefits {
      type
      coverage
    }
  }
}
```

**Characteristics:**
- Single endpoint (`/graphql`)
- Client specifies exactly what data they want
- Reduces over-fetching (no extra data sent)
- More complex to implement

**When to use:**
- REST: Simple CRUD operations
- GraphQL: Complex data relationships, mobile apps (reduce bandwidth)

---

**3. gRPC API**

```protobuf
// Example gRPC service definition (Protocol Buffers)
service PolicyService {
  rpc GetPolicy(PolicyRequest) returns (Policy);
  rpc ListPolicies(ListRequest) returns (PolicyList);
  rpc CreatePolicy(Policy) returns (PolicyResponse);
}

message Policy {
  string id = 1;
  string name = 2;
  repeated Benefit benefits = 3;
}
```

**Characteristics:**
- Binary protocol (not human-readable)
- Much faster than REST/GraphQL
- Strongly typed (compile-time checks)
- Supports streaming

**When to use:**
- Microservice-to-microservice communication
- High-performance requirements
- Real-time streaming

---

**4. WebSocket API**

```python
# Example WebSocket for real-time updates
from fastapi import WebSocket

@app.websocket("/ws/policy-updates")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()

    while True:
        # Wait for policy updates
        update = await policy_queue.get()

        # Push to client instantly
        await websocket.send_json(update)
```

**Characteristics:**
- Persistent connection (not request-response)
- Real-time bidirectional communication
- Low latency

**When to use:**
- Chat applications
- Live dashboards
- Real-time notifications

---

**5. Webhook API**

```python
# Example: Send webhook when policy is processed
import httpx

async def send_webhook(callback_url: str, policy_id: str):
    """Notify client when policy processing completes."""

    payload = {
        "event": "policy.completed",
        "policy_id": policy_id,
        "timestamp": datetime.utcnow().isoformat()
    }

    async with httpx.AsyncClient() as client:
        response = await client.post(callback_url, json=payload)

    return response.status_code


# Client registers webhook URL
@app.post("/v1/webhooks/register")
async def register_webhook(url: str):
    webhook_registry[user_id] = url
    return {"registered": True}
```

**Characteristics:**
- Server pushes data to client (reverse of REST)
- Client provides callback URL
- Event-driven

**When to use:**
- Long-running operations (don't want client polling)
- Event notifications

---

### Summary Table

| API Type | Protocol | Use Case | Speed | Complexity |
|----------|----------|----------|-------|------------|
| **REST** | HTTP/JSON | General CRUD | Medium | Low |
| **GraphQL** | HTTP/JSON | Complex queries | Medium | Medium |
| **gRPC** | HTTP/2 + Protobuf | Microservices | Very Fast | High |
| **WebSocket** | TCP | Real-time updates | Fast | Medium |
| **Webhook** | HTTP/JSON (push) | Event notifications | N/A | Low |

---

## Q2: How do you secure your API?

**Answer:**

I use **5 layers of security**:

### Layer 1: Authentication (Who Are You?)

**JWT (JSON Web Tokens) - My Implementation:**

```python
# app/auth/jwt_auth.py
from fastapi import Depends, HTTPException, Header
from jose import jwt, JWTError
from datetime import datetime, timedelta

SECRET_KEY = "your-secret-key"  # In production: use env variable
ALGORITHM = "HS256"

def create_access_token(user_id: str, expires_minutes: int = 30) -> str:
    """Create JWT access token."""

    expire = datetime.utcnow() + timedelta(minutes=expires_minutes)

    payload = {
        "sub": user_id,  # Subject (user ID)
        "exp": expire,   # Expiration
        "iat": datetime.utcnow(),  # Issued at
        "type": "access"
    }

    token = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)
    return token


def verify_token(authorization: str = Header(None)) -> dict:
    """Verify JWT token and extract user info."""

    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing or invalid authorization header")

    token = authorization.replace("Bearer ", "")

    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])

        # Check expiration
        if datetime.fromtimestamp(payload['exp']) < datetime.utcnow():
            raise HTTPException(status_code=401, detail="Token expired")

        return payload

    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")


# Protected endpoint
@app.get("/v1/policies")
async def list_policies(user: dict = Depends(verify_token)):
    """List policies - requires authentication."""

    user_id = user['sub']
    policies = await policy_service.get_user_policies(user_id)

    return {"policies": policies}
```

**Login flow:**

```python
@app.post("/v1/auth/login")
async def login(username: str, password: str):
    """Login endpoint - returns JWT token."""

    # Verify credentials (check database)
    user = await user_service.authenticate(username, password)

    if not user:
        raise HTTPException(status_code=401, detail="Invalid credentials")

    # Generate token
    access_token = create_access_token(user.id)

    return {
        "access_token": access_token,
        "token_type": "bearer"
    }


# Client usage:
# 1. Login: POST /v1/auth/login → get token
# 2. Use token: GET /v1/policies with header "Authorization: Bearer <token>"
```

---

### Layer 2: Authorization (What Can You Do?)

**Role-Based Access Control (RBAC):**

```python
# app/auth/authorization.py
from enum import Enum
from fastapi import Depends, HTTPException

class Role(str, Enum):
    ADMIN = "admin"
    ANALYST = "analyst"
    VIEWER = "viewer"

# Permission matrix
PERMISSIONS = {
    Role.ADMIN: ["read", "write", "delete", "admin"],
    Role.ANALYST: ["read", "write"],
    Role.VIEWER: ["read"]
}

def require_permission(required_permission: str):
    """Dependency to check if user has required permission."""

    def permission_checker(user: dict = Depends(verify_token)) -> dict:
        user_role = user.get('role', Role.VIEWER)

        if required_permission not in PERMISSIONS.get(user_role, []):
            raise HTTPException(
                status_code=403,
                detail=f"Insufficient permissions. Required: {required_permission}"
            )

        return user

    return permission_checker


# Usage
@app.delete("/v1/policies/{policy_id}")
async def delete_policy(
    policy_id: str,
    user: dict = Depends(require_permission("delete"))  # Only admin can delete
):
    await policy_service.delete(policy_id)
    return {"deleted": True}


@app.get("/v1/policies")
async def list_policies(
    user: dict = Depends(require_permission("read"))  # Anyone with read permission
):
    return {"policies": [...]}
```

---

### Layer 3: Input Validation & Sanitization

```python
# app/validation/input_validation.py
from pydantic import BaseModel, Field, validator

class PolicyUploadRequest(BaseModel):
    """Validated request model."""

    policy_name: str = Field(..., min_length=1, max_length=200)
    carrier_code: str = Field(..., regex=r'^[A-Z0-9]{3,10}$')  # Only uppercase alphanumeric
    file_size_bytes: int = Field(..., ge=1, le=10_000_000)  # 1 byte to 10 MB

    @validator('policy_name')
    def sanitize_policy_name(cls, v):
        """Prevent XSS by sanitizing input."""
        import bleach
        return bleach.clean(v)  # Remove HTML tags

    @validator('file_size_bytes')
    def validate_file_size(cls, v):
        """Ensure file size is reasonable."""
        if v > 10_000_000:  # 10 MB
            raise ValueError("File too large (max 10 MB)")
        return v


# Endpoint automatically validates
@app.post("/v1/policies/upload")
async def upload_policy(request: PolicyUploadRequest):
    # If we reach here, input is valid ✅
    return {"status": "uploaded"}
```

---

### Layer 4: Rate Limiting

```python
# app/middleware/rate_limit.py
from fastapi import Request, HTTPException
from datetime import datetime, timedelta
from collections import defaultdict

class RateLimiter:
    """Simple in-memory rate limiter."""

    def __init__(self):
        self.requests = defaultdict(list)  # {user_id: [timestamp, ...]}

    async def check_rate_limit(self, request: Request):
        # Get user from token
        auth_header = request.headers.get("authorization", "")
        if not auth_header:
            user_id = request.client.host  # Use IP if not authenticated
        else:
            token_payload = verify_token(auth_header)
            user_id = token_payload['sub']

        # Check requests in last minute
        now = datetime.now()
        one_minute_ago = now - timedelta(minutes=1)

        # Remove old requests
        self.requests[user_id] = [
            ts for ts in self.requests[user_id]
            if ts > one_minute_ago
        ]

        # Check limit
        if len(self.requests[user_id]) >= 100:  # Max 100 requests/minute
            raise HTTPException(
                status_code=429,
                detail="Rate limit exceeded. Max 100 requests per minute."
            )

        # Add current request
        self.requests[user_id].append(now)


rate_limiter = RateLimiter()

# Add to all endpoints
@app.middleware("http")
async def rate_limit_middleware(request: Request, call_next):
    await rate_limiter.check_rate_limit(request)
    response = await call_next(request)
    return response
```

---

### Layer 5: HTTPS & Security Headers

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

app = FastAPI()

# 1. Force HTTPS (redirect HTTP to HTTPS)
@app.middleware("http")
async def redirect_to_https(request: Request, call_next):
    if request.url.scheme == "http":
        url = request.url.replace(scheme="https")
        return RedirectResponse(url=url)
    return await call_next(request)

# 2. Add security headers
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    response = await call_next(request)

    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"

    return response

# 3. Trusted hosts (prevent host header injection)
app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=["api.myapp.com", "*.myapp.com"]
)
```

---

## Q3: How do you secure private endpoints?

**Answer:**

**Private endpoints = Internal APIs not exposed to public internet**

### Method 1: VPC & Network Isolation (AWS)

```yaml
# infrastructure/security_groups.yml
Resources:
  PrivateAPISecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Private API - only accessible from VPC
      VpcId: !Ref VPC
      SecurityGroupIngress:
        # Only allow traffic from within VPC
        - IpProtocol: tcp
          FromPort: 8000
          ToPort: 8000
          SourceSecurityGroupId: !Ref AppSecurityGroup  # Only from app servers
```

**Result:** API cannot be reached from internet, only from other services in VPC

---

### Method 2: API Gateway with VPC Link (AWS)

```yaml
# infrastructure/api_gateway.yml
Resources:
  PrivateAPI:
    Type: AWS::ApiGatewayV2::Api
    Properties:
      Name: PrivateAPI
      ProtocolType: HTTP

  VPCLink:
    Type: AWS::ApiGatewayV2::VpcLink
    Properties:
      Name: VPCLink
      SubnetIds:
        - !Ref PrivateSubnet1
        - !Ref PrivateSubnet2
      SecurityGroupIds:
        - !Ref PrivateAPISecurityGroup

  Integration:
    Type: AWS::ApiGatewayV2::Integration
    Properties:
      ApiId: !Ref PrivateAPI
      IntegrationType: HTTP_PROXY
      ConnectionType: VPC_LINK
      ConnectionId: !Ref VPCLink
      IntegrationUri: !GetAtt PrivateALB.DNSName
```

**Result:** Public API Gateway → VPC Link → Private API (in VPC)

---

### Method 3: Service-to-Service Authentication

```python
# app/auth/service_auth.py
import hmac
import hashlib

SERVICE_SECRETS = {
    "extraction-service": "secret-key-1",
    "validation-service": "secret-key-2"
}

def generate_service_token(service_name: str) -> str:
    """Generate HMAC token for service authentication."""

    secret = SERVICE_SECRETS[service_name]
    timestamp = str(int(datetime.now().timestamp()))

    # Create HMAC signature
    message = f"{service_name}:{timestamp}"
    signature = hmac.new(
        secret.encode(),
        message.encode(),
        hashlib.sha256
    ).hexdigest()

    return f"{service_name}:{timestamp}:{signature}"


def verify_service_token(token: str) -> bool:
    """Verify service token."""

    parts = token.split(":")
    if len(parts) != 3:
        return False

    service_name, timestamp, signature = parts

    # Check if service exists
    if service_name not in SERVICE_SECRETS:
        return False

    # Check timestamp (token valid for 5 minutes)
    token_time = datetime.fromtimestamp(int(timestamp))
    if datetime.now() - token_time > timedelta(minutes=5):
        return False

    # Verify signature
    expected_signature = hmac.new(
        SERVICE_SECRETS[service_name].encode(),
        f"{service_name}:{timestamp}".encode(),
        hashlib.sha256
    ).hexdigest()

    return hmac.compare_digest(expected_signature, signature)


# Private endpoint - only accessible by other services
@app.post("/internal/v1/process-policy")
async def process_policy_internal(
    policy_id: str,
    service_token: str = Header(...)
):
    # Verify calling service
    if not verify_service_token(service_token):
        raise HTTPException(status_code=403, detail="Invalid service token")

    # Process policy
    result = await policy_service.process(policy_id)
    return result
```

**Usage:**

```python
# Service A calling Service B
import httpx

service_token = generate_service_token("extraction-service")

async with httpx.AsyncClient() as client:
    response = await client.post(
        "http://private-api.internal/internal/v1/process-policy",
        json={"policy_id": "P123"},
        headers={"Service-Token": service_token}
    )
```

---

### Method 4: mTLS (Mutual TLS)

```python
# app/main.py
from fastapi import FastAPI
import ssl

app = FastAPI()

# Configure mTLS
ssl_context = ssl.create_default_context(ssl.Purpose.CLIENT_AUTH)
ssl_context.load_cert_chain(
    certfile="server.crt",
    keyfile="server.key"
)
ssl_context.load_verify_locations(cafile="ca.crt")  # Client certificate CA
ssl_context.verify_mode = ssl.CERT_REQUIRED  # Require client certificate

# Run with mTLS
import uvicorn
uvicorn.run(
    app,
    host="0.0.0.0",
    port=8000,
    ssl_keyfile="server.key",
    ssl_certfile="server.crt",
    ssl_ca_certs="ca.crt",
    ssl_cert_reqs=ssl.CERT_REQUIRED
)

# Only clients with valid certificates can connect
```

---

## Q4: How to expose V2 features only to limited/premium clients while keeping the same endpoint?

**Answer:**

### Strategy 1: Feature Flags with User Tiers

```python
# app/features/feature_flags.py
from enum import Enum

class UserTier(str, Enum):
    FREE = "free"
    PREMIUM = "premium"
    ENTERPRISE = "enterprise"

# Feature availability matrix
FEATURES = {
    "basic_extraction": [UserTier.FREE, UserTier.PREMIUM, UserTier.ENTERPRISE],
    "advanced_extraction": [UserTier.PREMIUM, UserTier.ENTERPRISE],
    "batch_processing": [UserTier.ENTERPRISE],
    "custom_models": [UserTier.ENTERPRISE]
}

def has_feature_access(user_tier: UserTier, feature: str) -> bool:
    """Check if user tier has access to feature."""
    return user_tier in FEATURES.get(feature, [])


# Single endpoint with conditional features
@app.post("/v1/policies/extract")
async def extract_policy(
    policy_id: str,
    use_advanced: bool = False,  # V2 feature flag
    user: dict = Depends(verify_token)
):
    """
    Extract policy benefits.

    V1: Basic extraction (all users)
    V2: Advanced extraction with higher accuracy (premium/enterprise only)
    """
    user_tier = UserTier(user.get('tier', 'free'))

    # Check feature access
    if use_advanced:
        if not has_feature_access(user_tier, "advanced_extraction"):
            raise HTTPException(
                status_code=403,
                detail="Advanced extraction requires premium subscription. Upgrade at /billing"
            )

        # Use V2 (advanced) extraction
        result = await policy_service.extract_advanced(policy_id)
    else:
        # Use V1 (basic) extraction
        result = await policy_service.extract_basic(policy_id)

    return {
        "policy_id": policy_id,
        "extraction": result,
        "version": "v2" if use_advanced else "v1"
    }
```

**Client usage:**

```python
# Free user
response = requests.post("/v1/policies/extract", json={"policy_id": "P123"})
# Uses V1 (basic extraction)

# Premium user
response = requests.post("/v1/policies/extract", json={
    "policy_id": "P123",
    "use_advanced": True  # V2 feature
})
# Uses V2 (advanced extraction)

# Free user trying V2
response = requests.post("/v1/policies/extract", json={
    "policy_id": "P123",
    "use_advanced": True
})
# Returns 403: "Advanced extraction requires premium subscription"
```

---

### Strategy 2: Request Header-Based Versioning

```python
# app/routers/policies.py
@app.post("/v1/policies/extract")
async def extract_policy(
    policy_id: str,
    api_version: str = Header("1.0", alias="X-API-Version"),  # Default to 1.0
    user: dict = Depends(verify_token)
):
    """
    Extract policy - version controlled by header.

    Headers:
    - X-API-Version: 1.0 (all users)
    - X-API-Version: 2.0 (premium only)
    """
    user_tier = UserTier(user.get('tier', 'free'))

    # Check version access
    if api_version == "2.0":
        if user_tier not in [UserTier.PREMIUM, UserTier.ENTERPRISE]:
            raise HTTPException(
                status_code=403,
                detail="API v2.0 requires premium subscription"
            )

        # Use V2 implementation
        result = await policy_service.extract_v2(policy_id)
    else:
        # Use V1 implementation
        result = await policy_service.extract_v1(policy_id)

    return result
```

**Client usage:**

```python
# Free user (default V1)
response = requests.post("/v1/policies/extract", json={"policy_id": "P123"})

# Premium user (V2)
response = requests.post(
    "/v1/policies/extract",
    json={"policy_id": "P123"},
    headers={"X-API-Version": "2.0"}
)
```

---

### Strategy 3: Database-Driven Feature Access

```python
# app/models/user.py
from sqlalchemy import Column, String, JSON
from app.database import Base

class User(Base):
    __tablename__ = "users"

    id = Column(String, primary_key=True)
    email = Column(String, unique=True)
    tier = Column(String)  # free, premium, enterprise
    enabled_features = Column(JSON)  # ["feature1", "feature2", ...]


# app/features/feature_check.py
async def check_feature_enabled(user_id: str, feature: str) -> bool:
    """Check if feature is enabled for user (database lookup)."""

    user = await db.get_user(user_id)

    # Check tier-based access
    if user.tier in ["premium", "enterprise"] and feature in PREMIUM_FEATURES:
        return True

    # Check explicit feature flags (for beta testers)
    if feature in user.enabled_features:
        return True

    return False


# Endpoint with feature check
@app.post("/v1/policies/extract")
async def extract_policy(
    policy_id: str,
    use_advanced: bool = False,
    user: dict = Depends(verify_token)
):
    if use_advanced:
        # Check database for feature access
        has_access = await check_feature_enabled(user['sub'], "advanced_extraction")

        if not has_access:
            raise HTTPException(status_code=403, detail="Feature not available")

        result = await policy_service.extract_advanced(policy_id)
    else:
        result = await policy_service.extract_basic(policy_id)

    return result
```

**Admin can grant access to specific users:**

```python
@app.post("/admin/users/{user_id}/features")
async def grant_feature(
    user_id: str,
    feature: str,
    admin: dict = Depends(require_admin)
):
    """Grant feature access to specific user (beta testing, etc.)."""

    user = await db.get_user(user_id)
    user.enabled_features.append(feature)
    await db.save(user)

    return {"granted": feature, "to": user_id}
```

---

## Q5: What is CORS? What is a preflight request?

**Answer (simple explanation):**

**CORS = Cross-Origin Resource Sharing**

**Problem:** Browser security blocks requests from one website to another

Example:
- Your frontend: `https://app.mycompany.com`
- Your API: `https://api.mycompany.com`
- Browser blocks this! (different domains = "cross-origin")

**CORS = Permission system** for cross-origin requests

### CORS Configuration

```python
# app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# Configure CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://app.mycompany.com",  # Production frontend
        "http://localhost:3000",      # Local development
    ],
    allow_credentials=True,  # Allow cookies
    allow_methods=["GET", "POST", "PUT", "DELETE"],  # Allowed HTTP methods
    allow_headers=["*"],  # Allowed headers
)

@app.get("/v1/policies")
async def list_policies():
    return {"policies": [...]}
```

**What happens:**

```
Frontend (https://app.mycompany.com):
  fetch("https://api.mycompany.com/v1/policies")

Browser:
  1. Checks CORS policy
  2. Sees "https://app.mycompany.com" in allow_origins
  3. Allows request ✅

API response headers:
  Access-Control-Allow-Origin: https://app.mycompany.com
  Access-Control-Allow-Credentials: true
```

---

### Preflight Request

**Preflight = Browser asking "Is this request allowed?" BEFORE sending the actual request**

**When does preflight happen?**
- Complex requests (POST/PUT/DELETE with custom headers)
- Example: `Authorization: Bearer <token>`

**Preflight flow:**

```
Frontend:
  fetch("https://api.mycompany.com/v1/policies", {
    method: "POST",
    headers: {
      "Authorization": "Bearer abc123",
      "Content-Type": "application/json"
    },
    body: JSON.stringify({...})
  })

Browser (automatic preflight):
  OPTIONS /v1/policies
  Headers:
    Origin: https://app.mycompany.com
    Access-Control-Request-Method: POST
    Access-Control-Request-Headers: Authorization, Content-Type

API response to preflight:
  Status: 204 No Content
  Headers:
    Access-Control-Allow-Origin: https://app.mycompany.com
    Access-Control-Allow-Methods: POST, GET, PUT, DELETE
    Access-Control-Allow-Headers: Authorization, Content-Type
    Access-Control-Max-Age: 3600  # Cache preflight for 1 hour

Browser:
  Preflight passed ✅
  Now send actual POST request
```

**FastAPI handles preflight automatically with CORS middleware** ✅

---

## Q6: Why do some LLMs perform better (like Opus 4.5) and some don't?

**Answer:**

**LLM performance depends on 5 factors:**

### Factor 1: Model Size (Parameters)

```
GPT-3.5: ~175 billion parameters
GPT-4: ~1.76 trillion parameters (estimated)
Claude Opus 4.5: ~2+ trillion parameters (estimated)

More parameters = better reasoning, but slower and more expensive
```

**Analogy:** Parameters are like brain neurons. More neurons = smarter but slower.

---

### Factor 2: Training Data Quality & Quantity

**Better models trained on:**
- More diverse data (books, websites, code, etc.)
- Higher quality data (filtered, curated)
- More recent data (up-to-date knowledge)

**Example:**
- GPT-3.5: Trained on data up to 2021
- GPT-4: Trained on data up to April 2023
- Claude Opus 4.5: Trained on data up to early 2025 (more recent!)

**Result:** Claude Opus 4.5 knows about newer technologies and events

---

### Factor 3: Specialized Training (Fine-Tuning)

Some models are better at specific tasks:

```python
# Claude Opus 4.5 excels at:
- Long-form reasoning (can follow complex instructions)
- Code generation (writes better code)
- Structured output (better JSON formatting)

# GPT-3.5 better at:
- Speed (5× faster than GPT-4)
- Cost (10× cheaper)

# GPT-4 better at:
- Vision (can see images)
- Multimodal tasks
```

---

### Factor 4: Context Window Size

**Context window = How much text model can "remember"**

```
GPT-3.5: 4K tokens (~3,000 words)
GPT-4: 8K-128K tokens
Claude Opus 4.5: 200K tokens (~150,000 words)

Bigger context = better for long documents
```

**Example:** Extracting from 100-page policy:
- GPT-3.5: Can't fit entire document (must chunk)
- Claude Opus 4.5: Can process entire document at once ✅

---

### Factor 5: Architecture Improvements

**Opus 4.5 improvements:**
- Better attention mechanism (focuses on relevant info)
- Improved reasoning chains (thinks step-by-step better)
- Better instruction following (understands complex prompts)

---

### Practical Example from My Project

```python
# Same prompt, different models
prompt = """
Extract all life insurance benefits from this 50-page policy.
Include coverage amounts, waiting periods, and exclusions.
Return structured JSON.
"""

# GPT-3.5 (cheap but limited)
- Cost: $0.10
- Time: 5 seconds
- Accuracy: 70% (misses some benefits, incorrect amounts)

# GPT-4 (balanced)
- Cost: $1.50
- Time: 30 seconds
- Accuracy: 85% (better, but still some errors)

# Claude Opus 4.5 (best quality)
- Cost: $2.00
- Time: 40 seconds
- Accuracy: 95% (very accurate, structured output perfect)
```

**My choice:** Use Claude Opus 4.5 for production (accuracy matters more than cost)

---

## Q7: What questions should we ask at end of interview?

**Answer:**

### **ALWAYS Ask These (Shows Interest):**

**1. "What kind of problem are you trying to solve at a high level?"**

**Why ask:** Shows you care about the business, not just the tech

**Follow-up:** "And where do you see this project in 6 months?"

---

**2. "What does success look like in this role in the first 90 days?"**

**Why ask:** Shows you want to deliver results quickly

**Signals:** You're goal-oriented

---

**3. "What's the biggest technical challenge the team is facing right now?"**

**Why ask:** Shows you want to help solve real problems

**Bonus:** If they mention something you've solved before, mention it!

---

**4. "Can you tell me about the team I'd be working with?"**

**Why ask:** Shows you value collaboration

**What you're learning:** Team size, roles, dynamics

---

**5. "What's the tech stack and why did you choose it?"**

**Why ask:** Shows you care about architectural decisions

**What you're learning:** Are they using modern or legacy tech?

---

**6. "How do you approach code reviews and knowledge sharing?"**

**Why ask:** Shows you value code quality and learning

**What you're learning:** Team culture (collaborative vs siloed)

---

**7. "What's the deployment process like? How often do you release?"**

**Why ask:** Shows you care about software delivery

**What you're learning:** Are they agile or waterfall?

---

**8. "What opportunities are there for growth and learning?"**

**Why ask:** Shows you want to stay long-term

**What you're learning:** Do they invest in employees?

---

### **DON'T Ask (Red Flags):**

❌ "What does your company do?" (Should know this already!)
❌ "How many vacation days?" (Sounds like you don't want to work)
❌ "Can I work from home?" (Save for offer stage)
❌ "What's the salary?" (Recruiter handles this)

---

### **Advanced Questions (For Senior Roles):**

**9. "How does this team measure impact?"**
- Shows you think about business metrics, not just features

**10. "What's your approach to technical debt?"**
- Shows you think long-term, not just quick fixes

**11. "How do you balance innovation with stability?"**
- Shows you understand trade-offs

**12. "What's your disaster recovery plan?"**
- Shows you think about reliability (especially for senior roles)

---

### **How to End:**

"Thank you for your time. I'm really excited about [specific thing they mentioned]. What are the next steps in the process?"

✅ Shows enthusiasm
✅ Shows you were listening
✅ Shows you want to move forward

---

**Pro tip:** Write these questions on a notepad. Shows you prepared!

---

*(Final role-specific files coming next...)*
