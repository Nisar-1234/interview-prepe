# Interview Prep: Data Ingestion & ETL for Marsh McLennan

## Data Pipeline Architecture & Processing

### Q1: Walk me through how you'd design a data ingestion pipeline for millions of insurance documents.

"Great question. At my current scale (5,000 docs/month), the pipeline is fairly straightforward. But for Marsh McLennan processing millions of policies globally, here's how I'd architect it:

**High-level architecture:**

```
Document Sources                 Ingestion Layer              Processing Layer             Storage Layer
─────────────────                ───────────────              ────────────────             ─────────────
Email Attachments    →
SFTP Upload          →           AWS S3               →       Lambda Trigger      →
Partner APIs         →           (Landing Zone)               ↓
Manual Upload        →                                       Step Functions              MongoDB Atlas
Batch Files          →                                        Orchestration               (Metadata)
                                                              ↓
                                                              ECS/Fargate                 S3
                                                              (Processing)                (Documents)
                                                              ↓
                                                              SNS/SQS                     Redshift
                                                              (Notifications)             (Analytics)
```

**Phase 1: Ingestion (Multiple sources):**

1. **Email integration** - Parse attachments from broker emails:
```python
import imaplib
import email

async def ingest_from_email():
    mail = imaplib.IMAP4_SSL('imap.marsh.com')
    mail.login(user, password)
    mail.select('inbox')

    # Search for unread emails with PDF attachments
    _, messages = mail.search(None, '(UNSEEN HEADER Content-Type \"application/pdf\")')

    for msg_id in messages[0].split():
        _, msg_data = mail.fetch(msg_id, '(RFC822)')
        email_body = msg_data[0][1]
        message = email.message_from_bytes(email_body)

        # Extract attachments
        for part in message.walk():
            if part.get_content_type() == 'application/pdf':
                filename = part.get_filename()
                file_data = part.get_payload(decode=True)

                # Upload to S3 landing zone
                await upload_to_s3_landing(filename, file_data)
```

2. **SFTP integration** - For partners who send batch files:
```python
import paramiko

async def ingest_from_sftp():
    sftp = paramiko.SFTPClient.from_transport(
        paramiko.Transport(('sftp.partner.com', 22))
    )
    sftp.connect(username='marsh', password='...')

    # List new files
    files = sftp.listdir('/incoming')

    for filename in files:
        # Download
        sftp.get(f'/incoming/{filename}', f'/tmp/{filename}')

        # Upload to S3
        await upload_to_s3_landing(filename)

        # Move to processed folder
        sftp.rename(f'/incoming/{filename}', f'/processed/{filename}')
```

3. **API integration** - For real-time partner submissions:
```python
@router.post(\"/api/v1/ingest/partner\")
async def ingest_from_partner(
    api_key: str = Header(...),
    file: UploadFile = File(...),
    metadata: dict = Body(...)
):
    # Verify partner API key
    partner = await verify_partner_api_key(api_key)

    # Upload to S3 with partner tag
    s3_key = await upload_to_s3_landing(
        file,
        tags={'partner': partner.name, 'source': 'api'}
    )

    return {\"status\": \"queued\", \"s3_key\": s3_key}
```

4. **S3 landing zone structure:**
```
s3://marsh-policy-ingestion/
├── landing/
│   ├── email/2025-02-07/policy_001.pdf
│   ├── sftp/2025-02-07/batch_123.pdf
│   └── api/2025-02-07/partner_abc.pdf
├── processing/
├── processed/
└── failed/
```

**Phase 2: Event-driven processing:**

S3 upload triggers Lambda:

```python
# Lambda function (Python)
import boto3
import json

s3 = boto3.client('s3')
stepfunctions = boto3.client('stepfunctions')

def lambda_handler(event, context):
    # Parse S3 event
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    # Move to processing folder
    new_key = key.replace('landing/', 'processing/')
    s3.copy_object(Bucket=bucket, CopySource={'Bucket': bucket, 'Key': key}, Key=new_key)
    s3.delete_object(Bucket=bucket, Key=key)

    # Trigger Step Functions workflow
    stepfunctions.start_execution(
        stateMachineArn='arn:aws:states:us-east-1:123:stateMachine:PolicyProcessing',
        input=json.dumps({
            'bucket': bucket,
            'key': new_key,
            'timestamp': event['Records'][0]['eventTime']
        })
    )

    return {'statusCode': 200}
```

**Phase 3: AWS Step Functions orchestration:**

```json
{
  \"Comment\": \"Policy document processing workflow\",
  \"StartAt\": \"ExtractText\",
  \"States\": {
    \"ExtractText\": {
      \"Type\": \"Task\",
      \"Resource\": \"arn:aws:ecs:task:extract-text\",
      \"Next\": \"ExtractPolicyDetails\"
    },
    \"ExtractPolicyDetails\": {
      \"Type\": \"Parallel\",
      \"Branches\": [
        {
          \"StartAt\": \"ExtractMetadata\",
          \"States\": {
            \"ExtractMetadata\": {
              \"Type\": \"Task\",
              \"Resource\": \"arn:aws:ecs:task:extract-policy-details\",
              \"End\": true
            }
          }
        },
        {
          \"StartAt\": \"IdentifyBenefitPages\",
          \"States\": {
            \"IdentifyBenefitPages\": {
              \"Type\": \"Task\",
              \"Resource\": \"arn:aws:ecs:task:identify-pages\",
              \"End\": true
            }
          }
        }
      ],
      \"Next\": \"ExtractBenefits\"
    },
    \"ExtractBenefits\": {
      \"Type\": \"Task\",
      \"Resource\": \"arn:aws:ecs:task:extract-benefits\",
      \"Retry\": [
        {
          \"ErrorEquals\": [\"LLMTimeout\"],
          \"MaxAttempts\": 2
        }
      ],
      \"Catch\": [
        {
          \"ErrorEquals\": [\"States.ALL\"],
          \"Next\": \"HandleFailure\"
        }
      ],
      \"Next\": \"MatchCatalog\"
    },
    \"MatchCatalog\": {
      \"Type\": \"Task\",
      \"Resource\": \"arn:aws:ecs:task:match-catalog\",
      \"Next\": \"GenerateOutput\"
    },
    \"GenerateOutput\": {
      \"Type\": \"Task\",
      \"Resource\": \"arn:aws:ecs:task:generate-excel\",
      \"Next\": \"NotifyComplete\"
    },
    \"NotifyComplete\": {
      \"Type\": \"Task\",
      \"Resource\": \"arn:aws:sns:publish\",
      \"End\": true
    },
    \"HandleFailure\": {
      \"Type\": \"Task\",
      \"Resource\": \"arn:aws:sns:publish-failure\",
      \"End\": true
    }
  }
}
```

**Phase 4: Scaling strategy:**

1. **SQS for queueing:**
```python
# Instead of processing immediately, queue in SQS
import boto3

sqs = boto3.client('sqs')

async def queue_document_for_processing(s3_key):
    sqs.send_message(
        QueueUrl='https://sqs.us-east-1.amazonaws.com/123/policy-processing',
        MessageBody=json.dumps({
            's3_key': s3_key,
            'priority': 'high',
            'retry_count': 0
        }),
        MessageAttributes={
            'document_type': {'StringValue': 'policy', 'DataType': 'String'},
            'source': {'StringValue': 'email', 'DataType': 'String'}
        }
    )
```

2. **ECS workers pulling from queue:**
```python
# Worker process (runs in ECS Fargate)
async def worker():
    while True:
        # Poll SQS
        messages = sqs.receive_message(
            QueueUrl=queue_url,
            MaxNumberOfMessages=10,
            WaitTimeSeconds=20  # Long polling
        )

        for message in messages.get('Messages', []):
            try:
                # Process document
                body = json.loads(message['Body'])
                await process_policy_document(body['s3_key'])

                # Delete from queue
                sqs.delete_message(
                    QueueUrl=queue_url,
                    ReceiptHandle=message['ReceiptHandle']
                )

            except Exception as e:
                # Re-queue with backoff
                logger.error(f\"Processing failed: {e}\")
                # Message will return to queue after visibility timeout
```

3. **Auto-scaling based on queue depth:**
```yaml
# ECS service auto-scaling
Resources:
  ScalingPolicy:
    Type: AWS::ApplicationAutoScaling::ScalingPolicy
    Properties:
      PolicyType: TargetTrackingScaling
      ScalingTargetId: !Ref ScalableTarget
      TargetTrackingScalingPolicyConfiguration:
        CustomizedMetricSpecification:
          MetricName: ApproximateNumberOfMessagesVisible
          Namespace: AWS/SQS
          Statistic: Average
        TargetValue: 100  # Target 100 messages per instance
```

**Phase 5: Data quality checks:**

```python
async def validate_ingested_document(s3_key):
    # Download from S3
    obj = s3.get_object(Bucket=bucket, Key=s3_key)
    content = obj['Body'].read()

    # Check file is valid PDF
    if not content.startswith(b'%PDF'):
        raise DataQualityException(\"Not a valid PDF\")

    # Check file size
    if len(content) > 100 * 1024 * 1024:  # 100MB
        raise DataQualityException(\"File too large\")

    # Extract basic metadata
    import PyPDF2
    pdf = PyPDF2.PdfReader(io.BytesIO(content))

    if pdf.is_encrypted:
        raise DataQualityException(\"PDF is encrypted\")

    if len(pdf.pages) < 3:
        raise DataQualityException(\"PDF too short to be a policy\")

    return {
        'page_count': len(pdf.pages),
        'has_text': bool(pdf.pages[0].extract_text()),
        'valid': True
    }
```

**Throughput targets:**

- 1 million docs/month = ~385 docs/hour
- With 10 ECS workers, each needs to process ~38 docs/hour = ~1.5 minutes/doc
- Our current pipeline takes ~2 minutes/doc
- With parallelization and caching: easily achievable

This architecture would handle Marsh McLennan's scale with high reliability and low latency."

---

### Q2: How do you handle duplicate documents in the ingestion pipeline?

"Duplicate detection is critical — we don't want to process the same policy twice. Here's my strategy:

**1. Content-based deduplication (most reliable):**

```python
import hashlib

async def detect_duplicate_by_content(file_content):
    # Compute hash of file content
    file_hash = hashlib.sha256(file_content).hexdigest()

    # Check if hash exists in database
    existing = await db.filter_records(
        \"document_hashes\",
        {\"content_hash\": file_hash}
    )

    if existing:
        logger.info(f\"Duplicate detected: {file_hash} (original: {existing[0]['file_id']})\")
        return {
            \"is_duplicate\": True,
            \"original_file_id\": existing[0]['file_id'],
            \"original_timestamp\": existing[0]['timestamp']
        }

    # Not a duplicate, store hash
    await db.insert_record(\"document_hashes\", {
        \"content_hash\": file_hash,
        \"file_id\": generate_file_id(),
        \"timestamp\": datetime.utcnow()
    })

    return {\"is_duplicate\": False}
```

**2. Metadata-based deduplication:**

```python
async def detect_duplicate_by_metadata(policy_number, policy_start_date, insurer):
    # Check if we've already processed this policy
    existing = await db.filter_records(
        \"policy_details\",
        {
            \"policy_number\": policy_number,
            \"policy_start_date\": policy_start_date,
            \"policy_insurer_name\": insurer
        }
    )

    if existing:
        # Same policy, check if it's an update or true duplicate
        return {
            \"is_duplicate\": True,
            \"existing_file_id\": existing[0]['file_id']
        }

    return {\"is_duplicate\": False}
```

**3. Fuzzy matching for near-duplicates:**

```python
from fuzzywuzzy import fuzz

async def detect_near_duplicates(extracted_text):
    # Get recently processed documents
    recent_docs = await db.filter_records(
        \"extraction_metadata\",
        {
            \"current_timestamp\": {
                \"$gte\": (datetime.utcnow() - timedelta(days=30)).strftime(\"%m-%d-%Y %H:%M:%S\")
            }
        }
    )

    for doc in recent_docs:
        # Load text from previous document
        with open(doc['text_content_path']) as f:
            prev_text = json.load(f)

        # Compare first 5 pages (policy details section)
        similarity = fuzz.ratio(
            \" \".join(extracted_text.values())[:5000],
            \" \".join(prev_text.values())[:5000]
        )

        if similarity > 95:  # 95% similar
            logger.warning(f\"Near-duplicate detected: {similarity}% similar to {doc['file_id']}\")
            return {
                \"is_near_duplicate\": True,
                \"similarity\": similarity,
                \"similar_to\": doc['file_id']
            }

    return {\"is_near_duplicate\": False}
```

**4. Filename-based deduplication (weak, but useful):**

```python
async def detect_duplicate_by_filename(filename):
    # Normalize filename (remove timestamps, versions)
    normalized = re.sub(r'_v\\d+|_\\d{8}|_copy', '', filename)

    existing = await db.filter_records(
        \"extraction_metadata\",
        {\"normalized_filename\": normalized}
    )

    if existing:
        return {
            \"is_duplicate\": True,
            \"warning\": \"Filename-based detection is not 100% reliable\"
        }

    return {\"is_duplicate\": False}
```

**5. Combined deduplication strategy:**

```python
@router.post(\"/upload\")
async def upload_with_dedup_check(
    file: UploadFile,
    db: Database = Depends(get_mongo_wrapper)
):
    # Read file content
    content = await file.read()

    # 1. Check content hash (strongest signal)
    dup_check = await detect_duplicate_by_content(content)
    if dup_check[\"is_duplicate\"]:
        return {
            \"status\": \"duplicate\",
            \"message\": \"This exact file has already been processed\",
            \"original_file_id\": dup_check[\"original_file_id\"]
        }

    # 2. Extract text and check for near-duplicates
    extracted_text = await extract_text_from_pdf(content)
    near_dup_check = await detect_near_duplicates(extracted_text)

    if near_dup_check[\"is_near_duplicate\"]:
        # Ask user to confirm
        return {
            \"status\": \"possible_duplicate\",
            \"message\": f\"This document is {near_dup_check['similarity']}% similar to another\",
            \"similar_to\": near_dup_check['similar_to'],
            \"action\": \"Please confirm if you want to process this document\"
        }

    # 3. Proceed with processing
    file_id = await save_and_process(file)

    return {\"status\": \"success\", \"file_id\": file_id}
```

**6. Policy version handling (not duplicates, but updates):**

```python
async def handle_policy_version(policy_number, new_content):
    # Find existing versions of this policy
    existing_versions = await db.filter_records(
        \"policy_details\",
        {\"policy_number\": policy_number}
    )

    if existing_versions:
        # This is an updated policy, not a duplicate
        version_number = len(existing_versions) + 1

        await db.insert_record(\"policy_details\", {
            \"policy_number\": policy_number,
            \"version\": version_number,
            \"previous_version_id\": existing_versions[-1]['file_id'],
            \"is_active\": True,
            # ... other fields
        })

        # Mark previous version as inactive
        await db.update_one_record(
            \"policy_details\",
            {\"is_active\": False},
            {\"file_id\": existing_versions[-1]['file_id']}
        )
```

**7. Deduplication at ingestion layer (before processing):**

```python
# Lambda function that checks duplicates before queuing
def lambda_handler(event, context):
    s3_key = event['Records'][0]['s3']['object']['key']

    # Download file
    obj = s3.get_object(Bucket=bucket, Key=s3_key)
    content = obj['Body'].read()

    # Compute hash
    file_hash = hashlib.sha256(content).hexdigest()

    # Check DynamoDB for duplicate
    dynamodb = boto3.resource('dynamodb')
    table = dynamodb.Table('DocumentHashes')

    response = table.get_item(Key={'hash': file_hash})

    if 'Item' in response:
        # Duplicate! Move to duplicates folder
        s3.copy_object(
            Bucket=bucket,
            CopySource={'Bucket': bucket, 'Key': s3_key},
            Key=s3_key.replace('landing/', 'duplicates/')
        )
        s3.delete_object(Bucket=bucket, Key=s3_key)

        # Send notification
        sns.publish(
            TopicArn='arn:aws:sns:topic:duplicates',
            Message=f\"Duplicate document detected: {s3_key}\"
        )

        return {'statusCode': 200, 'body': 'Duplicate skipped'}

    # Not duplicate, store hash and proceed
    table.put_item(Item={
        'hash': file_hash,
        's3_key': s3_key,
        'timestamp': int(time.time())
    })

    # Queue for processing
    sqs.send_message(...)

    return {'statusCode': 200, 'body': 'Queued for processing'}
```

**Duplicate handling policy:**

- **Exact duplicates (100% match)**: Skip processing, return reference to original
- **Near duplicates (95-99% match)**: Flag for review, require user confirmation
- **Policy updates (same policy_number, different content)**: Version and process
- **Filename duplicates**: Weak signal, log warning but process

This saves compute costs and prevents data inconsistencies from processing the same document multiple times."

---

### Q3: How do you handle failures and retries in a data pipeline?

"Failures are inevitable in any pipeline. Here's my comprehensive retry and error handling strategy:

**1. Categorize failures (different handling for each):**

```python
class FailureCategory(Enum):
    TRANSIENT = \"transient\"  # Retry automatically
    PERMANENT = \"permanent\"  # Don't retry, needs manual intervention
    DATA_QUALITY = \"data_quality\"  # Document issue, not system issue
    RATE_LIMIT = \"rate_limit\"  # Backoff and retry

async def categorize_failure(exception: Exception) -> FailureCategory:
    if isinstance(exception, (TimeoutError, ConnectionError)):
        return FailureCategory.TRANSIENT

    if isinstance(exception, OpenAI.RateLimitError):
        return FailureCategory.RATE_LIMIT

    if isinstance(exception, (PyPDF2.PdfReadError, fitz.FileDataError)):
        return FailureCategory.DATA_QUALITY

    # Unknown errors are permanent until investigated
    return FailureCategory.PERMANENT
```

**2. Exponential backoff with jitter:**

```python
import random
import asyncio

async def retry_with_backoff(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return await func()

        except Exception as e:
            category = await categorize_failure(e)

            if category == FailureCategory.PERMANENT:
                # Don't retry
                raise

            if category == FailureCategory.DATA_QUALITY:
                # Move to failed queue
                await handle_data_quality_failure(e)
                raise

            if attempt == max_retries - 1:
                # Last attempt failed
                raise

            # Calculate backoff (exponential + jitter)
            base_delay = 2 ** attempt  # 1s, 2s, 4s
            jitter = random.uniform(0, 1)
            delay = base_delay + jitter

            logger.warning(f\"Attempt {attempt + 1} failed: {e}. Retrying in {delay:.2f}s\")
            await asyncio.sleep(delay)
```

**3. Circuit breaker pattern (for external services):**

```python
from datetime import datetime, timedelta

class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.failures = 0
        self.last_failure_time = None
        self.state = \"CLOSED\"  # CLOSED, OPEN, HALF_OPEN

    async def call(self, func):
        if self.state == \"OPEN\":
            # Check if timeout has passed
            if datetime.utcnow() - self.last_failure_time > timedelta(seconds=self.timeout):
                self.state = \"HALF_OPEN\"
                logger.info(\"Circuit breaker: Trying half-open state\")
            else:
                raise Exception(\"Circuit breaker is OPEN. Service unavailable.\")

        try:
            result = await func()

            # Success in HALF_OPEN state → close circuit
            if self.state == \"HALF_OPEN\":
                self.state = \"CLOSED\"
                self.failures = 0
                logger.info(\"Circuit breaker: Closed\")

            return result

        except Exception as e:
            self.failures += 1
            self.last_failure_time = datetime.utcnow()

            # Open circuit if threshold reached
            if self.failures >= self.failure_threshold:
                self.state = \"OPEN\"
                logger.error(f\"Circuit breaker: Opened after {self.failures} failures\")

            raise

# Usage
azure_openai_circuit_breaker = CircuitBreaker(failure_threshold=5, timeout=120)

async def call_llm_with_circuit_breaker(prompt):
    return await azure_openai_circuit_breaker.call(
        lambda: azure_chat_openai.ainvoke(prompt)
    )
```

**4. Dead letter queue (DLQ) for failed messages:**

```python
# SQS configuration
main_queue = sqs.create_queue(
    QueueName='policy-processing',
    Attributes={
        'RedrivePolicy': json.dumps({
            'deadLetterTargetArn': 'arn:aws:sqs:us-east-1:123:policy-processing-dlq',
            'maxReceiveCount': 3  # After 3 failures, move to DLQ
        })
    }
)

# Process DLQ periodically (manual review)
async def process_dead_letter_queue():
    messages = sqs.receive_message(
        QueueUrl=dlq_url,
        MaxNumberOfMessages=10
    )

    for message in messages.get('Messages', []):
        body = json.loads(message['Body'])

        # Log for manual investigation
        logger.error(f\"DLQ message: {body}\")

        # Send alert
        await send_alert(f\"Document failed processing 3 times: {body['s3_key']}\")

        # Optionally: Route to manual review queue
        await db.insert_record(\"manual_review_queue\", {
            \"s3_key\": body['s3_key'],
            \"failure_reason\": body.get('error'),
            \"attempts\": 3,
            \"status\": \"pending_review\"
        })
```

**5. Partial failure handling (save progress):**

```python
async def process_with_checkpoints(file_id):
    try:
        # Checkpoint 1: Text extraction
        if not await is_completed(file_id, \"text_extraction\"):
            await extract_text(file_id)
            await mark_completed(file_id, \"text_extraction\")

        # Checkpoint 2: Policy details
        if not await is_completed(file_id, \"policy_details\"):
            await extract_policy_details(file_id)
            await mark_completed(file_id, \"policy_details\")

        # Checkpoint 3: Benefits
        if not await is_completed(file_id, \"benefits\"):
            await extract_benefits(file_id)
            await mark_completed(file_id, \"benefits\")

    except Exception as e:
        # Save error state
        await db.update_one_record(
            \"extraction_metadata\",
            {
                \"file_status\": \"failed\",
                \"error\": str(e),
                \"failed_step\": await get_current_step(file_id)
            },
            {\"file_id\": file_id}
        )
        raise

async def is_completed(file_id, step):
    metadata = await db.filter_records(\"extraction_metadata\", {\"file_id\": file_id})
    return metadata[-1].get(f\"{step}_completed\", False)

async def mark_completed(file_id, step):
    await db.update_one_record(
        \"extraction_metadata\",
        {f\"{step}_completed\": True},
        {\"file_id\": file_id}
    )
```

**6. Failure notifications:**

```python
async def handle_failure(file_id, error, step):
    # Log
    logger.error(f\"Pipeline failure at {step} for {file_id}: {error}\")

    # Update database
    await db.update_one_record(
        \"extraction_metadata\",
        {
            \"file_status\": \"failed\",
            \"failed_step\": step,
            \"error_message\": str(error),
            \"failed_at\": datetime.utcnow()
        },
        {\"file_id\": file_id}
    )

    # Send SNS notification
    sns.publish(
        TopicArn='arn:aws:sns:topic:processing-failures',
        Subject=f\"Processing failed: {file_id}\",
        Message=json.dumps({
            \"file_id\": file_id,
            \"step\": step,
            \"error\": str(error),
            \"timestamp\": datetime.utcnow().isoformat()
        })
    )

    # Optionally: Create Jira ticket for investigation
    await create_jira_ticket(
        title=f\"Document processing failed: {file_id}\",
        description=f\"Step: {step}\\nError: {error}\",
        priority=\"High\"
    )
```

**7. Retry with different strategies:**

```python
async def extract_benefits_with_fallback(file_id):
    try:
        # Primary strategy: GPT-4o-mini
        return await extract_with_gpt4o_mini(file_id)

    except Exception as e:
        logger.warning(f\"GPT-4o-mini failed: {e}. Trying GPT-4o\")

        try:
            # Fallback 1: GPT-4o (more powerful, more expensive)
            return await extract_with_gpt4o(file_id)

        except Exception as e2:
            logger.warning(f\"GPT-4o failed: {e2}. Trying simplified prompt\")

            # Fallback 2: Simplified prompt (less structured)
            return await extract_with_simple_prompt(file_id)
```

**8. Monitoring and alerting:**

```python
# Track failure rates
async def track_failure_metrics():
    # Get recent processing attempts
    recent = await db.filter_records(
        \"extraction_metadata\",
        {
            \"current_timestamp\": {
                \"$gte\": (datetime.utcnow() - timedelta(hours=1)).strftime(\"%m-%d-%Y %H:%M:%S\")
            }
        }
    )

    total = len(recent)
    failed = len([r for r in recent if r.get('file_status') == 'failed'])

    failure_rate = failed / total if total > 0 else 0

    # Alert if failure rate > 10%
    if failure_rate > 0.1:
        await send_alert(
            f\"High failure rate: {failure_rate*100:.1f}% ({failed}/{total}) in last hour\",
            severity=\"critical\"
        )

    # Publish metric to CloudWatch
    cloudwatch.put_metric_data(
        Namespace='PolicyProcessing',
        MetricData=[{
            'MetricName': 'FailureRate',
            'Value': failure_rate,
            'Unit': 'Percent'
        }]
    )
```

**9. Manual retry interface:**

```python
@router.post(\"/retry/{file_id}\")
async def retry_failed_document(
    file_id: str,
    from_step: str = Query(None),  # Optional: retry from specific step
    current_user: User = Depends(require_role([\"admin\", \"analyst\"]))
):
    metadata = await db.filter_records(\"extraction_metadata\", {\"file_id\": file_id})

    if not metadata or metadata[-1].get('file_status') != 'failed':
        raise HTTPException(400, \"Document is not in failed state\")

    # Reset status
    await db.update_one_record(
        \"extraction_metadata\",
        {
            \"file_status\": \"retry_queued\",
            \"retry_from_step\": from_step or metadata[-1].get('failed_step'),
            \"retried_by\": current_user.username,
            \"retried_at\": datetime.utcnow()
        },
        {\"file_id\": file_id}
    )

    # Re-queue for processing
    await queue_for_processing(file_id)

    return {\"status\": \"retry_queued\", \"file_id\": file_id}
```

**Failure handling policy:**

- Transient errors (network, timeout): Auto-retry with backoff (max 3 attempts)
- Rate limits: Backoff and retry with circuit breaker
- Data quality issues: Move to manual review queue
- LLM failures: Try fallback models
- After 3 failures: Dead letter queue + alert

This ensures pipelines are resilient and can recover from most failures automatically."

---

### Q4: How would you implement data validation and quality checks in the pipeline?

"Data quality is critical for insurance documents. Bad data in = bad results out. Here's my comprehensive validation strategy:

**Stage 1: Input validation (at ingestion):**

```python
async def validate_uploaded_document(file: UploadFile):
    errors = []

    # 1. File type validation
    if not file.filename.lower().endswith('.pdf'):
        errors.append(\"Only PDF files are accepted\")

    # 2. File size validation
    content = await file.read()
    file_size_mb = len(content) / (1024 * 1024)

    if file_size_mb > 100:
        errors.append(f\"File too large: {file_size_mb:.1f}MB (max 100MB)\")

    if file_size_mb < 0.1:
        errors.append(f\"File too small: {file_size_mb:.1f}MB (min 0.1MB)\")

    # 3. Valid PDF structure
    try:
        pdf = PyPDF2.PdfReader(io.BytesIO(content))

        # Check encryption
        if pdf.is_encrypted:
            errors.append(\"PDF is password-protected\")

        # Check page count
        if len(pdf.pages) < 5:
            errors.append(f\"PDF has only {len(pdf.pages)} pages (minimum 5 for a policy)\")

        # Check if PDF has extractable text
        first_page_text = pdf.pages[0].extract_text()
        if not first_page_text or len(first_page_text.strip()) < 100:
            errors.append(\"PDF appears to be scanned/image-only (no extractable text)\")

    except Exception as e:
        errors.append(f\"Invalid PDF structure: {str(e)}\")

    # Return validation result
    if errors:
        return {\"valid\": False, \"errors\": errors}

    return {\"valid\": True, \"warnings\": []}
```

**Stage 2: Text extraction quality check:**

```python
async def validate_extracted_text(extracted_text_by_page):
    issues = []

    # Check each page
    for page_num, text in extracted_text_by_page.items():
        # Empty pages
        if not text or len(text.strip()) < 50:
            issues.append({
                \"page\": page_num,
                \"severity\": \"warning\",
                \"issue\": \"Page appears empty or has very little text\"
            })

        # Gibberish detection (high ratio of non-alphanumeric)
        alphanumeric = sum(c.isalnum() for c in text)
        if len(text) > 0 and alphanumeric / len(text) < 0.5:
            issues.append({
                \"page\": page_num,
                \"severity\": \"error\",
                \"issue\": \"Page contains mostly garbled/non-readable text\"
            })

    # Overall text volume check
    total_text = \" \".join(extracted_text_by_page.values())
    if len(total_text) < 1000:
        issues.append({
            \"page\": \"all\",
            \"severity\": \"error\",
            \"issue\": \"Total extracted text is too short for a policy document\"
        })

    return {
        \"quality_score\": calculate_quality_score(issues),
        \"issues\": issues
    }

def calculate_quality_score(issues):
    base_score = 100
    for issue in issues:
        if issue[\"severity\"] == \"error\":
            base_score -= 20
        elif issue[\"severity\"] == \"warning\":
            base_score -= 5
    return max(0, base_score)
```

**Stage 3: Policy details validation:**

```python
from pydantic import BaseModel, validator

class PolicyDetailsValidated(BaseModel):
    policy_number: str
    policy_type: str
    policy_insurer_name: str
    policy_start_date: str
    policy_end_date: str

    @validator('policy_number')
    def validate_policy_number(cls, v):
        if not v or v == \"Not Available\":
            raise ValueError(\"Policy number is required\")
        # Check format (alphanumeric with hyphens)
        if not re.match(r'^[A-Z0-9-]+$', v):
            raise ValueError(\"Invalid policy number format\")
        return v

    @validator('policy_start_date', 'policy_end_date')
    def validate_dates(cls, v):
        if not v or v == \"Not Available\":
            raise ValueError(\"Date is required\")

        # Try to parse date
        try:
            parsed = dateutil.parser.parse(v)
            return parsed.strftime(\"%m-%d-%Y\")
        except:
            raise ValueError(f\"Invalid date format: {v}\")

    @validator('policy_end_date')
    def validate_date_range(cls, v, values):
        if 'policy_start_date' in values:
            start = dateutil.parser.parse(values['policy_start_date'])
            end = dateutil.parser.parse(v)

            if end < start:
                raise ValueError(\"End date cannot be before start date\")

            # Check for unreasonably long policies (>5 years)
            if (end - start).days > 5 * 365:
                raise ValueError(\"Policy period exceeds 5 years (unusual)\")

        return v
```

**Stage 4: Benefits validation:**

```python
async def validate_extracted_benefits(benefits):
    validation_results = {
        \"valid\": True,
        \"errors\": [],
        \"warnings\": []
    }

    if not benefits or len(benefits) == 0:
        validation_results[\"valid\"] = False
        validation_results[\"errors\"].append(\"No benefits extracted\")
        return validation_results

    # Check minimum expected benefits (insurance policies typically have 20+)
    total_benefits = sum(len(cat[\"benefit_names\"]) for cat in benefits)
    if total_benefits < 5:
        validation_results[\"warnings\"].append(
            f\"Only {total_benefits} benefits found (expected 20+)\"
        )

    # Validate each benefit
    for category in benefits:
        # Check headers
        if not category.get(\"benefit_header\"):
            validation_results[\"errors\"].append(\"Missing benefit header\")

        for benefit in category[\"benefit_names\"]:
            # Required fields
            if not benefit.get(\"benefit_name\"):
                validation_results[\"errors\"].append(\"Benefit missing name\")

            # Page numbers should be valid
            page = benefit.get(\"benefit_page\", 0)
            if page <= 0:
                validation_results[\"warnings\"].append(
                    f\"Invalid page number for benefit: {benefit.get('benefit_name')}\"
                )

            # Benefit limits should follow patterns
            limit = benefit.get(\"benefit_limit\")
            if limit:
                valid_patterns = [
                    r'\\d+',  # Numeric
                    r'\\d+%',  # Percentage
                    r'Paid in Full',
                    r'Full Refund',
                    r'Not Covered'
                ]

                if not any(re.search(pattern, str(limit)) for pattern in valid_patterns):
                    validation_results[\"warnings\"].append(
                        f\"Unusual benefit limit format: {limit} for {benefit['benefit_name']}\"
                    )

    if validation_results[\"errors\"]:
        validation_results[\"valid\"] = False

    return validation_results
```

**Stage 5: Cross-validation (metadata vs benefits):**

```python
async def cross_validate(policy_details, benefits, extracted_text):
    issues = []

    # 1. Check if policy dates in metadata match dates mentioned in benefits
    for category in benefits:
        for benefit in category[\"benefit_names\"]:
            # Some benefits mention coverage periods
            if \"annual\" in benefit[\"benefit_name\"].lower():
                # Could validate this matches policy period
                pass

    # 2. Check insurer name consistency
    insurer = policy_details[\"policy_insurer_name\"]
    full_text = \" \".join(extracted_text.values())

    # Insurer name should appear multiple times in document
    mentions = full_text.lower().count(insurer.lower())
    if mentions < 3:
        issues.append({
            \"type\": \"insurer_validation\",
            \"severity\": \"warning\",
            \"message\": f\"Insurer '{insurer}' only mentioned {mentions} times in document\"
        })

    # 3. Validate benefit page numbers are within document page range
    max_page = len(extracted_text)
    for category in benefits:
        for benefit in category[\"benefit_names\"]:
            page = benefit.get(\"benefit_page\", 0)
            if page > max_page:
                issues.append({
                    \"type\": \"page_number\",
                    \"severity\": \"error\",
                    \"message\": f\"Benefit page {page} exceeds document pages ({max_page})\"
                })

    return {\"cross_validation_issues\": issues}
```

**Stage 6: Business rule validation:**

```python
async def validate_business_rules(policy_details, benefits):
    violations = []

    # Rule 1: Health insurance must have certain mandatory benefits
    if \"health\" in policy_details[\"policy_type\"].lower():
        mandatory_benefits = [\"Hospitalization\", \"Emergency\"]

        for mandatory in mandatory_benefits:
            found = False
            for category in benefits:
                for benefit in category[\"benefit_names\"]:
                    if mandatory.lower() in benefit[\"benefit_name\"].lower():
                        found = True
                        break

            if not found:
                violations.append(f\"Missing mandatory benefit: {mandatory}\")

    # Rule 2: Premium amount should be reasonable
    try:
        premium = float(policy_details.get(\"policy_premium_amount\", \"0\").replace(\",\", \"\"))
        if premium > 10000000:  # $10M
            violations.append(f\"Premium amount seems unusually high: ${premium:,.0f}\")
        if premium < 1000:
            violations.append(f\"Premium amount seems unusually low: ${premium:,.0f}\")
    except:
        pass

    return {\"business_rule_violations\": violations}
```

**Stage 7: Quality gates (block processing if quality too low):**

```python
async def apply_quality_gates(file_id, validation_results):
    # Combine all validation results
    quality_score = validation_results[\"quality_score\"]
    errors = validation_results.get(\"errors\", [])

    # Gate 1: Block if quality score < 60
    if quality_score < 60:
        await db.update_one_record(
            \"extraction_metadata\",
            {
                \"file_status\": \"quality_check_failed\",
                \"quality_score\": quality_score,
                \"quality_errors\": errors
            },
            {\"file_id\": file_id}
        )

        # Send to manual review
        await send_to_manual_review_queue(file_id, \"Low quality score\")
        return False

    # Gate 2: Block if critical errors
    critical_errors = [e for e in errors if \"required\" in e.lower()]
    if critical_errors:
        await send_to_manual_review_queue(file_id, \"Missing required fields\")
        return False

    # Passed all gates
    return True
```

**Monitoring quality metrics:**

```python
async def track_quality_metrics():
    # Get recent processed documents
    recent = await db.filter_records(
        \"extraction_metadata\",
        {
            \"current_timestamp\": {
                \"$gte\": (datetime.utcnow() - timedelta(days=7)).strftime(\"%m-%d-%Y %H:%M:%S\")
            }
        }
    )

    # Calculate metrics
    avg_quality_score = np.mean([r.get(\"quality_score\", 0) for r in recent])
    manual_review_rate = len([r for r in recent if r.get(\"file_status\") == \"manual_review\"]) / len(recent)

    # Alert if quality drops
    if avg_quality_score < 75:
        await send_alert(f\"Average quality score dropped to {avg_quality_score:.1f}\")

    return {
        \"avg_quality_score\": avg_quality_score,
        \"manual_review_rate\": manual_review_rate,
        \"total_processed\": len(recent)
    }
```

Quality validation ensures we catch bad data early before it causes downstream issues."

---

### Q5: How would you implement monitoring and observability for the data pipeline?

"For a production pipeline at Marsh McLennan scale, comprehensive monitoring is essential. Here's my full observability strategy:

**1. Metrics (CloudWatch):**

```python
import boto3

cloudwatch = boto3.client('cloudwatch')

async def publish_pipeline_metrics(file_id, step, duration_ms, status):
    # Publish custom metrics
    cloudwatch.put_metric_data(
        Namespace='PolicyProcessing',
        MetricData=[
            {
                'MetricName': 'ProcessingDuration',
                'Dimensions': [
                    {'Name': 'Step', 'Value': step},
                    {'Name': 'Status', 'Value': status}
                ],
                'Value': duration_ms,
                'Unit': 'Milliseconds'
            },
            {
                'MetricName': 'DocumentsProcessed',
                'Dimensions': [{'Name': 'Step', 'Value': step}],
                'Value': 1,
                'Unit': 'Count'
            }
        ]
    )

# Usage in pipeline
import time

async def extract_benefits_with_metrics(file_id):
    start = time.time()
    status = \"success\"

    try:
        result = await extract_benefits(file_id)
        return result
    except Exception as e:
        status = \"failed\"
        raise
    finally:
        duration_ms = (time.time() - start) * 1000
        await publish_pipeline_metrics(file_id, \"benefit_extraction\", duration_ms, status)
```

**2. Distributed tracing (AWS X-Ray):**

```python
from aws_xray_sdk.core import xray_recorder
from aws_xray_sdk.ext.aiohttp.client import aws_xray_trace_config

# Instrument FastAPI
from aws_xray_sdk.core import patch_all
patch_all()

@router.get(\"/{file_id}\")
@xray_recorder.capture(\"extract_benefits\")
async def extract_benefits(file_id: str):
    # Subsegment for database query
    with xray_recorder.capture(\"query_metadata\"):
        metadata = await db.filter_records(\"extraction_metadata\", {\"file_id\": file_id})

    # Subsegment for LLM call
    with xray_recorder.capture(\"llm_extraction\"):
        result = await azure_chat_openai.ainvoke(prompt)

    # Subsegment for database insert
    with xray_recorder.capture(\"insert_benefits\"):
        await db.insert_record(\"policy_benefits\", result)

    return result
```

This creates a trace showing the entire request flow with timing for each step.

**3. Structured logging (JSON format for easy parsing):**

```python
import json
import logging

class JSONFormatter(logging.Formatter):
    def format(self, record):
        log_data = {
            \"timestamp\": datetime.utcnow().isoformat(),
            \"level\": record.levelname,
            \"message\": record.getMessage(),
            \"module\": record.module,
            \"function\": record.funcName,
            \"line\": record.lineno
        }

        # Add extra fields if available
        if hasattr(record, 'file_id'):
            log_data['file_id'] = record.file_id
        if hasattr(record, 'duration_ms'):
            log_data['duration_ms'] = record.duration_ms

        return json.dumps(log_data)

# Configure logger
handler = logging.StreamHandler()
handler.setFormatter(JSONFormatter())
logger.addHandler(handler)

# Usage
logger.info(\"Benefit extraction started\", extra={
    \"file_id\": file_id,
    \"step\": \"benefit_extraction\"
})
```

**4. Dashboard (Grafana + CloudWatch):**

Create dashboards showing:

- **Throughput**: Documents processed per hour
- **Latency**: P50, P90, P99 processing times by step
- **Error rate**: Percentage of failed extractions
- **Queue depth**: SQS message backlog
- **Cost**: Azure OpenAI API costs per day

```python
# CloudWatch dashboard definition
dashboard_body = {
    \"widgets\": [
        {
            \"type\": \"metric\",
            \"properties\": {
                \"metrics\": [
                    [\"PolicyProcessing\", \"DocumentsProcessed\", {\"stat\": \"Sum\", \"period\": 300}]
                ],
                \"title\": \"Documents Processed (Last 24h)\"
            }
        },
        {
            \"type\": \"metric\",
            \"properties\": {
                \"metrics\": [
                    [\"PolicyProcessing\", \"ProcessingDuration\", {\"stat\": \"Average\"}],
                    [\"...\", {\"stat\": \"p99\"}]
                ],
                \"title\": \"Processing Time (Avg & P99)\"
            }
        }
    ]
}

cloudwatch.put_dashboard(
    DashboardName='PolicyProcessingDashboard',
    DashboardBody=json.dumps(dashboard_body)
)
```

**5. Alerting (SNS + PagerDuty):**

```python
async def check_sla_and_alert():
    # Check if processing is keeping up
    queue_depth = await get_sqs_queue_depth()

    if queue_depth > 1000:
        await send_alert(
            f\"Queue backlog: {queue_depth} messages\",
            severity=\"warning\"
        )

    # Check error rate
    error_rate = await calculate_error_rate(last_hours=1)

    if error_rate > 0.1:  # 10%
        await send_alert(
            f\"High error rate: {error_rate*100:.1f}%\",
            severity=\"critical\"
        )

    # Check processing latency
    avg_latency = await get_avg_latency(last_hours=1)

    if avg_latency > 5 * 60 * 1000:  # 5 minutes
        await send_alert(
            f\"High latency: {avg_latency/1000:.1f}s average\",
            severity=\"warning\"
        )

async def send_alert(message, severity=\"info\"):
    # Send to SNS
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:123:policy-alerts',
        Subject=f\"[{severity.upper()}] Policy Processing Alert\",
        Message=message
    )

    # Critical alerts also go to PagerDuty
    if severity == \"critical\":
        requests.post('https://events.pagerduty.com/v2/enqueue', json={
            \"routing_key\": os.getenv(\"PAGERDUTY_KEY\"),
            \"event_action\": \"trigger\",
            \"payload\": {
                \"summary\": message,
                \"severity\": \"critical\",
                \"source\": \"policy-processing-pipeline\"
            }
        })
```

**6. Health checks:**

```python
@router.get(\"/health\")
async def health_check():
    checks = {}

    # Database health
    try:
        await db.db.command(\"ping\")
        checks[\"database\"] = \"healthy\"
    except:
        checks[\"database\"] = \"unhealthy\"

    # Azure OpenAI health
    try:
        await azure_chat_openai.ainvoke(\"test\", max_tokens=5, timeout=5)
        checks[\"azure_openai\"] = \"healthy\"
    except:
        checks[\"azure_openai\"] = \"unhealthy\"

    # S3 health
    try:
        s3.head_bucket(Bucket='policy-ingestion')
        checks[\"s3\"] = \"healthy\"
    except:
        checks[\"s3\"] = \"unhealthy\"

    # Overall health
    healthy = all(status == \"healthy\" for status in checks.values())

    return {
        \"status\": \"healthy\" if healthy else \"degraded\",
        \"checks\": checks,
        \"timestamp\": datetime.utcnow().isoformat()
    }

# External monitoring (pingdom, StatusCake) hits this every minute
```

**7. Cost monitoring:**

```python
async def track_llm_costs():
    # Get recent audit logs
    recent_logs = await db.filter_records(
        \"audit_logs\",
        {
            \"action\": {\"$in\": [\"policy_details_extraction\", \"benefit_extraction\"]},
            \"timestamp\": {\"$gte\": datetime.utcnow() - timedelta(days=1)}
        }
    )

    # Calculate tokens used
    total_input_tokens = sum(log.get(\"input_tokens\", 0) for log in recent_logs)
    total_output_tokens = sum(log.get(\"output_tokens\", 0) for log in recent_logs)

    # GPT-4o-mini pricing: $0.150 per million input, $0.600 per million output
    cost_input = (total_input_tokens / 1_000_000) * 0.150
    cost_output = (total_output_tokens / 1_000_000) * 0.600
    total_cost = cost_input + cost_output

    # Publish to CloudWatch
    cloudwatch.put_metric_data(
        Namespace='PolicyProcessing',
        MetricData=[{
            'MetricName': 'LLMCost',
            'Value': total_cost,
            'Unit': 'None'  # Dollars
        }]
    )

    # Alert if costs spike
    if total_cost > 100:  # $100/day threshold
        await send_alert(f\"High LLM costs: ${total_cost:.2f} in last 24h\")

    return {
        \"input_tokens\": total_input_tokens,
        \"output_tokens\": total_output_tokens,
        \"cost_usd\": total_cost
    }
```

For Marsh McLennan, I'd set up full observability with real-time dashboards, alerts, and cost tracking to ensure the pipeline runs smoothly at scale."

---

