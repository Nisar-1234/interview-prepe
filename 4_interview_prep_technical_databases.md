# Interview Prep: MongoDB & Database Design

## MongoDB Architecture and Operations

### Q1: Why did you choose MongoDB over a relational database like PostgreSQL?

"So for this project, MongoDB made way more sense than a relational database. Here's why:

**Schema flexibility:**
The data we're storing is deeply nested. A single policy document has nested benefits that look like this:

```json
{
  "file_id": "abc123",
  "benefits": [
    {
      "benefit_header": "In-Patient Care",
      "benefit_names": [
        {
          "benefit_name": "Surgery",
          "benefit_plan": "PLAN-1",
          "benefit_limit": "Paid in Full",
          "benefit_limit_type": "per operation",
          "benefit_page": 12
        }
      ]
    }
  ]
}
```

In PostgreSQL, I'd need like 4-5 tables: `policies`, `benefit_categories`, `benefit_names`, `benefit_limits`. Every query would need joins. In MongoDB, it's just one document that mirrors our Pydantic schema exactly.

**Evolving schema:**
We're constantly adding new fields as we discover what data users need. With Mongo, I just add the field to the Pydantic model and start writing it. Old documents don't break — they just don't have that field. In Postgres, I'd need migrations every time.

**No transactions needed:**
Each document processing workflow is independent. We're not doing things like transferring money between accounts where ACID is critical. If one document fails to process, it doesn't affect others. So Mongo's eventual consistency is fine.

**JSON-native:**
Our LLM returns JSON. Our API returns JSON. MongoDB stores JSON (well, BSON). There's no impedance mismatch. In Postgres, I'd be converting between JSON and relational tables constantly.

**Motor async driver:**
MongoDB has Motor, which is a fantastic async driver for Python. It integrates perfectly with FastAPI's async/await patterns. Postgres has asyncpg, which is good, but the ecosystem around async MongoDB is really mature.

**When I WOULD use Postgres:**

If we were building a transactional system with complex relationships and reporting needs (like a billing system or inventory management), I'd 100% use Postgres. But for document storage with flexible schemas, Mongo is the right tool."

---

### Q2: Walk me through your MongoDB schema design. What collections do you have and why?

"We have three main collections, each serving a specific purpose:

**1. `extraction_metadata` collection:**

This is the master record for each uploaded document. It tracks the entire workflow state:

```javascript
{
  file_id: "PDB_02_07_2025_10_30_45_123",
  document_short_code: "PDB",
  actual_file_path: "/artifacts/PDB/actual/policy.pdf",
  text_content_path: "/artifacts/PDB/text_extraction/cleaned_text.json",
  cleaned_text_content_path_subsectioned: "/artifacts/PDB/subsection/cleaned_subsection.json",
  benefit_xlsx_file_path: "/artifacts/PDB/hbb_transform_benefits_folder/benefits_STAGE.xlsx",

  benefit_page_first_auto: 10,
  benefit_page_last_auto: 25,

  file_status: "completed",
  workflow_health: true,

  country: "USA",
  current_timestamp: "02-07-2025 10:30:45",
  file_size: 2457600,

  _id: ObjectId("...")
}
```

Why separate collection: This is the single source of truth for where a document is in the pipeline. Every service queries this first to get file paths and workflow state.

**2. `policy_details` collection:**

Stores extracted policy metadata (the stuff from the first 5 pages):

```javascript
{
  file_id: "PDB_02_07_2025_10_30_45_123",

  policy_number: "POL-2024-USA-12345",
  policy_type: "Group Health Insurance",
  policy_insurer_name: "Blue Cross Blue Shield",
  policy_holder: "Marsh McLennan Companies",
  policy_start_date: "01-01-2024",
  policy_end_date: "12-31-2024",
  policy_country: "USA",
  policy_currency: "USD",
  policy_premium_amount: "2,500,000",

  _id: ObjectId("...")
}
```

Why separate: Policy details extraction happens once, early in the pipeline. Benefits extraction happens later. If benefits fail, we don't lose the policy details. Also, these are flat fields, while benefits are deeply nested.

**3. `policy_benefits` collection:**

Stores the extracted benefits (the main data):

```javascript
{
  file_id: "PDB_02_07_2025_10_30_45_123",

  benefits: [
    {
      benefit_header: "In-Patient or Day Case",
      benefit_names: [
        {
          benefit_name: "Operating Theatre (OT) - complex operation",
          benefit_plan: "PLAN-1",
          benefit_limit: "Paid in Full",
          benefit_limit_type: null,
          benefit_additional_limit: null,
          benefit_page: 12
        },
        {
          benefit_name: "Parental Accommodation",
          benefit_plan: "PLAN-1",
          benefit_limit: "150",
          benefit_limit_type: "per night",
          benefit_additional_limit: "Maximum 10 nights",
          benefit_page: 13
        }
      ]
    },
    {
      benefit_header: "Out-Patient",
      benefit_names: [...]
    }
  ],

  _id: ObjectId("...")
}
```

Why separate: Benefits are the largest dataset. A single document can have 50+ benefits across 10+ categories. Keeping this in its own collection makes queries faster and the schema cleaner.

**Key design decisions:**

1. **file_id as the join key**: All three collections link via `file_id`. It's like a foreign key, but not enforced by the database.

2. **Denormalization**: We could have normalized benefits into separate documents per category, but that would require multiple queries to reconstruct. This way, one query gets all benefits.

3. **No references**: We don't use MongoDB's `$ref` or DBRef. Just plain string file_id matching. Simpler and faster.

4. **Arrays for nested data**: `benefit_names` is an array of objects. MongoDB handles this well, and it mirrors our Pydantic schema.

**What we could improve:**

- Add indexes on `file_id` for faster queries
- Add TTL index to auto-delete old records after 90 days
- Consider sharding if we hit millions of documents"

---

### Q3: How do you handle database connections in FastAPI with Motor?

"We use Motor, which is the async MongoDB driver for Python. Here's the full setup:

**Database connection class:**

```python
from motor.motor_asyncio import AsyncIOMotorClient
from fastapi import FastAPI
import logging as logger

class Database:
    def __init__(self):
        self.uri = f"mongodb://{mongo_server}:{mongo_port}"
        self.db_name = "policy_processing"
        self.client: AsyncIOMotorClient | None = None
        self.db = None

    async def connect(self, app: FastAPI):
        # Create async client
        self.client = AsyncIOMotorClient(self.uri)
        self.db = self.client[self.db_name]

        # Store in app state for dependency injection
        app.state.mongodb_client = self.client
        app.state.mongo_db = self.db
        app.state.mongo_wrapper = self

        logger.info("Connected to MongoDB.")

    async def close(self):
        if self.client:
            self.client.close()
            logger.info("Disconnected from MongoDB.")
```

**Lifespan events (startup/shutdown):**

```python
from contextlib import asynccontextmanager

database = Database()

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    logger.info("Application startup")
    await database.connect(app)

    yield  # App runs

    # Shutdown
    await database.close()
    logger.info("Application shutdown")

app = FastAPI(lifespan=lifespan)
```

**Dependency injection:**

```python
def get_mongo_wrapper(request: Request):
    return request.app.state.mongo_wrapper

@router.get("/{file_id}")
async def extract_benefits(
    file_id: str,
    db: Database = Depends(get_mongo_wrapper)
):
    # db is injected, connection already open
    records = await db.filter_records("extraction_metadata", {"file_id": file_id})
```

**Why this approach:**

1. **Single connection pool**: Created once at startup, shared across all requests
2. **Async native**: Motor uses asyncio, perfect for FastAPI
3. **Clean shutdown**: Connection closed gracefully when app stops
4. **Dependency injection**: No global variables, easy to test

**Connection pooling:**

Motor handles connection pooling automatically. We could configure it:

```python
self.client = AsyncIOMotorClient(
    self.uri,
    maxPoolSize=50,  # Max concurrent connections
    minPoolSize=10   # Keep 10 connections always open
)
```

**Error handling:**

```python
async def connect(self, app: FastAPI):
    try:
        self.client = AsyncIOMotorClient(self.uri)
        # Test connection
        await self.client.admin.command('ping')
        logger.info("MongoDB connection successful")
    except Exception as e:
        logger.error(f"MongoDB connection failed: {e}")
        raise
```

**Local vs production:**

For local development:
```
MONGO_DATABASE_SERVER=localhost
MONGO_DATABASE_PORT=27017
```

For production (MongoDB Atlas):
```
MONGO_DATABASE_SERVER=cluster0.mongodb.net
MONGO_URI=mongodb+srv://user:pass@cluster0.mongodb.net/policy_processing?retryWrites=true&w=majority
```

The beauty of Motor is it just works with FastAPI's event loop. No threading, no blocking."

---

### Q4: Show me how you perform CRUD operations. What async patterns do you use?

"All our database operations are async. Here's how we've implemented CRUD:

**Create (Insert):**

```python
async def insert_record(self, collection_name: str, record: dict):
    collection = self.db[collection_name]
    result = await collection.insert_one(record)
    return str(result.inserted_id)

# Usage
policy_data = {
    "file_id": "abc123",
    "policy_number": "POL-2024-12345",
    "policy_type": "Health Insurance"
}
inserted_id = await db.insert_record("policy_details", policy_data)
```

**Read (Filter/Query):**

```python
async def filter_records(self, collection_name: str, criteria: dict):
    collection = self.db[collection_name]
    records = await collection.find(criteria).to_list(length=None)
    return records

# Usage - get by file_id
records = await db.filter_records(
    "extraction_metadata",
    {"file_id": "abc123"}
)

# Usage - get latest record
records = await db.filter_records(
    "extraction_metadata",
    {"file_id": "abc123"}
)
latest = records[-1]  # Last element
```

**Update:**

```python
async def update_one_record(self, collection_name: str, info_to_add: dict, criteria: dict):
    result = await self.db[collection_name].update_one(
        criteria,
        {"$set": info_to_add}
    )
    return None

# Usage - update file paths after extraction
await db.update_one_record(
    "extraction_metadata",
    {
        "text_content_path": "/artifacts/PDB/text.json",
        "file_status": "text_extracted"
    },
    {"file_id": "abc123"}
)
```

**Delete (we don't use, but would look like):**

```python
async def delete_record(self, collection_name: str, criteria: dict):
    result = await self.db[collection_name].delete_one(criteria)
    return result.deleted_count

# Usage
deleted = await db.delete_record("extraction_metadata", {"file_id": "abc123"})
```

**Complex queries:**

MongoDB operators work the same way:

```python
# Find all documents from January 2025
records = await db.filter_records(
    "extraction_metadata",
    {
        "current_timestamp": {
            "$gte": "01-01-2025 00:00:00",
            "$lte": "01-31-2025 23:59:59"
        }
    }
)

# Find all with specific country
us_policies = await db.filter_records(
    "policy_details",
    {"policy_country": "USA"}
)

# Find documents with missing fields
incomplete = await db.filter_records(
    "extraction_metadata",
    {"benefit_xlsx_file_path": {"$exists": False}}
)
```

**Async patterns we use:**

1. **Sequential operations** (when order matters):
```python
# Must happen in order
await db.insert_record("extraction_metadata", metadata)
await db.insert_record("policy_details", details)
await db.insert_record("policy_benefits", benefits)
```

2. **Parallel operations** (when independent):
```python
# Can happen at same time
metadata_task = db.filter_records("extraction_metadata", criteria)
policy_task = db.filter_records("policy_details", criteria)
benefits_task = db.filter_records("policy_benefits", criteria)

metadata, policy, benefits = await asyncio.gather(
    metadata_task,
    policy_task,
    benefits_task
)
```

3. **Error handling**:
```python
try:
    records = await db.filter_records("extraction_metadata", {"file_id": file_id})
    if not records:
        raise PolicyBenefitExtractionException(
            detail="File_id not found",
            status_code=404
        )
except Exception as e:
    logger.error(f"Database query failed: {e}")
    raise
```

**Performance tip:**

Always use `to_list(length=None)` with async find:

```python
# This is async
records = await collection.find(criteria).to_list(length=None)

# This would block
records = list(collection.find(criteria))  # DON'T DO THIS
```

The async patterns keep everything non-blocking, which is critical for handling concurrent requests."

---

### Q5: How would you optimize MongoDB queries for better performance?

"Right now our queries are simple, but if we scale to millions of documents, here's what I'd do:

**1. Add indexes on frequently queried fields:**

```python
# Create index on file_id (most common query)
await db.db["extraction_metadata"].create_index("file_id")

# Compound index for multi-field queries
await db.db["extraction_metadata"].create_index([
    ("file_id", 1),
    ("current_timestamp", -1)
])

# Index on nested fields
await db.db["policy_benefits"].create_index("benefits.benefit_header")
```

**2. Use projection to limit returned fields:**

Instead of returning entire documents:

```python
# Current (returns everything)
records = await collection.find({"file_id": "abc123"}).to_list(length=None)

# Optimized (returns only needed fields)
records = await collection.find(
    {"file_id": "abc123"},
    {"_id": 0, "text_content_path": 1, "benefit_xlsx_file_path": 1}
).to_list(length=None)
```

**3. Limit result set size:**

```python
# Get only latest 100 records
records = await collection.find(criteria).sort("current_timestamp", -1).limit(100).to_list(length=None)
```

**4. Use aggregation pipeline for complex queries:**

Instead of fetching data and processing in Python:

```python
# Get count of documents by country
pipeline = [
    {"$group": {"_id": "$policy_country", "count": {"$sum": 1}}},
    {"$sort": {"count": -1}}
]

results = await db.db["policy_details"].aggregate(pipeline).to_list(length=None)
# [{"_id": "USA", "count": 5000}, {"_id": "UK", "count": 3000}, ...]
```

**5. Use explain() to analyze queries:**

```python
# Check if index is being used
explain = await collection.find({"file_id": "abc123"}).explain()
print(explain["executionStats"])
```

**6. Bulk operations for batch inserts:**

Instead of inserting one at a time:

```python
# Slow
for benefit in benefits:
    await db.insert_record("policy_benefits", benefit)

# Fast
await db.db["policy_benefits"].insert_many(benefits)
```

**7. TTL index for automatic cleanup:**

Delete old records automatically:

```python
# Delete records after 90 days
await db.db["extraction_metadata"].create_index(
    "current_timestamp",
    expireAfterSeconds=90*24*60*60
)
```

**8. Read preferences for scaled replica sets:**

```python
from pymongo import ReadPreference

# Read from secondary replicas (reduces load on primary)
collection = db.db["extraction_metadata"].with_options(
    read_preference=ReadPreference.SECONDARY_PREFERRED
)
```

**9. Connection pooling tuning:**

```python
client = AsyncIOMotorClient(
    uri,
    maxPoolSize=100,        # Increase for high concurrency
    minPoolSize=10,
    maxIdleTimeMS=30000,    # Close idle connections after 30s
    waitQueueTimeoutMS=5000 # Fail fast if pool exhausted
)
```

**10. Caching frequently accessed data:**

Use Redis for hot data:

```python
# Check cache first
cached = await redis.get(f"policy:{file_id}")
if cached:
    return json.loads(cached)

# Cache miss, query MongoDB
record = await db.filter_records("policy_details", {"file_id": file_id})
await redis.setex(f"policy:{file_id}", 3600, json.dumps(record))
return record
```

**Monitoring query performance:**

```python
import time

async def filter_records_with_timing(self, collection_name, criteria):
    start = time.time()
    records = await self.db[collection_name].find(criteria).to_list(length=None)
    elapsed = time.time() - start

    if elapsed > 1.0:  # Log slow queries
        logger.warning(f"Slow query ({elapsed:.2f}s): {collection_name} {criteria}")

    return records
```

At our current scale (5,000 docs/month), basic queries are fast enough. But if we hit 100,000+/month, these optimizations would be critical."

---

### Q6: How do you handle data consistency across your three MongoDB collections?

"Good question. Since MongoDB doesn't have foreign key constraints or transactions across collections (well, it does have multi-document transactions, but we don't use them), we have to maintain consistency manually.

**Our approach (application-level consistency):**

**1. Write in correct order:**

Always write to `extraction_metadata` first, then other collections:

```python
# Step 1: Insert metadata
await db.insert_record("extraction_metadata", {
    "file_id": file_id,
    "actual_file_path": file_path,
    "file_status": "uploaded"
})

# Step 2: Insert policy details (later in pipeline)
await db.insert_record("policy_details", {
    "file_id": file_id,
    "policy_number": "POL-123"
})

# Step 3: Insert benefits (later still)
await db.insert_record("policy_benefits", {
    "file_id": file_id,
    "benefits": [...]
})
```

If policy details insertion fails, we still have the metadata record. The file_status would show it's incomplete.

**2. Idempotent operations:**

Every endpoint can be called multiple times without breaking things:

```python
# Get latest record for this file_id
records = await db.filter_records("extraction_metadata", {"file_id": file_id})
latest_record = records[-1]

# Update this specific record (not insert new)
await db.update_one_record(
    "extraction_metadata",
    {"benefit_xlsx_file_path": new_path},
    {"_id": latest_record["_id"]}
)
```

If user calls the same endpoint twice, we update the existing record, not create duplicates.

**3. Validation before writes:**

Check that prerequisite data exists:

```python
async def policy_benefit_extraction(self):
    # Verify metadata exists
    metadata = await self.db.filter_records(
        "extraction_metadata",
        {"file_id": self.file_id}
    )
    if not metadata:
        raise PolicyBenefitExtractionException("Metadata not found")

    # Verify subsectioned text was created
    if not metadata[-1].get("cleaned_text_content_path_subsectioned"):
        raise PolicyBenefitExtractionException("Run subsectioning first")

    # Now safe to extract benefits
    ...
```

**4. Status tracking:**

Use `file_status` field to track pipeline progress:

```python
# After upload
await db.update_one_record("extraction_metadata",
    {"file_status": "uploaded"},
    {"file_id": file_id})

# After text extraction
await db.update_one_record("extraction_metadata",
    {"file_status": "text_extracted"},
    {"file_id": file_id})

# After benefits extraction
await db.update_one_record("extraction_metadata",
    {"file_status": "benefits_extracted"},
    {"file_id": file_id})
```

This lets us know what stage a document is at.

**5. Cleanup on failure:**

If something fails partway:

```python
try:
    await db.insert_record("policy_benefits", benefits_data)
    await db.update_one_record("extraction_metadata",
        {"file_status": "completed"},
        {"file_id": file_id})
except Exception as e:
    # Mark as failed, don't leave in inconsistent state
    await db.update_one_record("extraction_metadata",
        {"file_status": "failed", "error": str(e)},
        {"file_id": file_id})
    raise
```

**What we DON'T do (but could):**

**Multi-document transactions:**

MongoDB 4.0+ supports ACID transactions across collections:

```python
async with await client.start_session() as session:
    async with session.start_transaction():
        await db.insert_record("policy_details", policy_data)
        await db.insert_record("policy_benefits", benefits_data)
        # Both succeed or both rollback
```

We don't use this because:
- Our workflow stages are independent
- Each stage writes to only one collection at a time
- Eventual consistency is fine for our use case

**Referential integrity checks:**

We could validate file_id exists before writing:

```python
async def insert_with_validation(self, collection_name, record):
    # Ensure file_id exists in metadata
    metadata = await self.filter_records("extraction_metadata", {"file_id": record["file_id"]})
    if not metadata:
        raise ValueError("Invalid file_id")

    return await self.insert_record(collection_name, record)
```

But it's overkill for our linear workflow.

**The key insight:**

We trade strict consistency for simplicity. If a step fails, we just retry that step. The file_id linking and status tracking give us enough consistency for a document processing pipeline."

---

### Q7: Explain how you query nested documents in MongoDB. Show real examples from your code.

"MongoDB handles nested documents really well, which is why we chose it. Here are real examples from our codebase:

**Our nested structure (policy_benefits):**

```javascript
{
  file_id: "abc123",
  benefits: [
    {
      benefit_header: "In-Patient Care",
      benefit_names: [
        {
          benefit_name: "Surgery",
          benefit_plan: "PLAN-1",
          benefit_limit: "Paid in Full",
          benefit_page: 12
        }
      ]
    }
  ]
}
```

**Query 1: Find all documents with a specific benefit name:**

```python
# Find policies that cover "Surgery"
results = await db.db["policy_benefits"].find({
    "benefits.benefit_names.benefit_name": "Surgery"
}).to_list(length=None)
```

MongoDB uses dot notation to traverse nested fields.

**Query 2: Find benefits on a specific plan:**

```python
# Find all PLAN-1 benefits
results = await db.db["policy_benefits"].find({
    "benefits.benefit_names.benefit_plan": "PLAN-1"
}).to_list(length=None)
```

**Query 3: Use aggregation to flatten nested data:**

This is what we do in `create_benefit_xlsx_srv.py` to generate Excel:

```python
async def flatten_benefits(self):
    # Get nested document from MongoDB
    benefits_record = await self.db.filter_records(
        "policy_benefits",
        {"file_id": self.file_id}
    )

    benefits = benefits_record[-1]["benefits"]

    # Flatten to list of dicts for DataFrame
    flattened = []
    for category in benefits:
        benefit_header = category["benefit_header"]
        for name in category["benefit_names"]:
            flattened.append({
                "BENEFIT_HEADER": benefit_header,
                "BENEFIT_NAME": name["benefit_name"],
                "BENEFIT_PLAN": name["benefit_plan"],
                "BENEFIT_LIMIT": name.get("benefit_limit"),
                "BENEFIT_LIMIT_TYPE": name.get("benefit_limit_type"),
                "BENEFIT_PAGE": name["benefit_page"]
            })

    # Convert to DataFrame for Excel
    df = pd.DataFrame(flattened)
```

We do the flattening in Python rather than MongoDB aggregation because it's more readable.

**Query 4: Using $elemMatch for array queries:**

If we wanted to find benefits where PLAN-1 has "Paid in Full":

```python
results = await db.db["policy_benefits"].find({
    "benefits.benefit_names": {
        "$elemMatch": {
            "benefit_plan": "PLAN-1",
            "benefit_limit": "Paid in Full"
        }
    }
}).to_list(length=None)
```

$elemMatch ensures both conditions match on the SAME array element.

**Query 5: Aggregation pipeline to group benefits by header:**

```python
pipeline = [
    {"$unwind": "$benefits"},
    {"$group": {
        "_id": "$benefits.benefit_header",
        "count": {"$sum": 1}
    }},
    {"$sort": {"count": -1}}
]

results = await db.db["policy_benefits"].aggregate(pipeline).to_list(length=None)
# [{"_id": "In-Patient Care", "count": 1500}, ...]
```

**Query 6: Update nested field:**

```python
# Update a specific benefit's limit
await db.db["policy_benefits"].update_one(
    {
        "file_id": "abc123",
        "benefits.benefit_header": "In-Patient Care"
    },
    {
        "$set": {
            "benefits.$[elem].benefit_names.$[name].benefit_limit": "Updated Limit"
        }
    },
    array_filters=[
        {"elem.benefit_header": "In-Patient Care"},
        {"name.benefit_name": "Surgery"}
    ]
)
```

This is complex, which is why we typically just replace the whole document.

**How we actually use nested queries:**

Honestly, most of our queries are simple — get entire document by file_id:

```python
benefits_record = await db.filter_records("policy_benefits", {"file_id": file_id})
benefits = benefits_record[-1]  # Get latest
```

Then we process the nested structure in Python. This is simpler and more debuggable than complex MongoDB aggregations.

**When to use MongoDB queries vs Python processing:**

- Use MongoDB: Filtering, sorting, counting across many documents
- Use Python: Complex transformations, flattening, business logic

The beauty of MongoDB is it stores our data in the exact nested structure we use in code. No ORM mapping, no joins, just straightforward document retrieval."

---

### Q8: How would you implement full-text search across policy documents?

"We don't have full-text search implemented yet, but here's how I'd do it with MongoDB:

**Option 1: MongoDB Text Indexes**

```python
# Create text index on benefit names
await db.db["policy_benefits"].create_index([
    ("benefits.benefit_names.benefit_name", "text")
])

# Search for benefits containing "cancer"
results = await db.db["policy_benefits"].find({
    "$text": {"$search": "cancer treatment"}
}).to_list(length=None)
```

This works for basic keyword search but isn't great for fuzzy matching or semantic search.

**Option 2: Atlas Search (Lucene-based)**

If using MongoDB Atlas:

```python
# Define search index in Atlas UI or via API
search_index = {
    "mappings": {
        "dynamic": False,
        "fields": {
            "benefits.benefit_names.benefit_name": {
                "type": "string",
                "analyzer": "lucene.standard"
            }
        }
    }
}

# Search with fuzzy matching
pipeline = [
    {
        "$search": {
            "text": {
                "query": "dental",
                "path": "benefits.benefit_names.benefit_name",
                "fuzzy": {"maxEdits": 2}
            }
        }
    }
]

results = await db.db["policy_benefits"].aggregate(pipeline).to_list(length=None)
```

Atlas Search is much more powerful — supports fuzzy matching, relevance scoring, autocomplete.

**Option 3: Semantic Search with Embeddings (what I'd actually use)**

Store embeddings alongside text for semantic search:

```python
# When inserting benefits, generate embeddings
from langchain_openai import AzureOpenAIEmbeddings

embeddings_model = AzureOpenAIEmbeddings(...)

for category in benefits:
    for name in category["benefit_names"]:
        # Generate embedding for benefit name
        embedding = await embeddings_model.aembed_query(name["benefit_name"])
        name["embedding"] = embedding

# Insert with embeddings
await db.insert_record("policy_benefits", benefits_with_embeddings)

# Create vector index (MongoDB Atlas Vector Search)
await db.db["policy_benefits"].create_search_index({
    "name": "vector_index",
    "type": "vectorSearch",
    "definition": {
        "fields": [{
            "type": "vector",
            "path": "benefits.benefit_names.embedding",
            "numDimensions": 1536,
            "similarity": "cosine"
        }]
    }
})

# Search by semantic similarity
query = "dental care"
query_embedding = await embeddings_model.aembed_query(query)

pipeline = [
    {
        "$vectorSearch": {
            "index": "vector_index",
            "path": "benefits.benefit_names.embedding",
            "queryVector": query_embedding,
            "numCandidates": 100,
            "limit": 10
        }
    }
]

results = await db.db["policy_benefits"].aggregate(pipeline).to_list(length=None)
```

This would find "Dental Treatment", "Dentist Visits", etc. even if user searches "teeth care".

**Option 4: Hybrid approach (best of both worlds)**

Combine keyword + semantic search:

```python
# 1. Text search for exact matches
text_results = await db.db["policy_benefits"].find({
    "$text": {"$search": query}
}).to_list(length=None)

# 2. Vector search for semantic matches
vector_results = await vector_search(query)

# 3. Merge and deduplicate
all_results = merge_results(text_results, vector_results)
```

**What we actually do now (fuzzy matching):**

Currently we use fuzzywuzzy for product catalog matching:

```python
from fuzzywuzzy import fuzz

def match_benefit_name(benefit_name):
    matches = process.extract(
        benefit_name,
        catalog_benefit_names,
        scorer=fuzz.token_sort_ratio
    )
    return [match[0] for match in matches if match[1] >= 65]
```

This works well enough for our current scale, but semantic search would be better for 100,000+ policies.

**Which approach to choose:**

- Small scale (<10K docs): fuzzywuzzy is fine
- Medium scale (10K-100K): MongoDB text index or Atlas Search
- Large scale (100K+): Vector search with embeddings
- Best accuracy: Hybrid (text + vector)

For Marsh McLennan's scale, I'd definitely go with vector search + MongoDB Atlas."

---

### Q9: What's your database backup and disaster recovery strategy?

"Right now we're running MongoDB locally for development, but for production I'd have a comprehensive backup strategy:

**Development (current):**

We just have MongoDB running locally. No formal backups, but:
- Raw PDFs are saved to disk in `artifacts/` folder
- All intermediate JSON files saved at each stage
- If database is lost, we can re-process from the PDFs

Not ideal, but okay for dev.

**Production (what I'd implement):**

**1. MongoDB Atlas (managed service):**

Use MongoDB Atlas instead of self-hosted:
- Automated daily backups
- Point-in-time recovery (restore to any point in last 7 days)
- Cross-region replication
- Automatic failover

Configuration:
```python
# Connection string with replica set
MONGO_URI = "mongodb+srv://user:pass@cluster0.mongodb.net/?retryWrites=true&w=majority"
```

**2. Backup schedule:**

- Daily full backups (retained for 30 days)
- Hourly incremental backups (retained for 7 days)
- Weekly backups retained for 1 year

**3. Backup MongoDB manually (if self-hosted):**

```bash
# Full backup with mongodump
mongodump --uri="mongodb://localhost:27017/policy_processing" --out=/backups/$(date +%Y%m%d)

# Compress
tar -czf /backups/backup_$(date +%Y%m%d).tar.gz /backups/$(date +%Y%m%d)

# Upload to S3
aws s3 cp /backups/backup_$(date +%Y%m%d).tar.gz s3://policy-backups/
```

Automate with cron:
```cron
0 2 * * * /scripts/backup_mongo.sh
```

**4. Restore procedure:**

```bash
# Download from S3
aws s3 cp s3://policy-backups/backup_20250207.tar.gz .

# Extract
tar -xzf backup_20250207.tar.gz

# Restore with mongorestore
mongorestore --uri="mongodb://localhost:27017" --drop ./backup_20250207
```

**5. Disaster recovery testing:**

Monthly DR drill:
1. Restore backup to staging environment
2. Verify all collections present
3. Run sample queries to validate data integrity
4. Document time to recovery

**6. File artifacts backup:**

The `artifacts/` folder with PDFs and JSON also needs backup:

```bash
# Sync to S3 daily
aws s3 sync /app/artifacts/ s3://policy-artifacts/ --delete
```

**7. Replica set for high availability:**

```
Primary MongoDB (us-east-1)
   ↓
Secondary Replica (us-west-2)  ← Auto-failover if primary fails
   ↓
Arbiter (us-central-1)         ← Voting member
```

If primary fails, secondary is automatically promoted.

**8. Monitoring and alerts:**

```python
# Health check endpoint
@router.get("/health/db")
async def check_db_health(db: Database = Depends(get_mongo_wrapper)):
    try:
        await db.db.command("ping")
        return {"status": "healthy"}
    except Exception as e:
        return {"status": "unhealthy", "error": str(e)}
```

Alert if health check fails for > 2 minutes.

**9. Recovery Point Objective (RPO) and Recovery Time Objective (RTO):**

- RPO: Maximum 1 hour of data loss (hourly backups)
- RTO: Restore within 30 minutes (automated restore scripts)

**10. Backup validation:**

Weekly automated test:
```python
async def validate_backup():
    # Restore to test database
    restore_backup("latest_backup")

    # Run integrity checks
    metadata_count = await test_db.count_documents("extraction_metadata")
    policy_count = await test_db.count_documents("policy_details")
    benefits_count = await test_db.count_documents("policy_benefits")

    # Verify counts match production
    assert metadata_count > 0
    logger.info(f"Backup validated: {metadata_count} records")
```

**Real-world scenario:**

If production database crashes:
1. CloudWatch alarm triggers
2. Auto-failover to replica (< 30 seconds downtime)
3. If replica also fails, restore from latest backup
4. Restore time: ~10 minutes for full database

For Marsh McLennan scale, I'd absolutely use MongoDB Atlas with automated backups and cross-region replication. The cost is worth the reliability."

---

### Q10: How do you handle database migrations when schema changes?

"Since MongoDB is schemaless, we don't have traditional migrations like ALTER TABLE in SQL. But we still need to manage schema evolution. Here's how:

**Current approach (manual handling):**

```python
# Old schema
{
    "file_id": "abc123",
    "policy_holder_name": "Marsh McLennan"  # OLD FIELD
}

# New schema
{
    "file_id": "abc123",
    "policy_holder": "Marsh McLennan"  # RENAMED FIELD
}

# Code handles both
holder = record.get("policy_holder") or record.get("policy_holder_name", "Unknown")
```

**Better approach (migration scripts):**

Create a migrations folder:

```
migrations/
├── 001_rename_policy_holder.py
├── 002_add_region_field.py
└── 003_remove_legacy_fields.py
```

**Migration 001: Rename field**

```python
# migrations/001_rename_policy_holder.py
async def upgrade(db):
    \"\"\"Rename policy_holder_name to policy_holder\"\"\"
    result = await db.db["policy_details"].update_many(
        {"policy_holder_name": {"$exists": True}},
        {"$rename": {"policy_holder_name": "policy_holder"}}
    )
    print(f"Renamed field in {result.modified_count} documents")

async def downgrade(db):
    \"\"\"Rollback: rename back to policy_holder_name\"\"\"
    result = await db.db["policy_details"].update_many(
        {"policy_holder": {"$exists": True}},
        {"$rename": {"policy_holder": "policy_holder_name"}}
    )
    print(f"Rolled back {result.modified_count} documents")
```

**Migration 002: Add new field with default value**

```python
# migrations/002_add_region_field.py
async def upgrade(db):
    \"\"\"Add policy_region field to all documents\"\"\"
    result = await db.db["policy_details"].update_many(
        {"policy_region": {"$exists": False}},
        {"$set": {"policy_region": "Not Available"}}
    )
    print(f"Added policy_region to {result.modified_count} documents")
```

**Migration 003: Remove deprecated fields**

```python
# migrations/003_remove_legacy_fields.py
async def upgrade(db):
    \"\"\"Remove legacy_field from all documents\"\"\"
    result = await db.db["extraction_metadata"].update_many(
        {},
        {"$unset": {"legacy_field": ""}}
    )
    print(f"Removed legacy_field from {result.modified_count} documents")
```

**Migration runner:**

```python
# migrations/runner.py
import importlib

async def run_migrations(db):
    # Track applied migrations in database
    applied = await db.filter_records("migrations_applied", {})
    applied_ids = {m["migration_id"] for m in applied}

    # Get all migration files
    migration_files = sorted(glob.glob("migrations/0*.py"))

    for migration_file in migration_files:
        migration_id = os.path.basename(migration_file).replace(".py", "")

        if migration_id in applied_ids:
            print(f"Skipping {migration_id} (already applied)")
            continue

        # Import and run migration
        module = importlib.import_module(f"migrations.{migration_id}")
        await module.upgrade(db)

        # Mark as applied
        await db.insert_record("migrations_applied", {
            "migration_id": migration_id,
            "applied_at": datetime.now(),
            "status": "success"
        })

        print(f"Applied migration: {migration_id}")

# Run on app startup
@app.on_event("startup")
async def startup():
    await database.connect(app)
    await run_migrations(database)
```

**Schema versioning approach:**

Add version to each document:

```python
class PolicyDetails(BaseModel):
    schema_version: int = 3  # Current version
    file_id: str
    policy_number: str
    # ...

# When reading
record = await db.filter_records("policy_details", {"file_id": file_id})

if record["schema_version"] == 1:
    # Migrate v1 → v3
    record = migrate_v1_to_v3(record)
elif record["schema_version"] == 2:
    # Migrate v2 → v3
    record = migrate_v2_to_v3(record)

# Now use current schema
policy = PolicyDetails(**record)
```

**Best practices:**

1. **Make migrations idempotent** - running twice doesn't break
2. **Test on dev database first** - never run untested migration in prod
3. **Backup before migrating** - always have rollback option
4. **Write both upgrade and downgrade** - in case we need to rollback
5. **Document why** - explain what changed and why

**Real example from our project:**

If we wanted to split `benefit_limit` into `benefit_limit_value` and `benefit_limit_unit`:

```python
async def upgrade(db):
    records = await db.filter_records("policy_benefits", {})

    for record in records:
        for category in record["benefits"]:
            for name in category["benefit_names"]:
                limit = name.get("benefit_limit", "")

                # Parse "100%" into value=100, unit=%
                if "%" in limit:
                    name["benefit_limit_value"] = limit.replace("%", "")
                    name["benefit_limit_unit"] = "%"
                else:
                    name["benefit_limit_value"] = limit
                    name["benefit_limit_unit"] = None

        # Update document
        await db.update_one_record(
            "policy_benefits",
            {"benefits": record["benefits"]},
            {"_id": record["_id"]}
        )
```

MongoDB's flexibility makes schema evolution easier than SQL, but we still need discipline to manage it properly."

---

### Q11: How would you implement database sharding for massive scale?

"Right now we're running a single MongoDB instance, which is fine for 5,000 docs/month. But if Marsh McLennan needs to scale to millions of policies across regions, we'd need sharding.

**What is sharding:**

Horizontal partitioning — split data across multiple servers:

```
Client
  ↓
Mongos (Router)
  ↓
  ├→ Shard 1 (USA policies)    - file_id: PDB_USA_*
  ├→ Shard 2 (UK policies)     - file_id: PDB_UK_*
  └→ Shard 3 (APAC policies)   - file_id: PDB_APAC_*
```

**How to implement:**

**1. Choose shard key:**

This is critical. Bad shard key = unbalanced shards.

Option A: Shard by `file_id`:
```javascript
sh.shardCollection("policy_processing.extraction_metadata", { file_id: 1 })
```

Pros: Even distribution (file_ids are random)
Cons: Queries without file_id hit all shards

Option B: Shard by `country`:
```javascript
sh.shardCollection("policy_processing.policy_details", { policy_country: 1 })
```

Pros: Regional queries fast (USA policies on one shard)
Cons: Unbalanced (USA might have 10x more policies than others)

Option C: Compound shard key `{country, file_id}`:
```javascript
sh.shardCollection("policy_processing.extraction_metadata",
    { country: 1, file_id: 1 })
```

Pros: Regional distribution + even balance
Best option for our use case.

**2. Set up shard cluster:**

```bash
# Config servers (store metadata about shards)
mongod --configsvr --replSet configReplSet --port 27019

# Shard 1
mongod --shardsvr --replSet shard1 --port 27018

# Shard 2
mongod --shardsvr --replSet shard2 --port 27020

# Mongos (router)
mongos --configdb configReplSet/localhost:27019 --port 27017
```

**3. Add shards:**

```javascript
// Connect to mongos
sh.addShard("shard1/localhost:27018")
sh.addShard("shard2/localhost:27020")

// Enable sharding on database
sh.enableSharding("policy_processing")

// Shard collections
sh.shardCollection("policy_processing.extraction_metadata", {country: 1, file_id: 1})
sh.shardCollection("policy_processing.policy_details", {country: 1, file_id: 1})
sh.shardCollection("policy_processing.policy_benefits", {country: 1, file_id: 1})
```

**4. Update application code:**

Connection string changes:

```python
# Before (single instance)
client = AsyncIOMotorClient("mongodb://localhost:27017")

# After (sharded cluster)
client = AsyncIOMotorClient("mongodb://mongos1:27017,mongos2:27017")
```

Application code stays mostly the same! MongoDB routes queries automatically.

**5. Queries on sharded cluster:**

```python
# Targeted query (hits one shard)
results = await db.filter_records(
    "policy_details",
    {"country": "USA", "file_id": "abc123"}
)
# Mongos knows this is on USA shard, queries only that shard

# Scatter-gather query (hits all shards)
results = await db.filter_records(
    "policy_details",
    {"policy_type": "Health"}  # No shard key!
)
# Mongos queries all shards, merges results
# SLOW - avoid if possible
```

**6. Zone sharding (data locality):**

Put USA data on USA servers, EU data on EU servers:

```javascript
// Tag shards with zones
sh.addShardToZone("shard1", "USA")
sh.addShardToZone("shard2", "EU")

// Define zone ranges
sh.updateZoneKeyRange(
    "policy_processing.policy_details",
    { country: "USA", file_id: MinKey },
    { country: "USA", file_id: MaxKey },
    "USA"
)
```

**Performance considerations:**

1. **Always include shard key in queries:**
```python
# GOOD
await db.find({"country": "USA", "file_id": "abc"})

# BAD (scatter-gather)
await db.find({"file_id": "abc"})
```

2. **Bulk operations:**
```python
# Batch inserts to same shard together
usa_policies = [...]
uk_policies = [...]

await db.insert_many(usa_policies)  # All go to same shard
await db.insert_many(uk_policies)
```

3. **Aggregations:**
Some aggregations can run on individual shards (fast):
```javascript
// This can be distributed
db.policy_details.aggregate([
    {$match: {country: "USA"}},
    {$group: {_id: "$policy_type", count: {$sum: 1}}}
])
```

**When to shard:**

- Data > 500GB (single server limits)
- Queries/sec > 1000 (need horizontal scale)
- Geographic distribution (EU data in EU, USA data in USA)

At 5,000 docs/month we don't need sharding. But at 1 million docs/month processing globally for Marsh McLennan, absolutely."

---

### Q12: How do you secure MongoDB in production?

"Security is critical for insurance data. Here's what I'd implement:

**1. Authentication:**

Enable auth, don't run MongoDB open to the world:

```bash
# Create admin user
use admin
db.createUser({
    user: "admin",
    pwd: "strong_password",
    roles: ["root"]
})

# Create app user with specific permissions
use policy_processing
db.createUser({
    user: "policy_app",
    pwd: "app_password",
    roles: [
        {role: "readWrite", db: "policy_processing"}
    ]
})
```

**2. Use encrypted connection string:**

```python
# Development (no auth)
MONGO_URI = "mongodb://localhost:27017"

# Production (with auth + TLS)
MONGO_URI = "mongodb://policy_app:password@mongo.example.com:27017/policy_processing?authSource=policy_processing&tls=true"
```

**3. Network security:**

- Run MongoDB on private subnet (no public internet access)
- Only allow FastAPI server to connect
- Use AWS Security Groups / firewall rules

```bash
# Only allow from app server
iptables -A INPUT -s 10.0.1.5 -p tcp --dport 27017 -j ACCEPT
iptables -A INPUT -p tcp --dport 27017 -j DROP
```

**4. Encryption:**

- **At rest**: Encrypt MongoDB data files
- **In transit**: Use TLS for connections

```python
client = AsyncIOMotorClient(
    uri,
    tls=True,
    tlsCAFile="/path/to/ca.pem",
    tlsCertificateKeyFile="/path/to/client.pem"
)
```

**5. Field-level encryption (for PII):**

Encrypt sensitive fields:

```python
from pymongo.encryption import ClientEncryption

# Encrypt policy_holder field
encrypted_holder = await client_encryption.encrypt(
    value="Marsh McLennan",
    algorithm="AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic",
    key_id=data_key_id
)

await db.insert_record("policy_details", {
    "file_id": "abc123",
    "policy_holder": encrypted_holder  # Encrypted in database
})
```

**6. Access control (RBAC):**

Different users, different permissions:

```javascript
// Read-only user for analytics
db.createUser({
    user: "analyst",
    pwd: "analyst_password",
    roles: [{role: "read", db: "policy_processing"}]
})

// Limited write user for API
db.createUser({
    user: "api_user",
    pwd: "api_password",
    roles: [
        {role: "readWrite", db: "policy_processing", collection: "extraction_metadata"}
    ]
})
```

**7. Audit logging:**

Track who accessed what:

```bash
# Enable audit log
mongod --auditDestination=file --auditFormat=JSON --auditPath=/var/log/mongodb/audit.json
```

**8. Input validation (prevent injection):**

Never construct queries from raw user input:

```python
# BAD - MongoDB injection risk
file_id = request.query_params["file_id"]
query = {"file_id": file_id}  # If file_id is {"$gt": ""}, returns all records

# GOOD - validate input
from pydantic import BaseModel, validator

class FileIdRequest(BaseModel):
    file_id: str

    @validator('file_id')
    def validate_file_id(cls, v):
        if not v.startswith("PDB_"):
            raise ValueError("Invalid file_id format")
        return v
```

**9. Rate limiting:**

Prevent abuse:

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@app.get("/api/v1/benefit_extraction/{file_id}")
@limiter.limit("10/minute")  # Max 10 requests per minute
async def extract_benefits(request: Request, file_id: str):
    ...
```

**10. Secrets management:**

Don't hardcode credentials:

```python
# BAD
MONGO_PASSWORD = "hardcoded_password"

# GOOD - use environment variables
MONGO_PASSWORD = os.getenv("MONGO_PASSWORD")

# BETTER - use AWS Secrets Manager
import boto3

secrets_client = boto3.client('secretsmanager')
secret = secrets_client.get_secret_value(SecretId="prod/mongodb/password")
MONGO_PASSWORD = json.loads(secret['SecretString'])['password']
```

**11. Regular security updates:**

```bash
# Keep MongoDB updated
apt update
apt upgrade mongodb-org
```

**12. Backup encryption:**

Encrypt backups:

```bash
mongodump --uri="..." --out=/tmp/backup
tar -czf backup.tar.gz /tmp/backup
gpg --encrypt --recipient admin@example.com backup.tar.gz
```

For Marsh McLennan handling insurance data, I'd implement all of this plus regular security audits and compliance checks (SOC 2, ISO 27001, etc.)."

---
