# Interview Prep: Introduction & Project Overview

## Your Self-Introductions

### Version A: Concise (60 seconds)

"Hi, I'm Nisaruddin Mohammed. I'm a Senior Software Engineer with about 7 years of experience, currently working at Solugenix within the Marsh ecosystem. My main focus right now is building AI-powered document processing systems for insurance policies.

What I'm working on is basically taking these massive, unstructured PDF policy documents and using Azure OpenAI and LangChain to automatically extract all the benefit information that used to take analysts 4 hours per document. We've brought that down to about 15 minutes with 85% accuracy. We're processing around 5,000 policies a month now.

I've built the whole backend for this using FastAPI and MongoDB, and I'm really interested in the data ingestion challenges at Marsh McLennan because that's exactly the kind of complex, high-volume pipeline work I enjoy doing."

---

### Version B: Standard (2 minutes)

"Thanks for having me. I'm Nisaruddin Mohammed, and I've been working as a Senior Software Engineer for the past 7 years, with my current role at Solugenix focused on Marsh and Mercer projects.

So basically, I started my career doing data analysis work at Wipro and Amazon, working with large datasets for fraud detection and AI training. But over time, I transitioned more into backend engineering and data pipelines. The last few years, I've been heavily focused on Python, AWS services like Glue and Lambda, and more recently, generative AI.

Right now, my main project is this insurance policy document intelligence system. The problem we're solving is pretty interesting — insurance companies get these huge PDF policy documents, sometimes 50-100 pages, and they need to extract all the benefit details, match them to their product catalog, and export everything in a specific format. Before our system, analysts were manually reading through each document, which took 4 hours per policy and was prone to errors.

What I built is essentially a multi-phase FastAPI pipeline that uses Azure OpenAI for intelligent extraction. We do RAG-based retrieval for policy metadata, then structured output extraction for benefits using LangChain, and fuzzy matching against product catalogs. The whole thing is async, uses MongoDB for state tracking, and generates Excel exports. We've processed over 5,000 policies per month, reduced processing time by 70%, and hit 85% accuracy.

The reason I'm excited about this role at Marsh McLennan is that data ingestion at scale is exactly what I've been doing, and I know you guys deal with even larger volumes and more complex data sources. I'd love to bring my experience with Python, AI, and pipeline automation to help solve those challenges."

---

### Version C: Detailed (3 minutes)

"Hi, I'm Nisaruddin Mohammed. I really appreciate the opportunity to talk today. Let me give you a bit of background on where I'm coming from.

I've been working as a software engineer for about 7 years now. I actually started in more of a data analysis role — I was at Wipro working on Google's fraud detection systems, doing a lot of SQL-based analysis, then moved to Amazon where I was helping with data validation and annotation for AI models. That's where I really got interested in how data flows through systems and how quality impacts everything downstream.

From there, I moved into more of an engineering role. I worked on financial risk analytics, building data prep pipelines for Monte Carlo simulations. Then I got into real-time log analytics at Multiplier Technologies, which is where I really started working with cloud infrastructure and Python backends.

For the past year and a half, I've been at Solugenix working on projects for the Marsh and Mercer ecosystem. My main project right now is an AI-powered document processing system for insurance policies, and honestly, this has been the most technically interesting work I've done.

Here's the problem: Insurance companies receive these massive policy documents — sometimes 50, 60, even 100 pages — and they need to extract structured benefit information from them. Things like benefit names, limits, plan types, page numbers, all of that. Analysts were doing this manually, which took about 4 hours per document, and the accuracy was only around 60% because of how tedious and error-prone it is.

What I built is basically a full end-to-end pipeline. Users upload a PDF, and then we have this 6-phase processing flow: text extraction with PyMuPDF, policy details extraction using RAG with Azure OpenAI, automatic page identification for where benefits actually are, benefit extraction with structured output via LangChain, fuzzy matching against a product catalog using fuzzywuzzy, and finally Excel export with specific HBB formatting.

The whole backend is FastAPI with async/await patterns, MongoDB for tracking workflow state, Azure OpenAI for the AI piece, and LangChain for orchestration. I've built about 10 different microservice endpoints, each handling one phase of the pipeline, and they're all idempotent so you can retry any step without breaking things.

The results have been pretty significant. We're now processing around 5,000 policies per month, we've brought processing time down from 4 hours to 15 minutes, and accuracy is up to 85%. That's saved about 200 analyst hours per month.

What really excites me about Marsh McLennan and this Senior Python Developer role is that you guys are dealing with data ingestion at a much larger scale and probably with way more complexity — different formats, real-time feeds, compliance requirements. I've built these kinds of pipelines before with PySpark and AWS Glue in a previous project, and I love the challenge of making data flow reliably through complex systems. So yeah, that's a bit about me."

---

## Project Deep Dive: Talking Points

### Project Overview (Plain English)

"So this is an AI-powered insurance document processing system. Insurance brokers and companies use it to automatically extract benefit information from policy PDFs. Before we built this, analysts were manually reading through 50-page documents and typing everything into Excel, which took 4 hours per document. Now the system does it in 15 minutes with 85% accuracy. We're processing about 5,000 policies a month."

---

### Architecture Overview: End-to-End Flow

Here's how data flows through the system:

**Phase 1: Document Upload**
- User hits POST `/api/v1/upload` with PDF file and country metadata
- `FileUpload` service (in `document_upload_srv.py`) saves file to artifacts directory with timestamp
- Creates folder structure: `actual/`, `text_extraction/`, `subsection/`, `policy_benefits/`, `hbb_transform_benefits_folder/`
- Inserts metadata into MongoDB `extraction_metadata` collection
- Returns unique `file_id` for tracking

**Phase 2: Text Extraction**
- GET `/api/v1/extract-text/{file_id}`
- `TextExtractionFromPDF` service uses PyMuPDF (fitz library) to extract text from each PDF page
- Smart header/footer removal: analyzes line frequency across all pages, removes lines that appear in >80% of pages (common headers/footers)
- Saves both raw text and cleaned text as JSON files
- Updates MongoDB with file paths

**Phase 3: Policy Details Extraction (AI/RAG)**
- GET `/api/v1/policy_details/{file_id}`
- `PolicyDetailsExtraction` service loads first 5 pages of PDF using PyPDFLoader
- Splits documents using MarkdownTextSplitter
- Creates Chroma vector store with Azure OpenAI embeddings (text-embedding-ada-002)
- Sets up MultiQueryRetriever for semantic search
- Uses RAG chain: retriever → context → ChatPromptTemplate → structured_llm
- Azure OpenAI GPT-4o-mini extracts structured output via Pydantic schema: policy_number, policy_type, policy_insurer_name, policy_holder, dates, country, currency, premium
- Inserts into `policy_details` collection

**Phase 4: Benefit Page Identification**
Two paths:
- **Auto**: GET `/api/v1/subsection_auto/{file_id}` - `SubsectionAutoIdentify` service uses GPT-4o-mini to analyze each page (skips first 2), identifies pages containing benefit tables
- **Manual**: POST `/api/v1/subsection_manual/{file_id}` - User specifies page range in request body

Creates subsectioned PDF with just benefit pages, extracts text, saves as `cleaned_text_content_subsectioned.json`

**Phase 5: Benefit Extraction (AI/Structured Output)**
- GET `/api/v1/benefit_extraction/{file_id}`
- `PolicyBenefitExtraction` service loads subsectioned clean text
- Formats with page markers: `##################################<page_number>##################################`
- Uses LangChain with structured output: `azure_chat_openai.with_structured_output(Benefits, method="function_calling")`
- Extracts nested structure: benefit_header → benefit_names[] → {benefit_name, benefit_plan, benefit_limit, benefit_limit_type, benefit_additional_limit, benefit_page}
- Inserts into `policy_benefits` collection

**Phase 6: Catalogue Matching**
- GET `/api/v1/benefit_match/{file_id}`
- `CatalougeBenefitMatching` service reads staged Excel file and product catalog
- Filters catalog: Record Type='attribute', Line Code='HGM'
- Uses fuzzywuzzy `token_sort_ratio` with 65% similarity threshold
- Removes duplicates, saves as `benefit_matched_hbb_RAW_{timestamp}.xlsx`

**Phase 7: Excel Export**
- GET `/api/v1/benefit_xlsx/{file_id}`
- `TransformBenefitJsonToXlsx` service converts JSON benefits to DataFrame
- Applies RAW → STAGE transformations: extract % from limits, remove brackets, extract digits
- Generates two Excel files with openpyxl: RAW and STAGE versions
- Custom styling: blue headers, striped rows, proper column widths
- Two sheets: POLICY DETAILS (transposed metadata) and POLICY BENEFITS (flattened table)

---

### Tech Stack Justification

**Why FastAPI over Flask/Django?**
"FastAPI was the obvious choice here because of native async/await support. We're making multiple external API calls to Azure OpenAI, MongoDB queries, and file I/O operations. With FastAPI, I can handle all of this asynchronously, which means when we're waiting for an LLM response that might take 10-20 seconds, we're not blocking the entire thread. Flask would require threading or Celery, which adds complexity. Plus FastAPI's automatic OpenAPI docs and Pydantic integration make development way faster."

**Why MongoDB over PostgreSQL?**
"MongoDB made sense for a few reasons. First, the document structure we're storing is deeply nested — benefits are organized in categories, each category has multiple benefit names, each name has multiple attributes. Storing this in a relational DB would mean like 4-5 tables with joins everywhere. In Mongo, it's just one document that mirrors our Pydantic schema.

Second, we don't need ACID transactions for this workflow. Each processing phase writes to different collections, and we're okay with eventual consistency. The schema is also evolving as we add more fields, and Mongo's flexibility makes that way easier than migrations in Postgres.

Third, we use MongoDB Atlas which handles scaling and backups for us. With Motor (async MongoDB driver), it integrates perfectly with FastAPI's async nature."

**Why Azure OpenAI?**
"Azure OpenAI over direct OpenAI because the client already has an enterprise Azure subscription with compliance and security agreements in place. We get the same GPT models but with better data privacy guarantees, Microsoft support, and integration with their existing Azure infrastructure. Also, Azure OpenAI has better rate limits and SLA for enterprise use cases."

---

### API Flow & Orchestration

The APIs are designed to be called sequentially but each one is independent:

```
upload → extract_text → policy_details ─┐
                                        ├→ benefit_extraction → benefit_match → benefit_xlsx
           (optional) ←  subsection_auto ┘
                   └→ subsection_manual
```

Key design decisions:
1. **Stateless services**: Each service reads its own state from MongoDB using `filter_criteria_from_db`. No in-memory state.
2. **Idempotent operations**: You can call any endpoint multiple times. Latest record in MongoDB always used.
3. **File-based intermediate storage**: Each phase writes JSON/Excel files to disk, stores path in MongoDB. Makes debugging easy.
4. **Dependency injection**: Database connection, AI models injected via FastAPI Depends(). Testability and clean separation.

The `extraction_metadata` collection acts as the "state machine" for the entire workflow:
- `file_status`: tracks current processing stage
- `workflow_health`: boolean flag for pipeline health
- Multiple file paths: `text_content_path`, `benefit_xlsx_file_path`, etc.

---

### Key Components I Built

**1. DatabaseConnection (`database_connection.py`)**
Motor async client for MongoDB. Handles connection pooling, inserts, filters, and updates across three collections: `extraction_metadata`, `policy_details`, `policy_benefits`. Connected in FastAPI lifespan events.

**2. FileUpload Service (`document_upload_srv.py`)**
Handles PDF uploads, creates folder structure, calculates file size, generates document short code from folder name, inserts metadata. Returns unique file_id for workflow tracking.

**3. TextExtractionFromPDF (`text_extraction_srv.py`)**
Uses PyMuPDF to extract text page by page. Implements header/footer removal by analyzing line frequency across all pages. Lines appearing in >80% of pages are considered common headers/footers and removed. Saves raw and cleaned text.

**4. PolicyDetailsExtraction (`policy_details_srv.py`)**
RAG implementation using LangChain. Loads first 5 pages (policy details usually at start), creates Chroma vector store with Azure embeddings, uses MultiQueryRetriever to generate multiple query variations, extracts structured PolicyDetails schema via GPT-4o-mini.

**5. SubsectionAutoIdentify (`sub_section_auto_identify_srv.py`)**
Iterates through all PDF pages (skips first 2), sends each page's text to GPT-4o-mini with a prompt asking if it contains benefit tables. Identifies first and last benefit page, stores in MongoDB.

**6. SubsectionManual (`sub_section_manual_srv.py`)**
User-provided page range. Uses PyPDF2 to create new PDF with only specified pages. Extracts text from subsectioned PDF, saves as `cleaned_text_content_subsectioned.json`.

**7. PolicyBenefitExtraction (`policy_benefit_srv.py`)**
Loads subsectioned text, formats with page markers. Uses LangChain's `with_structured_output()` with Benefits Pydantic schema. Extracts nested benefit structure with headers, names, limits, types. Handles optional fields gracefully.

**8. CatalougeBenefitMatching (`catalouge_benefit_match_srv.py`)**
Reads product catalog Excel, filters by Record Type and Line Code. Uses fuzzywuzzy token_sort_ratio for semantic matching. Threshold 65%. Removes duplicates while preserving order. Saves matched benefits Excel.

**9. TransformBenefitJsonToXlsx (`create_benefit_xlsx_srv.py`)**
Converts MongoDB benefits to pandas DataFrame. Applies transformations: removes %, brackets, extracts digits. Uses openpyxl for styling: blue headers (color #154C79), white font, striped rows, merged cells. Two sheets: transposed policy details and flattened benefits.

**10. Custom Exception Handling (`custom_exception.py`)**
`PolicyBenefitExtractionException` with status_code and detail. Caught in controllers, converted to HTTPException. Consistent error format across all APIs.

---

### Challenges I Faced & How I Solved Them

**Challenge 1: LLM Hallucinations for Benefit Limits**
*Problem*: GPT-4o-mini was sometimes making up benefit limits that didn't exist in the document, especially for optional fields like `benefit_additional_limit`.

*What I did*:
- Made `benefit_limit`, `benefit_limit_type`, and `benefit_additional_limit` Optional in the Pydantic schema with default None
- Updated the prompt to explicitly say "If this information is missing, just mention None"
- Added validation in the transformation layer to check for nonsensical values
- Used page markers (##########<page_number>##########) in the context so the model could reference specific pages

*Result*: Hallucination rate dropped significantly. When the model couldn't find a value, it now returns None instead of inventing one.

**Challenge 2: Header/Footer Contamination in Text Extraction**
*Problem*: PyMuPDF was extracting headers like "Policy Document - Page 5" and footers like "Copyright © 2024" on every page, which was confusing the LLM and inflating token counts.

*What I did*:
- Analyzed line frequency across all pages
- Any line appearing on >80% of pages in the exact same position was flagged as common header/footer
- Removed these lines from all pages
- Saved both raw and cleaned versions for debugging

*Result*: Cleaner text input to LLM, better extraction accuracy, and reduced token usage by about 15%.

**Challenge 3: Async MongoDB Connection Pool Exhaustion**
*Problem*: Under load, the Motor async client was running out of connections because we were creating new connections on every request.

*What I did*:
- Moved MongoDB connection to FastAPI lifespan events
- Created single AsyncIOMotorClient instance at startup
- Stored it in `app.state.mongo_wrapper`
- Injected via dependency `get_mongo_wrapper()`
- Closed connection pool gracefully at shutdown

*Result*: Connection pooling now working correctly. Can handle concurrent requests without exhausting connections.

**Challenge 4: Excel File Locking on Windows**
*Problem*: When generating Excel files with openpyxl, sometimes the file would remain locked and subsequent writes would fail. Especially in the matched benefits step.

*What I did*:
- Used context manager pattern: `with pd.ExcelWriter(path, engine='openpyxl') as writer:`
- Ensured workbook and worksheet references were inside the context
- Added proper exception handling to close resources on error
- Added timestamp-based file naming to avoid overwriting

*Result*: File locking issues eliminated. Clean resource management.

**Challenge 5: Fuzzy Matching Returning Too Many False Positives**
*Problem*: Fuzzywuzzy was matching unrelated benefits. For example, "Dental Treatment" was matching with "Mental Health Treatment" at 70% similarity.

*What I did*:
- Tried different scorers: `fuzz.ratio`, `fuzz.partial_ratio`, `fuzz.token_sort_ratio`
- Token_sort_ratio worked best because it handles word order differences
- Increased threshold from 60% to 65%
- Added duplicate removal logic
- Filtered catalog by Record Type='attribute' and Line Code='HGM' upfront

*Result*: Much more accurate matches. False positive rate dropped from ~30% to ~10%.

**Challenge 6: Token Limit Exceeded for Large Documents**
*Problem*: Some policy documents were 80+ pages, and sending all benefit pages to GPT-4o-mini was hitting the 16K token limit.

*What I did*:
- Implemented subsectioning to only process benefit pages (usually 10-20 pages)
- Added auto-identification that scans each page separately first to find benefit section
- Used page markers to maintain context about which page benefits came from
- Considered chunking strategy but didn't need it after subsectioning

*Result*: Token usage stayed well under limits. Longest document so far was 18 benefit pages, which fit comfortably.

**Challenge 7: Pydantic Validation Errors for Nested Structures**
*Problem*: The Benefits schema has 3 levels of nesting: Benefits → BenefitCategory → BenefitNameLimit. When the LLM returned slightly malformed JSON, Pydantic validation would fail with cryptic errors.

*What I did*:
- Used `with_structured_output(Benefits, method="function_calling")` which forces the model to return valid structure
- Added clear descriptions in Field() for each attribute
- Included examples in the schema definition
- Wrapped invocation in try/except with custom PolicyBenefitExtractionException

*Result*: Structure validation became much more reliable. When it does fail, we get clear error messages.

---

### HBB Export Feature: Deep Dive

**What is HBB?**
HBB stands for "Health Benefit Builder" — it's a proprietary system used by Marsh and some insurers to configure benefit packages. It has a very specific Excel template format that's used downstream for importing benefits into their systems.

**Why it was needed:**
Initially, we were just extracting benefits into a generic Excel format. But the client said, "This is great, but we can't import it into HBB because the column names are wrong, the transformations aren't applied, and we need matched catalog codes."

So I had to reverse-engineer their HBB template and build a transformation pipeline to match it exactly.

**How it works technically:**

1. **Transformation Layer** (`benefit_raw_stage_transform_srv.py`):
   - Takes extracted benefits DataFrame
   - Removes "%" from `benefit_limit` column, moves it to `benefit_limit_type`
   - Removes brackets from `benefit_additional_limit`
   - Removes unnecessary words like "limit" from type fields
   - Extracts digits from additional limits: "Maximum 90 days" → limit=90, type="days"

2. **Catalogue Matching**:
   - Loads product catalog from `product_catalogue/product_catalogue.xlsx`
   - Filters to HGM line code and attribute records
   - Fuzzy matches each extracted benefit name against catalog benefit names
   - Adds `MATCHED_BENEFIT_FROM_CATALOGUE` column with matched catalog entries

3. **Excel Formatting**:
   - Two sheets: POLICY DETAILS and POLICY BENEFITS
   - Blue headers (#154C79) with white bold text
   - Striped rows (white and light gray #F2F2F2)
   - Specific column widths and alignments
   - Merged cells for section headers
   - Two versions: RAW (original extraction) and STAGE (transformed)

**What was tricky:**

1. **Column name standardization**: HBB expects exact column names like "BENEFIT_HEADER", "BENEFIT_LIMIT_TYPE" in all caps. Had to map from our snake_case to their format.

2. **Nested structure flattening**: Our MongoDB schema has nested objects (benefit_header → benefit_names[]). Had to flatten this into a DataFrame where each row is one benefit name with the header repeated.

3. **Catalog matching accuracy**: Initial fuzzy matching was too loose (60% threshold). Some generic benefit names like "Hospitalization" were matching with dozens of catalog entries. Had to fine-tune the threshold and add deduplication.

4. **Excel styling with openpyxl**: Getting the exact color codes, making sure merged cells don't break formulas, handling column width calculations. Had to iterate with the client on the exact styling.

5. **Date and currency formatting**: HBB expects dates in specific format ("MM-DD-YYYY"), currency without symbols. Had to add these transformations.

The end result is that users get a STAGE Excel file that can be directly imported into HBB without any manual adjustments. Saves another 30 minutes per document.
