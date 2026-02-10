# ROLE-SPECIFIC: DATA ENGINEER

**Comprehensive Interview Prep for Data Engineer Positions**

---

## 📋 What Interviewers Look For

| Area | What They Want | How to Demonstrate |
|------|----------------|-------------------|
| **ETL/ELT Pipelines** | Build scalable data pipelines | Talk about PySpark, Glue, Airflow |
| **Data Quality** | Ensure data reliability | Show validation frameworks |
| **Performance Optimization** | Handle large-scale data | Share optimization wins (2hr → 20min) |
| **Cloud Platforms** | AWS/Azure/GCP experience | Discuss S3, Glue, Redshift, Databricks |
| **Real-time Processing** | Streaming data | Kafka, Kinesis, Spark Streaming |

---

## Q1: Design a data pipeline for ingesting data from 100+ sources

**Answer:**

**My Real Implementation (Multi-Carrier Insurance Data):**

### Architecture Overview

```
100+ Carriers (CSV/JSON/XML/Fixed-width)
    ↓
S3 Landing Zone (Raw)
    ↓
AWS Glue (PySpark ETL)
    ↓
S3 Curated Zone (Parquet)
    ↓
Redshift (Analytics) + MongoDB (Operational)
```

### Design Decisions

**1. Landing Zone Strategy**

```python
# S3 folder structure
s3://data-lake/
    raw/
        carrier-001/2025/01/15/claims_20250115.csv
        carrier-002/2025/01/15/policies_20250115.json
        carrier-003/2025/01/15/members_20250115.xml
    curated/
        claims/year=2025/month=01/day=15/claims.parquet
        policies/year=2025/month=01/day=15/policies.parquet
```

**Why this structure:**
- Partitioned by date → Enable partition pruning
- Separate raw/curated → Raw = immutable source of truth
- Carrier-specific folders → Easy to reprocess single carrier

---

**2. Schema Registry (Handle 100+ Different Schemas)**

```python
# app/pipeline/schema_registry.py
from typing import Dict, Any
from pydantic import BaseModel

class CarrierSchema(BaseModel):
    carrier_id: str
    schema_version: str
    field_mappings: Dict[str, str]  # Source field → canonical field

# Example: Carrier A schema
CARRIER_A_SCHEMA = CarrierSchema(
    carrier_id="carrier-001",
    schema_version="v2.1",
    field_mappings={
        "claim_id": "id",              # Carrier A calls it "id"
        "policy_num": "policy_id",     # Carrier A calls it "policy_num"
        "claim_amt": "claim_amount"    # Carrier A calls it "claim_amt"
    }
)

# Example: Carrier B schema
CARRIER_B_SCHEMA = CarrierSchema(
    carrier_id="carrier-002",
    schema_version="v1.0",
    field_mappings={
        "claimID": "id",               # Carrier B calls it "claimID"
        "policyNumber": "policy_id",   # Different naming
        "claimAmount": "claim_amount"
    }
)

# Canonical schema (target)
class CanonicalClaim(BaseModel):
    id: str
    policy_id: str
    claim_amount: float
    carrier_id: str
    ingestion_timestamp: datetime


def transform_to_canonical(row: Dict, carrier_id: str) -> CanonicalClaim:
    """Transform carrier-specific schema to canonical."""

    schema = get_schema(carrier_id)

    canonical_data = {}
    for canonical_field, source_field in schema.field_mappings.items():
        canonical_data[canonical_field] = row.get(source_field)

    canonical_data['carrier_id'] = carrier_id
    canonical_data['ingestion_timestamp'] = datetime.now()

    return CanonicalClaim(**canonical_data)
```

**Why this matters:**
- **Decoupling:** Downstream systems depend on canonical schema, not carrier schemas
- **Extensibility:** Adding carrier 101 doesn't break existing code
- **Versioning:** Track schema changes over time

---

**3. Glue ETL Pipeline (PySpark)**

```python
# glue_jobs/transform_claims.py
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job
from pyspark.sql import functions as F

args = getResolvedOptions(sys.argv, ['JOB_NAME', 'carrier_id', 'date'])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Read raw data
raw_path = f"s3://data-lake/raw/{args['carrier_id']}/{args['date']}/"
df = spark.read.format("csv").option("header", "true").load(raw_path)

# Get schema mapping
schema_mapping = get_schema_mapping(args['carrier_id'])

# Transform to canonical schema
canonical_df = df.select([
    F.col(source_field).alias(canonical_field)
    for canonical_field, source_field in schema_mapping.items()
])

# Add metadata
canonical_df = canonical_df.withColumn("carrier_id", F.lit(args['carrier_id']))
canonical_df = canonical_df.withColumn("ingestion_timestamp", F.current_timestamp())

# Data quality checks
canonical_df = canonical_df.filter(F.col("id").isNotNull())  # No null IDs
canonical_df = canonical_df.filter(F.col("claim_amount") > 0)  # Positive amounts

# Write to curated zone (Parquet + partitioned)
output_path = f"s3://data-lake/curated/claims/"
canonical_df.write.mode("append").partitionBy("year", "month", "day").parquet(output_path)

job.commit()
```

---

**4. Orchestration (AWS Step Functions)**

```json
{
  "Comment": "Multi-carrier data ingestion workflow",
  "StartAt": "DetectNewFiles",
  "States": {
    "DetectNewFiles": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:us-east-1:123:function:detect-new-files",
      "Next": "ProcessCarriers"
    },
    "ProcessCarriers": {
      "Type": "Map",
      "ItemsPath": "$.carriers",
      "MaxConcurrency": 10,
      "Iterator": {
        "StartAt": "ValidateSchema",
        "States": {
          "ValidateSchema": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:us-east-1:123:function:validate-schema",
            "Next": "RunGlueJob"
          },
          "RunGlueJob": {
            "Type": "Task",
            "Resource": "arn:aws:states:::glue:startJobRun.sync",
            "Parameters": {
              "JobName": "transform-claims",
              "Arguments": {
                "--carrier_id.$": "$.carrier_id",
                "--date.$": "$.date"
              }
            },
            "Next": "DataQualityCheck"
          },
          "DataQualityCheck": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:us-east-1:123:function:data-quality-check",
            "End": true
          }
        }
      },
      "End": true
    }
  }
}
```

---

### Scale & Performance

**Handling 5-10 Million Events/Day:**

```python
# PySpark optimizations
# 1. Broadcast small lookup tables
carrier_lookup_df = spark.read.table("carrier_dim")  # Small table (100 carriers)

# Broadcast to all executors
from pyspark.sql.functions import broadcast
claims_df = claims_df.join(broadcast(carrier_lookup_df), "carrier_id")

# 2. Partition pruning
claims_df = spark.read.parquet("s3://data-lake/curated/claims/")
filtered = claims_df.filter(
    (F.col("year") == "2025") &
    (F.col("month") == "01") &
    (F.col("day") == "15")
)
# Only reads relevant partitions (10x faster)

# 3. Coalesce for writing
claims_df.coalesce(10).write.parquet(output_path)
# Reduces small files problem
```

**Result:** 2 hours → 20 minutes processing time

---

## Q2: How do you ensure data quality in pipelines?

**Answer:**

### Multi-Layer Data Quality Framework

**Layer 1: Schema Validation**

```python
# app/data_quality/schema_validation.py
from pyspark.sql import DataFrame
from pyspark.sql.types import StructType, StructField, StringType, DoubleType

EXPECTED_SCHEMA = StructType([
    StructField("id", StringType(), nullable=False),
    StructField("policy_id", StringType(), nullable=False),
    StructField("claim_amount", DoubleType(), nullable=False),
    StructField("carrier_id", StringType(), nullable=False)
])

def validate_schema(df: DataFrame) -> tuple[bool, list]:
    """Validate DataFrame schema."""

    errors = []

    # Check columns exist
    expected_cols = set(EXPECTED_SCHEMA.fieldNames())
    actual_cols = set(df.columns)

    missing_cols = expected_cols - actual_cols
    if missing_cols:
        errors.append(f"Missing columns: {missing_cols}")

    extra_cols = actual_cols - expected_cols
    if extra_cols:
        errors.append(f"Extra columns: {extra_cols}")

    # Check data types
    for field in EXPECTED_SCHEMA.fields:
        if field.name in df.columns:
            actual_type = df.schema[field.name].dataType
            if actual_type != field.dataType:
                errors.append(f"Column {field.name}: expected {field.dataType}, got {actual_type}")

    return len(errors) == 0, errors
```

---

**Layer 2: Data Validation Rules**

```python
# app/data_quality/validation_rules.py
from pyspark.sql import DataFrame
from pyspark.sql import functions as F

class DataQualityRules:
    """Data quality validation rules."""

    @staticmethod
    def check_null_values(df: DataFrame, columns: list) -> dict:
        """Check for null values in required columns."""

        null_counts = df.select([
            F.sum(F.col(col).isNull().cast("int")).alias(col)
            for col in columns
        ]).collect()[0].asDict()

        return null_counts

    @staticmethod
    def check_value_ranges(df: DataFrame, column: str, min_val: float, max_val: float) -> int:
        """Check values are within expected range."""

        out_of_range = df.filter(
            (F.col(column) < min_val) | (F.col(column) > max_val)
        ).count()

        return out_of_range

    @staticmethod
    def check_referential_integrity(df: DataFrame, ref_df: DataFrame, join_key: str) -> int:
        """Check foreign key constraints."""

        # Left anti join: rows in df but not in ref_df
        orphaned = df.join(ref_df, on=join_key, how="left_anti").count()

        return orphaned

    @staticmethod
    def check_duplicates(df: DataFrame, key_columns: list) -> int:
        """Check for duplicate records."""

        total = df.count()
        distinct = df.select(key_columns).distinct().count()

        return total - distinct  # Number of duplicates


# Usage
rules = DataQualityRules()

# Check nulls
null_counts = rules.check_null_values(claims_df, ["id", "policy_id", "claim_amount"])
if any(count > 0 for count in null_counts.values()):
    raise ValueError(f"Null values found: {null_counts}")

# Check ranges
out_of_range = rules.check_value_ranges(claims_df, "claim_amount", min_val=0, max_val=10_000_000)
if out_of_range > 0:
    logger.warning(f"{out_of_range} claims have out-of-range amounts")

# Check referential integrity
orphaned = rules.check_referential_integrity(claims_df, policies_df, "policy_id")
if orphaned > 0:
    raise ValueError(f"{orphaned} claims reference non-existent policies")
```

---

**Layer 3: Statistical Checks (Anomaly Detection)**

```python
# app/data_quality/anomaly_detection.py
from pyspark.sql import functions as F

def detect_anomalies(df: DataFrame, date_column: str = "ingestion_date") -> dict:
    """Detect statistical anomalies."""

    # Get historical statistics
    historical_stats = df.filter(
        F.col(date_column) < F.current_date()
    ).agg(
        F.avg("claim_amount").alias("avg_amount"),
        F.stddev("claim_amount").alias("stddev_amount"),
        F.count("*").alias("avg_daily_count")
    ).collect()[0]

    # Get today's statistics
    today_stats = df.filter(
        F.col(date_column) == F.current_date()
    ).agg(
        F.avg("claim_amount").alias("today_avg"),
        F.count("*").alias("today_count")
    ).collect()[0]

    anomalies = {}

    # Check if today's average is >3 standard deviations from historical
    if abs(today_stats.today_avg - historical_stats.avg_amount) > 3 * historical_stats.stddev_amount:
        anomalies['avg_amount_spike'] = {
            "historical_avg": historical_stats.avg_amount,
            "today_avg": today_stats.today_avg,
            "deviation": abs(today_stats.today_avg - historical_stats.avg_amount) / historical_stats.stddev_amount
        }

    # Check if volume is significantly different
    if abs(today_stats.today_count - historical_stats.avg_daily_count) / historical_stats.avg_daily_count > 0.5:
        anomalies['volume_change'] = {
            "historical_avg": historical_stats.avg_daily_count,
            "today": today_stats.today_count,
            "percent_change": (today_stats.today_count - historical_stats.avg_daily_count) / historical_stats.avg_daily_count * 100
        }

    return anomalies


# Alert on anomalies
anomalies = detect_anomalies(claims_df)
if anomalies:
    send_alert("Data quality anomalies detected", anomalies)
```

---

**Layer 4: Data Quality Score**

```python
# app/data_quality/scoring.py
def calculate_data_quality_score(df: DataFrame) -> float:
    """Calculate overall data quality score (0-100)."""

    total_rows = df.count()

    # Completeness (no nulls in required fields)
    required_fields = ["id", "policy_id", "claim_amount", "carrier_id"]
    complete_rows = df.dropna(subset=required_fields).count()
    completeness_score = (complete_rows / total_rows) * 100

    # Accuracy (values in valid ranges)
    valid_rows = df.filter(
        (F.col("claim_amount") > 0) &
        (F.col("claim_amount") < 10_000_000) &
        (F.col("carrier_id").isNotNull())
    ).count()
    accuracy_score = (valid_rows / total_rows) * 100

    # Uniqueness (no duplicates)
    distinct_rows = df.select("id").distinct().count()
    uniqueness_score = (distinct_rows / total_rows) * 100

    # Weighted average
    overall_score = (
        0.4 * completeness_score +
        0.4 * accuracy_score +
        0.2 * uniqueness_score
    )

    return overall_score


# Usage
quality_score = calculate_data_quality_score(claims_df)

if quality_score < 95:
    send_alert(f"Data quality score below threshold: {quality_score:.2f}%")

if quality_score < 80:
    raise ValueError(f"Data quality score too low: {quality_score:.2f}%. Blocking pipeline.")
```

---

## Q3: How do you optimize slow-running PySpark jobs?

**Answer:**

### My Real Optimization (2 Hours → 20 Minutes)

**Step 1: Profiling (Find Bottleneck)**

```python
# Add timing to each stage
from datetime import datetime

start_time = datetime.now()
df = spark.read.parquet("s3://data-lake/raw/claims/")
print(f"Read time: {(datetime.now() - start_time).total_seconds()}s")  # 5 min

start_time = datetime.now()
df = df.join(policies_df, "policy_id")
print(f"Join time: {(datetime.now() - start_time).total_seconds()}s")  # 90 min ← BOTTLENECK!

start_time = datetime.now()
df.write.parquet("s3://data-lake/curated/claims/")
print(f"Write time: {(datetime.now() - start_time).total_seconds()}s")  # 10 min
```

**Bottleneck identified:** Join taking 90 minutes

---

**Step 2: Analyze Join**

```python
# Check data skew
claims_df.groupBy("policy_id").count().orderBy(F.desc("count")).show(10)

# Result:
# policy_id    | count
# POL-12345    | 500,000  ← SKEW! 80% of claims from 3 policies
# POL-67890    | 400,000
# POL-11111    | 300,000
# POL-22222    | 1,000
# ...

# Root cause: Data skew on policy_id
```

---

**Step 3: Fix Data Skew (Salting)**

```python
# BEFORE: Skewed join (90 minutes)
result = claims_df.join(policies_df, "policy_id")

# AFTER: Salted join (15 minutes)
from pyspark.sql.functions import rand, array, explode

# Add salt to claims (distribute skewed keys)
claims_salted = claims_df.withColumn(
    "salt",
    (rand() * 10).cast("int")  # Random salt 0-9
)

# Replicate policies 10 times (match salt values)
policies_salted = policies_df.withColumn(
    "salt",
    explode(array(*[F.lit(i) for i in range(10)]))
)

# Join on policy_id AND salt
result = claims_salted.join(
    policies_salted,
    on=["policy_id", "salt"],
    how="inner"
)

# Remove salt column
result = result.drop("salt")

# Result: 90 min → 15 min (6x faster!)
```

**Why this works:** Skewed keys distributed across 10 partitions instead of 1

---

**Step 4: Other Optimizations**

```python
# Optimization 2: Broadcast join for small tables
carrier_df = spark.read.table("carrier_dim")  # 100 rows

# BEFORE: Shuffle join
result = claims_df.join(carrier_df, "carrier_id")

# AFTER: Broadcast join (no shuffle)
from pyspark.sql.functions import broadcast
result = claims_df.join(broadcast(carrier_df), "carrier_id")

# Optimization 3: Partition pruning
# BEFORE: Scan entire table
claims_df = spark.read.parquet("s3://data-lake/curated/claims/")
filtered = claims_df.filter(F.col("date") == "2025-01-15")

# AFTER: Only read relevant partitions
claims_df = spark.read.parquet("s3://data-lake/curated/claims/year=2025/month=01/day=15/")
# 100x less data scanned

# Optimization 4: Coalesce for small files
# BEFORE: 10,000 small files (slow to read)
df.write.parquet(output_path)

# AFTER: 100 optimally-sized files
df.coalesce(100).write.parquet(output_path)

# Optimization 5: Cache intermediate results
# BEFORE: Recompute df multiple times
df.filter(...).count()
df.filter(...).show()

# AFTER: Cache once, use multiple times
df = df.cache()
df.filter(...).count()
df.filter(...).show()
```

---

**Final Result:**
- Read: 5 min (unchanged)
- Join: 90 min → 15 min (salting + broadcast)
- Write: 10 min → 5 min (coalesce)
- **Total: 120 min → 25 min (5x faster!)**

---

## Q4: Explain Lambda architecture and when to use it

**Answer (Simple Explanation):**

**Lambda Architecture = Two pipelines running in parallel**

```
Batch Layer (slow, accurate) + Speed Layer (fast, approximate) = Complete view
```

### Architecture Diagram

```
Data Sources
    ↓
    ├─────────────────────────────┬──────────────────────────┐
    ↓                             ↓                          ↓
Batch Layer                   Speed Layer               Serving Layer
(S3 + Glue)                   (Kinesis + Lambda)        (Query results)
- Complete data               - Recent data only        - Batch view
- Run every hour              - Real-time (<1 min)      + Speed view
- Accurate                    - Approximate             = Complete view
```

### My Implementation

**Batch Layer (Historical Data):**

```python
# Glue job runs hourly
claims_batch = spark.read.parquet("s3://data-lake/raw/claims/")

# Aggregate (accurate, complete)
daily_stats = claims_batch.groupBy("carrier_id", "date").agg(
    F.sum("claim_amount").alias("total_amount"),
    F.count("*").alias("claim_count"),
    F.avg("claim_amount").alias("avg_amount")
)

# Write to Redshift
daily_stats.write.jdbc(
    url="jdbc:redshift://...",
    table="claim_stats_batch",
    mode="overwrite"
)
```

**Speed Layer (Real-time Data):**

```python
# Lambda function processes Kinesis stream
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('claim_stats_realtime')

def lambda_handler(event, context):
    for record in event['Records']:
        claim = json.loads(record['kinesis']['data'])

        # Update real-time stats (approximate)
        table.update_item(
            Key={'carrier_id': claim['carrier_id']},
            UpdateExpression='ADD total_amount :amount, claim_count :one',
            ExpressionAttributeValues={
                ':amount': Decimal(str(claim['claim_amount'])),
                ':one': 1
            }
        )
```

**Serving Layer (Query Both):**

```python
# API combines batch + speed layers
@app.get("/v1/stats/{carrier_id}")
async def get_stats(carrier_id: str):
    # Get batch stats (up to last hour)
    batch_stats = redshift.query(f"""
        SELECT SUM(total_amount), SUM(claim_count)
        FROM claim_stats_batch
        WHERE carrier_id = '{carrier_id}'
    """)

    # Get real-time stats (last hour)
    speed_stats = dynamodb.get_item(
        Key={'carrier_id': carrier_id}
    ).get('Item', {})

    # Combine
    total_amount = batch_stats['total_amount'] + speed_stats.get('total_amount', 0)
    total_count = batch_stats['claim_count'] + speed_stats.get('claim_count', 0)

    return {
        "carrier_id": carrier_id,
        "total_amount": total_amount,
        "claim_count": total_count
    }
```

---

### When to Use Lambda Architecture

✅ **Use Lambda when:**
- Need real-time + historical data
- Can tolerate approximate real-time values
- Have high data volume (millions of events/day)

❌ **Don't use Lambda when:**
- Only need batch processing (use simple batch pipeline)
- Need strong consistency (Lambda has eventual consistency)
- Team is small (Lambda adds operational complexity)

---

## Q5: How do you handle schema evolution?

**Answer:**

### Strategy: Schema Versioning + Backward Compatibility

```python
# app/schemas/versioning.py
from enum import Enum

class SchemaVersion(str, Enum):
    V1 = "v1"
    V2 = "v2"
    V3 = "v3"

# Schema evolution example
# V1: Original schema
CLAIM_SCHEMA_V1 = {
    "id": "string",
    "policy_id": "string",
    "claim_amount": "double"
}

# V2: Added new field
CLAIM_SCHEMA_V2 = {
    "id": "string",
    "policy_id": "string",
    "claim_amount": "double",
    "claim_type": "string"  # NEW FIELD
}

# V3: Renamed field (breaking change!)
CLAIM_SCHEMA_V3 = {
    "claim_id": "string",  # Renamed from "id"
    "policy_id": "string",
    "claim_amount": "double",
    "claim_type": "string"
}


def transform_to_latest(row: dict, version: SchemaVersion) -> dict:
    """Transform any version to latest schema."""

    if version == SchemaVersion.V1:
        # Add missing fields with defaults
        row['claim_type'] = "unknown"
        row['claim_id'] = row.pop('id')  # Rename

    elif version == SchemaVersion.V2:
        # Rename field
        row['claim_id'] = row.pop('id')

    elif version == SchemaVersion.V3:
        # Already latest
        pass

    return row
```

---

### Implementation in Pipeline

```python
# PySpark schema evolution
from pyspark.sql import DataFrame
from pyspark.sql import functions as F

def read_with_schema_evolution(path: str) -> DataFrame:
    """Read data with schema evolution support."""

    # Read with all possible columns
    df = spark.read.parquet(path)

    # Detect schema version
    if "claim_id" in df.columns:
        version = "v3"
    elif "claim_type" in df.columns:
        version = "v2"
    else:
        version = "v1"

    # Transform to latest schema
    if version == "v1":
        df = df.withColumn("claim_type", F.lit("unknown"))
        df = df.withColumnRenamed("id", "claim_id")

    elif version == "v2":
        df = df.withColumnRenamed("id", "claim_id")

    return df
```

---

*(More questions available in separate documents: 19_backend_developer, 20_comprehensive_master_update...)*
