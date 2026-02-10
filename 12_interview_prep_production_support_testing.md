# PRODUCTION SUPPORT & TESTING STRATEGIES

**Comprehensive Guide for Production Issues & Cloud Testing**

---

## Q1: Have you been asked to triage a severity one production issue? Walk me through your process.

**Answer:**

Yes, absolutely. In my current role, I've handled multiple severity one incidents. Let me walk you through a real example from my AI policy processing system.

### Real Incident: LLM API Complete Failure (S1)

**Situation:**
- **Time:** 2 AM, woken up by PagerDuty
- **Impact:** 100% of policy extractions failing
- **Error:** "Azure OpenAI API returning 503 Service Unavailable"
- **Business impact:** 500+ policies stuck in queue, analysts can't work in the morning

### My Systematic Triage Process (7 Steps)

**Step 1: Acknowledge and assess (2 minutes)**
```bash
# First, acknowledge the alert
pagerduty acknowledge --incident-id=12345

# Check system health dashboard
curl https://status-api.internal/health
# Response: {"llm_api": "DOWN", "database": "UP", "s3": "UP"}
```

**What I'm looking for:**
- Is it a total outage or partial?
- How many users affected?
- What's the blast radius?

**Result:** 100% LLM API failure, all 3 replicas down

---

**Step 2: Check recent changes (3 minutes)**
```bash
# Check recent deployments
git log --since="24 hours ago" --oneline
# Result: No deployments in last 24 hours

# Check CloudWatch for config changes
aws cloudwatch describe-alarms --state-value ALARM
# Result: No infrastructure changes
```

**What I'm looking for:**
- Did we deploy recently?
- Did someone change config?
- Is this our code or external dependency?

**Result:** No recent changes on our side → External dependency issue

---

**Step 3: Check external dependencies (2 minutes)**
```bash
# Check Azure OpenAI status page
curl https://status.azure.com/en-us/status
# Result: "Azure OpenAI East US region experiencing degraded performance"

# Verify by hitting Azure API directly
curl -X POST https://my-resource.openai.azure.com/openai/deployments/gpt-4/chat/completions \
  -H "api-key: $AZURE_KEY" \
  -d '{"messages": [{"role": "user", "content": "test"}]}'
# Result: 503 Service Unavailable
```

**What I found:**
- Azure OpenAI East US region is down
- This is Azure's issue, not ours
- We need to route around it

---

**Step 4: Immediate mitigation (5 minutes)**

**Option 1: Failover to secondary region** ✅
```python
# We had multi-region setup, but it wasn't automatic
# Quick config change to route to West US region

# old config (config/llm_config.py)
AZURE_OPENAI_ENDPOINT = "https://my-resource-eastus.openai.azure.com"

# emergency change
AZURE_OPENAI_ENDPOINT = "https://my-resource-westus.openai.azure.com"

# Deploy config change
kubectl set env deployment/policy-processor AZURE_OPENAI_ENDPOINT="https://my-resource-westus.openai.azure.com"
kubectl rollout restart deployment/policy-processor
```

**Step 5: Verify mitigation (3 minutes)**
```bash
# Test a sample policy extraction
curl -X POST https://api.internal/v1/policies/extract \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@test_policy.pdf"

# Check success rate
watch -n 5 'curl https://metrics.internal/success_rate'
# Result: Success rate recovering: 0% → 30% → 70% → 95%
```

**Step 6: Communicate (5 minutes)**
```markdown
# Slack message to #incidents channel

**INCIDENT UPDATE - S1 Policy Extraction Outage**

Status: MITIGATED
Impact: Policy extraction API was down for 15 minutes (2:00 AM - 2:15 AM)
Root cause: Azure OpenAI East US region outage (external)
Mitigation: Failed over to West US region
Current status: 95% success rate, recovering

Actions:
- Queued policies being reprocessed automatically
- No data loss
- All systems operational

Next steps:
- Monitor for 30 minutes
- Post-mortem tomorrow at 10 AM
- Implement automatic failover (prevent future manual intervention)
```

**Step 7: Post-incident review (next day)**
```markdown
# Postmortem Document

## Incident: LLM API Outage - 2025-01-15

**Timeline:**
- 2:00 AM: Alert triggered
- 2:02 AM: Triage complete (identified Azure issue)
- 2:07 AM: Failover to West US deployed
- 2:15 AM: 95% success rate restored
- 2:30 AM: 100% success rate, incident closed

**Root Cause:**
Azure OpenAI East US region outage (external dependency failure)

**What Went Well:**
- ✅ Multi-region setup existed
- ✅ Quick triage (2 minutes)
- ✅ Clear runbook for Azure status check
- ✅ Zero data loss

**What Didn't Go Well:**
- ❌ Failover was manual, not automatic
- ❌ No pre-alert (we found out when it was already 100% down)

**Action Items:**
1. Implement automatic health checks with auto-failover (JIRA-1234)
2. Add synthetic monitoring to detect issues before users do (JIRA-1235)
3. Set up alerts for Azure status page changes (JIRA-1236)
```

---

### Key Principles for S1 Triage

**1. Don't panic, systematize:**
- Follow a checklist (I have a physical card with 7 steps)
- Don't jump to solutions before understanding the problem

**2. Communicate early and often:**
- Acknowledge alert immediately
- Update stakeholders every 10 minutes
- Over-communicate rather than under-communicate

**3. Mitigate first, fix later:**
- Get the system working ASAP (even if it's a band-aid)
- Deep dive into root cause after the fire is out

**4. Learn from every incident:**
- Always write a postmortem
- Always have action items to prevent recurrence

---

## Q2: How do you test code locally before deploying?

**Answer:**

I use a **3-layer testing pyramid** before any code touches production.

### Layer 1: Unit Tests (Isolated Logic)

**Example from my policy extraction code:**

```python
# app/services/benefit_extraction.py
class BenefitExtractionService:
    def __init__(self, llm_client):
        self.llm_client = llm_client

    def extract_benefits(self, text: str) -> List[Benefit]:
        """Extract benefits from policy text."""
        prompt = self._build_prompt(text)
        response = self.llm_client.generate(prompt)
        return self._parse_response(response)

    def _build_prompt(self, text: str) -> str:
        """Build extraction prompt - PURE FUNCTION."""
        return f"""Extract benefits from this text:
{text}

Return JSON format: {{"benefit_type": "...", "coverage": "..."}}"""

    def _parse_response(self, response: str) -> List[Benefit]:
        """Parse LLM response - PURE FUNCTION."""
        try:
            data = json.loads(response)
            return [Benefit(**item) for item in data]
        except Exception as e:
            logger.error(f"Parse error: {e}")
            return []
```

**Unit test (no cloud dependencies):**

```python
# tests/unit/test_benefit_extraction.py
import pytest
from app.services.benefit_extraction import BenefitExtractionService

class TestBenefitExtraction:
    """Unit tests - no external dependencies."""

    def test_build_prompt_formatting(self):
        """Test prompt formatting logic."""
        service = BenefitExtractionService(llm_client=None)  # No LLM needed

        text = "Life insurance: $100,000 coverage"
        prompt = service._build_prompt(text)

        assert "Extract benefits" in prompt
        assert text in prompt
        assert "JSON format" in prompt

    def test_parse_response_valid_json(self):
        """Test parsing valid LLM response."""
        service = BenefitExtractionService(llm_client=None)

        response = '{"benefit_type": "Life", "coverage": "$100,000"}'
        benefits = service._parse_response(response)

        assert len(benefits) == 1
        assert benefits[0].benefit_type == "Life"
        assert benefits[0].coverage == "$100,000"

    def test_parse_response_invalid_json(self):
        """Test error handling for malformed response."""
        service = BenefitExtractionService(llm_client=None)

        response = 'This is not JSON'
        benefits = service._parse_response(response)

        assert benefits == []  # Should return empty list, not crash

# Run locally
pytest tests/unit/ -v
```

**Why this works locally:**
- No cloud dependencies (no LLM API calls)
- Tests pure business logic
- Runs in <1 second

---

### Layer 2: Integration Tests (With Mocks)

**Example: Testing LLM integration without calling Azure:**

```python
# tests/integration/test_benefit_extraction_integration.py
import pytest
from unittest.mock import Mock, patch
from app.services.benefit_extraction import BenefitExtractionService

class TestBenefitExtractionIntegration:
    """Integration tests with mocked cloud services."""

    @patch('app.clients.azure_openai_client.AzureOpenAIClient')
    def test_extract_benefits_end_to_end(self, mock_llm_client):
        """Test full extraction flow with mocked LLM."""

        # Mock LLM response
        mock_llm_client.generate.return_value = '''[
            {"benefit_type": "Life", "coverage": "$100,000"},
            {"benefit_type": "Disability", "coverage": "$5,000/month"}
        ]'''

        service = BenefitExtractionService(mock_llm_client)

        text = "Sample policy text..."
        benefits = service.extract_benefits(text)

        # Verify LLM was called correctly
        mock_llm_client.generate.assert_called_once()

        # Verify output
        assert len(benefits) == 2
        assert benefits[0].benefit_type == "Life"

    @patch('app.clients.azure_openai_client.AzureOpenAIClient')
    def test_extract_benefits_llm_timeout(self, mock_llm_client):
        """Test handling of LLM timeout."""

        # Simulate timeout
        mock_llm_client.generate.side_effect = TimeoutError("API timeout")

        service = BenefitExtractionService(mock_llm_client)

        with pytest.raises(TimeoutError):
            service.extract_benefits("text")

# Run locally
pytest tests/integration/ -v
```

**Why this works locally:**
- Uses `unittest.mock` to fake Azure OpenAI
- Tests integration logic without cloud costs
- Runs in <5 seconds

---

### Layer 3: Local End-to-End Tests (Docker Compose)

**Example: Full system test with LocalStack for AWS:**

```yaml
# docker-compose.test.yml
version: '3.8'
services:
  # Local MongoDB (instead of Atlas)
  mongodb:
    image: mongo:7
    ports:
      - "27017:27017"

  # LocalStack (fake AWS services)
  localstack:
    image: localstack/localstack
    ports:
      - "4566:4566"
    environment:
      SERVICES: s3,lambda,dynamodb

  # Your app (pointing to local services)
  app:
    build: .
    environment:
      MONGO_URI: mongodb://mongodb:27017/test
      AWS_ENDPOINT: http://localstack:4566
      AZURE_OPENAI_ENDPOINT: http://mock-llm:8000
    depends_on:
      - mongodb
      - localstack

  # Mock LLM server
  mock-llm:
    image: wiremock/wiremock
    ports:
      - "8000:8080"
    volumes:
      - ./tests/mocks:/home/wiremock
```

**Mock LLM responses:**

```json
// tests/mocks/mappings/azure_openai.json
{
  "request": {
    "method": "POST",
    "url": "/openai/deployments/gpt-4/chat/completions"
  },
  "response": {
    "status": 200,
    "jsonBody": {
      "choices": [
        {
          "message": {
            "content": "[{\"benefit_type\": \"Life\", \"coverage\": \"$100,000\"}]"
          }
        }
      ]
    }
  }
}
```

**Run full system locally:**

```bash
# Start all services
docker-compose -f docker-compose.test.yml up -d

# Run end-to-end tests
pytest tests/e2e/ -v

# Example E2E test
# tests/e2e/test_policy_extraction_e2e.py
import requests
import pytest

def test_full_policy_extraction_flow():
    """Test complete policy extraction (upload → extract → store)."""

    # Upload policy
    with open('tests/fixtures/sample_policy.pdf', 'rb') as f:
        response = requests.post(
            'http://localhost:8000/v1/policies/upload',
            files={'file': f}
        )

    assert response.status_code == 200
    policy_id = response.json()['policy_id']

    # Wait for processing (or use polling)
    import time
    time.sleep(5)

    # Get extraction results
    response = requests.get(f'http://localhost:8000/v1/policies/{policy_id}')

    assert response.status_code == 200
    data = response.json()
    assert data['status'] == 'completed'
    assert len(data['benefits']) > 0

# Cleanup
docker-compose -f docker-compose.test.yml down
```

---

### My Local Testing Workflow

```bash
# 1. Unit tests (fast feedback)
pytest tests/unit/ -v --cov=app --cov-report=term-missing
# Takes: 2 seconds
# Covers: Pure business logic

# 2. Integration tests (with mocks)
pytest tests/integration/ -v
# Takes: 10 seconds
# Covers: Service integration, error handling

# 3. End-to-end tests (full system)
docker-compose -f docker-compose.test.yml up -d
pytest tests/e2e/ -v
docker-compose -f docker-compose.test.yml down
# Takes: 30 seconds
# Covers: Full user flows

# 4. Manual smoke test
# Start local environment
docker-compose up -d

# Upload a real policy via Postman
# Check logs
docker-compose logs -f app
```

---

## Q3: How do you test cloud-based functions (Lambda/serverless) before deploying?

**Answer:**

I use a **3-stage approach**: local emulation → dev environment → canary deployment.

### Stage 1: Local Testing with SAM/Serverless Framework

**Example Lambda function:**

```python
# lambda_functions/process_policy/handler.py
import json
import boto3
from typing import Dict, Any

# Dependency injection for testability
def get_s3_client():
    return boto3.client('s3')

def lambda_handler(event: Dict[str, Any], context: Any) -> Dict[str, Any]:
    """Process policy uploaded to S3."""

    # Parse S3 event
    s3_event = event['Records'][0]['s3']
    bucket = s3_event['bucket']['name']
    key = s3_event['object']['key']

    # Download file
    s3_client = get_s3_client()
    response = s3_client.get_object(Bucket=bucket, Key=key)
    content = response['Body'].read()

    # Process (business logic separated)
    result = process_policy_content(content)

    return {
        'statusCode': 200,
        'body': json.dumps(result)
    }

def process_policy_content(content: bytes) -> Dict[str, Any]:
    """Pure business logic - no AWS dependencies."""
    # This can be unit tested without AWS
    text = content.decode('utf-8')
    return {
        'length': len(text),
        'preview': text[:100]
    }
```

**Unit test (no AWS):**

```python
# tests/unit/test_lambda_handler.py
from lambda_functions.process_policy.handler import process_policy_content

def test_process_policy_content():
    """Test business logic without AWS."""
    content = b"This is a sample policy document..."

    result = process_policy_content(content)

    assert result['length'] == 37
    assert 'sample policy' in result['preview']
```

**Integration test with mocks:**

```python
# tests/integration/test_lambda_handler_integration.py
import pytest
from unittest.mock import Mock, patch
from lambda_functions.process_policy.handler import lambda_handler

@patch('lambda_functions.process_policy.handler.get_s3_client')
def test_lambda_handler_s3_event(mock_get_s3_client):
    """Test Lambda with mocked S3."""

    # Mock S3 client
    mock_s3 = Mock()
    mock_s3.get_object.return_value = {
        'Body': Mock(read=lambda: b"Policy content")
    }
    mock_get_s3_client.return_value = mock_s3

    # Simulate S3 event
    event = {
        'Records': [{
            's3': {
                'bucket': {'name': 'my-bucket'},
                'object': {'key': 'policies/policy123.pdf'}
            }
        }]
    }

    # Invoke handler
    response = lambda_handler(event, context=None)

    # Verify S3 was called correctly
    mock_s3.get_object.assert_called_once_with(
        Bucket='my-bucket',
        Key='policies/policy123.pdf'
    )

    # Verify response
    assert response['statusCode'] == 200
```

**Local invocation with SAM:**

```bash
# Install SAM CLI
pip install aws-sam-cli

# SAM template (template.yaml)
cat > template.yaml << EOF
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  ProcessPolicyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: handler.lambda_handler
      Runtime: python3.11
      CodeUri: lambda_functions/process_policy/
      Environment:
        Variables:
          S3_BUCKET: my-bucket
EOF

# Run Lambda locally (with LocalStack for S3)
sam local start-api --docker-network localstack

# Invoke with test event
sam local invoke ProcessPolicyFunction -e tests/events/s3_event.json
```

**Test event:**

```json
// tests/events/s3_event.json
{
  "Records": [
    {
      "s3": {
        "bucket": {"name": "my-bucket"},
        "object": {"key": "policies/policy123.pdf"}
      }
    }
  ]
}
```

---

### Stage 2: Dev Environment Testing

**Deploy to dev AWS account:**

```bash
# Deploy to dev
sam build
sam deploy --config-env dev

# Test in dev environment
aws lambda invoke \
  --function-name process-policy-dev \
  --payload file://tests/events/s3_event.json \
  response.json

# Check logs
aws logs tail /aws/lambda/process-policy-dev --follow
```

**Automated integration tests against dev:**

```python
# tests/dev/test_lambda_dev.py
import boto3
import pytest

@pytest.fixture
def lambda_client():
    return boto3.client('lambda', region_name='us-east-1')

def test_lambda_in_dev_environment(lambda_client):
    """Test deployed Lambda in dev account."""

    event = {
        "Records": [{
            "s3": {
                "bucket": {"name": "dev-policies-bucket"},
                "object": {"key": "test-policy.pdf"}
            }
        }]
    }

    response = lambda_client.invoke(
        FunctionName='process-policy-dev',
        InvocationType='RequestResponse',
        Payload=json.dumps(event)
    )

    result = json.loads(response['Payload'].read())
    assert result['statusCode'] == 200
```

---

### Stage 3: Canary Deployment to Production

**Gradual rollout strategy:**

```yaml
# template.yaml (with canary deployment)
Resources:
  ProcessPolicyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: handler.lambda_handler
      Runtime: python3.11
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes  # 10% traffic for 5 min, then 100%
        Alarms:
          - !Ref CanaryErrorAlarm
        Hooks:
          PreTraffic: !Ref PreTrafficHook
          PostTraffic: !Ref PostTrafficHook

  CanaryErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      MetricName: Errors
      Namespace: AWS/Lambda
      Statistic: Sum
      Period: 60
      EvaluationPeriods: 2
      Threshold: 5
      ComparisonOperator: GreaterThanThreshold

  PreTrafficHook:
    Type: AWS::Serverless::Function
    Properties:
      Handler: hooks.pre_traffic
      # Runs before any traffic is shifted
      # Can run smoke tests

  PostTrafficHook:
    Type: AWS::Serverless::Function
    Properties:
      Handler: hooks.post_traffic
      # Runs after traffic is shifted
      # Can validate metrics
```

**Pre-traffic validation hook:**

```python
# hooks.py
import boto3

def pre_traffic(event, context):
    """Run before shifting traffic to new version."""

    # Get new function version
    new_version = event['DeploymentId']

    # Invoke new version with test payload
    lambda_client = boto3.client('lambda')

    test_event = {
        "Records": [{
            "s3": {
                "bucket": {"name": "test-bucket"},
                "object": {"key": "canary-test.pdf"}
            }
        }]
    }

    response = lambda_client.invoke(
        FunctionName=f"process-policy:{new_version}",
        Payload=json.dumps(test_event)
    )

    result = json.loads(response['Payload'].read())

    if result['statusCode'] != 200:
        raise Exception("Canary test failed - blocking deployment")

    return {"statusCode": 200}
```

---

### Summary: Testing Strategy for Serverless

| Stage | Tool | What | Duration |
|-------|------|------|----------|
| **Local Unit** | pytest | Business logic | 2 sec |
| **Local Integration** | pytest + moto | With mocked AWS | 10 sec |
| **Local Invocation** | SAM Local | Full Lambda locally | 30 sec |
| **Dev Deploy** | SAM + AWS Dev | Real AWS (dev account) | 2 min |
| **Canary Prod** | SAM + CodeDeploy | Gradual rollout | 10 min |

**Key principle:** Test as much as possible locally (fast, cheap), validate in dev (medium), deploy cautiously to prod (slow, safe).

---

## Q4: How do you separate business logic from cloud dependencies for testing?

**Answer:**

I use **Dependency Injection + Ports & Adapters (Hexagonal Architecture)**.

### Problem: Tightly Coupled Code (Hard to Test)

```python
# ❌ BAD: Business logic mixed with cloud dependencies
def process_policy(policy_id: str):
    # Direct dependency on AWS
    s3 = boto3.client('s3')
    policy_file = s3.get_object(Bucket='policies', Key=f'{policy_id}.pdf')

    # Direct dependency on Azure OpenAI
    openai_client = AzureOpenAI(api_key=os.getenv('AZURE_KEY'))
    extraction = openai_client.chat.completions.create(...)

    # Direct dependency on MongoDB
    mongo_client = MongoClient(os.getenv('MONGO_URI'))
    mongo_client.policies.insert_one(extraction)
```

**Why this is bad:**
- Can't test without real AWS, Azure, MongoDB
- Can't mock individual dependencies
- Hard to switch cloud providers

---

### Solution: Dependency Injection + Abstractions

**Step 1: Define abstractions (ports):**

```python
# app/ports/storage.py
from abc import ABC, abstractmethod
from typing import BinaryIO

class StoragePort(ABC):
    """Abstract storage interface (port)."""

    @abstractmethod
    def get_file(self, key: str) -> bytes:
        """Get file content."""
        pass

    @abstractmethod
    def put_file(self, key: str, content: BinaryIO) -> str:
        """Store file, return key."""
        pass

# app/ports/llm.py
class LLMPort(ABC):
    """Abstract LLM interface."""

    @abstractmethod
    def generate(self, prompt: str) -> str:
        """Generate text from prompt."""
        pass

# app/ports/database.py
class DatabasePort(ABC):
    """Abstract database interface."""

    @abstractmethod
    def save_policy(self, policy: Dict) -> str:
        """Save policy, return ID."""
        pass

    @abstractmethod
    def get_policy(self, policy_id: str) -> Optional[Dict]:
        """Get policy by ID."""
        pass
```

---

**Step 2: Implement adapters for real cloud services:**

```python
# app/adapters/s3_storage.py
import boto3
from app.ports.storage import StoragePort

class S3StorageAdapter(StoragePort):
    """S3 implementation of storage port."""

    def __init__(self, bucket: str):
        self.bucket = bucket
        self.s3_client = boto3.client('s3')

    def get_file(self, key: str) -> bytes:
        response = self.s3_client.get_object(Bucket=self.bucket, Key=key)
        return response['Body'].read()

    def put_file(self, key: str, content: BinaryIO) -> str:
        self.s3_client.put_object(Bucket=self.bucket, Key=key, Body=content)
        return key

# app/adapters/azure_openai_llm.py
from openai import AzureOpenAI
from app.ports.llm import LLMPort

class AzureOpenAIAdapter(LLMPort):
    """Azure OpenAI implementation of LLM port."""

    def __init__(self, api_key: str, endpoint: str):
        self.client = AzureOpenAI(api_key=api_key, azure_endpoint=endpoint)

    def generate(self, prompt: str) -> str:
        response = self.client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": prompt}]
        )
        return response.choices[0].message.content

# app/adapters/mongo_database.py
from pymongo import MongoClient
from app.ports.database import DatabasePort

class MongoDBAdapter(DatabasePort):
    """MongoDB implementation of database port."""

    def __init__(self, uri: str):
        self.client = MongoClient(uri)
        self.db = self.client.policies

    def save_policy(self, policy: Dict) -> str:
        result = self.db.policies.insert_one(policy)
        return str(result.inserted_id)

    def get_policy(self, policy_id: str) -> Optional[Dict]:
        return self.db.policies.find_one({"_id": policy_id})
```

---

**Step 3: Business logic depends on abstractions (NOT implementations):**

```python
# app/services/policy_service.py
from app.ports.storage import StoragePort
from app.ports.llm import LLMPort
from app.ports.database import DatabasePort

class PolicyService:
    """Business logic - depends on ABSTRACTIONS, not implementations."""

    def __init__(
        self,
        storage: StoragePort,     # Abstract interface
        llm: LLMPort,             # Abstract interface
        database: DatabasePort     # Abstract interface
    ):
        self.storage = storage
        self.llm = llm
        self.database = database

    def process_policy(self, policy_id: str) -> Dict:
        """Pure business logic - no cloud dependencies."""

        # 1. Get file (doesn't know if it's S3, local, or Azure Blob)
        content = self.storage.get_file(f"policies/{policy_id}.pdf")

        # 2. Extract text (doesn't know if it's Azure, OpenAI, or local model)
        text = self._extract_text(content)

        # 3. Generate extraction (uses LLM abstraction)
        extraction_result = self.llm.generate(f"Extract benefits from: {text}")

        # 4. Save (doesn't know if it's MongoDB, PostgreSQL, or DynamoDB)
        policy_data = {
            "policy_id": policy_id,
            "extraction": extraction_result,
            "status": "completed"
        }
        saved_id = self.database.save_policy(policy_data)

        return policy_data

    def _extract_text(self, content: bytes) -> str:
        """Helper - pure function."""
        # Text extraction logic (no dependencies)
        return content.decode('utf-8')
```

---

**Step 4: Dependency injection in production:**

```python
# app/main.py (FastAPI application)
from fastapi import FastAPI, Depends
from app.services.policy_service import PolicyService
from app.adapters.s3_storage import S3StorageAdapter
from app.adapters.azure_openai_llm import AzureOpenAIAdapter
from app.adapters.mongo_database import MongoDBAdapter
import os

app = FastAPI()

def get_policy_service() -> PolicyService:
    """Dependency injection factory - wires real implementations."""

    # Real cloud implementations for production
    storage = S3StorageAdapter(bucket=os.getenv('S3_BUCKET'))
    llm = AzureOpenAIAdapter(
        api_key=os.getenv('AZURE_KEY'),
        endpoint=os.getenv('AZURE_ENDPOINT')
    )
    database = MongoDBAdapter(uri=os.getenv('MONGO_URI'))

    return PolicyService(storage=storage, llm=llm, database=database)

@app.post("/v1/policies/{policy_id}/process")
async def process_policy(
    policy_id: str,
    service: PolicyService = Depends(get_policy_service)
):
    """Endpoint - service is injected."""
    result = service.process_policy(policy_id)
    return result
```

---

**Step 5: Testing with fake implementations (no cloud needed):**

```python
# tests/fakes/fake_storage.py
from app.ports.storage import StoragePort

class FakeStorageAdapter(StoragePort):
    """In-memory storage for testing."""

    def __init__(self):
        self.files = {}  # {key: content}

    def get_file(self, key: str) -> bytes:
        return self.files[key]

    def put_file(self, key: str, content: bytes) -> str:
        self.files[key] = content
        return key

# tests/fakes/fake_llm.py
class FakeLLMAdapter(LLMPort):
    """Fake LLM that returns predefined responses."""

    def __init__(self, responses: Dict[str, str]):
        self.responses = responses

    def generate(self, prompt: str) -> str:
        # Return canned response based on prompt keyword
        for keyword, response in self.responses.items():
            if keyword in prompt:
                return response
        return "default response"

# tests/fakes/fake_database.py
class FakeDatabaseAdapter(DatabasePort):
    """In-memory database for testing."""

    def __init__(self):
        self.policies = {}  # {id: policy_data}

    def save_policy(self, policy: Dict) -> str:
        policy_id = policy['policy_id']
        self.policies[policy_id] = policy
        return policy_id

    def get_policy(self, policy_id: str) -> Optional[Dict]:
        return self.policies.get(policy_id)
```

**Unit test with fakes (no cloud, no mocks):**

```python
# tests/unit/test_policy_service.py
import pytest
from app.services.policy_service import PolicyService
from tests.fakes.fake_storage import FakeStorageAdapter
from tests.fakes.fake_llm import FakeLLMAdapter
from tests.fakes.fake_database import FakeDatabaseAdapter

def test_process_policy():
    """Test business logic with fake implementations (no cloud)."""

    # Arrange: Create fakes
    storage = FakeStorageAdapter()
    storage.put_file("policies/P123.pdf", b"Sample policy content")

    llm = FakeLLMAdapter(responses={
        "Extract benefits": '{"benefit": "Life Insurance", "amount": "$100K"}'
    })

    database = FakeDatabaseAdapter()

    # Create service with fakes
    service = PolicyService(storage=storage, llm=llm, database=database)

    # Act: Process policy
    result = service.process_policy("P123")

    # Assert: Verify business logic
    assert result['policy_id'] == "P123"
    assert result['status'] == "completed"
    assert 'Life Insurance' in result['extraction']

    # Verify saved to database
    saved_policy = database.get_policy("P123")
    assert saved_policy is not None
```

**Why this is amazing:**
- ✅ **No cloud dependencies** - runs in <1 second
- ✅ **No mocks** - real object behavior (just in-memory)
- ✅ **Tests business logic** - not cloud integration
- ✅ **Deterministic** - no flaky tests from network issues

---

### Summary: Separation of Concerns

```
┌─────────────────────────────────────────┐
│         Business Logic Layer            │
│    (PolicyService - Pure Logic)         │
│    Depends on ABSTRACTIONS only         │
└──────────────┬──────────────────────────┘
               │ Dependency Injection
               ▼
┌──────────────────────────────────────────┐
│           Ports (Interfaces)             │
│  StoragePort | LLMPort | DatabasePort    │
└──────┬───────────────────────────────────┘
       │ Implemented by...
       ▼
┌──────────────────────────────────────────┐
│         Adapters (Implementations)       │
│ S3Adapter | AzureOpenAIAdapter | MongoDB │
│ OR FakeAdapter (for testing)             │
└──────────────────────────────────────────┘
```

**Benefits:**
1. **Testability:** Swap real adapters with fakes
2. **Flexibility:** Switch from S3 to Azure Blob without changing business logic
3. **Speed:** Tests run in milliseconds (no cloud calls)
4. **Reliability:** No network flakiness in tests

---

*(Continued in next response...)*
