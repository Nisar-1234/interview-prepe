# Interview Prep: Security & JWT Authentication

## API Security and Authentication

### Q1: How would you implement JWT authentication for this FastAPI application?

"Currently our API is open — no authentication. For production at Marsh McLennan, we'd definitely need JWT auth. Here's how I'd implement it:

**JWT setup with FastAPI:**

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jose import JWTError, jwt
from datetime import datetime, timedelta
from passlib.context import CryptContext

# Config
SECRET_KEY = os.getenv("JWT_SECRET_KEY")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

# Password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# HTTP Bearer scheme
security = HTTPBearer()

# User model
class User(BaseModel):
    username: str
    email: str
    role: str  # "analyst", "admin", "api_user"

# Create JWT token
def create_access_token(data: dict):
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})

    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

# Verify JWT token
async def get_current_user(credentials: HTTPAuthorizationCredentials = Depends(security)):
    token = credentials.credentials

    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        role: str = payload.get("role")

        if username is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid authentication credentials"
            )

        return User(username=username, email=payload.get("email"), role=role)

    except JWTError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token"
        )
```

**Login endpoint:**

```python
@router.post("/login")
async def login(username: str, password: str, db: Database = Depends(get_mongo_wrapper)):
    # Verify user credentials
    user = await db.filter_records("users", {"username": username})
    if not user or not pwd_context.verify(password, user[0]["hashed_password"]):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password"
        )

    # Create JWT token
    access_token = create_access_token(data={
        "sub": username,
        "email": user[0]["email"],
        "role": user[0]["role"]
    })

    return {"access_token": access_token, "token_type": "bearer"}
```

**Protect endpoints:**

```python
@router.get("/{file_id}")
async def extract_benefits(
    file_id: str,
    current_user: User = Depends(get_current_user),  # JWT protection
    db: Database = Depends(get_mongo_wrapper)
):
    logger.info(f"User {current_user.username} extracting benefits for {file_id}")

    # Check permissions
    if current_user.role not in ["analyst", "admin"]:
        raise HTTPException(status_code=403, detail="Insufficient permissions")

    # Proceed with extraction
    result = await policy_benefits.policy_benefit_extraction()
    return result
```

**Client usage:**

```python
# Login to get token
response = requests.post("http://api/login", data={"username": "john", "password": "pass123"})
token = response.json()["access_token"]

# Use token in subsequent requests
headers = {"Authorization": f"Bearer {token}"}
response = requests.get("http://api/benefit_extraction/abc123", headers=headers)
```

**Role-based access control (RBAC):**

```python
def require_role(allowed_roles: List[str]):
    def role_checker(current_user: User = Depends(get_current_user)):
        if current_user.role not in allowed_roles:
            raise HTTPException(
                status_code=403,
                detail=f"Role '{current_user.role}' not authorized"
            )
        return current_user
    return role_checker

# Admin-only endpoint
@router.delete("/{file_id}")
async def delete_document(
    file_id: str,
    current_user: User = Depends(require_role(["admin"]))
):
    # Only admins can delete
    await db.delete_record("extraction_metadata", {"file_id": file_id})
```

**Refresh tokens:**

```python
REFRESH_TOKEN_EXPIRE_DAYS = 7

def create_refresh_token(username: str):
    expire = datetime.utcnow() + timedelta(days=REFRESH_TOKEN_EXPIRE_DAYS)
    return jwt.encode(
        {"sub": username, "exp": expire, "type": "refresh"},
        SECRET_KEY,
        algorithm=ALGORITHM
    )

@router.post("/refresh")
async def refresh_token(refresh_token: str):
    try:
        payload = jwt.decode(refresh_token, SECRET_KEY, algorithms=[ALGORITHM])

        if payload.get("type") != "refresh":
            raise HTTPException(status_code=401, detail="Invalid refresh token")

        # Create new access token
        new_access_token = create_access_token(data={"sub": payload["sub"]})
        return {"access_token": new_access_token}

    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid refresh token")
```

This gives us secure, stateless authentication with role-based access control."

---

### Q2: How do you handle API security beyond authentication?

"Authentication is just one layer. Here are other security measures I'd implement:

**1. HTTPS / TLS:**

Never run production API over HTTP:

```python
# In deployment
uvicorn main:app --host 0.0.0.0 --port 443 --ssl-keyfile=/path/to/key.pem --ssl-certfile=/path/to/cert.pem
```

Or use a reverse proxy (nginx, AWS ALB) to handle TLS termination.

**2. CORS (Cross-Origin Resource Sharing):**

Currently we have CORS wide open. For production:

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://marsh-portal.com"],  # Specific domains only
    allow_credentials=True,
    allow_methods=["GET", "POST"],  # Only needed methods
    allow_headers=["Authorization", "Content-Type"],
)
```

**3. Rate limiting:**

Prevent abuse and DoS attacks:

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# Per-endpoint limits
@router.post("/upload")
@limiter.limit("5/minute")  # Max 5 uploads per minute
async def upload_file(request: Request, ...):
    ...

@router.get("/benefit_extraction/{file_id}")
@limiter.limit("20/minute")  # More lenient for reads
async def extract_benefits(request: Request, ...):
    ...
```

**4. Input validation (prevent injection attacks):**

We already use Pydantic, but we could be stricter:

```python
from pydantic import BaseModel, validator
import re

class FileUploadRequest(BaseModel):
    country: str
    document_type: str

    @validator('country')
    def validate_country(cls, v):
        allowed_countries = ["USA", "UK", "Canada", "Australia"]
        if v not in allowed_countries:
            raise ValueError(f"Country must be one of {allowed_countries}")
        return v

    @validator('document_type')
    def validate_document_type(cls, v):
        # Prevent path traversal
        if "../" in v or "..\\" in v:
            raise ValueError("Invalid document type")
        return v
```

**5. File upload security:**

```python
from fastapi import UploadFile
import magic  # python-magic for file type detection

ALLOWED_EXTENSIONS = {".pdf"}
MAX_FILE_SIZE = 50 * 1024 * 1024  # 50 MB

async def validate_upload(file: UploadFile):
    # Check extension
    ext = os.path.splitext(file.filename)[1].lower()
    if ext not in ALLOWED_EXTENSIONS:
        raise HTTPException(400, detail="Only PDF files allowed")

    # Check actual file type (not just extension)
    content = await file.read()
    mime = magic.from_buffer(content, mime=True)
    if mime != "application/pdf":
        raise HTTPException(400, detail="File is not a valid PDF")

    # Check file size
    if len(content) > MAX_FILE_SIZE:
        raise HTTPException(400, detail="File too large (max 50MB)")

    # Reset file pointer
    await file.seek(0)
    return file
```

**6. Sanitize file names:**

```python
import re

def sanitize_filename(filename: str) -> str:
    # Remove path traversal attempts
    filename = os.path.basename(filename)

    # Remove special characters
    filename = re.sub(r'[^a-zA-Z0-9._-]', '_', filename)

    # Limit length
    if len(filename) > 255:
        name, ext = os.path.splitext(filename)
        filename = name[:250] + ext

    return filename
```

**7. SQL/NoSQL injection prevention:**

We're already safe because Motor doesn't execute string queries, but if we did:

```python
# UNSAFE - don't do this
file_id = request.query_params["file_id"]
query = f"{{file_id: '{file_id}'}}"  # Injectable!

# SAFE - parameterized queries
file_id = request.query_params["file_id"]
query = {"file_id": file_id}  # Safe, Motor escapes
```

**8. Secrets management:**

```python
# BAD - hardcoded secrets
AZURE_OPENAI_API_KEY = "sk-proj-abc123..."

# GOOD - environment variables
AZURE_OPENAI_API_KEY = os.getenv("AZURE_OPENAI_API_KEY")

# BETTER - AWS Secrets Manager
import boto3

def get_secret(secret_name):
    client = boto3.client('secretsmanager', region_name='us-east-1')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

secrets = get_secret("prod/policy-processing/secrets")
AZURE_OPENAI_API_KEY = secrets['AZURE_OPENAI_API_KEY']
```

**9. Logging and monitoring (without exposing sensitive data):**

```python
# BAD - logs sensitive data
logger.info(f"User uploaded file: {file.filename} with API key {api_key}")

# GOOD - sanitized logging
logger.info(f"User {user.username} uploaded file: {sanitize(file.filename)}")

def sanitize(text):
    # Redact patterns that look like API keys
    text = re.sub(r'sk-[a-zA-Z0-9]+', 'sk-***', text)
    # Redact email addresses
    text = re.sub(r'[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}', '***@***.***', text)
    return text
```

**10. Security headers:**

```python
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

# Only allow requests from trusted domains
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["marsh-api.com", "*.marsh-api.com"])

# Redirect HTTP to HTTPS
app.add_middleware(HTTPSRedirectMiddleware)

# Add security headers
@app.middleware("http")
async def add_security_headers(request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    return response
```

**11. API versioning:**

Allows us to deprecate old insecure endpoints:

```python
# v1 (old, deprecated)
@app.get("/api/v1/benefits/{file_id}")
async def get_benefits_v1(...):
    # Deprecated, will be removed
    pass

# v2 (new, secure)
@app.get("/api/v2/benefits/{file_id}")
async def get_benefits_v2(
    current_user: User = Depends(get_current_user)  # Requires auth
):
    pass
```

For insurance data at Marsh McLennan, security is paramount. I'd implement all of these plus regular penetration testing and security audits."

---

### Q3: How would you protect against common API vulnerabilities (OWASP Top 10)?

"Let me go through the OWASP API Security Top 10 and how we'd address each:

**1. Broken Object Level Authorization (BOLA):**

Problem: User can access other users' resources by changing file_id.

Solution:

```python
@router.get("/{file_id}")
async def extract_benefits(
    file_id: str,
    current_user: User = Depends(get_current_user),
    db: Database = Depends(get_mongo_wrapper)
):
    # Verify user owns this file_id
    metadata = await db.filter_records(
        "extraction_metadata",
        {"file_id": file_id, "uploaded_by": current_user.username}
    )

    if not metadata:
        raise HTTPException(403, detail="Access denied to this resource")

    # Proceed
    ...
```

**2. Broken Authentication:**

We already covered JWT authentication. Key points:
- Strong passwords (enforce minimum length, complexity)
- Secure password hashing (bcrypt with high cost factor)
- Token expiration (30-minute access tokens, 7-day refresh tokens)
- Logout endpoint that invalidates tokens

**3. Broken Object Property Level Authorization:**

Problem: User can modify fields they shouldn't (like setting their role to admin).

Solution:

```python
class UserUpdateRequest(BaseModel):
    email: str  # Allowed
    # role: str NOT ALLOWED - admins only

@router.patch("/profile")
async def update_profile(
    update: UserUpdateRequest,
    current_user: User = Depends(get_current_user),
    db: Database = Depends(get_mongo_wrapper)
):
    # User can only update their own email, not role
    await db.update_one_record(
        "users",
        {"email": update.email},
        {"username": current_user.username}
    )
```

**4. Unrestricted Resource Consumption:**

Problem: User uploads 1000 files simultaneously, crashes the server.

Solution:

```python
# Rate limiting
@router.post("/upload")
@limiter.limit("10/hour")  # Max 10 uploads per hour
async def upload_file(...):
    ...

# File size limits
MAX_FILE_SIZE = 50 * 1024 * 1024  # 50 MB

# Timeout for long-running operations
@router.get("/benefit_extraction/{file_id}")
async def extract_benefits(...):
    try:
        # Set timeout
        result = await asyncio.wait_for(
            policy_benefits.policy_benefit_extraction(),
            timeout=180  # 3 minutes max
        )
    except asyncio.TimeoutError:
        raise HTTPException(504, detail="Processing timeout")
```

**5. Broken Function Level Authorization:**

Problem: Regular user can call admin-only endpoints.

Solution:

```python
# Admin-only endpoint
@router.delete("/users/{username}")
async def delete_user(
    username: str,
    current_user: User = Depends(require_role(["admin"]))
):
    await db.delete_record("users", {"username": username})

# Analyst can read, but not delete
@router.get("/benefits/{file_id}")
async def get_benefits(
    file_id: str,
    current_user: User = Depends(require_role(["analyst", "admin"]))
):
    ...
```

**6. Unrestricted Access to Sensitive Business Flows:**

Problem: User can skip payment and directly download results.

Solution:

```python
async def verify_workflow_state(file_id: str, required_state: str, db: Database):
    metadata = await db.filter_records("extraction_metadata", {"file_id": file_id})

    if not metadata or metadata[-1]["file_status"] != required_state:
        raise HTTPException(
            400,
            detail=f"Document must be in '{required_state}' state. Run previous steps first."
        )

@router.get("/benefit_xlsx/{file_id}")
async def get_excel(
    file_id: str,
    db: Database = Depends(get_mongo_wrapper)
):
    # Verify benefits were extracted first
    await verify_workflow_state(file_id, "benefits_extracted", db)

    # Proceed
    ...
```

**7. Server Side Request Forgery (SSRF):**

Problem: User provides URL, we fetch it, they point to internal services.

Solution:

```python
import ipaddress
import requests

ALLOWED_DOMAINS = ["trusted-api.com"]

async def fetch_external_data(url: str):
    # Parse URL
    parsed = urlparse(url)

    # Only allow specific domains
    if parsed.netloc not in ALLOWED_DOMAINS:
        raise HTTPException(400, detail="Untrusted domain")

    # Block internal IPs
    try:
        ip = ipaddress.ip_address(socket.gethostbyname(parsed.netloc))
        if ip.is_private:
            raise HTTPException(400, detail="Cannot access internal IPs")
    except:
        pass

    # Fetch with timeout
    response = requests.get(url, timeout=5)
    return response.content
```

**8. Security Misconfiguration:**

- Don't run with DEBUG=True in production
- Keep dependencies updated: `pip install --upgrade -r requirements.txt`
- Remove unused endpoints
- Disable directory listing on static files
- Use strong TLS ciphers

```python
# Production settings
DEBUG = False
ENVIRONMENT = os.getenv("ENVIRONMENT", "production")

if ENVIRONMENT == "production":
    # Stricter settings
    CORS_ALLOWED_ORIGINS = ["https://marsh-portal.com"]
else:
    # Development
    CORS_ALLOWED_ORIGINS = ["*"]
```

**9. Improper Inventory Management:**

- Document all endpoints with OpenAPI
- Deprecate and remove old API versions
- Track which clients use which endpoints

```python
# Auto-generated API docs
app = FastAPI(
    title="Policy Processing API",
    version="2.0.0",
    description="Secure API for insurance document processing"
)

# Deprecated endpoints
@app.get("/api/v1/benefits/{file_id}", deprecated=True)
async def old_endpoint():
    raise HTTPException(410, detail="This endpoint is deprecated. Use /api/v2/benefits")
```

**10. Unsafe Consumption of APIs:**

Problem: We call Azure OpenAI without validating responses.

Solution:

```python
async def call_llm_safely(prompt: str):
    try:
        response = await azure_chat_openai.ainvoke(prompt)

        # Validate response structure
        if not isinstance(response, dict):
            raise ValueError("Invalid response format")

        # Check for errors in response
        if "error" in response:
            logger.error(f"LLM returned error: {response['error']}")
            raise PolicyBenefitExtractionException("LLM processing failed")

        return response

    except Exception as e:
        # Don't expose internal error details
        logger.error(f"LLM call failed: {str(e)}")
        raise HTTPException(500, detail="Processing failed")
```

**Security checklist for production:**

- [x] JWT authentication
- [x] HTTPS only
- [x] Rate limiting
- [x] Input validation (Pydantic)
- [x] CORS configured
- [x] Role-based access control
- [x] File upload validation
- [x] Secrets in environment variables
- [x] Error handling (no stack traces to users)
- [x] Logging (sanitized)
- [ ] Regular security audits
- [ ] Penetration testing
- [ ] Dependency scanning (Snyk, Dependabot)

For Marsh McLennan handling sensitive insurance data, I'd definitely complete that checklist plus SOC 2 compliance."

---

### Q4: How do you implement audit logging for compliance?

"For insurance data, we need comprehensive audit logs for compliance (SOC 2, GDPR, HIPAA). Here's how I'd implement it:

**Audit log schema:**

```python
class AuditLog(BaseModel):
    timestamp: datetime
    user: str
    action: str
    resource_type: str
    resource_id: str
    ip_address: str
    user_agent: str
    status: str  # "success" or "failed"
    details: Optional[dict] = None
```

**MongoDB collection:**

```javascript
// audit_logs collection
{
    timestamp: ISODate("2025-02-07T10:30:45Z"),
    user: "john.doe@marsh.com",
    action: "upload_document",
    resource_type: "policy_pdf",
    resource_id: "PDB_02_07_2025_10_30_45_123",
    ip_address: "10.0.1.5",
    user_agent: "Mozilla/5.0...",
    status: "success",
    details: {
        file_name: "policy_123.pdf",
        file_size: 2457600,
        country: "USA"
    }
}
```

**Audit logging middleware:**

```python
import time
from fastapi import Request

@app.middleware("http")
async def audit_logging_middleware(request: Request, call_next):
    start_time = time.time()

    # Get user from JWT token
    user = "anonymous"
    if "authorization" in request.headers:
        try:
            token = request.headers["authorization"].split(" ")[1]
            payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
            user = payload.get("sub")
        except:
            pass

    # Call endpoint
    try:
        response = await call_next(request)
        status = "success"
    except Exception as e:
        status = "failed"
        response = JSONResponse({"error": str(e)}, status_code=500)

    # Log to database
    await log_audit_event(
        user=user,
        action=f"{request.method} {request.url.path}",
        ip_address=request.client.host,
        user_agent=request.headers.get("user-agent"),
        status=status,
        duration_ms=int((time.time() - start_time) * 1000)
    )

    return response

async def log_audit_event(user, action, ip_address, user_agent, status, duration_ms):
    await audit_db.insert_record("audit_logs", {
        "timestamp": datetime.utcnow(),
        "user": user,
        "action": action,
        "ip_address": ip_address,
        "user_agent": user_agent,
        "status": status,
        "duration_ms": duration_ms
    })
```

**Specific audit events:**

```python
@router.post("/upload")
async def upload_file(
    file: UploadFile,
    current_user: User = Depends(get_current_user)
):
    # Upload file
    file_id = await file_upload.save_uploaded_file()

    # Audit log
    await log_audit_event(
        user=current_user.username,
        action="upload_document",
        resource_type="policy_pdf",
        resource_id=file_id,
        details={
            "file_name": file.filename,
            "file_size": file.size,
            "content_type": file.content_type
        },
        status="success"
    )

    return {"file_id": file_id}

@router.get("/benefit_extraction/{file_id}")
async def extract_benefits(
    file_id: str,
    current_user: User = Depends(get_current_user)
):
    # Extract benefits
    result = await policy_benefits.policy_benefit_extraction()

    # Audit log
    await log_audit_event(
        user=current_user.username,
        action="extract_benefits",
        resource_type="policy_benefits",
        resource_id=file_id,
        details={
            "benefit_count": len(result["benefits"]),
            "processing_time_ms": result.get("processing_time")
        },
        status="success"
    )

    return result
```

**Query audit logs:**

```python
@router.get("/audit/user/{username}")
async def get_user_audit_logs(
    username: str,
    current_user: User = Depends(require_role(["admin"])),
    db: Database = Depends(get_mongo_wrapper)
):
    # Get all actions by this user
    logs = await db.filter_records(
        "audit_logs",
        {"user": username}
    )

    return logs

@router.get("/audit/resource/{file_id}")
async def get_resource_audit_trail(
    file_id: str,
    current_user: User = Depends(require_role(["admin", "analyst"]))
):
    # Get full history of this document
    logs = await db.filter_records(
        "audit_logs",
        {"resource_id": file_id}
    )

    return logs
```

**Compliance reports:**

```python
async def generate_compliance_report(start_date, end_date):
    pipeline = [
        {
            "$match": {
                "timestamp": {
                    "$gte": start_date,
                    "$lte": end_date
                }
            }
        },
        {
            "$group": {
                "_id": "$user",
                "total_actions": {"$sum": 1},
                "failed_actions": {
                    "$sum": {"$cond": [{"$eq": ["$status", "failed"]}, 1, 0]}
                },
                "documents_uploaded": {
                    "$sum": {"$cond": [{"$eq": ["$action", "upload_document"]}, 1, 0]}
                }
            }
        }
    ]

    report = await db.db["audit_logs"].aggregate(pipeline).to_list(length=None)
    return report
```

**Retention and archival:**

```python
# Delete logs older than 7 years (compliance requirement)
async def archive_old_logs():
    seven_years_ago = datetime.utcnow() - timedelta(days=7*365)

    # Export to S3 before deleting
    old_logs = await db.filter_records(
        "audit_logs",
        {"timestamp": {"$lt": seven_years_ago}}
    )

    # Save to S3
    s3_client.put_object(
        Bucket="audit-archive",
        Key=f"audit_logs_{seven_years_ago.year}.json",
        Body=json.dumps(old_logs)
    )

    # Delete from MongoDB
    await db.db["audit_logs"].delete_many(
        {"timestamp": {"$lt": seven_years_ago}}
    )
```

**Tamper-proof logging:**

Hash each log entry:

```python
import hashlib

async def log_audit_event_secure(event_data):
    # Hash previous log entry
    last_log = await db.filter_records("audit_logs", {}, sort=[("timestamp", -1)], limit=1)
    previous_hash = last_log[0]["hash"] if last_log else "genesis"

    # Create current entry
    event_data["previous_hash"] = previous_hash
    event_data["hash"] = hashlib.sha256(
        json.dumps(event_data, sort_keys=True).encode()
    ).hexdigest()

    # Insert
    await db.insert_record("audit_logs", event_data)
```

This creates a blockchain-like audit trail where tampering would break the hash chain.

For Marsh McLennan, comprehensive audit logging is mandatory for compliance and investigating any security incidents."

---

### Q5: How would you implement data encryption at rest and in transit?

"For insurance data, encryption is non-negotiable. Here's the full strategy:

**1. Encryption in transit (HTTPS/TLS):**

**Option A: Uvicorn with SSL:**

```bash
uvicorn main:app \\
    --host 0.0.0.0 \\
    --port 443 \\
    --ssl-keyfile=/etc/ssl/private/server.key \\
    --ssl-certfile=/etc/ssl/certs/server.crt
```

**Option B: Nginx reverse proxy (better for production):**

```nginx
server {
    listen 443 ssl http2;
    server_name api.marsh.com;

    ssl_certificate /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Enforce HTTPS:**

```python
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

app.add_middleware(HTTPSRedirectMiddleware)
```

**2. Encryption at rest (file system):**

**Encrypt uploaded PDFs:**

```python
from cryptography.fernet import Fernet

# Generate key (store in AWS Secrets Manager)
encryption_key = Fernet.generate_key()
cipher = Fernet(encryption_key)

async def save_file_encrypted(file_path, content):
    # Encrypt content
    encrypted_content = cipher.encrypt(content)

    # Save to disk
    with open(file_path, 'wb') as f:
        f.write(encrypted_content)

async def read_file_encrypted(file_path):
    # Read from disk
    with open(file_path, 'rb') as f:
        encrypted_content = f.read()

    # Decrypt
    decrypted_content = cipher.decrypt(encrypted_content)
    return decrypted_content
```

**3. Encryption at rest (MongoDB):**

**Option A: MongoDB Client-Side Field Level Encryption (CSFLE):**

```python
from pymongo.encryption import ClientEncryption, Algorithm

# Create data encryption key
kms_providers = {
    "aws": {
        "accessKeyId": os.getenv("AWS_ACCESS_KEY_ID"),
        "secretAccessKey": os.getenv("AWS_SECRET_ACCESS_KEY")
    }
}

client_encryption = ClientEncryption(
    kms_providers,
    "encryption.__keyVault",
    client,
    CodecOptions(uuid_representation=STANDARD)
)

data_key_id = client_encryption.create_data_key("aws")

# Encrypt sensitive fields
encrypted_policy_number = client_encryption.encrypt(
    value="POL-2024-12345",
    algorithm=Algorithm.AEAD_AES_256_CBC_HMAC_SHA_512_Deterministic,
    key_id=data_key_id
)

# Insert encrypted
await db.insert_record("policy_details", {
    "file_id": "abc123",
    "policy_number": encrypted_policy_number,  # Encrypted
    "policy_type": "Health"  # Not encrypted
})

# Automatic decryption on read
record = await db.filter_records("policy_details", {"file_id": "abc123"})
print(record["policy_number"])  # Automatically decrypted
```

**Option B: MongoDB Encryption at Rest (enterprise):**

```yaml
# mongod.conf
security:
  enableEncryption: true
  encryptionKeyFile: /path/to/keyfile
```

All data on disk is encrypted. Transparent to application.

**4. Encrypt MongoDB backups:**

```bash
# Backup with encryption
mongodump --uri="..." --out=/tmp/backup --gzip

# Encrypt with GPG
gpg --encrypt \\
    --recipient admin@marsh.com \\
    --output backup_encrypted.tar.gz.gpg \\
    backup.tar.gz

# Upload to S3 with server-side encryption
aws s3 cp backup_encrypted.tar.gz.gpg \\
    s3://backups/ \\
    --sse aws:kms \\
    --sse-kms-key-id arn:aws:kms:us-east-1:123456789:key/12345
```

**5. Encrypt sensitive environment variables:**

```python
# Use AWS Secrets Manager
import boto3
from botocore.exceptions import ClientError

def get_secret(secret_name):
    client = boto3.client('secretsmanager', region_name='us-east-1')

    try:
        response = client.get_secret_value(SecretId=secret_name)
        return json.loads(response['SecretString'])
    except ClientError as e:
        logger.error(f"Failed to retrieve secret: {e}")
        raise

# Get encrypted secrets
secrets = get_secret("prod/policy-processing/secrets")
MONGO_PASSWORD = secrets['MONGO_PASSWORD']
AZURE_OPENAI_API_KEY = secrets['AZURE_OPENAI_API_KEY']
```

**6. Encrypt data in memory (for super sensitive data):**

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.backends import default_backend

class SecureString:
    def __init__(self, value: str, key: bytes):
        self.key = key
        self.encrypted = self._encrypt(value)

    def _encrypt(self, value: str) -> bytes:
        cipher = Cipher(
            algorithms.AES(self.key),
            modes.GCM(os.urandom(12)),
            backend=default_backend()
        )
        encryptor = cipher.encryptor()
        return encryptor.update(value.encode()) + encryptor.finalize()

    def get_value(self) -> str:
        # Decrypt only when needed
        cipher = Cipher(algorithms.AES(self.key), modes.GCM(...))
        decryptor = cipher.decryptor()
        return (decryptor.update(self.encrypted) + decryptor.finalize()).decode()

# Usage
api_key = SecureString(os.getenv("API_KEY"), encryption_key)
# api_key.encrypted is stored in memory, not plaintext
# Get plaintext only when calling API
response = await llm.ainvoke(..., api_key=api_key.get_value())
```

**7. Key rotation:**

```python
async def rotate_encryption_keys():
    # Generate new key
    new_key = Fernet.generate_key()

    # Re-encrypt all files with new key
    for file_path in get_all_encrypted_files():
        # Decrypt with old key
        content = cipher_old.decrypt(read_file(file_path))

        # Encrypt with new key
        cipher_new = Fernet(new_key)
        encrypted_content = cipher_new.encrypt(content)

        # Overwrite file
        write_file(file_path, encrypted_content)

    # Store new key in Secrets Manager
    update_secret("encryption_key", new_key)
```

**8. Encryption compliance checklist:**

- [x] TLS 1.2+ for all API traffic
- [x] Encrypted file storage
- [x] Encrypted database backups
- [x] Field-level encryption for PII (policy_holder, insurer_name)
- [x] Encrypted secrets (AWS Secrets Manager)
- [x] Key rotation every 90 days
- [x] Secure key storage (never in code)
- [ ] Hardware Security Module (HSM) for key storage
- [ ] Compliance audit (FIPS 140-2, SOC 2)

For Marsh McLennan, I'd implement end-to-end encryption with regular audits to ensure compliance with insurance industry regulations."

---

### Q6: How do you prevent and detect security incidents in production?

"Security is not just prevention, it's also detection and response. Here's my strategy:

**1. Intrusion Detection System (IDS):**

Monitor for suspicious patterns:

```python
# Detect brute force login attempts
@router.post("/login")
async def login(username: str, password: str):
    # Check failed login attempts in last 15 minutes
    failed_attempts = await redis.get(f"failed_login:{username}")

    if failed_attempts and int(failed_attempts) >= 5:
        # Block user temporarily
        logger.warning(f"Brute force attack detected for user: {username}")
        await send_security_alert(f"Brute force attempt on {username}")

        raise HTTPException(
            status_code=429,
            detail="Too many failed attempts. Try again in 15 minutes."
        )

    # Try login
    if not verify_credentials(username, password):
        await redis.incr(f"failed_login:{username}")
        await redis.expire(f"failed_login:{username}", 900)  # 15 min
        raise HTTPException(401, detail="Invalid credentials")

    # Reset on successful login
    await redis.delete(f"failed_login:{username}")
    return {"access_token": create_token(username)}
```

**2. Anomaly detection:**

```python
# Detect unusual activity
async def detect_anomalies(user: str, action: str):
    # Get user's typical behavior
    recent_actions = await db.filter_records(
        "audit_logs",
        {
            "user": user,
            "timestamp": {"$gte": datetime.utcnow() - timedelta(days=30)}
        }
    )

    # Analyze patterns
    avg_daily_uploads = len([a for a in recent_actions if a["action"] == "upload"]) / 30

    # Current day uploads
    today_uploads = await db.filter_records(
        "audit_logs",
        {
            "user": user,
            "action": "upload",
            "timestamp": {"$gte": datetime.utcnow().replace(hour=0, minute=0)}
        }
    )

    # Alert if 10x normal behavior
    if len(today_uploads) > avg_daily_uploads * 10:
        await send_security_alert(
            f"Anomaly detected: {user} uploaded {len(today_uploads)} files today (avg: {avg_daily_uploads})"
        )
```

**3. Real-time alerting:**

```python
import boto3

sns_client = boto3.client('sns')

async def send_security_alert(message: str, severity: str = "high"):
    # Log
    logger.error(f"SECURITY ALERT [{severity}]: {message}")

    # Send to SNS topic (triggers email, Slack, PagerDuty)
    sns_client.publish(
        TopicArn="arn:aws:sns:us-east-1:123456789:security-alerts",
        Subject=f"Security Alert [{severity.upper()}]",
        Message=message
    )

    # Store in security_incidents collection
    await db.insert_record("security_incidents", {
        "timestamp": datetime.utcnow(),
        "severity": severity,
        "message": message,
        "status": "open"
    })
```

**4. File integrity monitoring:**

```python
import hashlib

# On file upload, hash and store
async def save_file_with_integrity_check(file_path, content):
    # Compute hash
    file_hash = hashlib.sha256(content).hexdigest()

    # Save file
    with open(file_path, 'wb') as f:
        f.write(content)

    # Store hash
    await db.insert_record("file_hashes", {
        "file_path": file_path,
        "hash": file_hash,
        "created_at": datetime.utcnow()
    })

# Periodically verify integrity
async def verify_file_integrity():
    files = await db.filter_records("file_hashes", {})

    for file_record in files:
        # Re-compute hash
        with open(file_record["file_path"], 'rb') as f:
            current_hash = hashlib.sha256(f.read()).hexdigest()

        # Compare
        if current_hash != file_record["hash"]:
            await send_security_alert(
                f"File integrity violation: {file_record['file_path']}",
                severity="critical"
            )
```

**5. Security monitoring dashboard:**

```python
@router.get("/security/dashboard")
async def security_dashboard(
    current_user: User = Depends(require_role(["admin"]))
):
    # Failed login attempts (last 24h)
    failed_logins = await db.filter_records(
        "audit_logs",
        {
            "action": "login",
            "status": "failed",
            "timestamp": {"$gte": datetime.utcnow() - timedelta(hours=24)}
        }
    )

    # Blocked IPs
    blocked_ips = await redis.smembers("blocked_ips")

    # Open security incidents
    incidents = await db.filter_records(
        "security_incidents",
        {"status": "open"}
    )

    # Recent anomalies
    anomalies = await db.filter_records(
        "anomalies",
        {"timestamp": {"$gte": datetime.utcnow() - timedelta(hours=24)}}
    )

    return {
        "failed_logins_24h": len(failed_logins),
        "blocked_ips": list(blocked_ips),
        "open_incidents": len(incidents),
        "recent_anomalies": anomalies
    }
```

**6. Incident response playbook:**

```python
async def handle_security_incident(incident_id: str):
    incident = await db.filter_records("security_incidents", {"_id": incident_id})

    # 1. Isolate affected resources
    if incident["type"] == "compromised_user":
        # Revoke user's tokens
        await revoke_all_tokens(incident["user"])

        # Lock account
        await db.update_one_record(
            "users",
            {"locked": True},
            {"username": incident["user"]}
        )

    # 2. Collect evidence
    audit_logs = await db.filter_records(
        "audit_logs",
        {"user": incident["user"]}
    )

    # 3. Notify stakeholders
    await send_security_alert(
        f"Incident {incident_id} is being investigated",
        severity="critical"
    )

    # 4. Remediate
    # (Manual process)

    # 5. Update incident
    await db.update_one_record(
        "security_incidents",
        {
            "status": "investigating",
            "evidence_collected": True,
            "updated_at": datetime.utcnow()
        },
        {"_id": incident_id}
    )
```

**7. Automated blocking:**

```python
# Block IP after suspicious activity
async def block_ip(ip_address: str, reason: str, duration_seconds: int = 3600):
    # Add to Redis (auto-expire after duration)
    await redis.setex(f"blocked_ip:{ip_address}", duration_seconds, reason)
    await redis.sadd("blocked_ips", ip_address)

    logger.warning(f"Blocked IP {ip_address} for {duration_seconds}s: {reason}")

# Middleware to check blocked IPs
@app.middleware("http")
async def block_malicious_ips(request: Request, call_next):
    client_ip = request.client.host

    # Check if blocked
    if await redis.sismember("blocked_ips", client_ip):
        reason = await redis.get(f"blocked_ip:{client_ip}")
        return JSONResponse(
            {"error": f"Your IP is temporarily blocked: {reason}"},
            status_code=403
        )

    return await call_next(request)
```

**8. Regular security scans:**

```bash
# Run security scans (cron job)
# 1. Dependency vulnerabilities
pip install safety
safety check

# 2. Code vulnerabilities
pip install bandit
bandit -r src/

# 3. Secrets in code
pip install detect-secrets
detect-secrets scan

# 4. Open ports
nmap localhost
```

**9. Penetration testing:**

Schedule quarterly pen tests with security firm, or run internally:

```python
# Automated security tests
async def run_security_tests():
    # Test 1: SQL injection
    response = await client.get("/benefits/{file_id}", params={"file_id": "' OR '1'='1"})
    assert response.status_code == 400

    # Test 2: XSS
    response = await client.post("/upload", files={"file": "<script>alert('xss')</script>"})
    assert "script" not in response.text

    # Test 3: Unauthorized access
    response = await client.get("/admin/users")  # No token
    assert response.status_code == 401
```

Security is an ongoing process. For Marsh McLennan, I'd have a dedicated security team, regular audits, and 24/7 monitoring."

---
