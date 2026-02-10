# Interview Prep: Gen AI & LLM Technical Questions

## Azure OpenAI Integration

### Q1: How do you integrate Azure OpenAI in your pipeline?

"So we're using the LangChain wrapper for Azure OpenAI, which makes it pretty clean. At application startup, in the FastAPI lifespan events, we initialize two models:

First is the chat model — we're using GPT-4o-mini:
```python
AzureChatOpenAI(
    deployment_name="GPT4o-Mini-Dev",
    openai_api_version="2024-07-18-preview",
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
    max_tokens=16384,
    temperature=0.1,
    top_p=0.95,
    timeout=180,
    max_retries=2
)
```

Second is the embeddings model:
```python
AzureOpenAIEmbeddings(
    deployment="text-embedding-ada-002-Dev",
    openai_api_version="2024-07-18-preview",
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    api_key=os.getenv("AZURE_OPENAI_API_KEY")
)
```

We store these as singletons in `app.state.azure_chat_openai` and `app.state.azure_embedding`, then inject them into services via FastAPI's Depends(). This way we're not creating new clients on every request.

The key thing is we set timeout to 180 seconds because some of the document processing can take a while, and max_retries to 2 for transient failures. Temperature is at 0.1 because we want consistent, deterministic extraction, not creative responses."

---

### Q2: What prompting strategies do you use for document extraction?

"We use two different prompting strategies depending on the extraction phase:

**For Policy Details (RAG-based):**
We use a retrieval-augmented approach with a structured prompt template. The prompt is something like:

```
Context: {context}
Question: {question}

Extract the following details from the insurance policy document:
- Policy number
- Policy type
- Insurer name
- Policy holder
- Start date, end date
- Country, currency, premium amount

If any information is missing, return 'Not Available'.
```

The context comes from our vector store retriever, so it's the most relevant chunks from the first 5 pages of the document. This works well because policy metadata is usually at the beginning.

**For Benefit Extraction (Structured Output):**
For benefits, we use a much more detailed extraction instruction with in-context examples. The prompt includes:

1. Clear field definitions with examples in the Pydantic schema:
```python
benefit_name: str = Field(
    description=\"\"\"The name of the benefit. (E.g - Parental Accommodation,
    Cancer Treatment). If there are subsections, extract benefit name along
    with section name (e.g - Operating Theatre (OT) - complex operation).\"\"\"
)
```

2. Instructions about page numbers: 'The page number is marked with #####<page_number>#####'

3. Handling of missing data: 'If this information is missing, just mention None'

4. Examples of what we expect:
```python
examples=[
    {\"example\": \"Operating Theatre (OT) - complex operation\"},
    {\"example\": \"Parental Accommodation\"}
]
```

The key strategy is being very explicit about what we want, giving examples, and using structured output with Pydantic so the model is forced to return the exact schema we need."

---

### Q3: How do you handle LLM hallucinations or inaccurate extractions?

"Hallucinations were a big issue early on, especially for optional fields like benefit limits. Here's what we did:

**1. Schema design:**
Made optional fields actually Optional in Pydantic with default None:
```python
benefit_limit: Optional[str] = Field(default=None, ...)
```

This way the model can return None instead of making something up.

**2. Explicit prompting:**
Added clear instructions: 'If this information is missing, just mention None. DO NOT add any info about the limit that is not explicitly stated in the document.'

**3. Structured output forcing:**
Using `with_structured_output(Benefits, method=\"function_calling\")` means the model has to return valid JSON matching our schema. It can't just ramble or return unstructured text.

**4. Page markers for grounding:**
We format the input text with page markers:
```
##################################13##################################
[page content]
##################################
```

This forces the model to reference specific pages when extracting benefits, which reduces hallucinations because it has to point to where it found the data.

**5. Post-extraction validation:**
We do some basic sanity checks:
- Benefit limits should be numeric or specific phrases like 'Paid in Full'
- Page numbers should be within the actual document page range
- If benefit_plan is missing, default to 'PLAN-1'

**6. Human-in-the-loop for edge cases:**
For low-confidence extractions (which we're not fully detecting yet but plan to), we flag them for manual review.

The combination of these techniques brought hallucination rate way down. We went from maybe 20-30% of fields being made up to less than 5%."

---

### Q4: What's your approach to chunking documents before sending to LLM?

"We actually use two different chunking strategies depending on the phase:

**For Policy Details Extraction:**
We use LangChain's `MarkdownTextSplitter` with default settings (chunk size ~1000 chars). This breaks the first 5 pages into manageable chunks that we embed and store in Chroma. The chunks are small enough to fit in the embedding model's context window but large enough to preserve semantic meaning.

We don't send all chunks to the LLM though — we use MultiQueryRetriever to generate multiple query variations like 'What is the policy number?', 'Find the policy start date', etc., and retrieve only the most relevant chunks. This keeps token usage down and gives the model focused context.

**For Benefit Extraction:**
Here's where it gets interesting — we don't actually chunk the benefits section at all. Instead, we do subsectioning at the page level.

First, we identify which pages contain benefits (either auto-detect with LLM or user specifies manually). Usually it's 10-20 pages out of a 50-page document. We extract just those pages and send the entire subsection as one context.

We format it with page markers:
```
##################################Page 10##################################
[full page content]
##################################Page 11##################################
```

This preserves the table structure across pages, which is critical because benefit tables often span multiple pages and chunking would break them.

If we ever hit token limits (which hasn't happened yet with our current documents), the plan would be to:
1. Process pages in batches of 5-10
2. Use a MapReduce pattern: extract from each batch, then merge results
3. Or use a streaming approach where we extract incrementally

But so far, subsectioning has worked well enough that we haven't needed more sophisticated chunking."

---

### Q5: How do you handle token limits?

"We've designed the system to stay well under token limits, but here's our approach:

**Input side:**
1. **Subsectioning:** Instead of sending entire 50-100 page documents, we identify just the benefit pages (usually 10-20 pages) and process only those. This is the biggest token saver.

2. **First-5-pages for policy details:** Policy metadata is almost always in the first few pages, so we only load pages 1-5 for the PolicyDetails extraction. No need to process the whole document.

3. **Header/footer removal:** We analyze line frequency and remove common headers and footers. This can save 10-15% of tokens because that stuff repeats on every page.

4. **Smart retrieval:** For RAG, we use MultiQueryRetriever which generates focused queries and retrieves only relevant chunks. We're not dumping the entire vector store into context.

**Output side:**
We use structured output, so the model returns concise JSON matching our schema. No verbose explanations or markdown formatting.

**Model selection:**
We're using GPT-4o-mini which has a 128K context window but we configured max_tokens to 16,384 for the response. This is more than enough for our use case — typical benefit extraction returns maybe 2-3K tokens.

**Monitoring:**
We're logging token usage (input + output) for each API call. So far our longest document used about 12K input tokens and 3K output tokens, well under the 128K limit.

**Fallback plan (not implemented yet):**
If we ever do hit limits, we'd:
1. Implement page batching with MapReduce
2. Or use a two-pass approach: first pass extracts benefit headers only, second pass processes each header's section separately
3. Or consider fine-tuning a smaller model that doesn't need as much context

But honestly, with subsectioning, we haven't needed any of this yet."

---

### Q6: Explain your RAG implementation — how does it work?

"Sure, so RAG is Retrieval-Augmented Generation — basically you retrieve relevant context from your documents, then send that context to the LLM along with your question. We use it specifically for Policy Details extraction.

Here's the flow:

**1. Document Loading:**
```python
loader = PyPDFLoader(file_path)
documents = loader.load()[:5]  # First 5 pages only
```

**2. Splitting:**
```python
splits = MarkdownTextSplitter().split_documents(documents)
```
This gives us chunks of ~1000 characters each.

**3. Embedding & Vector Store:**
```python
vectorstore = Chroma.from_documents(
    documents=splits,
    embedding=azure_embedding  # text-embedding-ada-002
)
```
Each chunk gets embedded into a 1536-dimensional vector, stored in Chroma (in-memory).

**4. Retriever Setup:**
```python
retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(),
    llm=azure_chat_openai
)
```
MultiQueryRetriever is cool — it takes your question and generates multiple variations of it, then retrieves chunks matching any of the variations. So if you ask 'What is the policy number?', it might also generate 'Find the policy ID', 'Locate the contract number', etc. This improves recall.

**5. RAG Chain:**
```python
rag_chain = (
    {\"context\": retriever | docs2str, \"question\": RunnablePassthrough()}
    | extract_prompt
    | structured_llm
)
```

Breaking this down:
- `retriever` fetches relevant chunks
- `docs2str` concatenates them into a single string
- That becomes the `context` variable in our prompt template
- `question` is passed through as-is
- `extract_prompt` is a ChatPromptTemplate that combines context + question
- `structured_llm` is our Azure OpenAI model with structured output

**6. Invocation:**
```python
response = await rag_chain.ainvoke(\"Extract all the details from the document.\")
```

The response is a Pydantic PolicyDetails object with all fields populated.

**Why RAG works well here:**
Policy details are scattered across the first few pages. The policy number might be on page 1, the dates on page 2, the premium on page 3. RAG retrieves all these relevant chunks and presents them to the model in one context, so it can extract everything in a single call.

**Why we don't use RAG for benefits:**
Benefits are structured tables that often span multiple pages. Chunking would break the table structure. So for benefits, we send the full subsection as one context instead of using retrieval."

---

### Q7: What LangChain components do you use and why?

"We use several LangChain components, each for a specific purpose:

**1. Document Loaders:**
- `PyPDFLoader` for loading PDF files page by page
- Gives us `Document` objects with page_content and metadata
- Why: Built-in pagination, metadata extraction, works well with the rest of LangChain

**2. Text Splitters:**
- `MarkdownTextSplitter` for splitting policy details pages
- Why: Preserves semantic structure better than character splitting

**3. Vector Stores:**
- `Chroma` for in-memory vector storage
- Why: Fast, no separate database to manage, perfect for per-request processing
- We create a new Chroma instance for each file_id, not a persistent store

**4. Embeddings:**
- `AzureOpenAIEmbeddings` wrapper for text-embedding-ada-002
- Why: Integrates with our Azure subscription, handles API calls and retries

**5. Retrievers:**
- `MultiQueryRetriever` for generating query variations
- Why: Better recall than simple similarity search, finds relevant chunks even if query phrasing differs from document phrasing

**6. Chat Models:**
- `AzureChatOpenAI` wrapper for GPT-4o-mini
- Why: Handles Azure authentication, retries, streaming, async

**7. Prompts:**
- `ChatPromptTemplate` for structured prompts with variables
- Why: Clean separation of prompts from code, easy to version and test

**8. Structured Output:**
- `.with_structured_output(schema, method=\"function_calling\")`
- Why: Forces LLM to return valid Pydantic objects, no parsing errors

**9. Chains (LCEL):**
- LangChain Expression Language for composing pipelines
- Example: `{\"context\": retriever | docs2str, \"question\": RunnablePassthrough()} | prompt | llm`
- Why: Declarative, easy to understand data flow, built-in async support

**10. Runnables:**
- `RunnableLambda` for custom processing functions
- Example: formatting our page-marked text for benefit extraction
- Why: Integrates custom logic into LangChain pipelines

**What we DON'T use:**
- LangChain Agents - don't need multi-step reasoning, our pipeline is deterministic
- Memory - each request is stateless
- Callbacks - not doing streaming responses currently
- LangSmith - not set up for tracing yet (but would be useful)

The key is we're using LangChain where it adds value (orchestration, Azure integration, structured output) but not over-engineering with features we don't need."

---

### Q8: How do you evaluate LLM output quality? What metrics?

"This is something we're still improving, honestly. Right now we have a few approaches:

**1. Manual Review (current primary method):**
- Business analysts spot-check ~10% of extractions
- They compare the generated Excel against the original PDF
- Track errors by category: missing benefit, wrong limit, wrong page number, etc.
- Overall accuracy is around 85% based on these reviews

**2. Field-level validation:**
We do programmatic checks for obvious errors:
- Page numbers should be within document page range
- Benefit limits should match certain patterns (numeric, percentage, or phrases like 'Paid in Full')
- Required fields should not be empty
- Date formats should be valid

**3. Confidence scoring (planned):**
We're planning to add a confidence score by using token log probabilities from the LLM API. If the model has low confidence in a field, flag it for review.

**4. Comparison metrics (not automated yet):**
For documents we've already processed manually, we could compute:
- **Precision:** Of the benefits we extracted, how many are correct?
- **Recall:** Of the benefits in the document, how many did we extract?
- **F1 score:** Harmonic mean of precision and recall

**5. Error categorization:**
When we find errors, we categorize them:
- Hallucination (made up data)
- Omission (missed a benefit)
- Incorrect value (wrong limit, wrong page number)
- Schema violation (wrong format)

**What I'd like to implement:**
- **Golden dataset:** Create a set of 20-30 manually annotated policy documents as ground truth
- **Automated evaluation:** Run extraction on golden dataset, compute precision/recall automatically
- **Regression testing:** Every time we change prompts or models, re-run on golden dataset
- **A/B testing:** Test prompt variations and compare accuracy
- **Human feedback loop:** Let analysts correct errors, feed corrections back into prompt engineering

The challenge is insurance documents are highly variable, so it's hard to create a one-size-fits-all evaluation metric. Some documents are super clean with nice tables, others are scanned PDFs with weird formatting. Accuracy varies a lot by document quality."

---

### Q9: How do you handle cost optimization with LLM API calls?

"Cost is definitely something we pay attention to. Here's what we're doing:

**1. Model selection:**
We use GPT-4o-mini instead of GPT-4o. Mini is way cheaper ($0.150 per million input tokens vs $5 for GPT-4o) and for structured extraction, it works just as well. We don't need the advanced reasoning of GPT-4o.

**2. Input reduction:**
- Subsectioning: Only process benefit pages, not entire 50-page documents
- First 5 pages only for policy details
- Header/footer removal to cut 10-15% of tokens
- Smart retrieval with RAG instead of sending all pages

**3. Caching (Azure side):**
Azure OpenAI caches frequently used tokens on their end, which we benefit from when processing similar documents.

**4. Single-call extraction:**
Instead of making multiple LLM calls for each field, we extract everything in one call using structured output. One call costs less than 10 separate calls.

**5. Lazy processing:**
We only call the LLM APIs when the user explicitly triggers extraction endpoints. File upload and text extraction don't use AI, so there's no cost until the user is ready.

**6. Monitoring:**
We log token usage for every API call and track costs. Current average:
- Policy details extraction: ~2K input + 500 output tokens = $0.0004 per document
- Benefit extraction: ~8K input + 2K output tokens = $0.0015 per document
- Total per document: ~$0.002

At 5,000 documents/month, we're spending about $10/month on LLM API costs. Way cheaper than the 200 analyst hours we're saving.

**7. Error handling:**
We have max_retries=2, but we don't blindly retry on every error. If it's a validation error or token limit, we don't retry because it'll just fail again.

**What we could improve:**
- Fine-tune a smaller model (though upfront cost and effort might not be worth it at our scale)
- Implement prompt caching if Azure supports it
- Use different models for different tasks (cheaper model for page identification, better model for extraction)

But honestly, at $10/month, optimization isn't urgent. The ROI is already massive compared to manual processing costs."

---

### Q10: What's the difference between using embeddings vs. direct prompting for your use case?

"Great question. We actually use both, but for different purposes:

**Embeddings (via RAG for Policy Details):**

We embed the first 5 pages of the document into vectors using text-embedding-ada-002. Then when we want to extract policy details, we retrieve the most relevant chunks based on semantic similarity.

Why use embeddings here:
- Policy details are scattered: number on page 1, dates on page 2, insurer on page 3
- Embedding-based retrieval finds all relevant sections without reading the entire 5 pages
- More token-efficient than sending all 5 pages to the LLM
- Better for finding information across multiple pages

**Direct Prompting (for Benefit Extraction):**

For benefits, we send the full subsectioned text directly to the LLM without embeddings or retrieval.

Why direct prompting here:
- Benefits are structured tables that span multiple pages
- We need to preserve the table structure: headers, rows, columns, page breaks
- Chunking/embedding would break the table relationships
- We need ALL benefits, not just the most relevant ones
- The subsection is already focused (just benefit pages, not whole document)

**The trade-off:**

Embeddings:
- Pros: Efficient retrieval, focuses on relevant content, works for sparse information
- Cons: Adds complexity, can miss context if chunking is wrong, requires vector store

Direct prompting:
- Pros: Simple, preserves structure, guarantees complete coverage
- Cons: Uses more tokens, limited by context window

**When to use which:**

Use embeddings/RAG when:
- Information is scattered across large documents
- You're doing Q&A or selective extraction
- Token efficiency is critical
- Document structure doesn't matter much

Use direct prompting when:
- You need to preserve complex structure (tables, nested lists)
- You need exhaustive extraction (all benefits, not just some)
- Context window can fit the content
- Simpler is better for maintenance

In our case, the combination works well: RAG for sparse policy metadata, direct prompting for dense benefit tables."

---

### Q11: How would you fine-tune a model for insurance document processing?

"Fine-tuning is something we've discussed but haven't done yet. If we were to do it, here's how I'd approach it:

**1. Collect training data:**
We'd need 500-1000 high-quality examples of:
- Input: Raw text from insurance policy documents
- Output: Extracted benefits in our JSON schema

Sources:
- Documents we've already processed and manually reviewed as correct
- New documents manually annotated by analysts
- Mix of document types: different insurers, countries, formats

**2. Data preparation:**
Convert to OpenAI fine-tuning format:
```json
{
  \"messages\": [
    {\"role\": \"system\", \"content\": \"Extract benefits from insurance policy\"},
    {\"role\": \"user\", \"content\": \"[full document text]\"},
    {\"role\": \"assistant\", \"content\": \"[JSON benefits]\"}
  ]
}
```

**3. Choose base model:**
Probably start with GPT-4o-mini since that's what we're using. Fine-tuning is available for GPT-4o mini on Azure.

**4. Fine-tuning process:**
- Upload training data to Azure OpenAI
- Run fine-tuning job (takes a few hours)
- Validate on hold-out test set
- Compare accuracy to base model

**5. Evaluation:**
Test fine-tuned model on 100 unseen documents:
- Measure precision/recall for benefit extraction
- Compare to GPT-4o-mini baseline
- Check for overfitting (works on training data but fails on new data)

**6. Deployment:**
If fine-tuned model outperforms baseline by >10% accuracy:
- Deploy as new deployment in Azure
- Update deployment name in config
- A/B test with subset of traffic
- Roll out fully if no issues

**Challenges:**
1. **Data quality:** Garbage in, garbage out. Need high-quality annotations.
2. **Data diversity:** Insurance documents vary wildly. Need enough variety to generalize.
3. **Cost:** Fine-tuning costs money upfront (training compute) and ongoing (inference costs)
4. **Maintenance:** As document formats change, we'd need to retrain

**When it makes sense:**
- If we're processing 50,000+ documents/month (we're at 5,000 now)
- If we need >90% accuracy (we're at 85%)
- If we want to use a cheaper model (fine-tuned GPT-3.5 might match GPT-4o-mini at lower cost)
- If we have consistent document formats

**When it doesn't:**
- Current accuracy is good enough (85% is acceptable)
- Small volume (5,000/month is manageable with prompt engineering)
- Formats keep changing (fine-tuned model would need frequent retraining)

Right now, we're getting good results with prompt engineering and structured output. If we hit a ceiling, fine-tuning would be the next lever to pull."

---

### Q12: Multi-agent orchestration — how does it work in your system?

"We don't have true multi-agent orchestration in the LangChain Agents sense, but we do have a multi-service orchestration pattern that's kind of similar:

**Current architecture (service orchestration):**

We have 10+ independent services, each responsible for one phase:
1. FileUpload service
2. TextExtraction service
3. PolicyDetails extraction service (uses LLM)
4. SubsectionAutoIdentify service (uses LLM)
5. PolicyBenefit extraction service (uses LLM)
6. CatalogueBenefitMatching service
7. ExcelGeneration service

Each service:
- Reads its own state from MongoDB
- Performs one specific task
- Writes results back to MongoDB
- Can be called independently via API endpoint

**Orchestration pattern:**

The client (or an orchestrator service, which we don't have yet) calls them in sequence:
```
POST /upload → file_id
GET /extract-text/{file_id}
GET /policy_details/{file_id}
GET /subsection_auto/{file_id}
GET /benefit_extraction/{file_id}
GET /benefit_match/{file_id}
GET /benefit_xlsx/{file_id}
```

Each step is idempotent — you can retry any step without side effects.

**Why NOT true multi-agent:**

We don't use LangChain Agents (which can decide their own actions, use tools, etc.) because:
1. Our workflow is deterministic — always the same sequence
2. No need for dynamic decision-making or replanning
3. Simpler debugging with explicit sequential calls
4. Easier to monitor and control costs

**If we were to add multi-agent:**

Potential use cases:
1. **Smart subsectioning agent:** Decides whether to use auto-detect or manual, based on document quality
2. **Validation agent:** Checks extracted benefits for errors, decides whether to re-extract with different prompts
3. **Catalogue matching agent:** Tries fuzzy matching first, falls back to semantic search if matches are low quality

We could use LangChain Agents with tools:
```python
tools = [
  StructuredTool(name=\"extract_benefits\", func=benefit_extraction),
  StructuredTool(name=\"fuzzy_match\", func=fuzzy_matching),
  StructuredTool(name=\"semantic_match\", func=semantic_matching)
]

agent = create_structured_chat_agent(llm, tools, prompt)
```

**Trade-offs:**

Multi-agent pros:
- More flexible, adaptive behavior
- Can handle edge cases better
- Self-correcting if initial approach fails

Multi-agent cons:
- Non-deterministic behavior (hard to debug)
- Higher cost (multiple LLM calls for planning)
- Harder to test and validate
- Can get stuck in loops or make bad decisions

For a production data ingestion pipeline, I prefer the explicit orchestration we have now. It's predictable, debuggable, and cost-effective. If we were building a more exploratory or interactive system, agents would make more sense."

---

### Q13: How do you handle structured output extraction from LLMs?

"Structured output is critical for our use case — we need JSON that exactly matches our database schema, not free-form text. Here's how we handle it:

**Method: Function Calling (Forced Structured Output)**

LangChain provides `with_structured_output()` method:
```python
structured_llm = azure_chat_openai.with_structured_output(
    schema=Benefits,  # Pydantic model
    method=\"function_calling\"
)
```

This uses OpenAI's function calling feature under the hood. The model doesn't just return text — it's forced to return JSON matching the Pydantic schema.

**Our Pydantic schemas:**

We have nested schemas for benefits:
```python
class BenefitNameLimit(BaseModel):
    benefit_name: str = Field(description=\"...\", examples=[...])
    benefit_plan: str
    benefit_limit: Optional[str] = None
    benefit_limit_type: Optional[str] = None
    benefit_additional_limit: Optional[str] = None
    benefit_page: int

class BenefitCategory(BaseModel):
    benefit_header: str
    benefit_names: List[BenefitNameLimit]

class Benefits(BaseModel):
    benefits: List[BenefitCategory]
```

**Why this works well:**

1. **Validation:** Pydantic validates the response automatically. If the model returns invalid JSON, we get a clear error
2. **Type safety:** We get typed objects, not raw dictionaries
3. **No parsing:** No need to write custom JSON parsing or regex
4. **Examples in schema:** The Field() descriptions and examples are passed to the model as part of the function definition
5. **Optional fields:** Model knows which fields can be None

**Chain setup:**

```python
chain = (
    RunnableLambda(self.create_message)
    | self.structured_llm
)

response = await chain.ainvoke({
    \"context\": formatted_text,
    \"user_query\": \"Analyze this insurance document...\"
})
```

The response is directly a `Benefits` Pydantic object, not text.

**Error handling:**

```python
try:
    response = await chain.ainvoke(...)
except Exception as e:
    raise PolicyBenefitExtractionException(
        status_code=422,
        detail=f\"LLM extraction failed: {str(e)}\"
    )
```

If the model can't produce valid JSON (very rare with function calling), we catch it and return a clear error.

**Database insertion:**

```python
data_to_insert = response.model_dump()  # Convert Pydantic to dict
await db.insert_record(\"policy_benefits\", data_to_insert)
```

No manual serialization needed.

**Alternative approaches we considered:**

1. **Prompting to return JSON:** Unreliable. Model sometimes adds markdown code blocks, extra text, malformed JSON
2. **JSON mode:** OpenAI has a JSON mode, but it doesn't enforce schema. You still have to validate manually
3. **Instructor library:** Another structured output library, but LangChain's built-in method works fine

**Best practices we follow:**

1. Use clear field descriptions and examples
2. Make optional fields actually Optional with defaults
3. Keep schemas relatively flat (avoid super deep nesting)
4. Test with malformed inputs to ensure validation works
5. Log validation errors for debugging

This structured output approach is honestly one of the biggest quality wins we've had. It eliminated an entire class of bugs around JSON parsing and validation."

---

### Q14: Error handling when LLM calls fail — what's your retry/fallback strategy?

"LLM calls can fail for various reasons, so we have a multi-layered error handling strategy:

**1. Client-level retries (automatic):**

We configure the Azure OpenAI client with max_retries:
```python
AzureChatOpenAI(
    max_retries=2,
    timeout=180
)
```

This handles transient failures:
- Network timeouts
- 429 rate limit errors
- 500 internal server errors

The client automatically retries with exponential backoff.

**2. Service-level exception handling:**

Every LLM call is wrapped in try/except:
```python
try:
    response = await rag_chain.ainvoke(question)
except Exception as e:
    raise PolicyBenefitExtractionException(
        status_code=422,
        detail=f\"Policy Details extraction failed: {str(e)}\"
    )
```

We catch exceptions and convert them to our custom `PolicyBenefitExtractionException` with appropriate status codes.

**3. Controller-level error propagation:**

Controllers catch our custom exceptions and return HTTP errors:
```python
try:
    result = await policy_details.policy_detail_extraction()
except PolicyBenefitExtractionException as e:
    raise HTTPException(status_code=e.status_code, detail=e.detail)
except Exception as e:
    raise HTTPException(status_code=500, detail=f\"Internal error: {str(e)}\")
```

**4. Different handling for different error types:**

- **Token limit exceeded:** Don't retry. Log error, return to user with suggestion to use manual subsectioning
- **Validation error:** Don't retry. Likely a schema issue, need to fix prompt
- **Timeout:** Already retried 2x, log and fail
- **Rate limit:** Backoff and retry (handled by client)
- **Model deployment not found:** Don't retry. Configuration error, need to fix deployment name

**5. Partial failure handling:**

If benefit extraction fails partway through (rare, but possible), we don't lose all progress:
- Text extraction is already saved to disk
- Policy details are in a separate collection
- Subsectioning is already done
- User can retry just the failed step

**6. Logging for debugging:**

Every LLM call is logged:
```python
logger.info(f\"Starting policy details extraction for file_id: {file_id}\")
logger.error(f\"Extraction failed: {str(e)}\")
```

Logs include:
- File_id for traceability
- Input token count
- Output token count
- Error messages and stack traces

**7. Fallback strategies (not fully implemented yet):**

Planned fallbacks:
- If GPT-4o-mini fails, try with simpler prompt
- If structured output fails, try with JSON mode
- If auto subsectioning fails, prompt user for manual page range
- If fuzzy matching fails, skip matching step (still get raw extraction)

**What we DON'T do:**

- Infinite retries (would waste money and time)
- Silent failures (always propagate errors to user)
- Aggressive retries on validation errors (indicates a deeper issue)

**Monitoring:**

We track error rates by type:
- LLM API failures
- Validation errors
- Timeouts

If error rate spikes, we investigate. Usually it's:
- Azure OpenAI service degradation
- Bad batch of documents (scanned PDFs, etc.)
- Schema changes we didn't account for

The key is: fail fast, fail loudly, make it easy to retry, and don't lose data."

---

### Q15: How do you version and manage prompts in production?

"Prompt management is honestly one area we could improve, but here's what we do currently:

**Current approach:**

1. **Prompts in code:**
All prompts are defined in `src/utils/prompts.py`:
```python
pol_details_extraction_instruction = \"\"\"
Extract the following details from the insurance policy document:
...
\"\"\"

benefit_extraction_instruction = \"\"\"
Analyze this insurance document and extract benefit information...
...
\"\"\"
```

2. **Version control:**
Prompts are in Git, so every change is tracked:
- Commit message describes why we changed the prompt
- Can see history of prompt evolution
- Can roll back if a new prompt makes things worse

3. **Testing changes:**
When we update a prompt:
- Test on 5-10 sample documents manually
- Compare extraction quality to previous version
- If better, commit and deploy
- If worse, revert

**Problems with this approach:**

- No A/B testing (can't compare prompts on live traffic)
- No metrics tracking per prompt version
- Hard to experiment (need to deploy to test)
- Analysts can't update prompts (code change required)

**What I'd like to implement:**

**1. Prompt versioning system:**
Store prompts in MongoDB with version numbers:
```python
{
  \"prompt_id\": \"benefit_extraction\",
  \"version\": 2,
  \"content\": \"...\",
  \"created_at\": \"2025-01-15\",
  \"active\": true
}
```

Load active prompt at runtime:
```python
prompt = await db.get_active_prompt(\"benefit_extraction\")
```

**2. Prompt templates with variables:**
Use Jinja2 or similar:
```python
template = \"\"\"
Extract {{entity_type}} from the document.
Focus on pages {{start_page}} to {{end_page}}.
\"\"\"
```

This allows customization per document type without changing the core prompt.

**3. Prompt library:**
Separate prompts by use case:
- `prompts/policy_details/basic.txt`
- `prompts/policy_details/detailed.txt`
- `prompts/benefits/standard.txt`
- `prompts/benefits/table_format.txt`

**4. A/B testing:**
Route 10% of traffic to new prompt, 90% to old:
```python
if random.random() < 0.1:
    prompt = get_prompt_version(\"benefit_extraction\", version=3)
else:
    prompt = get_prompt_version(\"benefit_extraction\", version=2)
```

Track metrics:
- Extraction accuracy
- Token usage
- Latency
- Error rate

**5. Prompt monitoring:**
Dashboard showing per-prompt metrics:
- Accuracy over time
- Token cost
- Error rate
- User feedback (if analysts rate results)

**6. Prompt registry (like model registry):**
Tool where business users can:
- View current prompts
- Propose changes
- See A/B test results
- Approve promotions to production

**Why we haven't done this yet:**

- Small team, limited time
- Current prompt quality is good enough (85% accuracy)
- Only ~2 main prompts (policy details and benefits)
- Prompt changes are infrequent (maybe once a month)

**Best practices we do follow:**

1. **Clear prompt structure:** System message, examples, instructions
2. **Version control:** All changes in Git
3. **Testing before deploy:** Manual validation on sample docs
4. **Documentation:** Comments explaining why each instruction is there

If we were managing 50+ prompts or doing rapid experimentation, I'd invest in proper prompt management tooling. For now, the simple approach works."

