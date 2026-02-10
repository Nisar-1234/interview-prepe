# GenAI & AGENTS INTERVIEW PREP

**Comprehensive Guide for AI/LLM Agent Questions**

---

## Q1: If required to switch to Angular or React and deliver end-to-end in 4–5 days, what will be your learning approach?

**Answer:**

As a backend engineer being asked to deliver frontend in 5 days, I'd use a **project-based crash course approach**. Let me walk you through exactly how I'd do this.

### Day 1: Fundamentals Blitz (6-8 hours)

**Morning (4 hours): Core concepts**

```bash
# 1. Pick React (easier for backend devs, similar to Python with JSX)
# Skip Angular - steeper learning curve

# Hour 1-2: Official React tutorial
https://react.dev/learn

# Focus on:
- Components (like Python classes)
- Props (function arguments)
- State (like instance variables)
- Hooks (useState, useEffect)

# Hour 3-4: Build tiny project (Todo app)
npx create-react-app my-first-app
```

**Example: First component (relates to Python)**

```jsx
// React component (similar to Python class)
function PolicyList({ policies }) {  // Props = function arguments
  const [filter, setFilter] = useState('');  // State = instance variable

  // Like Python list comprehension
  const filtered = policies.filter(p => p.name.includes(filter));

  return (
    <div>
      <input
        value={filter}
        onChange={(e) => setFilter(e.target.value)}  // Like event handler
      />
      {filtered.map(policy => (  // Like: [<PolicyCard /> for policy in filtered]
        <PolicyCard key={policy.id} policy={policy} />
      ))}
    </div>
  );
}
```

**Afternoon (2-3 hours): API integration**

```jsx
// Fetch data from backend (like requests.get in Python)
function PolicyDashboard() {
  const [policies, setPolicies] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    // Runs on mount (like __init__)
    fetch('https://api.myapp.com/policies')
      .then(res => res.json())
      .then(data => {
        setPolicies(data);
        setLoading(false);
      });
  }, []);  // Empty array = run once

  if (loading) return <div>Loading...</div>;

  return <PolicyList policies={policies} />;
}
```

**Key insight as backend dev:**
> "React is just UI = f(state). Given the same state, you get the same UI. It's like a pure function—exactly how I think about Python code."

---

### Day 2: Build Real Features (8 hours)

**Clone a reference project similar to mine:**

```bash
# Find open-source project similar to my needs
# Example: Admin dashboard with API integration
git clone https://github.com/admin-dashboard-react
cd admin-dashboard-react
npm install
npm start

# Study the structure:
src/
  components/    # Reusable UI pieces
  pages/        # Full pages
  services/     # API calls (like my Python services)
  hooks/        # Custom reusable logic
```

**Build 3 core features I need:**

**Feature 1: Policy upload form**

```jsx
// components/PolicyUploadForm.jsx
import { useState } from 'react';
import axios from 'axios';

function PolicyUploadForm() {
  const [file, setFile] = useState(null);
  const [uploading, setUploading] = useState(false);
  const [error, setError] = useState(null);

  const handleUpload = async () => {
    setUploading(true);
    setError(null);

    const formData = new FormData();
    formData.append('file', file);

    try {
      const response = await axios.post('/api/v1/policies/upload', formData);
      alert(`Policy uploaded! ID: ${response.data.policy_id}`);
    } catch (err) {
      setError(err.message);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        onChange={(e) => setFile(e.target.files[0])}
      />
      <button onClick={handleUpload} disabled={!file || uploading}>
        {uploading ? 'Uploading...' : 'Upload Policy'}
      </button>
      {error && <div style={{color: 'red'}}>{error}</div>}
    </div>
  );
}
```

**Feature 2: Policy list with filters**

```jsx
// pages/PoliciesList.jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function PoliciesList() {
  const [policies, setPolicies] = useState([]);
  const [status, setStatus] = useState('all');

  useEffect(() => {
    fetchPolicies();
  }, [status]);  // Re-fetch when status changes

  const fetchPolicies = async () => {
    const params = status !== 'all' ? { status } : {};
    const response = await axios.get('/api/v1/policies', { params });
    setPolicies(response.data);
  };

  return (
    <div>
      <select value={status} onChange={(e) => setStatus(e.target.value)}>
        <option value="all">All</option>
        <option value="pending">Pending</option>
        <option value="completed">Completed</option>
      </select>

      <table>
        <thead>
          <tr><th>ID</th><th>Name</th><th>Status</th></tr>
        </thead>
        <tbody>
          {policies.map(policy => (
            <tr key={policy.id}>
              <td>{policy.id}</td>
              <td>{policy.name}</td>
              <td>{policy.status}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

**Feature 3: Policy detail view**

```jsx
// pages/PolicyDetail.jsx
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import axios from 'axios';

function PolicyDetail() {
  const { id } = useParams();  // Get ID from URL
  const [policy, setPolicy] = useState(null);

  useEffect(() => {
    axios.get(`/api/v1/policies/${id}`)
      .then(res => setPolicy(res.data));
  }, [id]);

  if (!policy) return <div>Loading...</div>;

  return (
    <div>
      <h1>{policy.name}</h1>
      <p>Status: {policy.status}</p>
      <h2>Extracted Benefits:</h2>
      <ul>
        {policy.benefits.map((benefit, idx) => (
          <li key={idx}>{benefit.benefit_type}: {benefit.coverage}</li>
        ))}
      </ul>
    </div>
  );
}
```

---

### Day 3: Styling & Polish (6 hours)

**Use a component library (don't write CSS from scratch):**

```bash
# Install Material-UI (most popular)
npm install @mui/material @emotion/react @emotion/styled

# Or Tailwind CSS (utility-first)
npm install -D tailwindcss
npx tailwindcss init
```

**Example with Material-UI:**

```jsx
import { Button, TextField, Card, CardContent } from '@mui/material';
import CloudUploadIcon from '@mui/icons-material/CloudUpload';

function PolicyUploadForm() {
  const [file, setFile] = useState(null);

  return (
    <Card>
      <CardContent>
        <TextField
          type="file"
          onChange={(e) => setFile(e.target.files[0])}
          fullWidth
          margin="normal"
        />
        <Button
          variant="contained"
          startIcon={<CloudUploadIcon />}
          disabled={!file}
        >
          Upload Policy
        </Button>
      </CardContent>
    </Card>
  );
}
```

**Why this works:** Pre-built components look professional without CSS expertise.

---

### Day 4: Integration & Testing (8 hours)

**Connect to my real backend:**

```jsx
// services/api.js (centralized API calls)
import axios from 'axios';

const API_BASE = process.env.REACT_APP_API_URL || 'http://localhost:8000';

const api = axios.create({
  baseURL: API_BASE,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Add auth token to all requests
api.interceptors.request.use(config => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

export const policyAPI = {
  upload: (file) => {
    const formData = new FormData();
    formData.append('file', file);
    return api.post('/v1/policies/upload', formData);
  },
  list: (params) => api.get('/v1/policies', { params }),
  get: (id) => api.get(`/v1/policies/${id}`),
  extract: (id) => api.post(`/v1/policies/${id}/extract`)
};
```

**Manual testing checklist:**

```markdown
## Day 4 Testing Checklist

- [ ] Upload policy file → Check network tab for POST /v1/policies/upload
- [ ] List policies → Verify data displays correctly
- [ ] Filter by status → URL params sent correctly
- [ ] View policy detail → Benefits render properly
- [ ] Error handling → Show error message when API fails
- [ ] Loading states → Spinners show during API calls
- [ ] Authentication → Redirect to login if 401
- [ ] Mobile responsive → Test on phone screen size
```

---

### Day 5: Deployment & Documentation (4 hours)

**Build for production:**

```bash
# Build optimized production bundle
npm run build

# Output: build/ folder with minified JS/CSS

# Deploy to S3 + CloudFront (or Vercel/Netlify)
aws s3 sync build/ s3://my-app-frontend/
aws cloudfront create-invalidation --distribution-id E123 --paths "/*"
```

**Create quick README:**

```markdown
# Policy Processing Frontend

## Quick Start
\`\`\`bash
npm install
npm start  # Runs on http://localhost:3000
\`\`\`

## Environment Variables
\`\`\`
REACT_APP_API_URL=https://api.myapp.com
\`\`\`

## Build
\`\`\`bash
npm run build  # Creates optimized production build
\`\`\`

## Architecture
- React 18 with Hooks
- Material-UI for components
- Axios for API calls
- React Router for navigation
```

---

### My Learning Resources (Time-Optimized)

**Don't waste time on:**
- ❌ Deep Redux (use useState/useContext)
- ❌ Class components (only hooks)
- ❌ Advanced patterns (HOCs, render props)

**Focus on:**
- ✅ Official React docs (best resource)
- ✅ Copy-paste from working examples
- ✅ Material-UI docs (component examples)
- ✅ ChatGPT for "how do I do X in React?"

---

### How to Articulate This in Interview

**Question:** "You're primarily backend. How would you handle a frontend task?"

**Answer:**
> "I'd take a pragmatic, project-based approach. Day 1, I'd crash-course React fundamentals—as a Python developer, I relate to React's component model like classes, and props like function arguments.
>
> Day 2, I'd clone a reference project similar to my needs and adapt it. I'm not trying to become a frontend expert—I'm delivering a working product. I'd use a component library like Material-UI so I don't need deep CSS knowledge.
>
> By Day 3, I'd have the core features working—upload form, data table, detail view—all integrated with my backend APIs. Days 4-5 are testing and polish.
>
> I've actually done this before when we needed an admin dashboard and couldn't wait for frontend resources. Delivered a fully functional interface in 4 days by focusing on working code, not perfect code."

**Key point:** Shows pragmatism, learning ability, and delivery focus.

---

## Q2: What is the difference between workflow and agent?

**Answer (in simple terms):**

Think of it like a restaurant:

**Workflow = Recipe (Fixed Steps)**
- You follow exact steps: dice onions → sauté → add tomatoes → simmer
- Same steps every time
- No decisions—just execute
- If step 3 fails, you know exactly what to do (retry or abort)

**Agent = Chef (Autonomous Decision Maker)**
- Chef decides what to cook based on available ingredients
- Can improvise: "No tomatoes? I'll use red peppers instead"
- Makes decisions: "Customer wants spicy? I'll add more chili"
- Learns and adapts

### Code Comparison

**Workflow Example (AWS Step Functions):**

```json
{
  "Comment": "Policy processing workflow - FIXED STEPS",
  "StartAt": "UploadToS3",
  "States": {
    "UploadToS3": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:upload",
      "Next": "ExtractText"
    },
    "ExtractText": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:extract",
      "Next": "CallLLM"
    },
    "CallLLM": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:llm-extract",
      "Next": "SaveToMongo"
    },
    "SaveToMongo": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:save",
      "End": true
    }
  }
}
```

**Characteristics:**
- ✅ Predictable: Always same order
- ✅ Reliable: Retry failed steps
- ✅ Observable: See exactly which step failed
- ❌ Rigid: Can't adapt to different policy types
- ❌ Can't make decisions: "If policy is complex, do extra validation"

---

**Agent Example (LangChain Agent):**

```python
from langchain.agents import create_openai_functions_agent, AgentExecutor
from langchain.tools import Tool
from langchain_openai import ChatOpenAI

# Define tools the agent CAN use (not MUST use)
tools = [
    Tool(
        name="extract_policy_text",
        func=extract_text_tool,
        description="Extract text from PDF policy document"
    ),
    Tool(
        name="search_policy_database",
        func=search_db_tool,
        description="Search for similar policies in database"
    ),
    Tool(
        name="validate_benefit",
        func=validate_benefit_tool,
        description="Validate if extracted benefit makes sense"
    ),
    Tool(
        name="calculate_coverage",
        func=calculate_coverage_tool,
        description="Calculate total coverage amount from benefits"
    )
]

llm = ChatOpenAI(model="gpt-4", temperature=0)

# Agent decides which tools to use and in what order
agent = create_openai_functions_agent(llm, tools)
executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# Give agent a GOAL, not steps
result = executor.invoke({
    "input": "Process this policy document and extract all benefits. If anything looks unusual, validate it against similar policies."
})

# Agent might do:
# 1. Use extract_policy_text
# 2. Notice benefit amount is very high ($10M)
# 3. Decide to use search_policy_database to check if normal
# 4. Use validate_benefit
# 5. Use calculate_coverage to sum up
# Agent decides these steps, not you!
```

**Characteristics:**
- ✅ Adaptive: Different path for simple vs complex policies
- ✅ Decision-making: Chooses which tools to use
- ✅ Can handle unexpected: "This policy is in French—I'll need translation"
- ❌ Less predictable: Might take different paths each time
- ❌ Harder to debug: "Why did it use tool X?"

---

### Real-World Example from My Project

**Scenario:** Extract benefits from insurance policy PDF

**Workflow approach (what I used initially):**
```python
# FIXED STEPS - every policy follows this
def process_policy_workflow(policy_id):
    # Step 1: Always upload to S3
    s3_key = upload_to_s3(policy_id)

    # Step 2: Always extract text
    text = extract_text(s3_key)

    # Step 3: Always do RAG lookup
    context = rag_lookup(text)

    # Step 4: Always extract benefits
    benefits = llm_extract(text, context)

    # Step 5: Always save to MongoDB
    save_to_db(benefits)
```

**Problems:**
- Simple policies went through expensive RAG lookup unnecessarily
- Complex policies needed extra validation but workflow couldn't adapt

**Agent approach (what I'd do if I were to redesign):**
```python
from langchain.agents import AgentExecutor

# Agent with tools
agent = create_agent(
    tools=[
        upload_tool,
        extract_text_tool,
        rag_lookup_tool,
        simple_extract_tool,
        complex_extract_tool,
        validation_tool,
        save_tool
    ],
    llm=llm
)

# Agent decides the path
result = agent.run(
    "Process this policy. If it's under 10 pages and has standard format, "
    "use simple extraction. If it's complex or over 50 pages, use RAG and "
    "validate the results."
)

# Agent execution might be:
# For simple policy (5 pages):
#   → extract_text → simple_extract → save (3 steps, fast, cheap)
#
# For complex policy (200 pages):
#   → extract_text → rag_lookup → complex_extract → validation → save (5 steps)
#
# Agent CHOOSES based on the policy!
```

---

### Summary Table

| Aspect | Workflow | Agent |
|--------|----------|-------|
| **Control** | Explicit steps | Goal-driven |
| **Flexibility** | Fixed path | Adaptive path |
| **Example** | "Do A, then B, then C" | "Achieve X, figure out how" |
| **Best for** | Predictable processes | Dynamic problems |
| **Tools** | AWS Step Functions, Airflow | LangChain Agents, AutoGPT |
| **Debugging** | Easy (see which step failed) | Hard (why did it choose X?) |
| **Cost** | Predictable | Variable (depends on decisions) |

---

## Q3: What are the endpoints you have used for your agent?

**Answer:**

In my current project, I don't have a full agent—I have a **workflow-based system**. But let me explain the endpoints I built, and how they could be used BY an agent.

### My Current Endpoints (Can Be Used as Agent Tools)

```python
# app/routers/policies.py
from fastapi import APIRouter, UploadFile, File

router = APIRouter(prefix="/v1/policies", tags=["policies"])

# 1. UPLOAD ENDPOINT - Upload policy document
@router.post("/upload")
async def upload_policy(file: UploadFile = File(...)):
    """
    Upload a policy PDF.

    Returns: {"policy_id": "P123", "status": "uploaded"}

    Agent use case: "I need to process a policy file, let me upload it first"
    """
    policy_id = await policy_service.upload(file)
    return {"policy_id": policy_id, "status": "uploaded"}


# 2. EXTRACT TEXT ENDPOINT - Extract text from PDF
@router.post("/{policy_id}/extract-text")
async def extract_text(policy_id: str):
    """
    Extract raw text from policy PDF.

    Returns: {"policy_id": "P123", "text": "...full text...", "pages": 45}

    Agent use case: "I need the text content to analyze this policy"
    """
    text_data = await policy_service.extract_text(policy_id)
    return text_data


# 3. RAG LOOKUP ENDPOINT - Find similar policies
@router.post("/{policy_id}/rag-lookup")
async def rag_lookup(policy_id: str, query: str):
    """
    Find similar policy sections using RAG.

    Returns: {"similar_sections": [...], "relevance_scores": [...]}

    Agent use case: "This policy section is confusing, let me find similar examples"
    """
    similar = await policy_service.rag_lookup(policy_id, query)
    return similar


# 4. EXTRACT BENEFITS ENDPOINT - Extract benefits using LLM
@router.post("/{policy_id}/extract-benefits")
async def extract_benefits(policy_id: str):
    """
    Extract structured benefits using LLM.

    Returns: {"benefits": [{"type": "Life", "coverage": "$100K"}, ...]}

    Agent use case: "Now that I have the text, extract the structured benefits"
    """
    benefits = await policy_service.extract_benefits(policy_id)
    return {"benefits": benefits}


# 5. VALIDATE ENDPOINT - Validate extracted benefits
@router.post("/{policy_id}/validate")
async def validate_benefits(policy_id: str):
    """
    Validate extracted benefits against business rules.

    Returns: {"valid": true, "errors": [], "warnings": ["Coverage amount is unusually high"]}

    Agent use case: "Let me double-check if these extracted benefits make sense"
    """
    validation = await policy_service.validate(policy_id)
    return validation


# 6. CATALOG MATCH ENDPOINT - Match benefits to standard catalog
@router.post("/{policy_id}/catalog-match")
async def catalog_match(policy_id: str):
    """
    Match extracted benefits to standard benefit catalog.

    Returns: {"matches": [{"benefit": "Life Insurance", "catalog_id": "CAT-001", "confidence": 0.95}]}

    Agent use case: "Map these custom benefit names to our standard catalog"
    """
    matches = await policy_service.catalog_match(policy_id)
    return matches


# 7. GET STATUS ENDPOINT - Check processing status
@router.get("/{policy_id}/status")
async def get_status(policy_id: str):
    """
    Get current processing status.

    Returns: {"policy_id": "P123", "status": "extracting", "progress": 60}

    Agent use case: "Before I continue, let me check if previous step is done"
    """
    status = await policy_service.get_status(policy_id)
    return status


# 8. SAVE RESULTS ENDPOINT - Persist final results
@router.post("/{policy_id}/save")
async def save_results(policy_id: str):
    """
    Mark policy as completed and save final results.

    Returns: {"policy_id": "P123", "status": "completed", "saved_at": "2025-01-15T10:30:00Z"}

    Agent use case: "Everything looks good, save the final results"
    """
    result = await policy_service.save_results(policy_id)
    return result


# 9. SEARCH SIMILAR POLICIES - Search for similar policies
@router.get("/search")
async def search_policies(query: str, limit: int = 10):
    """
    Search for policies by text query.

    Returns: {"policies": [...], "count": 42}

    Agent use case: "Find policies similar to this one for comparison"
    """
    results = await policy_service.search(query, limit)
    return results


# 10. GET POLICY DETAILS - Get full policy data
@router.get("/{policy_id}")
async def get_policy(policy_id: str):
    """
    Get complete policy data including all extracted information.

    Returns: {full policy object with all fields}

    Agent use case: "Let me see all the data we have for this policy"
    """
    policy = await policy_service.get_policy(policy_id)
    return policy
```

---

### How an Agent Would Use These Endpoints

**LangChain Agent Tool Definitions:**

```python
from langchain.tools import tool
import requests

BASE_URL = "https://api.myapp.com/v1/policies"

@tool
def upload_policy(file_path: str) -> str:
    """Upload a policy PDF file. Returns policy_id."""
    with open(file_path, 'rb') as f:
        response = requests.post(f"{BASE_URL}/upload", files={'file': f})
    return response.json()['policy_id']

@tool
def extract_text(policy_id: str) -> str:
    """Extract text from a policy PDF. Returns the full text."""
    response = requests.post(f"{BASE_URL}/{policy_id}/extract-text")
    return response.json()['text']

@tool
def extract_benefits(policy_id: str) -> list:
    """Extract structured benefits from policy. Returns list of benefits."""
    response = requests.post(f"{BASE_URL}/{policy_id}/extract-benefits")
    return response.json()['benefits']

@tool
def validate_benefits(policy_id: str) -> dict:
    """Validate extracted benefits. Returns validation results."""
    response = requests.post(f"{BASE_URL}/{policy_id}/validate")
    return response.json()

@tool
def search_similar_policies(query: str) -> list:
    """Search for similar policies. Returns list of matching policies."""
    response = requests.get(f"{BASE_URL}/search", params={'query': query})
    return response.json()['policies']

# Create agent with these tools
from langchain.agents import create_openai_functions_agent
from langchain_openai import ChatOpenAI

tools = [
    upload_policy,
    extract_text,
    extract_benefits,
    validate_benefits,
    search_similar_policies
]

llm = ChatOpenAI(model="gpt-4", temperature=0)
agent = create_openai_functions_agent(llm, tools)
executor = AgentExecutor(agent=agent, tools=tools)

# Agent decides which endpoints to call and in what order
result = executor.invoke({
    "input": "Process the policy at /tmp/policy.pdf. If the extracted benefits look unusual, search for similar policies to validate."
})

# Agent might execute:
# 1. upload_policy("/tmp/policy.pdf") → policy_id: P123
# 2. extract_text("P123") → text: "..."
# 3. extract_benefits("P123") → benefits: [...]
# 4. validate_benefits("P123") → warnings: ["Coverage unusually high"]
# 5. search_similar_policies("life insurance $10M") → [...] (checks if $10M is normal)
# 6. Responds: "Processed policy P123. Found $10M life insurance coverage, which is high but within normal range for executive policies."
```

---

### Key Insight for Interview

**Question:** "What endpoints would you expose for an agent?"

**Answer:**
> "I'd design **atomic, reusable endpoints** that an agent can compose. Each endpoint does ONE thing well—upload, extract, validate, search.
>
> The key is **separation of concerns**: my endpoints don't know if they're being called by a workflow, an agent, or a human via Postman. They're just tools.
>
> In my current system, I have 10 endpoints for policy processing. A workflow uses them sequentially (1→2→3→4). But an agent could use them adaptively:
> - Simple policy: endpoints 1, 2, 4 (skip RAG)
> - Complex policy: endpoints 1, 2, 3, 4, 5 (include validation)
>
> This is the **tool abstraction pattern**—endpoints are tools, and the caller (workflow or agent) decides how to use them."

---

## Q4: What are the types of agents / how can we categorize agents?

**Answer (simple explanation):**

Agents can be categorized in 3 dimensions:

### Dimension 1: By Decision-Making Approach

**1. ReAct Agents (Reason + Act)**
- **What**: Think, then act, then think again
- **Example**: "I need to process a policy. Let me THINK... I should first extract text. ACT: Call extract_text(). OBSERVE: Got 500 pages of text. THINK: That's a lot, I should use RAG. ACT: Call rag_lookup()..."

```python
# LangChain ReAct Agent
from langchain.agents import create_react_agent

agent = create_react_agent(
    llm=llm,
    tools=tools,
    prompt="You are a policy processing agent. Think step-by-step."
)

# Agent internal dialogue:
# THOUGHT: I need to process this policy
# ACTION: extract_text(policy_id="P123")
# OBSERVATION: Extracted 500 pages
# THOUGHT: That's a large policy, I should validate
# ACTION: validate_benefits(policy_id="P123")
# OBSERVATION: Validation passed
# THOUGHT: Now I can save
# ACTION: save_results(policy_id="P123")
```

**2. Plan-and-Execute Agents**
- **What**: Make a plan upfront, then execute all steps
- **Example**: "I'll: 1) Extract text, 2) Do RAG, 3) Extract benefits, 4) Validate, 5) Save. Now execute all steps."

```python
from langchain.agents import PlanAndExecute

agent = PlanAndExecute(
    planner=llm,  # Creates plan
    executor=executor  # Executes plan
)

# Agent creates plan first:
# PLAN:
#   Step 1: Upload policy → tool: upload_policy
#   Step 2: Extract text → tool: extract_text
#   Step 3: Extract benefits → tool: extract_benefits
#   Step 4: Save results → tool: save_results
#
# Then executes:
#   Executing Step 1... Done
#   Executing Step 2... Done
#   Executing Step 3... Done
#   Executing Step 4... Done
```

**3. Function-Calling Agents**
- **What**: LLM decides which function to call (like OpenAI function calling)
- **Example**: LLM outputs: `{"function": "extract_benefits", "args": {"policy_id": "P123"}}`

```python
from langchain.agents import create_openai_functions_agent

# Agent uses OpenAI function calling
agent = create_openai_functions_agent(
    llm=ChatOpenAI(model="gpt-4"),
    tools=tools
)

# LLM response format:
# {
#   "function_call": {
#     "name": "extract_benefits",
#     "arguments": {"policy_id": "P123"}
#   }
# }
```

---

### Dimension 2: By Autonomy Level

**1. Conversational Agents (Low Autonomy)**
- **What**: Chat with user, ask questions, need approval
- **Example**: Chatbot that helps process policies but asks user for decisions

```python
# Example: Customer support bot
agent = ConversationalAgent(
    tools=[search_kb, create_ticket],
    memory=conversation_history
)

# User: "My policy claim was denied"
# Agent: "I found your policy. It looks like it was denied due to missing documents. Would you like me to create a ticket?"
# User: "Yes"
# Agent: Uses create_ticket() tool
```

**2. Semi-Autonomous Agents (Medium Autonomy)**
- **What**: Can make decisions within guardrails, but escalates edge cases
- **Example**: Processes simple policies automatically, flags complex ones

```python
agent = SemiAutonomousAgent(
    tools=tools,
    escalation_rules={
        "coverage_over_1M": escalate_to_human,
        "validation_failed": escalate_to_human
    }
)

# Agent processes simple policy automatically
# But if coverage > $1M, sends notification: "Human review needed for policy P123"
```

**3. Fully Autonomous Agents (High Autonomy)**
- **What**: Makes all decisions without human intervention
- **Example**: AutoGPT, BabyAGI (set goal, agent figures out everything)

```python
# AutoGPT-style agent
agent = AutonomousAgent(
    goal="Process all pending policies in the queue",
    tools=all_tools,
    max_iterations=100
)

# Agent will:
# - Check queue
# - Process each policy
# - Handle errors automatically
# - Retry failures
# - Report completion
# All without human intervention
```

---

### Dimension 3: By Specialization

**1. Single-Task Agents (Specialist)**
- **What**: Expert at ONE thing
- **Example**: "Policy extraction agent" only extracts benefits

```python
class PolicyExtractionAgent:
    """Specialized agent for benefit extraction only."""

    def __init__(self):
        self.tools = [extract_text, rag_lookup, llm_extract]

    def run(self, policy_id):
        # Only does extraction, nothing else
        text = self.extract_text(policy_id)
        context = self.rag_lookup(text)
        benefits = self.llm_extract(text, context)
        return benefits
```

**2. Multi-Task Agents (Generalist)**
- **What**: Can handle multiple different tasks
- **Example**: "Policy processing agent" does upload, extract, validate, save

```python
class PolicyProcessingAgent:
    """General agent that can handle any policy-related task."""

    def __init__(self):
        self.tools = [
            upload, extract, validate, save, search, compare
        ]

    def run(self, task: str):
        # Can handle: "upload this file", "extract benefits", "validate results", etc.
        # Agent figures out which tools to use based on task
        pass
```

**3. Collaborative Agents (Team)**
- **What**: Multiple agents working together
- **Example**: One agent extracts, another validates, another saves

```python
# Multi-agent system
extraction_agent = SpecializedAgent(tools=[extract_text, llm_extract])
validation_agent = SpecializedAgent(tools=[validate, search_similar])
storage_agent = SpecializedAgent(tools=[save_to_db, backup_to_s3])

# Orchestrator coordinates them
orchestrator = AgentOrchestrator(agents=[
    extraction_agent,
    validation_agent,
    storage_agent
])

orchestrator.run("Process policy P123")
# Orchestrator:
#   → Assigns extraction to extraction_agent
#   → Assigns validation to validation_agent
#   → Assigns storage to storage_agent
```

---

### Summary Table

| Category | Type | Example Use Case |
|----------|------|------------------|
| **Decision-Making** |||
| | ReAct | Debugging, research |
| | Plan-and-Execute | Multi-step workflows |
| | Function-Calling | API integration |
| **Autonomy** |||
| | Conversational | Customer support |
| | Semi-Autonomous | Policy processing (with escalation) |
| | Fully Autonomous | AutoGPT, background tasks |
| **Specialization** |||
| | Single-Task | Benefit extraction specialist |
| | Multi-Task | General policy assistant |
| | Collaborative | Multi-agent pipeline |

---

### Real-World Example from My Experience

"In my current project, if I were to implement agents, I'd use a **semi-autonomous, single-task, ReAct agent** for policy extraction:

- **Semi-autonomous**: Processes policies automatically but flags high-value ones (>$1M) for human review
- **Single-task**: Focused only on benefit extraction (separation of concerns)
- **ReAct**: Thinks step-by-step ('This policy is 200 pages, I should use RAG. This benefit looks unusual, let me validate.')

For a more complex system, I'd have **collaborative specialized agents**:
- Extraction agent → Validation agent → Storage agent
- Each is an expert in their domain, orchestrated by a coordinator"

---

*(Continued in next file...)*
