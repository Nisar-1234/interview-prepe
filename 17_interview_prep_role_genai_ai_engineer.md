# ROLE-SPECIFIC: GENAI / AI ENGINEER

**Comprehensive Interview Prep for GenAI/AI Engineer Positions**

---

## 📋 What Interviewers Look For

| Area | What They Want | How to Demonstrate |
|------|----------------|-------------------|
| **LLM Expertise** | Prompt engineering, RAG, fine-tuning | Show real projects with metrics |
| **Production Experience** | Deployed AI systems at scale | Talk about monitoring, costs, failures |
| **Problem-Solving** | Handling hallucinations, latency, cost | Share specific solutions you built |
| **MLOps** | Model versioning, A/B testing, monitoring | Explain your deployment pipeline |
| **Business Impact** | ROI, time savings, accuracy improvements | Use numbers (85% accuracy, $10K saved) |

---

## Q1: Walk me through your GenAI project end-to-end

**Answer Framework (STAR + Technical Depth):**

**My Answer:**

> "I built an AI-powered insurance policy processing system that extracts benefits from PDF documents using Azure OpenAI and LangChain. Let me walk you through the architecture and key decisions.

**Architecture Overview:**

```
Upload PDF → Text Extraction → RAG Lookup → Subsection Split →
Benefit Extraction (LLM) → Catalog Matching (Fuzzy) → MongoDB Storage
```

**Key Technical Decisions:**

1. **Why Azure OpenAI instead of OpenAI:**
   - Enterprise compliance (SOC 2, HIPAA)
   - Data residency (data stays in Azure)
   - Predictable pricing

2. **Why RAG instead of fine-tuning:**
   - Dynamic knowledge updates (add new examples without retraining)
   - Cost: $10/month vs $5,000 per model update
   - Faster iteration (hours vs weeks)

3. **Why Chroma for vector store:**
   - Easy local development (no cloud setup)
   - Good enough for 10K documents
   - Can migrate to Pinecone if we hit 100K+ documents

**Prompt Engineering Example:**

```python
EXTRACTION_PROMPT = """
You are extracting benefits from an insurance policy.

Context from similar policies:
{rag_context}

Policy section:
{section_text}

Extract benefits in this JSON format:
{{
    "benefit_type": "Life Insurance" | "Dental" | "Vision" | ...,
    "coverage_amount": "$100,000" or null if not specified,
    "waiting_period": "30 days" or null,
    "page_number": <page where info was found>
}}

CRITICAL:
- Only extract what's explicitly stated
- If unsure, set field to null
- MUST include page_number for citation
"""
```

**Handling Hallucinations:**

- Problem: LLM inventing coverage amounts
- Solution 1: Made fields Optional (Pydantic)
- Solution 2: Required page citations
- Solution 3: Validation against reasonable ranges
- Result: Hallucination rate 42% → 8%

**Scale & Performance:**

- **Volume:** 5,000 policies/month
- **Latency:** 1.5 minutes per policy (down from 4 hours manual)
- **Accuracy:** 85% (up from 60% manual)
- **Cost:** $10/month in LLM API calls

**Challenges Solved:**

1. **Long documents (500+ pages):**
   - Chunked into subsections
   - Processed in parallel with `asyncio.gather()`
   - Result: 70% faster

2. **Fuzzy benefit matching:**
   - Used fuzzywuzzy with 65% threshold
   - Mapped "Life Ins" → "Life Insurance" automatically

3. **Production monitoring:**
   - Logged every LLM call (prompt, response, latency, cost)
   - Dashboard showing success rate, avg latency
   - Alerts if accuracy drops below 80%

**Business Impact:**

- Freed 200+ analyst hours/month
- Avoided hiring 5 additional analysts ($500K/year)
- Processing speed: 70% faster"

---

## Q2: How do you prevent LLM hallucinations in production?

**Answer (Multi-Layer Defense):**

### Layer 1: Structured Output (Force Schema)

```python
from pydantic import BaseModel, Field
from typing import Optional

class BenefitExtraction(BaseModel):
    benefit_type: str = Field(..., description="Type: Life, Dental, Vision, etc.")
    coverage_amount: Optional[str] = Field(None)  # Optional, not required
    waiting_period: Optional[str] = Field(None)
    page_number: int = Field(..., ge=1, description="Page where found")

# LLM MUST return this format
llm_with_structure = llm.with_structured_output(BenefitExtraction)
```

**Why this works:**
- LLM can't hallucinate format (forced schema)
- Optional fields allow "I don't know" (instead of inventing)
- page_number forces citation

---

### Layer 2: Few-Shot Prompting

```python
PROMPT_WITH_EXAMPLES = """
Extract benefits from policy text.

Examples:

Input: "Life insurance coverage: $100,000. Effective immediately."
Output: {{"benefit_type": "Life Insurance", "coverage_amount": "$100,000", "waiting_period": null, "page_number": 3}}

Input: "Dental coverage available after 6-month waiting period."
Output: {{"benefit_type": "Dental", "coverage_amount": null, "waiting_period": "6 months", "page_number": 5}}

Input: "This section describes eligibility requirements."
Output: null  (no benefits found)

Now extract from:
{policy_text}
"""
```

**Why this works:** Shows LLM what good output looks like

---

### Layer 3: Grounding with RAG

```python
# Retrieve similar examples
similar_policies = vectorstore.similarity_search(
    query=policy_text,
    k=3
)

# Add to prompt as grounding
prompt = f"""
Based on these similar policies:
{similar_policies}

Extract benefits from:
{policy_text}
"""
```

**Why this works:** LLM has concrete examples to reference

---

### Layer 4: Validation Layer

```python
def validate_extraction(extraction: BenefitExtraction, policy_text: str) -> bool:
    """Validate LLM output against source."""

    # Check 1: Page number exists
    if extraction.page_number > total_pages:
        raise ValueError("Invalid page number")

    # Check 2: Coverage amount is reasonable
    if extraction.coverage_amount:
        amount = extract_number(extraction.coverage_amount)
        if amount > 10_000_000:  # $10M cap
            logger.warning(f"Suspiciously high coverage: {amount}")

    # Check 3: Benefit type is in catalog
    valid_types = ["Life Insurance", "Dental", "Vision", "Disability"]
    if extraction.benefit_type not in valid_types:
        raise ValueError(f"Unknown benefit type: {extraction.benefit_type}")

    return True
```

---

### Layer 5: Human-in-the-Loop for High-Value

```python
def extract_with_confidence(policy_id: str) -> dict:
    """Extract with confidence scoring."""

    extraction = llm_extract(policy_id)

    # Calculate confidence score
    confidence = calculate_confidence(extraction)

    if confidence < 0.7:
        # Low confidence - flag for human review
        send_to_review_queue(policy_id, extraction, confidence)
        return {"status": "pending_review", "confidence": confidence}

    return {"status": "completed", "extraction": extraction}
```

---

## Q3: How do you optimize LLM costs in production?

**Answer (6 Strategies):**

### Strategy 1: Prompt Compression

```python
# ❌ EXPENSIVE: Long prompt
prompt = f"""
You are an AI assistant that extracts benefits from insurance policy documents.
Your task is to carefully read the following policy text and identify all benefits.
For each benefit, extract the type, coverage amount, waiting period, and page number.
Be thorough and accurate. Do not make up information.

Policy text (15,000 characters):
{full_policy_text}

Please extract all benefits.
"""
# Cost: ~4,000 tokens

# ✅ CHEAPER: Compressed prompt
prompt = f"""Extract benefits:
{full_policy_text}

Format: {{"type":"...", "coverage":"...", "page":...}}
"""
# Cost: ~2,000 tokens (50% savings)
```

---

### Strategy 2: Caching Repeated Calls

```python
import hashlib
import redis

redis_client = redis.Redis()

def llm_extract_cached(text: str) -> dict:
    """Cache LLM responses."""

    # Hash input
    text_hash = hashlib.sha256(text.encode()).hexdigest()

    # Check cache
    cached = redis_client.get(f"llm:{text_hash}")
    if cached:
        return json.loads(cached)

    # Cache miss - call LLM
    result = llm.generate(text)

    # Store in cache (30 days)
    redis_client.setex(
        f"llm:{text_hash}",
        30 * 24 * 60 * 60,
        json.dumps(result)
    )

    return result

# Savings: 100% on cache hits (duplicate policies)
```

---

### Strategy 3: Two-Tier Model Strategy

```python
# Use GPT-3.5 for filtering, GPT-4 for extraction

# Stage 1: Cheap filter (GPT-3.5)
is_relevant = gpt35.generate(f"Does this page have benefit info? Yes/No:\n{page}")

if "yes" in is_relevant.lower():
    # Stage 2: Expensive extraction (GPT-4)
    extraction = gpt4.generate(f"Extract benefits:\n{page}")

# Cost without filtering: 100 pages × $0.03 (GPT-4) = $3.00
# Cost with filtering: (100 × $0.002 GPT-3.5) + (20 × $0.03 GPT-4) = $0.80
# Savings: 73%
```

---

### Strategy 4: Batch API (For Non-Urgent)

```python
# Use OpenAI Batch API (50% cheaper)
# Trade-off: Results in 24 hours instead of real-time

import openai

# Create batch job
batch_job = openai.batches.create(
    input_file_id=file_id,  # JSONL file with requests
    endpoint="/v1/chat/completions",
    completion_window="24h"
)

# Check status later
status = openai.batches.retrieve(batch_job.id)

if status.status == "completed":
    results = openai.batches.retrieve_results(batch_job.id)

# Cost: 50% cheaper than real-time API
```

---

### Strategy 5: Smart Chunking

```python
# ❌ EXPENSIVE: Send entire 50-page policy
response = llm.generate(f"Extract benefits from:\n{entire_policy}")
# Cost: 15,000 tokens input

# ✅ CHEAPER: Only send relevant sections
benefit_sections = detect_benefit_sections(policy_text)  # Returns 5 pages
response = llm.generate(f"Extract benefits from:\n{benefit_sections}")
# Cost: 3,000 tokens input (80% savings)
```

---

### Strategy 6: Model Selection

```python
# Choose model based on complexity

def get_model_for_policy(policy: Policy) -> str:
    """Select cheapest model that can handle policy."""

    if policy.pages < 10 and policy.format == "standard":
        return "gpt-3.5-turbo"  # $0.002/1K tokens

    elif policy.pages < 50:
        return "gpt-4"  # $0.03/1K tokens

    else:  # Complex, long policy
        return "claude-opus-4.5"  # $0.015/1K tokens, 200K context

# Savings: Use cheapest model that works
```

---

### Cost Tracking Dashboard

```python
# Track costs per policy
class LLMCostTracker:
    def track_call(self, model: str, input_tokens: int, output_tokens: int):
        cost = calculate_cost(model, input_tokens, output_tokens)

        # Store in database
        db.insert({
            "model": model,
            "input_tokens": input_tokens,
            "output_tokens": output_tokens,
            "cost": cost,
            "timestamp": datetime.now()
        })

# Dashboard queries
total_cost_today = db.query("SELECT SUM(cost) FROM llm_calls WHERE date = today")
cost_per_policy = db.query("SELECT AVG(cost) FROM llm_calls GROUP BY policy_id")
most_expensive_model = db.query("SELECT model, SUM(cost) FROM llm_calls GROUP BY model")
```

---

## Q4: How would you implement A/B testing for different prompts?

**Answer:**

```python
# app/llm/ab_testing.py
import random
from enum import Enum

class PromptVariant(str, Enum):
    CONTROL = "control"  # Original prompt
    VARIANT_A = "variant_a"  # Shorter prompt
    VARIANT_B = "variant_b"  # With examples

PROMPTS = {
    PromptVariant.CONTROL: """
    Extract benefits from this policy:
    {text}
    """,

    PromptVariant.VARIANT_A: """
    Extract benefits: {text}
    """,

    PromptVariant.VARIANT_B: """
    Examples of benefits: Life Insurance, Dental, Vision

    Extract benefits: {text}
    """
}

class ABTestConfig:
    """A/B test configuration."""

    CONTROL_TRAFFIC = 0.5  # 50% control
    VARIANT_A_TRAFFIC = 0.25  # 25% variant A
    VARIANT_B_TRAFFIC = 0.25  # 25% variant B

def get_prompt_variant(user_id: str) -> PromptVariant:
    """Assign user to variant (consistent hashing)."""

    # Consistent assignment (same user always gets same variant)
    hash_value = int(hashlib.sha256(user_id.encode()).hexdigest(), 16)
    bucket = hash_value % 100  # 0-99

    if bucket < 50:
        return PromptVariant.CONTROL
    elif bucket < 75:
        return PromptVariant.VARIANT_A
    else:
        return PromptVariant.VARIANT_B


def extract_with_ab_test(policy_id: str, user_id: str) -> dict:
    """Extract benefits with A/B testing."""

    # Assign variant
    variant = get_prompt_variant(user_id)

    # Get prompt
    prompt_template = PROMPTS[variant]
    prompt = prompt_template.format(text=policy_text)

    # Call LLM
    start_time = time.time()
    result = llm.generate(prompt)
    latency = time.time() - start_time

    # Log metrics
    log_ab_test_result({
        "policy_id": policy_id,
        "user_id": user_id,
        "variant": variant,
        "latency": latency,
        "tokens_used": count_tokens(prompt + result),
        "timestamp": datetime.now()
    })

    return result


# Analysis query
def analyze_ab_test():
    """Analyze A/B test results."""

    results = db.query("""
        SELECT
            variant,
            COUNT(*) as total_requests,
            AVG(latency) as avg_latency,
            AVG(tokens_used) as avg_tokens,
            AVG(accuracy) as avg_accuracy
        FROM ab_test_results
        WHERE timestamp > NOW() - INTERVAL '7 days'
        GROUP BY variant
    """)

    print(results)
    # variant     | total | avg_latency | avg_tokens | avg_accuracy
    # control     | 5000  | 2.5s        | 1500       | 0.85
    # variant_a   | 2500  | 2.0s        | 1000       | 0.82
    # variant_b   | 2500  | 2.8s        | 1800       | 0.88

    # Decision: Variant B has best accuracy (0.88), use it!
```

---

## Q5: How do you monitor LLM applications in production?

**Answer:**

### Key Metrics to Track

```python
# app/monitoring/llm_metrics.py
from dataclasses import dataclass
from datetime import datetime

@dataclass
class LLMCallMetrics:
    """Metrics for each LLM call."""

    request_id: str
    model: str
    prompt_tokens: int
    completion_tokens: int
    latency_ms: float
    cost_usd: float
    user_id: str
    endpoint: str
    timestamp: datetime

    # Quality metrics
    hallucination_detected: bool
    validation_passed: bool
    user_feedback: Optional[str]  # thumbs up/down


class LLMMonitor:
    """Monitor LLM performance."""

    def log_call(self, metrics: LLMCallMetrics):
        """Log LLM call metrics."""

        # Store in database
        db.insert("llm_calls", metrics)

        # Real-time metrics (Prometheus)
        prometheus_metrics.llm_calls_total.labels(
            model=metrics.model,
            endpoint=metrics.endpoint
        ).inc()

        prometheus_metrics.llm_latency.labels(
            model=metrics.model
        ).observe(metrics.latency_ms)

        prometheus_metrics.llm_cost.labels(
            model=metrics.model
        ).inc(metrics.cost_usd)


    def check_alerts(self, metrics: LLMCallMetrics):
        """Check for alert conditions."""

        # Alert 1: High latency
        if metrics.latency_ms > 10000:  # 10 seconds
            send_alert("LLM latency high", metrics)

        # Alert 2: High cost
        if metrics.cost_usd > 1.0:  # $1 per call
            send_alert("LLM cost spike", metrics)

        # Alert 3: Validation failures
        if not metrics.validation_passed:
            send_alert("LLM validation failed", metrics)
```

---

### Dashboard Metrics

**1. Performance Metrics:**

```python
# app/monitoring/dashboard.py
def get_performance_metrics():
    return {
        "avg_latency_24h": db.query("SELECT AVG(latency_ms) FROM llm_calls WHERE timestamp > NOW() - INTERVAL '24 hours'"),
        "p95_latency_24h": db.query("SELECT PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY latency_ms) FROM llm_calls WHERE timestamp > NOW() - INTERVAL '24 hours'"),
        "success_rate_24h": db.query("SELECT AVG(CASE WHEN validation_passed THEN 1 ELSE 0 END) FROM llm_calls WHERE timestamp > NOW() - INTERVAL '24 hours'")
    }
```

**2. Cost Metrics:**

```python
def get_cost_metrics():
    return {
        "total_cost_today": db.query("SELECT SUM(cost_usd) FROM llm_calls WHERE DATE(timestamp) = CURRENT_DATE"),
        "cost_per_user": db.query("SELECT user_id, SUM(cost_usd) FROM llm_calls WHERE DATE(timestamp) = CURRENT_DATE GROUP BY user_id"),
        "cost_by_model": db.query("SELECT model, SUM(cost_usd) FROM llm_calls WHERE DATE(timestamp) = CURRENT_DATE GROUP BY model")
    }
```

**3. Quality Metrics:**

```python
def get_quality_metrics():
    return {
        "hallucination_rate": db.query("SELECT AVG(CASE WHEN hallucination_detected THEN 1 ELSE 0 END) FROM llm_calls WHERE timestamp > NOW() - INTERVAL '24 hours'"),
        "user_satisfaction": db.query("SELECT AVG(CASE WHEN user_feedback = 'positive' THEN 1 ELSE 0 END) FROM llm_calls WHERE user_feedback IS NOT NULL"),
        "validation_failure_rate": db.query("SELECT AVG(CASE WHEN validation_passed THEN 0 ELSE 1 END) FROM llm_calls WHERE timestamp > NOW() - INTERVAL '24 hours'")
    }
```

---

### Tools I Use

| Tool | Purpose | Metrics |
|------|---------|---------|
| **LangSmith** | LLM trace debugging | Prompts, responses, chains |
| **Prometheus** | Real-time metrics | Latency, throughput, errors |
| **Grafana** | Visualization | Dashboards |
| **DataDog** | APM | End-to-end tracing |
| **WhyLabs** | LLM monitoring | Drift detection, hallucinations |

---

## Q6: Explain RAG architecture and when to use it vs fine-tuning

**Answer:**

### RAG (Retrieval-Augmented Generation)

**Simple explanation:** Give LLM relevant documents before asking question

```
Question: "What is the dental coverage?"
    ↓
Retrieve relevant docs from vector DB
    ↓
Prompt: "Based on these docs: {docs}, answer: {question}"
    ↓
LLM generates answer grounded in docs
```

**Implementation:**

```python
# app/rag/rag_system.py
from langchain.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain.chains import RetrievalQA

class RAGSystem:
    def __init__(self):
        self.embeddings = OpenAIEmbeddings()
        self.vectorstore = Chroma(embedding_function=self.embeddings)
        self.llm = ChatOpenAI(model="gpt-4")

        self.qa_chain = RetrievalQA.from_chain_type(
            llm=self.llm,
            retriever=self.vectorstore.as_retriever(k=3),  # Top 3 docs
            return_source_documents=True
        )

    def add_documents(self, documents: List[str]):
        """Add documents to vector store."""
        self.vectorstore.add_texts(documents)

    def query(self, question: str) -> dict:
        """Query RAG system."""
        result = self.qa_chain.invoke({"query": question})

        return {
            "answer": result['result'],
            "sources": [doc.page_content for doc in result['source_documents']]
        }


# Usage
rag = RAGSystem()

# Add policy documents
rag.add_documents([
    "Life insurance coverage: $100,000",
    "Dental coverage: preventive and restorative",
    "Vision coverage: annual eye exam"
])

# Query
result = rag.query("What is the dental coverage?")
print(result)
# {
#   "answer": "Dental coverage includes preventive and restorative services.",
#   "sources": ["Dental coverage: preventive and restorative"]
# }
```

---

### Fine-Tuning

**Simple explanation:** Train model on your specific data

```
Your data: 10,000 policy extractions
    ↓
Fine-tune GPT-4 on your data
    ↓
Get specialized model
```

**Implementation:**

```python
# Fine-tuning with OpenAI
import openai

# Prepare training data (JSONL format)
training_data = [
    {"messages": [
        {"role": "user", "content": "Extract benefits: Life insurance coverage $100K"},
        {"role": "assistant", "content": '{"type": "Life", "coverage": "$100K"}'}
    ]},
    # ... 10,000 examples
]

# Upload training file
file = openai.files.create(
    file=open("training_data.jsonl", "rb"),
    purpose="fine-tune"
)

# Create fine-tuning job
job = openai.fine_tuning.jobs.create(
    training_file=file.id,
    model="gpt-4o-mini-2024-07-18"
)

# Wait for completion (hours to days)
status = openai.fine_tuning.jobs.retrieve(job.id)

# Use fine-tuned model
response = openai.chat.completions.create(
    model=status.fine_tuned_model,  # "ft:gpt-4o-mini:..."
    messages=[{"role": "user", "content": "Extract benefits: ..."}]
)
```

---

### RAG vs Fine-Tuning Comparison

| Aspect | RAG | Fine-Tuning |
|--------|-----|-------------|
| **Cost** | Low ($10/month) | High ($5,000+ per model) |
| **Speed** | Slow (retrieval overhead) | Fast (no retrieval) |
| **Data needed** | 100s of examples | 10,000+ examples |
| **Update frequency** | Real-time (add to vector DB) | Weeks (retrain model) |
| **Explainability** | High (see source docs) | Low (black box) |
| **Accuracy** | 85-90% | 90-95% |
| **Context limit** | Large (200K tokens) | Small (4-8K tokens) |

---

### When to Use RAG

✅ **Use RAG when:**
- Knowledge changes frequently (policies updated monthly)
- Need to cite sources (explainability)
- Have limited training data (<1,000 examples)
- Want fast iteration (add docs, no retraining)
- Documents are long (50+ pages)

**My use case:** Insurance policies change quarterly. RAG lets me add new policies without retraining.

---

### When to Use Fine-Tuning

✅ **Use Fine-Tuning when:**
- Knowledge is stable (doesn't change)
- Need consistent style/format
- Have lots of training data (10,000+ examples)
- Latency is critical (no retrieval overhead)
- Task is narrow (not general Q&A)

**Example:** Customer support bot with fixed responses → fine-tune

---

### Hybrid Approach (Best of Both)

```python
# Use fine-tuned model + RAG
class HybridSystem:
    def __init__(self):
        self.fine_tuned_llm = ChatOpenAI(model="ft:gpt-4:my-model")
        self.vectorstore = Chroma()

    def query(self, question: str) -> str:
        # Step 1: Retrieve relevant docs (RAG)
        docs = self.vectorstore.similarity_search(question, k=3)

        # Step 2: Use fine-tuned model (specialized)
        response = self.fine_tuned_llm.invoke(
            f"Based on: {docs}\n\nAnswer: {question}"
        )

        return response
```

**Benefits:**
- Fine-tuned model understands domain-specific patterns
- RAG provides up-to-date context
- Best of both worlds ✅

---

*(More role-specific questions continued in next file...)*
