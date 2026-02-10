# ROLE-SPECIFIC: BACKEND DEVELOPER

**Comprehensive Interview Prep for Backend Developer Positions**

---

## 📋 What Interviewers Look For

| Area | What They Want | How to Demonstrate |
|------|----------------|-------------------|
| **API Design** | RESTful best practices | Show endpoint design, versioning |
| **Async Programming** | Handle concurrency | Discuss async/await, event loops |
| **Database Design** | Efficient schemas, indexing | Show MongoDB/PostgreSQL optimization |
| **System Design** | Scalable architecture | Explain load balancing, caching |
| **Testing** | Unit, integration, E2E tests | Show test coverage, mocking strategies |

---

## Q1: Design a RESTful API for a policy management system

**Answer:**

### API Design (Resource-Based)

```python
# app/routers/policies.py
from fastapi import APIRouter, Depends, HTTPException, Query
from typing import List, Optional
from app.schemas import Policy, PolicyCreate, PolicyUpdate
from app.auth import get_current_user

router = APIRouter(prefix="/v1/policies", tags=["policies"])

# 1. LIST policies (with pagination, filtering, sorting)
@router.get("/", response_model=List[Policy])
async def list_policies(
    page: int = Query(1, ge=1),
    limit: int = Query(20, ge=1, le=100),
    status: Optional[str] = Query(None),
    carrier_id: Optional[str] = Query(None),
    sort_by: str = Query("created_at"),
    sort_order: str = Query("desc", regex="^(asc|desc)$"),
    user: dict = Depends(get_current_user)
):
    """
    List policies with pagination and filtering.

    Query params:
    - page: Page number (default: 1)
    - limit: Results per page (default: 20, max: 100)
    - status: Filter by status (pending/completed/failed)
    - carrier_id: Filter by carrier
    - sort_by: Sort field (created_at/updated_at)
    - sort_order: asc or desc
    """
    offset = (page - 1) * limit

    policies = await policy_service.list(
        user_id=user['id'],
        filters={"status": status, "carrier_id": carrier_id},
        offset=offset,
        limit=limit,
        sort_by=sort_by,
        sort_order=sort_order
    )

    return policies


# 2. CREATE policy
@router.post("/", response_model=Policy, status_code=201)
async def create_policy(
    policy: PolicyCreate,
    user: dict = Depends(get_current_user)
):
    """
    Create a new policy.

    Returns 201 Created with Location header.
    """
    created_policy = await policy_service.create(policy, user_id=user['id'])

    return created_policy


# 3. GET single policy
@router.get("/{policy_id}", response_model=Policy)
async def get_policy(
    policy_id: str,
    user: dict = Depends(get_current_user)
):
    """
    Get policy by ID.

    Returns 404 if not found.
    """
    policy = await policy_service.get(policy_id, user_id=user['id'])

    if not policy:
        raise HTTPException(status_code=404, detail="Policy not found")

    return policy


# 4. UPDATE policy (partial update)
@router.patch("/{policy_id}", response_model=Policy)
async def update_policy(
    policy_id: str,
    updates: PolicyUpdate,
    user: dict = Depends(get_current_user)
):
    """
    Partially update policy (PATCH).

    Only provided fields are updated.
    """
    policy = await policy_service.get(policy_id, user_id=user['id'])

    if not policy:
        raise HTTPException(status_code=404, detail="Policy not found")

    updated_policy = await policy_service.update(policy_id, updates)

    return updated_policy


# 5. DELETE policy
@router.delete("/{policy_id}", status_code=204)
async def delete_policy(
    policy_id: str,
    user: dict = Depends(get_current_user)
):
    """
    Delete policy (soft delete).

    Returns 204 No Content.
    """
    await policy_service.delete(policy_id, user_id=user['id'])

    return None


# 6. SUB-RESOURCE: Policy benefits
@router.get("/{policy_id}/benefits", response_model=List[Benefit])
async def list_policy_benefits(
    policy_id: str,
    user: dict = Depends(get_current_user)
):
    """Get all benefits for a policy."""
    benefits = await benefit_service.list_by_policy(policy_id)
    return benefits


# 7. ACTIONS: Trigger extraction
@router.post("/{policy_id}/extract", response_model=dict)
async def extract_policy_benefits(
    policy_id: str,
    user: dict = Depends(get_current_user)
):
    """
    Trigger benefit extraction (action endpoint).

    Returns 202 Accepted (async operation).
    """
    job_id = await extraction_service.start_extraction(policy_id)

    return {
        "status": "accepted",
        "job_id": job_id,
        "status_url": f"/v1/jobs/{job_id}"
    }


# 8. BULK operations
@router.post("/bulk-extract")
async def bulk_extract(
    policy_ids: List[str],
    user: dict = Depends(get_current_user)
):
    """
    Trigger extraction for multiple policies.

    Returns 202 Accepted with job IDs.
    """
    jobs = await extraction_service.bulk_extract(policy_ids)

    return {
        "status": "accepted",
        "jobs": jobs
    }
```

---

### API Best Practices I Follow

**1. HTTP Status Codes**

```python
# 200 OK - Successful GET
return {"data": [...]}

# 201 Created - Successful POST (resource created)
return Response(content=json.dumps(data), status_code=201, headers={"Location": f"/v1/policies/{id}"})

# 202 Accepted - Async operation started
return {"status": "accepted", "job_id": "..."}

# 204 No Content - Successful DELETE
return Response(status_code=204)

# 400 Bad Request - Validation error
raise HTTPException(status_code=400, detail="Invalid input")

# 401 Unauthorized - Authentication required
raise HTTPException(status_code=401, detail="Authentication required")

# 403 Forbidden - No permission
raise HTTPException(status_code=403, detail="Insufficient permissions")

# 404 Not Found - Resource doesn't exist
raise HTTPException(status_code=404, detail="Policy not found")

# 429 Too Many Requests - Rate limit exceeded
raise HTTPException(status_code=429, detail="Rate limit exceeded")

# 500 Internal Server Error - Unexpected error
raise HTTPException(status_code=500, detail="Internal server error")
```

**2. API Versioning**

```python
# URL versioning (my choice)
/v1/policies  # Version 1
/v2/policies  # Version 2 (breaking changes)

# Header versioning (alternative)
GET /policies
Headers: Accept: application/vnd.myapi.v2+json
```

**3. Pagination**

```python
# Offset-based pagination
GET /v1/policies?page=2&limit=20

# Cursor-based pagination (better for large datasets)
GET /v1/policies?cursor=abc123&limit=20

# Response includes pagination metadata
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total_pages": 50,
    "total_items": 1000,
    "next_cursor": "xyz789"
  }
}
```

---

## Q2: Explain async/await and when to use it

**Answer:**

### Sync vs Async (Simple Explanation)

**Sync (Blocking):**

```python
# ❌ BLOCKING: Each operation waits for previous to finish
def process_policies():
    policy1 = extract_text(file1)  # Wait 2 seconds
    policy2 = extract_text(file2)  # Wait 2 seconds
    policy3 = extract_text(file3)  # Wait 2 seconds
    # Total: 6 seconds

# Server can only handle ONE request at a time!
```

**Async (Non-Blocking):**

```python
# ✅ NON-BLOCKING: Operations run concurrently
async def process_policies():
    tasks = [
        extract_text_async(file1),  # Start all 3
        extract_text_async(file2),  # at the same time
        extract_text_async(file3)
    ]
    results = await asyncio.gather(*tasks)  # Wait for all to finish
    # Total: 2 seconds (parallel)

# Server can handle MULTIPLE requests concurrently!
```

---

### Real Example from My Project

**Problem:** Processing 100 policies took 200 seconds (blocking)

```python
# BEFORE: Synchronous (200 seconds)
def process_all_policies(policy_ids):
    for policy_id in policy_ids:  # 100 policies
        text = extract_text(policy_id)  # 2 seconds (blocks)
        save_to_db(text)

# Total: 100 × 2 seconds = 200 seconds
```

**Solution:** Async/await (20 seconds)

```python
# AFTER: Asynchronous (20 seconds)
async def process_all_policies(policy_ids):
    tasks = [
        process_policy_async(policy_id)
        for policy_id in policy_ids  # 100 policies
    ]
    results = await asyncio.gather(*tasks)  # All run concurrently

async def process_policy_async(policy_id):
    text = await extract_text_async(policy_id)  # 2 seconds (non-blocking)
    await save_to_db_async(text)

# Total: ~20 seconds (with concurrency limit of 10)
# 10x faster!
```

---

### When to Use Async

**Use async/await when:**

✅ **I/O-bound operations**
- Database queries
- API calls
- File I/O
- Network requests

```python
# I/O-bound: Waiting for external resources
async def get_policy(policy_id):
    policy = await db.policies.find_one({"id": policy_id})  # Wait for DB
    response = await httpx.get(f"https://api.carrier.com/policy/{policy_id}")  # Wait for API
    return policy
```

**Don't use async when:**

❌ **CPU-bound operations**
- Heavy computation
- Image processing
- Data transformation

```python
# CPU-bound: Use multiprocessing instead
from multiprocessing import Pool

def calculate_premium(policy):
    # Heavy computation
    return complex_calculation(policy)

with Pool(processes=4) as pool:
    results = pool.map(calculate_premium, policies)
```

---

### FastAPI Async Example

```python
# app/main.py
from fastapi import FastAPI
import asyncio
import httpx

app = FastAPI()

# Async endpoint (handles 100+ concurrent requests)
@app.get("/v1/policies/{policy_id}")
async def get_policy(policy_id: str):
    """Async endpoint - non-blocking."""

    # Fetch from database (I/O-bound, async)
    policy = await db.policies.find_one({"id": policy_id})

    # Fetch carrier info from external API (I/O-bound, async)
    async with httpx.AsyncClient() as client:
        carrier_info = await client.get(f"https://api.carrier.com/info")

    return {"policy": policy, "carrier": carrier_info.json()}


# Parallel processing example
@app.post("/v1/policies/bulk-process")
async def bulk_process(policy_ids: List[str]):
    """Process multiple policies in parallel."""

    # Process all policies concurrently
    tasks = [process_policy(policy_id) for policy_id in policy_ids]
    results = await asyncio.gather(*tasks)

    return {"processed": len(results), "results": results}
```

---

## Q3: How do you handle errors in production?

**Answer:**

### Multi-Layer Error Handling

**Layer 1: Try-Except with Specific Exceptions**

```python
# app/services/policy_service.py
from typing import Optional
import logging

logger = logging.getLogger(__name__)

class PolicyService:
    async def get_policy(self, policy_id: str) -> Optional[Policy]:
        try:
            policy = await self.db.policies.find_one({"id": policy_id})
            return policy

        except ConnectionError as e:
            # Database connection failed
            logger.error(f"Database connection error: {e}")
            raise HTTPException(
                status_code=503,
                detail="Service temporarily unavailable. Please try again."
            )

        except ValidationError as e:
            # Invalid data in database
            logger.error(f"Data validation error for policy {policy_id}: {e}")
            raise HTTPException(
                status_code=500,
                detail="Data integrity error"
            )

        except Exception as e:
            # Unexpected error
            logger.exception(f"Unexpected error getting policy {policy_id}: {e}")
            raise HTTPException(
                status_code=500,
                detail="Internal server error"
            )
```

---

**Layer 2: Custom Exception Classes**

```python
# app/exceptions.py
class PolicyNotFoundError(Exception):
    """Policy doesn't exist."""
    pass

class PolicyProcessingError(Exception):
    """Error processing policy."""
    pass

class ExternalAPIError(Exception):
    """External API call failed."""
    pass


# Usage in service
class PolicyService:
    async def extract_benefits(self, policy_id: str):
        policy = await self.get_policy(policy_id)

        if not policy:
            raise PolicyNotFoundError(f"Policy {policy_id} not found")

        try:
            result = await llm.extract(policy.text)
        except TimeoutError:
            raise PolicyProcessingError(f"LLM timeout for policy {policy_id}")

        return result
```

---

**Layer 3: Global Exception Handler**

```python
# app/main.py
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import JSONResponse
from app.exceptions import PolicyNotFoundError, PolicyProcessingError

app = FastAPI()

@app.exception_handler(PolicyNotFoundError)
async def policy_not_found_handler(request: Request, exc: PolicyNotFoundError):
    """Handle policy not found errors."""
    return JSONResponse(
        status_code=404,
        content={"error": "policy_not_found", "detail": str(exc)}
    )

@app.exception_handler(PolicyProcessingError)
async def processing_error_handler(request: Request, exc: PolicyProcessingError):
    """Handle processing errors."""
    return JSONResponse(
        status_code=500,
        content={"error": "processing_failed", "detail": str(exc)}
    )

@app.exception_handler(Exception)
async def generic_exception_handler(request: Request, exc: Exception):
    """Catch-all for unexpected errors."""
    logger.exception("Unhandled exception", exc_info=exc)
    return JSONResponse(
        status_code=500,
        content={"error": "internal_error", "detail": "An unexpected error occurred"}
    )
```

---

**Layer 4: Retry Logic (For Transient Failures)**

```python
# app/utils/retry.py
import asyncio
from functools import wraps

def async_retry(max_attempts=3, delay=1, backoff=2):
    """Retry decorator for async functions."""

    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            attempt = 0
            current_delay = delay

            while attempt < max_attempts:
                try:
                    return await func(*args, **kwargs)

                except (ConnectionError, TimeoutError) as e:
                    attempt += 1
                    if attempt >= max_attempts:
                        raise

                    logger.warning(f"Attempt {attempt} failed: {e}. Retrying in {current_delay}s...")
                    await asyncio.sleep(current_delay)
                    current_delay *= backoff  # Exponential backoff

        return wrapper
    return decorator


# Usage
@async_retry(max_attempts=3, delay=1, backoff=2)
async def call_external_api(url: str):
    """Call external API with retry logic."""
    async with httpx.AsyncClient() as client:
        response = await client.get(url, timeout=10.0)
        return response.json()

# Attempt 1: Fails → Wait 1s
# Attempt 2: Fails → Wait 2s
# Attempt 3: Fails → Raise exception
```

---

**Layer 5: Circuit Breaker (Prevent Cascading Failures)**

```python
# app/utils/circuit_breaker.py
from datetime import datetime, timedelta
from enum import Enum

class CircuitState(Enum):
    CLOSED = "closed"  # Normal operation
    OPEN = "open"      # Failing, reject requests
    HALF_OPEN = "half_open"  # Testing if recovered

class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout  # Seconds before trying again
        self.failures = 0
        self.last_failure_time = None
        self.state = CircuitState.CLOSED

    async def call(self, func, *args, **kwargs):
        """Execute function with circuit breaker."""

        if self.state == CircuitState.OPEN:
            # Check if timeout has passed
            if datetime.now() - self.last_failure_time > timedelta(seconds=self.timeout):
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker is OPEN. Service unavailable.")

        try:
            result = await func(*args, **kwargs)

            # Success - reset circuit
            if self.state == CircuitState.HALF_OPEN:
                self.state = CircuitState.CLOSED
                self.failures = 0

            return result

        except Exception as e:
            self.failures += 1
            self.last_failure_time = datetime.now()

            if self.failures >= self.failure_threshold:
                self.state = CircuitState.OPEN
                logger.error(f"Circuit breaker opened after {self.failures} failures")

            raise


# Usage
llm_circuit = CircuitBreaker(failure_threshold=5, timeout=60)

async def extract_with_circuit_breaker(policy_id: str):
    return await llm_circuit.call(llm.extract, policy_id)

# After 5 failures, circuit opens
# For 60 seconds, all requests are rejected immediately
# After 60s, allows one test request (half-open)
# If success, circuit closes. If fail, opens again.
```

---

## Q4: How do you design database schemas for scalability?

**Answer:**

### MongoDB Schema Design (My Approach)

**Principle: Embed vs Reference**

**Embed when:**
- Data is frequently accessed together
- Data doesn't change often
- 1-to-few relationship

```python
# Embedded schema (policy + benefits)
{
  "_id": "P123",
  "policy_name": "Executive Life Insurance",
  "carrier_id": "CARRIER-001",
  "benefits": [  # Embedded (1-to-few)
    {
      "type": "Life Insurance",
      "coverage": "$100,000",
      "waiting_period": null
    },
    {
      "type": "Dental",
      "coverage": "Preventive and restorative",
      "waiting_period": "6 months"
    }
  ],
  "created_at": "2025-01-15T10:30:00Z"
}

# Single query gets everything ✅
policy = db.policies.find_one({"_id": "P123"})
# Has policy + all benefits (no join needed)
```

**Reference when:**
- Data changes frequently
- Data is large
- Many-to-many relationship
- Need to query independently

```python
# Referenced schema (policy → carrier)
# Policy document
{
  "_id": "P123",
  "policy_name": "Executive Life Insurance",
  "carrier_id": "CARRIER-001",  # Reference (not embedded)
  "created_at": "2025-01-15T10:30:00Z"
}

# Carrier document (separate collection)
{
  "_id": "CARRIER-001",
  "name": "Acme Insurance",
  "address": "123 Main St",
  "contact": "..."
}

# Lookup when needed
policy = db.policies.find_one({"_id": "P123"})
carrier = db.carriers.find_one({"_id": policy['carrier_id']})
```

---

### Indexing Strategy

```python
# Create indexes for common queries
db.policies.create_index([("carrier_id", 1), ("created_at", -1)])  # Compound index
db.policies.create_index([("status", 1)])  # Single field index
db.policies.create_index([("policy_name", "text")])  # Text search index

# Explain query performance
db.policies.find({"carrier_id": "CARRIER-001"}).explain("executionStats")

# Check if index is used
{
  "executionStats": {
    "executionTimeMillis": 5,  # Fast!
    "totalDocsExamined": 100,
    "executionStages": {
      "stage": "IXSCAN",  # ✅ Index scan (good)
      "indexName": "carrier_id_1_created_at_-1"
    }
  }
}

# Bad query (no index)
{
  "executionStats": {
    "executionTimeMillis": 5000,  # Slow!
    "totalDocsExamined": 1000000,
    "executionStages": {
      "stage": "COLLSCAN"  # ❌ Collection scan (bad)
    }
  }
}
```

---

### PostgreSQL Schema Design

**Normalization (Avoid Duplication):**

```sql
-- Normalized schema (proper)
CREATE TABLE policies (
    id UUID PRIMARY KEY,
    policy_name VARCHAR(200),
    carrier_id UUID REFERENCES carriers(id),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE benefits (
    id UUID PRIMARY KEY,
    policy_id UUID REFERENCES policies(id),
    benefit_type VARCHAR(100),
    coverage TEXT,
    waiting_period VARCHAR(50)
);

CREATE TABLE carriers (
    id UUID PRIMARY KEY,
    name VARCHAR(200),
    address TEXT
);

-- Indexes for foreign keys
CREATE INDEX idx_benefits_policy_id ON benefits(policy_id);
CREATE INDEX idx_policies_carrier_id ON policies(carrier_id);

-- Query with JOIN
SELECT p.*, b.*, c.name AS carrier_name
FROM policies p
JOIN benefits b ON b.policy_id = p.id
JOIN carriers c ON c.id = p.carrier_id
WHERE p.carrier_id = '...'
```

---

### Partitioning (Handle Billions of Rows)

```sql
-- Partition by date (time-series data)
CREATE TABLE claims (
    id UUID,
    policy_id UUID,
    claim_amount DECIMAL,
    claim_date DATE
) PARTITION BY RANGE (claim_date);

-- Create partitions
CREATE TABLE claims_2024 PARTITION OF claims
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE claims_2025 PARTITION OF claims
    FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');

-- Query only scans relevant partition
SELECT * FROM claims WHERE claim_date = '2025-01-15';
-- Only scans claims_2025 partition (1/10 of data)
```

---

## Q5: How would you implement caching?

**Answer:**

### Multi-Layer Caching Strategy

**Layer 1: In-Memory Cache (Fast, Small)**

```python
# app/cache/memory_cache.py
from functools import lru_cache
from datetime import datetime, timedelta

# LRU Cache (Least Recently Used)
@lru_cache(maxsize=1000)
def get_carrier_info(carrier_id: str):
    """Cache carrier info in memory."""
    # Expensive database query
    return db.carriers.find_one({"id": carrier_id})

# Expires after 100 calls (LRU eviction)


# Time-based cache
class TimeBasedCache:
    def __init__(self, ttl_seconds: int = 300):
        self.cache = {}
        self.ttl = ttl_seconds

    def get(self, key: str):
        if key in self.cache:
            value, timestamp = self.cache[key]
            if datetime.now() - timestamp < timedelta(seconds=self.ttl):
                return value  # Cache hit
            else:
                del self.cache[key]  # Expired
        return None  # Cache miss

    def set(self, key: str, value):
        self.cache[key] = (value, datetime.now())


carrier_cache = TimeBasedCache(ttl_seconds=300)  # 5 minutes

async def get_carrier_cached(carrier_id: str):
    # Check cache
    cached = carrier_cache.get(carrier_id)
    if cached:
        return cached

    # Cache miss - fetch from DB
    carrier = await db.carriers.find_one({"id": carrier_id})

    # Store in cache
    carrier_cache.set(carrier_id, carrier)

    return carrier
```

---

**Layer 2: Redis Cache (Distributed, Persistent)**

```python
# app/cache/redis_cache.py
import redis
import json

redis_client = redis.Redis(host='localhost', port=6379, decode_responses=True)

async def get_policy_cached(policy_id: str):
    """Get policy with Redis caching."""

    # Check Redis cache
    cached = redis_client.get(f"policy:{policy_id}")
    if cached:
        print("Cache hit!")
        return json.loads(cached)

    # Cache miss - fetch from MongoDB
    print("Cache miss, fetching from DB")
    policy = await db.policies.find_one({"id": policy_id})

    # Store in Redis (TTL: 10 minutes)
    redis_client.setex(
        f"policy:{policy_id}",
        600,  # 10 minutes
        json.dumps(policy)
    )

    return policy


# Cache invalidation
async def update_policy(policy_id: str, updates: dict):
    """Update policy and invalidate cache."""

    # Update in database
    await db.policies.update_one(
        {"id": policy_id},
        {"$set": updates}
    )

    # Invalidate cache
    redis_client.delete(f"policy:{policy_id}")
```

---

**Layer 3: CDN Cache (Static Assets)**

```python
# S3 + CloudFront for static files
# Policy PDFs cached at edge locations

# app/services/file_service.py
import boto3

s3_client = boto3.client('s3')

def get_policy_pdf_url(policy_id: str) -> str:
    """Get CloudFront URL for policy PDF."""

    # Generate pre-signed CloudFront URL
    url = f"https://cdn.myapp.com/policies/{policy_id}.pdf"

    return url

# CloudFront caches PDF at edge locations
# First request: Slow (fetch from S3)
# Subsequent requests: Fast (cached at CDN)
```

---

## Summary: Interview Prep Checklist

**Before Interview:**
- [ ] Review async/await examples
- [ ] Practice API design patterns
- [ ] Prepare database schema examples
- [ ] Review error handling strategies
- [ ] Prepare caching examples

**During Interview:**
- [ ] Ask clarifying questions about scale
- [ ] Discuss trade-offs (e.g., embed vs reference)
- [ ] Mention production challenges you've solved
- [ ] Use concrete numbers (latency, throughput, costs)

**Questions to Ask:**
- "What's your current API request volume?"
- "What database do you use and why?"
- "How do you handle async operations?"
- "What's your caching strategy?"

---

**You're ready!** 🚀
