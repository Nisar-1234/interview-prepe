# Interview Prep: Python & Async Programming

## Async/Await and Concurrency

### Q1: How do you use async/await in your project? Show real patterns from your code.

"So the entire backend is built with async/await because we're using FastAPI, which is async-native. Pretty much every function is an async coroutine.

Here's a real pattern from our PolicyDetailsExtraction service:

```python
async def policy_detail_extraction(self) -> None:
    # Each step is an async function
    await self.filter_one_recored_from_db()
    await self.load_documents_for_details()
    await self.doc_splitter()
    await self.create_load_vector_store()
    await self.create_retriever()
    await self.create_chat_prompt_template()
    await self.convert_to_structured_llm()
    await self.invoke_rag_chain()
    await self.insert_to_db()

    return self.response_to_return
```

Each await call yields control back to the event loop while waiting for I/O:
- `filter_one_recored_from_db()` - async MongoDB query
- `invoke_rag_chain()` - async Azure OpenAI API call
- `insert_to_db()` - async MongoDB insert

**Another pattern - async file operations:**

```python
async def save_file(folder_path, upload_file, file_type):
    file_path = os.path.join(folder_path, f\"{timestamp}_{filename}\")

    # Read file content asynchronously
    content = await upload_file.read()

    # Write to disk (this isn't truly async with standard open(),
    # but the whole function is async so it integrates with the pipeline)
    with open(file_path, \"wb\") as f:
        f.write(content)

    return file_path
```

**MongoDB async pattern:**

```python
async def filter_records(self, collection_name: str, criteria: dict):
    collection = self.db[collection_name]
    # Motor's find() is async
    records = await collection.find(criteria).to_list(length=None)
    return records
```

**LangChain async pattern:**

```python
# Using ainvoke instead of invoke
response = await rag_chain.ainvoke(question)
```

The key is everything in the request path is async, so one slow OpenAI API call doesn't block other requests from being processed."

---

### Q2: What's the difference between sync and async in FastAPI and when do you choose which?

"FastAPI supports both sync and async route handlers, and it handles them differently under the hood.

**Async route handler (what we use):**
```python
@router.get(\"/{file_id}\")
async def extract_benefit_details(
    file_id: str,
    db: Database = Depends(get_mongo_wrapper)
):
    # Runs directly on the event loop
    result = await policy_benefits.policy_benefit_extraction()
    return result
```

FastAPI runs this directly on the main event loop. If we call `await db.filter_records()`, the event loop can handle other requests while waiting for MongoDB to respond.

**Sync route handler (we don't use):**
```python
@router.get(\"/{file_id}\")
def extract_benefit_details(file_id: str):
    # FastAPI runs this in a thread pool
    result = blocking_operation()
    return result
```

FastAPI would run this in a thread pool to avoid blocking the event loop.

**When to use async:**
- I/O-bound operations: database queries, API calls, file reading
- When using async libraries: Motor (MongoDB), httpx, Azure OpenAI SDK
- When you need to handle many concurrent requests efficiently
- When total request time is dominated by waiting

**When to use sync:**
- CPU-bound operations: complex calculations, image processing
- When using sync-only libraries (some old libraries don't support async)
- When the operation is so fast async overhead isn't worth it

**Our use case:**
We're definitely I/O-bound:
- MongoDB queries: 50-200ms
- Azure OpenAI API calls: 5-20 seconds
- File reading: 100-500ms for PDFs

So async is perfect. We can handle 10-20 concurrent extraction requests on a single worker, whereas sync would need 20 separate threads/processes.

**One gotcha:**
You can't call async functions from sync functions without using `asyncio.run()`, which is messy. So once you start with async, the whole call stack needs to be async. That's why even our utility functions are async."

---

### Q3: How do you handle concurrent API calls to external services?

"We make concurrent calls in a few places, mostly to Azure OpenAI when processing multiple pages or sections.

**Example: Auto subsectioning (processing multiple pages):**

In `SubsectionAutoIdentify`, we analyze each page to see if it contains benefits. Instead of calling the LLM sequentially for 50 pages, we could batch them:

```python
# Current implementation (sequential):
for page_num, text in pages.items():
    response = await self.check_if_page_contains_benefits(text)
    if response.contains_benefits:
        if not first_benefit_page:
            first_benefit_page = page_num
        last_benefit_page = page_num
```

**If we wanted concurrent (not implemented yet, but here's how):**

```python
import asyncio

# Create tasks for all pages
tasks = [
    self.check_if_page_contains_benefits(text, page_num)
    for page_num, text in pages.items()
]

# Wait for all to complete
results = await asyncio.gather(*tasks)

# Process results
for page_num, result in results:
    if result.contains_benefits:
        benefit_pages.append(page_num)
```

**Why we haven't done this:**
1. Cost - parallel calls could hit rate limits
2. Order matters - we want to find first and last page sequentially
3. Short-circuit optimization - if we find benefits on page 3, we can assume pages 4-15 also have benefits without calling LLM

**Where we DO use concurrent calls - MongoDB queries:**

In `TransformBenefitJsonToXlsx`, we query three collections:

```python
# Sequential (slower):
metadata = await self.db.filter_records(\"extraction_metadata\", criteria)
policy_details = await self.db.filter_records(\"policy_details\", criteria)
benefits = await self.db.filter_records(\"policy_benefits\", criteria)
```

**Could make concurrent:**
```python
metadata_task = self.db.filter_records(\"extraction_metadata\", criteria)
policy_task = self.db.filter_records(\"policy_details\", criteria)
benefits_task = self.db.filter_records(\"policy_benefits\", criteria)

metadata, policy_details, benefits = await asyncio.gather(
    metadata_task,
    policy_task,
    benefits_task
)
```

This would cut query time from 300ms (3 x 100ms) to ~100ms (parallel).

**Error handling with gather:**

```python
# Return exceptions instead of raising
results = await asyncio.gather(*tasks, return_exceptions=True)

for i, result in enumerate(results):
    if isinstance(result, Exception):
        logger.error(f\"Task {i} failed: {result}\")
    else:
        # Process successful result
        process(result)
```

**Rate limiting consideration:**

Azure OpenAI has rate limits (tokens per minute, requests per minute). If we send 50 concurrent requests, we might hit the limit. So we'd need to batch:

```python
# Process in batches of 5
batch_size = 5
for i in range(0, len(tasks), batch_size):
    batch = tasks[i:i + batch_size]
    results = await asyncio.gather(*batch)
    await asyncio.sleep(1)  # Rate limit breathing room
```

The async/await model makes concurrent I/O really natural in Python. The challenge is managing error handling and rate limits."

---

### Q4: Error handling patterns — how do you structure try/except in production code?

"We have a layered error handling strategy:

**Layer 1: Service-level (where errors originate):**

Every service method wraps risky operations in try/except:

```python
async def filter_one_recored_from_db(self) -> None:
    try:
        filter_records = await self.db.filter_records(
            collection_name=\"extraction_metadata\",
            criteria=self.filter_criteria_from_db
        )
        self.filter_record = filter_records[-1]

    except Exception as e:
        raise PolicyBenefitExtractionException(
            detail=f\"Data for the given File_id is not found in the database-> {str(e)}\",
            status_code=status.HTTP_404_NOT_FOUND
        )
```

We catch generic Exception (could be more specific), then raise our custom exception with:
- Descriptive error message
- Appropriate HTTP status code (404 for not found, 422 for LLM errors, 400 for bad data)

**Layer 2: Controller-level (API endpoints):**

Controllers catch our custom exceptions and convert to HTTP responses:

```python
@router.get(\"/{file_id}\")
async def extract_benefit_details(
    file_id: str,
    db: Database = Depends(get_mongo_wrapper),
    azure_chat_openai: AzureChatOpenAI = Depends(get_chat_open_ai_model)
):
    try:
        logger.info(\"#########Policy Benefit extraction starts#########\")

        policy_benefits = PolicyBenefitExtraction(
            db=db,
            filter_criteria_from_db={\"file_id\": file_id},
            azure_chat_openai=azure_chat_openai
        )

        await policy_benefits.policy_benefit_extraction()

        logger.info(\"#########Policy Benefit extraction ends#########\")

        return {\"file_id\": file_id, \"extract_benefit_details\": \"Success\"}

    except PolicyBenefitExtractionException as e:
        raise HTTPException(status_code=e.status_code, detail=e.detail)

    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail=f\"Internal Server Error. {str(e)}\"
        )
```

Two catch blocks:
1. Our custom exception - use the status code and detail we set
2. Unexpected exceptions - 500 Internal Server Error

**Layer 3: FastAPI exception handlers (global):**

FastAPI has built-in exception handlers that format HTTPException as JSON:

```json
{
  \"detail\": \"Data for the given File_id is not found in the database-> ...\"
}
```

**Custom exception class:**

```python
class PolicyBenefitExtractionException(Exception):
    def __init__(self, detail: str, status_code: int = 400):
        self.detail = detail
        self.status_code = status_code
```

Simple but effective. Carries both message and status code.

**Logging:**

Every error is logged before raising:

```python
except Exception as e:
    logger.error(f\"Failed to extract benefits for file_id {file_id}: {str(e)}\")
    raise PolicyBenefitExtractionException(...)
```

Logs go to both console and file: `LOGS/{timestamp}.log`

**What we DON'T do (but could):**

1. **Specific exception types:** We could have `DatabaseNotFoundException`, `LLMExtractionException`, etc. But one custom exception is simpler.

2. **Error codes:** We could add error codes like `ERR_001_DB_NOT_FOUND` for programmatic handling. Not needed yet.

3. **Retry logic:** We could retry on transient errors (Azure OpenAI client does this, but we don't in our code).

4. **Sentry/error tracking:** We could integrate Sentry to track errors across requests. Currently just using logs.

**Best practices we follow:**

1. Never swallow exceptions silently
2. Always log before raising
3. Include context in error messages (file_id, operation name)
4. Use appropriate HTTP status codes
5. Don't leak sensitive info in error messages (no stack traces to users in production)

The layered approach keeps error handling clean and consistent across 10+ API endpoints."

---

### Q5: How do you manage configuration and environment variables?

"We use a `ConfigService` class to centralize all configuration management:

**Environment variables in .env file:**

```env
# MongoDB
MONGO_DATABASE_SERVER=localhost
MONGO_DATABASE_PORT=27017
MONGO_DATABASE_NAME=policy_processing

# Azure OpenAI
AZURE_OPENAI_API_KEY=sk-...
AZURE_OPENAI_ENDPOINT=https://my-instance.openai.azure.com/
AZURE_OPENAI_DEPLOYMENT_NAME=GPT4o-Mini-Dev
AZURE_OPENAI_EMBEDDINGS_DEPLOYMENT=text-embedding-ada-002-Dev
AZURE_OPENAI_API_VERSION=2024-07-18-preview

# App config
APP_SHORT_KEY=PDB
NUMBER_OF_LINES_TO_CHECK_FOR_HEADER=5
```

**ConfigService class (simplified):**

```python
import os
from dotenv import load_dotenv

class ConfigService:
    def __init__(self):
        load_dotenv()  # Load .env file

    def get(self, key: str, default=None):
        return os.getenv(key, default)

    def get_int(self, key: str, default=0):
        value = os.getenv(key, str(default))
        return int(value)

# Singleton instance
config_service = ConfigService()
```

**Usage in code:**

```python
from src.utils.config_service import config_service

mongo_server = config_service.get(\"MONGO_DATABASE_SERVER\")
mongo_port = config_service.get(\"MONGO_DATABASE_PORT\")
deployment_name = config_service.get(\"AZURE_OPENAI_DEPLOYMENT_NAME\")
```

**Environment-specific configs:**

We have different .env files for different environments:
- `.env.local` - local development
- `.env.dev` - dev environment
- `.env.prod` - production (not checked into Git)

Load the right one based on environment variable:

```python
env = os.getenv(\"ENV\", \"local\")
load_dotenv(f\".env.{env}\")
```

**Secrets management (production):**

For production, we don't use .env files. Instead:

1. **Azure Key Vault:** Store secrets in Azure Key Vault
2. **ConfigService fetches from Vault:**

```python
class ConfigService:
    def __init__(self):
        self.vault_available = os.getenv(\"USE_VAULT\", \"false\") == \"true\"

    def get(self, key: str):
        if self.vault_available:
            return self._get_from_vault(key)
        else:
            return os.getenv(key)

    def _get_from_vault(self, key: str):
        # Azure Key Vault SDK
        from azure.keyvault.secrets import SecretClient
        from azure.identity import DefaultAzureCredential

        credential = DefaultAzureCredential()
        client = SecretClient(vault_url=os.getenv(\"VAULT_URL\"), credential=credential)
        secret = client.get_secret(key)
        return secret.value
```

**Validation at startup:**

We validate required configs exist:

```python
def validate_config():
    required = [
        \"MONGO_DATABASE_SERVER\",
        \"AZURE_OPENAI_API_KEY\",
        \"AZURE_OPENAI_ENDPOINT\"
    ]

    missing = [key for key in required if not config_service.get(key)]

    if missing:
        raise ValueError(f\"Missing required config: {', '.join(missing)}\")

# In main.py
validate_config()
```

**Best practices:**

1. Never hardcode secrets in code
2. Use .env for local development
3. Use Key Vault for production
4. Don't commit .env.prod to Git (.gitignore it)
5. Validate required configs at startup
6. Use type-safe getters (get_int, get_bool)

**What we could improve:**

1. Type hints for config keys (use enums instead of strings)
2. Config schema validation (Pydantic)
3. Hot reload of config without restart
4. Separate config classes (MongoConfig, AzureConfig) for better organization

But the current approach works well for our scale."

---

### Q6: Logging strategy — how do you implement logging across the application?

"We have a centralized logging setup in `src/utils/logger.py`:

**Logger configuration:**

```python
import logging
import os
from datetime import datetime

# Create logs directory
timestamp = datetime.now().strftime('%m_%d_%Y_%H_%M_%S')
LOG_FILE = f\"{timestamp}.log\"
logs_path = os.path.join(os.getcwd(), \"LOGS\")
os.makedirs(logs_path, exist_ok=True)
LOG_FILE_PATH = os.path.join(logs_path, LOG_FILE)

# Configure logger
logger = logging.getLogger()
logger.setLevel(logging.INFO)

# File handler - writes to file
file_handler = logging.FileHandler(LOG_FILE_PATH)
file_handler.setFormatter(logging.Formatter(
    \"[ %(asctime)s ] %(lineno)d %(name)s - %(levelname)s - %(message)s\"
))

# Stream handler - writes to console
stream_handler = logging.StreamHandler()
stream_handler.setFormatter(logging.Formatter(
    \"[ %(asctime)s ] %(lineno)d %(name)s - %(levelname)s - %(message)s\"
))

logger.addHandler(file_handler)
logger.addHandler(stream_handler)
```

**Usage in code:**

```python
import logging as logger

# Info logs - normal flow
logger.info(\"#########Policy Benefit extraction starts#########\")
logger.info(f\"Processing file_id: {file_id}\")

# Error logs - exceptions
logger.error(f\"Failed to extract benefits: {str(e)}\")

# Debug logs (not used much)
logger.debug(f\"Extracted {len(benefits)} benefits\")
```

**Log levels we use:**

- `INFO`: Entry/exit of major operations, important state changes
- `ERROR`: Exceptions and failures
- `DEBUG`: Detailed debugging info (rarely used)

We don't use WARNING or CRITICAL.

**Structured logging (what we do):**

We include context in every log message:

```python
logger.info(f\"Extracted {len(benefits)} benefits from file_id {file_id}\")
logger.error(f\"MongoDB connection failed: {str(e)}\")
```

**Log format:**

```
[ 2025-02-07 10:30:45,123 ] 156 src.services.policy_benefit_srv - INFO - Policy Benefit extraction starts
```

Includes:
- Timestamp
- Line number
- Module name
- Log level
- Message

**Log rotation:**

Each application run creates a new log file with timestamp. Old logs accumulate in LOGS/ directory.

**What we could improve:**

1. **Log rotation:** Use RotatingFileHandler to limit file size:
```python
from logging.handlers import RotatingFileHandler

handler = RotatingFileHandler(
    LOG_FILE_PATH,
    maxBytes=10*1024*1024,  # 10 MB
    backupCount=5
)
```

2. **Structured logging (JSON):**
```python
import json

logger.info(json.dumps({
    \"event\": \"benefit_extraction_start\",
    \"file_id\": file_id,
    \"timestamp\": datetime.now().isoformat()
}))
```

This makes logs easier to parse and analyze.

3. **Correlation IDs:**
Add request ID to track logs across multiple services:
```python
@app.middleware(\"http\")
async def add_correlation_id(request: Request, call_next):
    request_id = str(uuid.uuid4())
    request.state.request_id = request_id

    # Add to logger context
    logger.info(f\"[{request_id}] Request started\")

    response = await call_next(request)
    return response
```

4. **Log aggregation:**
Send logs to centralized system (ELK stack, CloudWatch, Datadog):
```python
import watchtower

logger.addHandler(watchtower.CloudWatchLogHandler())
```

5. **Sensitive data filtering:**
Make sure we don't log API keys, passwords, PII:
```python
def sanitize_log(message):
    # Redact patterns that look like API keys
    return re.sub(r'sk-[a-zA-Z0-9]+', 'sk-***', message)
```

**Best practices we follow:**

1. Log at appropriate levels (INFO for normal, ERROR for failures)
2. Include context (file_id, operation name)
3. Log entry and exit of major operations
4. Don't log sensitive data
5. Both file and console output (dev sees console, prod has files)

The logging setup is simple but effective for debugging and monitoring."

---

### Q7: How do you handle file processing (PDF, Excel, DOCX) in Python?

"We process three file types: PDF, Excel, and JSON. Here's how:

**PDF Processing (Multiple libraries):**

**1. PyMuPDF (fitz) for text extraction:**

```python
import fitz

def extract_text_from_pdf(pdf_path):
    doc = fitz.open(pdf_path)
    text_by_page = {}

    for page_num in range(doc.page_count):
        page = doc[page_num]
        text = page.get_text()
        text_by_page[page_num + 1] = text

    doc.close()
    return text_by_page
```

Why PyMuPDF: Fast, accurate text extraction, handles complex PDFs well.

**2. PyPDFLoader (LangChain) for RAG:**

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader(file_path)
documents = loader.load()  # Returns list of Document objects

# Each Document has page_content and metadata
for doc in documents[:5]:
    print(doc.page_content)
    print(doc.metadata)  # {'source': 'file.pdf', 'page': 0}
```

Why PyPDFLoader: Integrates with LangChain, provides structured Document objects.

**3. PyPDF2 for PDF manipulation:**

```python
from PyPDF2 import PdfReader, PdfWriter

# Create new PDF with specific pages
reader = PdfReader(input_pdf)
writer = PdfWriter()

for page_num in range(start_page, end_page + 1):
    writer.add_page(reader.pages[page_num - 1])

with open(output_pdf, 'wb') as f:
    writer.write(f)
```

Why PyPDF2: Good for splitting, merging, subsectioning PDFs.

**Excel Processing (openpyxl and pandas):**

**1. Reading Excel with pandas:**

```python
import pandas as pd

# Read Excel file
df = pd.read_excel(file_path, sheet_name=\"POLICY BENEFITS\")

# Read specific columns
df = pd.read_excel(file_path, usecols=['benefit_name', 'benefit_limit'])

# Read with header at specific row
df = pd.read_excel(file_path, header=2)
```

**2. Writing Excel with pandas + openpyxl for styling:**

```python
from openpyxl.styles import Font, PatternFill, Alignment

# Create Excel writer
with pd.ExcelWriter(output_path, engine='openpyxl') as writer:
    # Write DataFrame to sheet
    df.to_excel(writer, index=False, sheet_name='POLICY BENEFITS')

    # Get workbook and worksheet for styling
    workbook = writer.book
    worksheet = writer.sheets['POLICY BENEFITS']

    # Style header row
    header_fill = PatternFill(start_color='154C79', end_color='154C79', fill_type='solid')
    header_font = Font(color='FFFFFF', bold=True)

    for cell in worksheet[1]:
        cell.fill = header_fill
        cell.font = header_font
        cell.value = cell.value.upper()

    # Set column widths
    worksheet.column_dimensions['A'].width = 20
    worksheet.column_dimensions['B'].width = 40

    # Merge cells
    worksheet.merge_cells('A1:B1')

    # Striped rows
    fill_white = PatternFill(start_color='FFFFFF', fill_type='solid')
    fill_gray = PatternFill(start_color='F2F2F2', fill_type='solid')

    for row in worksheet.iter_rows(min_row=2):
        for cell in row:
            cell.fill = fill_gray if cell.row % 2 == 0 else fill_white
```

Why openpyxl: Full control over Excel formatting, styling, formulas.

**JSON Processing:**

```python
import json

# Read JSON
async def read_json_file(file_path):
    with open(file_path, 'r', encoding='utf-8') as f:
        data = json.load(f)
    return data

# Write JSON
async def write_json_file(file_path, data):
    with open(file_path, 'w', encoding='utf-8') as f:
        json.dump(data, f, indent=2, ensure_ascii=False)
```

**File upload handling (FastAPI):**

```python
from fastapi import UploadFile

@router.post(\"/upload\")
async def upload_file(file: UploadFile):
    # Read file content
    content = await file.read()

    # Save to disk
    file_path = f\"uploads/{file.filename}\"
    with open(file_path, 'wb') as f:
        f.write(content)

    # Reset file pointer for potential re-reading
    await file.seek(0)

    return {\"filename\": file.filename}
```

**Error handling for corrupted files:**

```python
try:
    doc = fitz.open(pdf_path)
except Exception as e:
    raise PolicyBenefitExtractionException(
        detail=f\"Failed to open PDF: {str(e)}\",
        status_code=400
    )
```

**Memory management for large files:**

For large PDFs, we process page by page instead of loading all into memory:

```python
# Don't do this for large files:
all_text = \"\"
for page in doc:
    all_text += page.get_text()  # Builds huge string in memory

# Do this instead:
for page in doc:
    text = page.get_text()
    process_page(text)  # Process and discard
```

**Best practices:**

1. Use context managers for file operations (automatic cleanup)
2. Handle encoding properly (utf-8)
3. Validate file types before processing
4. Stream large files instead of loading all in memory
5. Close file handles explicitly (or use context managers)

The key is choosing the right library for each task: PyMuPDF for extraction, pandas for tabular data, openpyxl for styling."

---

### Q8: Explain dependency injection in FastAPI — how do you use it?

"Dependency injection is a core FastAPI feature we use extensively. It's basically a way to inject shared resources like database connections, AI models, and configs into route handlers without creating them every time.

**Basic pattern (Database injection):**

```python
from fastapi import Depends

# Dependency function
def get_mongo_wrapper(request: Request):
    return request.app.state.mongo_wrapper

# Route handler
@router.get("/{file_id}")
async def extract_text(
    file_id: str,
    db: Database = Depends(get_mongo_wrapper)  # Injection here
):
    # db is now available, automatically injected
    records = await db.filter_records("extraction_metadata", {"file_id": file_id})
```

**How it works:**
1. FastAPI calls `get_mongo_wrapper(request)` automatically
2. The return value (database connection) is passed as the `db` parameter
3. This happens on every request, but the underlying connection is shared

**Azure OpenAI model injection:**

```python
def get_chat_open_ai_model(request: Request):
    return request.app.state.azure_chat_openai

@router.get("/{file_id}")
async def extract_policy_details(
    file_id: str,
    db: Database = Depends(get_mongo_wrapper),
    azure_chat_openai: AzureChatOpenAI = Depends(get_chat_open_ai_model),
    azure_embedding: AzureOpenAIEmbeddings = Depends(get_azure_embedding)
):
    # All dependencies automatically injected
    policy_details = PolicyDetailsExtraction(
        db=db,
        azure_chat_openai=azure_chat_openai,
        azure_embedding=azure_embedding
    )
```

**Why we use dependency injection:**

1. **Avoid global state**: No global variables, everything is explicitly passed
2. **Testability**: Can easily mock dependencies in tests
3. **Resource management**: Connections created once in lifespan events, injected everywhere
4. **Clean code**: Route handlers don't need to know how to create database connections
5. **Type safety**: Dependencies are typed, so IDE autocomplete works

**Lifespan events (where dependencies are created):**

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    logger.info("Application startup")

    # Connect to MongoDB
    await database.connect(app)

    # Initialize Azure OpenAI models
    app.state.azure_chat_openai = AzureChatOpenAI(...)
    app.state.azure_embedding = AzureOpenAIEmbeddings(...)

    yield  # App runs

    # Shutdown
    await database.close()
    logger.info("Application shutdown")
```

**Nested dependencies:**

We could have dependencies that depend on other dependencies:

```python
def get_policy_service(
    db: Database = Depends(get_mongo_wrapper),
    llm: AzureChatOpenAI = Depends(get_chat_open_ai_model)
):
    return PolicyDetailsExtraction(db=db, azure_chat_openai=llm)

# Route just needs the service
@router.get("/{file_id}")
async def extract(
    file_id: str,
    service: PolicyDetailsExtraction = Depends(get_policy_service)
):
    return await service.policy_detail_extraction()
```

FastAPI handles the dependency graph automatically."

---

### Q9: How do you structure a Python project for production? Talk about your folder structure.

"Our project follows a pretty standard FastAPI microservices structure:

```
policy_processing/
│
├── src/
│   ├── controllers/          # API route handlers
│   │   ├── upload_ctrl.py
│   │   ├── text_extraction_ctrl.py
│   │   ├── policy_details_ctrl.py
│   │   ├── benefit_extraction_ctrl.py
│   │   └── ...
│   │
│   ├── services/             # Business logic layer
│   │   ├── document_upload_srv.py
│   │   ├── text_extraction_srv.py
│   │   ├── policy_details_srv.py
│   │   ├── policy_benefit_srv.py
│   │   ├── catalouge_benefit_match_srv.py
│   │   └── create_benefit_xlsx_srv.py
│   │
│   ├── schemas/              # Pydantic models
│   │   ├── upload_document_schema.py
│   │   ├── policy_detail_extraction_schema.py
│   │   ├── benefit_extraction_schema.py
│   │   └── sub_section_manual_schema.py
│   │
│   ├── database_conn/        # Database layer
│   │   └── database_connection.py
│   │
│   └── utils/                # Utilities and helpers
│       ├── config_service.py
│       ├── logger.py
│       ├── prompts.py
│       ├── custom_exception.py
│       ├── dependency.py
│       └── utilities.py
│
├── product_catalogue/        # Static data
│   └── product_catalogue.xlsx
│
├── LOGS/                     # Application logs
│
├── artifacts/                # Uploaded files and outputs
│   └── {document_short_code}/
│       ├── actual/           # Original PDFs
│       ├── text_extraction/  # Extracted text JSON
│       ├── subsection/       # Subsectioned PDFs
│       ├── policy_benefits/  # Benefit JSON files
│       └── hbb_transform_benefits_folder/  # Excel outputs
│
├── main.py                   # FastAPI app entry point
├── requirements.txt
├── .env                      # Environment variables
└── README.md
```

**Layer separation:**

1. **Controllers**: HTTP layer. Handle requests/responses, call services, return JSON
2. **Services**: Business logic. Process data, call LLMs, interact with database
3. **Schemas**: Pydantic models for validation and structured output
4. **Database**: Abstraction over MongoDB. All queries go through this layer
5. **Utils**: Shared code used across services

**Why this structure:**

- **Separation of concerns**: Each layer has one responsibility
- **Testability**: Can test services without HTTP, can test controllers with mocked services
- **Reusability**: Services can be called from multiple controllers
- **Clarity**: Easy to find code. Need to add new endpoint? Add controller + service

**Import patterns:**

Controllers import services:
```python
from src.services.policy_benefit_srv import PolicyBenefitExtraction
```

Services import schemas and database:
```python
from src.schemas.benefit_extraction_schema import Benefits
from src.database_conn.database_connection import Database
```

No circular imports.

**Configuration management:**

All configs in `.env`, loaded via `ConfigService`:
```python
from src.utils.config_service import config_service
mongo_server = config_service.get("MONGO_DATABASE_SERVER")
```

**Artifacts folder structure:**

Each uploaded document gets its own folder, organized by document short code (PDB). Inside, we have subfolders for each processing stage. This makes debugging easy — you can see exactly what was extracted at each step.

**What we could improve:**

1. **Tests folder**: We don't have comprehensive unit tests yet
2. **Migrations folder**: For database schema changes
3. **Docker setup**: Currently manual deployment, should containerize
4. **API versioning**: All endpoints are `/api/v1/...`, but no separate folder structure

But overall, the structure is clean and scales well. Adding a new pipeline step is straightforward — create service, create controller, wire them up."

---

### Q10: How do you work with Pydantic for data validation?

"Pydantic is central to our project — we use it for request validation, response models, and LLM structured output.

**Input validation (API requests):**

```python
from pydantic import BaseModel, Field

class SubsectionManualRequest(BaseModel):
    benefit_page_first_manual: int = Field(gt=0, description="First page of benefits")
    benefit_page_last_manual: int = Field(gt=0, description="Last page of benefits")

# FastAPI automatically validates
@router.post("/{file_id}")
async def subsection_file_manual(
    file_id: str,
    request: SubsectionManualRequest  # Auto-validated
):
    # request.benefit_page_first_manual is guaranteed to be int > 0
    # If user sends {"benefit_page_first_manual": -5},
    # FastAPI returns 422 validation error automatically
```

**Nested models for complex structures:**

Our benefit extraction schema has 3 levels of nesting:

```python
class BenefitNameLimit(BaseModel):
    benefit_name: str = Field(
        description="The name of the benefit...",
        examples=[{"example": "Cancer Treatment"}]
    )
    benefit_plan: str
    benefit_limit: Optional[str] = None
    benefit_page: int

class BenefitCategory(BaseModel):
    benefit_header: str = Field(description="The header...")
    benefit_names: List[BenefitNameLimit]

class Benefits(BaseModel):
    benefits: List[BenefitCategory]
```

This mirrors the actual structure of insurance documents: headers contain benefits, benefits have limits.

**LLM structured output:**

We force Azure OpenAI to return Pydantic objects:

```python
structured_llm = azure_chat_openai.with_structured_output(
    schema=Benefits,
    method="function_calling"
)

response = await structured_llm.ainvoke(prompt)
# response is a Benefits object, not text
```

The LLM sees the Pydantic schema (field descriptions, types, examples) and is forced to return matching JSON.

**Type annotations for metadata extraction:**

For policy details, we use Annotated types:

```python
from typing_extensions import Annotated

class PolicyDetails(BaseModel):
    policy_number: Annotated[
        str,
        ...,
        "The unique identifier for the insurance policy"
    ]
    policy_type: Annotated[
        str,
        ...,
        "The category or type of insurance policy"
    ]
```

The annotations become part of the LLM prompt, guiding extraction.

**Optional fields with defaults:**

Critical for handling missing data:

```python
benefit_limit: Optional[str] = Field(
    default=None,
    description="If this information is missing, return None"
)
```

Without this, the LLM would hallucinate values when data is missing.

**Validation and serialization:**

```python
# Convert Pydantic to dict for MongoDB
data = response.model_dump()
await db.insert_record("policy_benefits", data)

# Validate dict against schema
try:
    validated = Benefits(**data)
except ValidationError as e:
    logger.error(f"Validation failed: {e}")
```

**Custom validators (we don't use yet, but could):**

```python
from pydantic import validator

class BenefitNameLimit(BaseModel):
    benefit_page: int

    @validator('benefit_page')
    def page_must_be_positive(cls, v):
        if v <= 0:
            raise ValueError('Page must be > 0')
        return v
```

**Why Pydantic is great:**

1. **Type safety**: Errors caught at validation, not runtime
2. **Self-documenting**: Field descriptions serve as documentation
3. **FastAPI integration**: Automatic OpenAPI docs, request validation
4. **LLM integration**: Schemas guide structured output
5. **Serialization**: Easy dict ↔ object conversion

The structured output feature alone has saved us from tons of JSON parsing bugs."

---

### Q11: How would you optimize this system for higher throughput?

"Great question. Right now we're processing about 5,000 policies per month, which is manageable. But if we needed to scale to 50,000 or 100,000, here's what I'd do:

**1. Async processing with task queue:**

Currently, each API endpoint is synchronous from the client's perspective. When you call `/benefit_extraction/{file_id}`, it waits 20-30 seconds for the LLM to respond.

I'd introduce a task queue:

```python
# Celery with Redis
from celery import Celery

celery = Celery('tasks', broker='redis://localhost:6379')

@celery.task
async def extract_benefits_task(file_id):
    # Actual extraction logic
    ...

# API endpoint just queues the task
@router.post("/{file_id}/queue")
async def queue_benefit_extraction(file_id: str):
    task = extract_benefits_task.delay(file_id)
    return {"task_id": task.id, "status": "queued"}

# Separate endpoint to check status
@router.get("/status/{task_id}")
async def check_status(task_id: str):
    result = celery.AsyncResult(task_id)
    return {"status": result.state}
```

This lets us process hundreds of documents concurrently without blocking API responses.

**2. Batch processing for LLM calls:**

Instead of processing one document at a time, batch multiple documents:

```python
# Process 10 documents in parallel
tasks = [extract_benefits(file_id) for file_id in file_ids]
results = await asyncio.gather(*tasks)
```

Rate limits permitting, this would 10x throughput.

**3. Caching and deduplication:**

Many policy documents are similar or identical. We could:

- Hash document content
- Check if we've processed this exact document before
- Return cached results instead of re-processing

```python
import hashlib

async def get_document_hash(pdf_path):
    with open(pdf_path, 'rb') as f:
        return hashlib.sha256(f.read()).hexdigest()

# Check cache before processing
doc_hash = await get_document_hash(pdf_path)
cached = await db.filter_records("cache", {"doc_hash": doc_hash})
if cached:
    return cached[0]["results"]
```

**4. Horizontal scaling:**

Deploy multiple FastAPI workers behind a load balancer:

```
Client → Load Balancer → Worker 1 (FastAPI)
                      → Worker 2 (FastAPI)
                      → Worker 3 (FastAPI)
                      → ...
```

Each worker has its own process, so CPU-bound operations don't block others.

With Docker:
```bash
docker-compose scale api=5
```

**5. Database optimization:**

MongoDB queries could be faster with proper indexing:

```python
# Create indexes on frequently queried fields
await db.db["extraction_metadata"].create_index("file_id")
await db.db["extraction_metadata"].create_index("current_timestamp")
```

Also, we could use MongoDB connection pooling more effectively:

```python
client = AsyncIOMotorClient(
    uri,
    maxPoolSize=50,  # More connections
    minPoolSize=10
)
```

**6. Parallel page processing:**

For subsectioning, instead of checking pages sequentially:

```python
# Current: Sequential
for page_num in range(3, total_pages):
    contains_benefits = await check_page(page_num)

# Optimized: Parallel batches
async def check_pages_batch(page_nums):
    tasks = [check_page(p) for p in page_nums]
    return await asyncio.gather(*tasks)

# Process in batches of 10
for i in range(3, total_pages, 10):
    batch = range(i, min(i + 10, total_pages))
    results = await check_pages_batch(batch)
```

**7. Use streaming responses:**

For Excel generation, stream the file instead of loading all in memory:

```python
from fastapi.responses import StreamingResponse

@router.get("/download/{file_id}")
async def download_excel(file_id: str):
    def file_iterator(path):
        with open(path, "rb") as f:
            yield from f

    return StreamingResponse(
        file_iterator(excel_path),
        media_type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
    )
```

**8. Separate read and write databases:**

Use MongoDB replica sets with read replicas:

```
FastAPI → Primary (writes)
       → Replica 1 (reads)
       → Replica 2 (reads)
```

Reads don't block writes.

**9. Azure OpenAI optimization:**

- Use batch API if available (process multiple requests in one call)
- Request higher rate limits from Azure
- Use provisioned throughput for predictable performance

**10. Monitoring and profiling:**

Add instrumentation to find bottlenecks:

```python
import time

async def extract_with_timing(file_id):
    start = time.time()

    t1 = time.time()
    await load_document()
    logger.info(f"Load took {time.time() - t1}s")

    t2 = time.time()
    await llm_call()
    logger.info(f"LLM took {time.time() - t2}s")

    logger.info(f"Total: {time.time() - start}s")
```

This would tell us where to focus optimization efforts.

**Realistic scaling targets:**

With these changes:
- Current: 5,000 docs/month = ~7 docs/hour
- With task queue + batching: 50 docs/hour = 35,000/month
- With horizontal scaling (5 workers): 250 docs/hour = 175,000/month

The LLM API is probably the bottleneck, not our code."

---

### Q12: Explain how you'd debug a production issue where documents are processed but benefits are missing.

"Good question — this is actually something that's happened a few times. Here's my debugging process:

**Step 1: Reproduce and isolate**

First, get the `file_id` from the user:

```python
@router.get("/debug/{file_id}")
async def debug_extraction(file_id: str, db: Database = Depends(get_mongo_wrapper)):
    # Check all intermediate states
    metadata = await db.filter_records("extraction_metadata", {"file_id": file_id})
    policy_details = await db.filter_records("policy_details", {"file_id": file_id})
    benefits = await db.filter_records("policy_benefits", {"file_id": file_id})

    return {
        "metadata": metadata,
        "policy_details": policy_details,
        "benefits": benefits
    }
```

This shows me exactly what's in the database.

**Step 2: Check the logs**

```bash
cd LOGS/
grep "file_id: abc123" *.log
```

Look for error messages, LLM responses, or clues about where it failed.

**Step 3: Inspect intermediate files**

Each processing stage saves files to disk:

```python
# Check text extraction
with open(f"artifacts/{doc_code}/text_extraction/cleaned_text_content.json") as f:
    text = json.load(f)
    print(text)  # Is text actually extracted?

# Check subsectioned text
with open(f"artifacts/{doc_code}/subsection/cleaned_text_content_subsectioned.json") as f:
    subsection = json.load(f)
    print(subsection)  # Are the right pages included?
```

**Step 4: Re-run extraction manually**

```python
# In a Jupyter notebook or Python REPL
from src.services.policy_benefit_srv import PolicyBenefitExtraction
from src.database_conn.database_connection import Database

db = Database()
await db.connect(app)

service = PolicyBenefitExtraction(
    db=db,
    filter_criteria_from_db={"file_id": "abc123"},
    azure_chat_openai=llm
)

# Run step by step
await service.filter_one_recored_from_db()
print(service.filter_record)  # Does MongoDB have the right data?

await service.load_subsectioned_text()
print(service.subsectioned_text)  # Is the text correct?

await service.invoke_llm_chain()
print(service.response_to_return)  # What did the LLM return?
```

**Step 5: Check LLM prompt and response**

Add logging to see exactly what we sent to the LLM:

```python
logger.info(f"LLM Input: {formatted_text[:500]}")
response = await chain.ainvoke(...)
logger.info(f"LLM Output: {response}")
```

Often the issue is:
- We sent empty text (subsectioning failed)
- We sent the wrong pages (page identification was off)
- LLM returned empty list (document format confusing)

**Step 6: Validate against schema**

```python
try:
    validated = Benefits(**response.model_dump())
except ValidationError as e:
    print(f"Validation error: {e}")
```

If this fails, the LLM returned invalid structure.

**Common root causes:**

1. **Subsectioning identified wrong pages**:
   - Check `benefit_page_first_auto` and `benefit_page_last_auto` in MongoDB
   - Compare to actual PDF — are those the right pages?
   - Fix: User can use manual subsectioning

2. **Header/footer removal too aggressive**:
   - Check cleaned vs raw text
   - If cleaned text is empty, our header removal broke it
   - Fix: Adjust header frequency threshold or skip header removal

3. **LLM hallucination or refusal**:
   - Sometimes GPT-4o-mini refuses to extract (says "no benefits found")
   - Check LLM response in logs
   - Fix: Adjust prompt or try different model

4. **Unusual document format**:
   - Scanned PDFs with bad OCR
   - Benefits in images, not text
   - Fix: Not much we can do, flag for manual processing

5. **MongoDB state corruption**:
   - Previous run partially failed, left bad state
   - Fix: Delete records and re-run from upload

**Prevention for next time:**

1. Add validation after each step:
```python
if not subsectioned_text:
    raise PolicyBenefitExtractionException("Subsectioned text is empty")
```

2. Add health check endpoint:
```python
@router.get("/health/{file_id}")
async def check_health(file_id: str):
    # Check all required data exists
    # Return status of each pipeline step
```

3. Save LLM inputs/outputs for every call (audit trail)

4. Add retry logic with different prompts if first attempt returns empty

The key is having visibility into every step of the pipeline."

---

### Q13: How do you handle schema changes in MongoDB with no migrations?

"Good question. Since MongoDB is schemaless, we don't have formal migrations like in SQL databases, but schema changes still need to be managed carefully.

**Current approach (manual):**

When we add a new field to the Pydantic schema:

```python
class PolicyDetails(BaseModel):
    policy_number: str
    # ... existing fields ...
    policy_region: str  # NEW FIELD
```

Old records in MongoDB won't have this field. Our code needs to handle this:

```python
# Defensive access
policy_region = record.get("policy_region", "Not Available")

# Or in Pydantic, use Optional with default
policy_region: Optional[str] = Field(default="Not Available")
```

**Handling backward compatibility:**

When reading from MongoDB:

```python
async def filter_one_recored_from_db(self):
    filter_records = await self.db.filter_records(
        collection_name="extraction_metadata",
        criteria=self.filter_criteria_from_db
    )
    self.filter_record = filter_records[-1]

    # Add default for new fields
    if "policy_region" not in self.filter_record:
        self.filter_record["policy_region"] = "Not Available"
```

**Batch update for existing records:**

If we want to backfill a new field:

```python
async def backfill_policy_region():
    # Find all records missing the new field
    records = await db.filter_records(
        "policy_details",
        {"policy_region": {"$exists": False}}
    )

    # Update each one
    for record in records:
        await db.update_one_record(
            "policy_details",
            {"policy_region": "Not Available"},
            {"_id": record["_id"]}
        )
```

**Version field pattern (recommended):**

Add a schema version field:

```python
class PolicyDetails(BaseModel):
    schema_version: int = 2  # Increment when schema changes
    policy_number: str
    # ...
```

Then in code:

```python
record = await db.filter_records(...)

if record["schema_version"] == 1:
    # Old schema, apply transformation
    record["policy_region"] = "Not Available"
elif record["schema_version"] == 2:
    # Current schema, no transformation needed
    pass
```

**Renaming fields:**

If we rename a field:

```python
# Old: policy_holder_name
# New: policy_holder

# Handle both in code
holder = record.get("policy_holder") or record.get("policy_holder_name", "Unknown")
```

Or run a one-time migration:

```python
await db.db["policy_details"].update_many(
    {"policy_holder_name": {"$exists": True}},
    {"$rename": {"policy_holder_name": "policy_holder"}}
)
```

**Removing fields:**

Just stop writing them. Old records keep the field, but it doesn't hurt anything:

```python
# Old code wrote "legacy_field"
# New code doesn't write it
# Old records still have it, but we ignore it
```

**What I'd do for production at scale:**

1. **Migration scripts folder**:
```
migrations/
├── 001_add_policy_region.py
├── 002_rename_policy_holder.py
└── 003_backfill_dates.py
```

Each script is idempotent (can run multiple times safely).

2. **Migration tracking collection**:
```python
# migrations_applied collection
{
    "migration_id": "001_add_policy_region",
    "applied_at": "2025-02-07T10:30:00",
    "status": "success"
}
```

3. **Auto-migration on startup**:
```python
async def apply_migrations(db):
    migrations = [migration_001, migration_002, migration_003]

    for migration in migrations:
        applied = await db.filter_records(
            "migrations_applied",
            {"migration_id": migration.id}
        )

        if not applied:
            await migration.run(db)
            await db.insert_record(
                "migrations_applied",
                {"migration_id": migration.id, "applied_at": datetime.now()}
            )
```

**Best practices:**

1. Always use Optional for new fields with sensible defaults
2. Never delete data without backup
3. Test migrations on dev database first
4. Make migrations idempotent (running twice doesn't break things)
5. Document schema changes in comments

MongoDB's flexibility is great for rapid development but requires discipline for production."

---

### Q14: What testing strategy do you use? Unit tests, integration tests?

"Honestly, testing is one area we haven't fully implemented yet, but I know exactly what we need. Let me talk about what I'd set up:

**Unit tests (service layer):**

Test individual services in isolation with mocked dependencies:

```python
import pytest
from unittest.mock import AsyncMock, Mock
from src.services.policy_benefit_srv import PolicyBenefitExtraction

@pytest.mark.asyncio
async def test_policy_benefit_extraction():
    # Mock database
    mock_db = AsyncMock()
    mock_db.filter_records.return_value = [{
        "file_id": "test123",
        "cleaned_text_content_path_subsectioned": "/path/to/text.json"
    }]

    # Mock LLM
    mock_llm = AsyncMock()
    mock_llm.ainvoke.return_value = Benefits(
        benefits=[
            BenefitCategory(
                benefit_header="In-Patient",
                benefit_names=[
                    BenefitNameLimit(
                        benefit_name="Hospitalization",
                        benefit_plan="PLAN-1",
                        benefit_limit="Paid in Full",
                        benefit_page=5
                    )
                ]
            )
        ]
    )

    # Test service
    service = PolicyBenefitExtraction(
        db=mock_db,
        filter_criteria_from_db={"file_id": "test123"},
        azure_chat_openai=mock_llm
    )

    result = await service.policy_benefit_extraction()

    # Assertions
    assert mock_db.filter_records.called
    assert mock_db.insert_record.called
    assert result["benefits"][0]["benefit_header"] == "In-Patient"
```

**Integration tests (API endpoints):**

Test the full API flow with a test database:

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_upload_and_extract():
    # Upload file
    with open("test_policy.pdf", "rb") as f:
        response = client.post(
            "/api/v1/upload",
            files={"file": f},
            data={"country": "USA"}
        )

    assert response.status_code == 200
    file_id = response.json()["file_id"]

    # Extract text
    response = client.get(f"/api/v1/extract-text/{file_id}")
    assert response.status_code == 200

    # Extract benefits
    response = client.get(f"/api/v1/benefit_extraction/{file_id}")
    assert response.status_code == 200
    assert "extract_benefit_details" in response.json()
```

**Fixture-based testing:**

Use pytest fixtures for common setup:

```python
@pytest.fixture
async def mock_db():
    db = AsyncMock()
    db.filter_records.return_value = [{"file_id": "test"}]
    return db

@pytest.fixture
def sample_policy_text():
    return {
        "1": "Policy Number: POL123...",
        "2": "Benefits: Hospitalization..."
    }

async def test_with_fixtures(mock_db, sample_policy_text):
    # Test uses fixtures
    ...
```

**Testing Pydantic schemas:**

```python
def test_benefit_schema_validation():
    # Valid data
    data = {
        "benefits": [{
            "benefit_header": "In-Patient",
            "benefit_names": [{
                "benefit_name": "Surgery",
                "benefit_plan": "PLAN-1",
                "benefit_page": 5
            }]
        }]
    }

    benefit = Benefits(**data)
    assert benefit.benefits[0].benefit_header == "In-Patient"

    # Invalid data (missing required field)
    with pytest.raises(ValidationError):
        Benefits(benefits=[{"benefit_header": "Test"}])
```

**LLM output testing (golden dataset):**

Create a set of known-good test cases:

```python
golden_tests = [
    {
        "input_file": "test_policy_1.pdf",
        "expected_benefits": ["Hospitalization", "Surgery", "Dental"],
        "expected_count": 15
    },
    {
        "input_file": "test_policy_2.pdf",
        "expected_benefits": ["Cancer Treatment"],
        "expected_count": 8
    }
]

@pytest.mark.parametrize("test_case", golden_tests)
async def test_extraction_accuracy(test_case):
    result = await extract_benefits(test_case["input_file"])
    extracted_names = [b["benefit_name"] for b in result["benefits"]]

    # Check all expected benefits found
    for expected in test_case["expected_benefits"]:
        assert any(expected in name for name in extracted_names)

    # Check count is reasonable
    assert len(result["benefits"]) >= test_case["expected_count"]
```

**Mocking external dependencies:**

```python
import pytest_mock

async def test_azure_openai_failure(mocker):
    # Mock LLM to raise exception
    mock_llm = mocker.patch("src.services.policy_benefit_srv.AzureChatOpenAI")
    mock_llm.ainvoke.side_effect = Exception("API timeout")

    # Test error handling
    with pytest.raises(PolicyBenefitExtractionException):
        await service.policy_benefit_extraction()
```

**Test coverage goals:**

- Unit tests: 80%+ coverage of services
- Integration tests: All happy paths
- Edge case tests: Error handling, invalid inputs
- Regression tests: Known bugs don't come back

**Running tests:**

```bash
# All tests
pytest

# With coverage
pytest --cov=src --cov-report=html

# Specific test file
pytest tests/test_policy_benefit_srv.py

# Verbose
pytest -v -s
```

**CI/CD integration:**

```yaml
# GitHub Actions
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: 3.11
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: pytest --cov=src
```

**Why we haven't done this yet:**

- Small team, focused on features first
- Manual testing has been sufficient at 5,000 docs/month
- But as we scale, automated tests become critical

If I had more time, setting up comprehensive tests would be my first priority."

---

### Q15: How do you handle Python package management and virtual environments?

"We use a standard setup with virtual environments and requirements.txt:

**Virtual environment setup:**

```bash
# Create venv
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (Linux/Mac)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

**requirements.txt structure:**

```txt
# FastAPI and web framework
fastapi==0.109.0
uvicorn==0.27.0
python-multipart==0.0.6

# LangChain and AI
langchain==0.1.6
langchain-openai==0.0.5
langchain-community==0.0.20
langchain-chroma==0.1.4

# Azure OpenAI
openai==1.10.0

# Database
motor==3.3.2
pymongo==4.6.1

# PDF processing
PyMuPDF==1.23.8
PyPDF2==3.0.1

# Excel processing
pandas==2.1.4
openpyxl==3.1.2

# Fuzzy matching
fuzzywuzzy==0.18.0
python-Levenshtein==0.25.0

# Utilities
python-dotenv==1.0.0
pydantic==2.5.3
```

**Pinning versions:**

We pin exact versions (`==`) instead of ranges (`>=`) to ensure reproducibility. If it works in dev, it'll work in production.

**Separating dev dependencies:**

We could have `requirements-dev.txt` for testing tools:

```txt
pytest==7.4.3
pytest-asyncio==0.21.1
pytest-cov==4.1.0
pytest-mock==3.12.0
black==23.12.1
flake8==6.1.0
```

**Upgrading packages:**

```bash
# Check outdated packages
pip list --outdated

# Upgrade specific package
pip install --upgrade langchain

# Update requirements.txt
pip freeze > requirements.txt
```

**Managing Python versions:**

We use Python 3.11. In production, we'd specify this:

```bash
# Check version
python --version

# Or use pyenv for version management
pyenv install 3.11.7
pyenv local 3.11.7
```

**Docker for consistent environments:**

Better than manual venv, we could containerize:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Build and run:

```bash
docker build -t policy-processing .
docker run -p 8000:8000 policy-processing
```

**Why Docker is better:**

- Same environment everywhere (dev, staging, prod)
- No "works on my machine" issues
- Easy to deploy to cloud (AWS ECS, Azure Container Instances)

**Poetry as alternative to pip:**

Could use Poetry for better dependency management:

```toml
# pyproject.toml
[tool.poetry]
name = "policy-processing"
version = "1.0.0"

[tool.poetry.dependencies]
python = "^3.11"
fastapi = "^0.109.0"
langchain = "^0.1.6"

[tool.poetry.dev-dependencies]
pytest = "^7.4.3"
```

```bash
poetry install  # Install all dependencies
poetry add pandas  # Add new package
poetry update  # Update all packages
```

**Best practices we follow:**

1. Always use virtual environment (never install globally)
2. Pin exact versions in requirements.txt
3. Document Python version required
4. Keep requirements.txt in Git
5. Regenerate requirements.txt after any install

**Best practices we should adopt:**

1. Separate dev dependencies
2. Use Docker for deployment
3. Automated dependency vulnerability scanning
4. Lock files for deterministic builds

The current setup works fine for our scale, but Docker would make deployment much cleaner."

---
