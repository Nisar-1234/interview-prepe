# Interview Prep: Data Engineering - In-Depth Q&A

## Big Data & PySpark

### Q1: Explain your experience with PySpark. What did you build with it?

"So in my previous project at Solugenix for the Marsh Cyber team, I built a real-time data pipeline using PySpark on AWS Glue. The problem we were solving was ingesting high-volume security event data from multiple sources and processing it for analytics.

**The architecture looked like this:**

We had MongoDB as our operational database where real-time events were coming in from various security monitoring systems. We needed to:
1. Capture changes in real-time using MongoDB Change Streams
2. Transform and enrich the data
3. Load it into S3 data lake for analytics
4. Eventually push aggregated data to PostgreSQL for dashboards

**PySpark implementation:**

I wrote Glue ETL jobs in PySpark that would:

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, to_timestamp, from_json, when
from pyspark.sql.types import StructType, StructField, StringType, TimestampType

# Initialize Spark session
spark = SparkSession.builder \
    .appName("SecurityEventsETL") \
    .config("spark.mongodb.input.uri", mongo_uri) \
    .getOrCreate()

# Read from MongoDB
df = spark.read \
    .format("mongo") \
    .option("database", "security_events") \
    .option("collection", "raw_events") \
    .load()

# Transformations
transformed_df = df \
    .withColumn("event_timestamp", to_timestamp(col("timestamp"))) \
    .withColumn("severity_level",
                when(col("severity") == "critical", 1)
                .when(col("severity") == "high", 2)
                .when(col("severity") == "medium", 3)
                .otherwise(4)) \
    .withColumn("event_date", col("event_timestamp").cast("date")) \
    .filter(col("event_timestamp").isNotNull())

# Write to S3 partitioned by date
transformed_df.write \
    .mode("append") \
    .partitionBy("event_date", "severity_level") \
    .parquet(f"s3://security-events-datalake/events/")
```

**Why PySpark:**
- We were dealing with millions of events per day
- Needed distributed processing across multiple nodes
- Spark's lazy evaluation and in-memory processing made transformations fast
- Native integration with AWS Glue and S3

**Optimizations I implemented:**
1. **Partitioning by date and severity** - Made queries way faster
2. **Using Parquet format** - Columnar storage, better compression than JSON
3. **Broadcast joins** - For small lookup tables (like event type mappings)
4. **Coalesce before write** - Reduced number of small files in S3

```python
# Broadcast small lookup table
event_types_df = spark.read.parquet("s3://lookups/event_types/")
broadcast_df = broadcast(event_types_df)

# Join with broadcast
enriched_df = transformed_df.join(
    broadcast_df,
    transformed_df.event_type_id == broadcast_df.type_id,
    "left"
)

# Coalesce to reduce file count
enriched_df.coalesce(10).write.parquet(...)
```

**Challenges:**
- **Small file problem**: Initial implementation created thousands of tiny files. Fixed with coalesce and proper partitioning strategy.
- **Data skew**: Some partitions had way more data. Used `repartition()` on skewed keys.
- **OOM errors**: Had to tune executor memory and increase parallelism.

The end result was a pipeline that processed 5-10 million events per day with near real-time latency (under 5 minutes from ingestion to availability in data lake)."

---

### Q2: How do you handle data skew in PySpark?

"Data skew was a real issue we faced. Here's what happened and how I fixed it:

**The problem:**

We were joining security events with user metadata. Some users (like admin accounts) generated way more events than normal users. So when we did a join on user_id, one partition would have millions of records while others had thousands.

```python
# This caused skew
events_df.join(users_df, "user_id")
```

Symptoms:
- One executor would take 30 minutes while others finished in 2 minutes
- That slow executor would run out of memory and fail

**Solution 1: Salting the join key**

For skewed keys, I added a random salt to distribute the load:

```python
from pyspark.sql.functions import rand, concat, lit

# Identify skewed keys (users with > 100k events)
skewed_users = events_df.groupBy("user_id") \
    .count() \
    .filter(col("count") > 100000) \
    .select("user_id")

# Add salt to skewed keys
events_with_salt = events_df.join(
    broadcast(skewed_users),
    "user_id",
    "left"
).withColumn(
    "salted_user_id",
    when(col("user_id").isNotNull(),
         concat(col("user_id"), lit("_"), (rand() * 10).cast("int")))
    .otherwise(col("user_id"))
)

# Explode users table for skewed users
users_exploded = users_df.join(
    broadcast(skewed_users),
    "user_id",
    "inner"
).withColumn("salt", explode(array([lit(i) for i in range(10)]))) \
 .withColumn("salted_user_id", concat(col("user_id"), lit("_"), col("salt")))

# Now join on salted key
result = events_with_salt.join(users_exploded, "salted_user_id")
```

**Solution 2: Adaptive Query Execution (Spark 3.0+)**

Enabled AQE which automatically handles some skew:

```python
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.skewedPartitionThresholdInBytes", "256MB")
```

**Solution 3: Repartition before aggregation**

For aggregations on skewed keys:

```python
# Instead of this (causes skew)
df.groupBy("user_id").agg(count("*"))

# Do this
df.repartition(200, "user_id") \
  .groupBy("user_id") \
  .agg(count("*"))
```

**Solution 4: Broadcast join for small tables**

If one side of the join was small:

```python
# Broadcast the small table
result = large_df.join(broadcast(small_df), "key")
```

**Monitoring for skew:**

I added logging to detect skew:

```python
# Check partition sizes
df.rdd.glom().map(len).collect()
# If one partition has 10x more records than others = skew
```

The salting approach worked best for our use case. It distributed the skewed user's events across 10 partitions instead of one, and processing time dropped from 30 minutes to 5 minutes."

---

### Q3: Explain your PySpark optimization techniques. How did you improve performance?

"Performance optimization was crucial because we were processing millions of records daily. Here's what I did:

**1. Partition pruning and predicate pushdown**

```python
# Bad - reads all data then filters
df = spark.read.parquet("s3://events/") \
    .filter(col("event_date") == "2025-01-15")

# Good - only reads relevant partitions
df = spark.read.parquet("s3://events/") \
    .where("event_date = '2025-01-15'")  # Pushed to storage layer
```

Saved 90% of read time by only scanning relevant partitions.

**2. Caching strategically**

```python
# Cache DataFrame that's reused multiple times
events_df = spark.read.parquet("s3://events/")
events_df.cache()

# Use it multiple times
critical_events = events_df.filter(col("severity") == "critical")
high_events = events_df.filter(col("severity") == "high")
stats = events_df.groupBy("event_type").count()

# Unpersist when done
events_df.unpersist()
```

**3. Avoid wide transformations when possible**

```python
# Bad - causes shuffle
df.orderBy("timestamp")  # Full shuffle

# Better - sort within partitions
df.sortWithinPartitions("timestamp")  # No shuffle
```

**4. Column pruning**

```python
# Bad - reads all columns
df = spark.read.parquet("s3://events/").select("event_id", "timestamp")

# Good - only reads needed columns (Parquet is columnar)
df = spark.read.parquet("s3://events/") \
    .select("event_id", "timestamp")  # Only these columns read from disk
```

**5. Broadcast joins for small tables**

```python
# 10 GB table JOIN 100 MB table
large_df.join(broadcast(small_df), "key")
# Broadcast copies small table to all executors, avoids shuffle
```

**6. Proper partitioning strategy**

```python
# Write with good partition size (128MB - 1GB per partition)
df.repartition(100).write.parquet(...)

# Or dynamic based on data
optimal_partitions = df.count() / 10000
df.repartition(int(optimal_partitions)).write.parquet(...)
```

**7. Use Parquet with compression**

```python
df.write \
    .option("compression", "snappy") \
    .mode("append") \
    .partitionBy("date") \
    .parquet("s3://output/")
```

Snappy gave us 70% compression with minimal CPU overhead.

**8. Coalesce vs Repartition**

```python
# Repartition - full shuffle, use when increasing partitions
df.repartition(200)

# Coalesce - no full shuffle, use when reducing partitions
df.coalesce(10)  # Faster for reducing partition count
```

**9. Avoid UDFs when possible**

```python
# Bad - UDF is slow
from pyspark.sql.functions import udf
def custom_transform(x):
    return x.upper()
custom_udf = udf(custom_transform)
df.withColumn("upper_name", custom_udf(col("name")))

# Good - use built-in functions
df.withColumn("upper_name", upper(col("name")))
```

Built-in functions are optimized and JIT-compiled.

**10. Monitor with Spark UI**

I constantly monitored:
- Stage execution times (identified slow stages)
- Shuffle read/write sizes (found unnecessary shuffles)
- Task execution times (found data skew)
- Executor memory usage (tuned executor configs)

**Results:**

These optimizations took our job runtime from 2 hours down to 20 minutes for the same volume of data. The biggest wins were:
1. Partition pruning (50% improvement)
2. Broadcast joins (30% improvement)
3. Parquet + compression (20% improvement)
4. Fixing data skew (50% improvement on skewed jobs)"

---

## AWS Glue & ETL Pipelines

### Q4: Describe your AWS Glue ETL pipeline architecture in detail.

"I'll walk you through the complete architecture of our real-time data pipeline:

**High-level flow:**

```
MongoDB (Operational DB)
    ↓ (Change Streams)
Lambda (Trigger)
    ↓ (Invokes)
AWS Glue Job (PySpark ETL)
    ↓ (Writes)
S3 Data Lake (Parquet files)
    ↓ (Reads)
AWS Glue Job (Aggregation)
    ↓ (Writes)
PostgreSQL (Analytics DB)
    ↓ (Queries)
Dashboards/Reports
```

**Component breakdown:**

**1. MongoDB Change Streams (Real-time capture):**

We used MongoDB Change Streams to capture inserts/updates in real-time:

```python
# Lambda function code
import pymongo
from pymongo import MongoClient

client = MongoClient(mongo_uri)
db = client['security_events']
collection = db['raw_events']

# Watch for changes
with collection.watch() as stream:
    for change in stream:
        if change['operationType'] in ['insert', 'update']:
            # Trigger Glue job
            event_data = change['fullDocument']
            invoke_glue_job(event_data)
```

**2. Lambda Orchestrator:**

Lambda would batch events and trigger Glue jobs:

```python
import boto3

glue = boto3.client('glue')

def lambda_handler(event, context):
    # Batch events (trigger Glue every 1000 events or 5 minutes)
    if should_trigger_glue():
        response = glue.start_job_run(
            JobName='SecurityEventsETL',
            Arguments={
                '--start_time': start_time,
                '--end_time': end_time,
                '--batch_id': batch_id
            }
        )
```

**3. AWS Glue ETL Job (Main processing):**

```python
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext
from awsglue.job import Job

# Initialize Glue context
args = getResolvedOptions(sys.argv, ['JOB_NAME', 'start_time', 'end_time'])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session
job = Job(glueContext)
job.init(args['JOB_NAME'], args)

# Read from MongoDB
mongo_uri = "mongodb://..."
df = spark.read \
    .format("mongo") \
    .option("uri", mongo_uri) \
    .option("database", "security_events") \
    .option("collection", "raw_events") \
    .load() \
    .filter(
        (col("timestamp") >= args['start_time']) &
        (col("timestamp") <= args['end_time'])
    )

# Apply transformations
transformed_df = apply_business_logic(df)

# Data quality checks
validated_df = apply_data_quality_checks(transformed_df)

# Write to S3
validated_df.write \
    .mode("append") \
    .partitionBy("event_date", "event_type") \
    .parquet("s3://datalake/events/")

job.commit()
```

**4. S3 Data Lake structure:**

```
s3://security-events-datalake/
├── raw/                    # Raw data (JSON)
│   └── events/
│       └── year=2025/
│           └── month=01/
│               └── day=15/
├── processed/              # Cleaned data (Parquet)
│   └── events/
│       └── event_date=2025-01-15/
│           └── event_type=login/
└── aggregated/             # Pre-aggregated (Parquet)
    └── daily_stats/
        └── date=2025-01-15/
```

**5. Step Functions Orchestration:**

Used Step Functions to orchestrate multiple Glue jobs:

```json
{
  "StartAt": "IngestFromMongoDB",
  "States": {
    "IngestFromMongoDB": {
      "Type": "Task",
      "Resource": "arn:aws:states:::glue:startJobRun.sync",
      "Parameters": {
        "JobName": "MongoDBIngestion"
      },
      "Next": "DataQualityCheck"
    },
    "DataQualityCheck": {
      "Type": "Task",
      "Resource": "arn:aws:states:::glue:startJobRun.sync",
      "Parameters": {
        "JobName": "DataQuality"
      },
      "Next": "AggregateData"
    },
    "AggregateData": {
      "Type": "Task",
      "Resource": "arn:aws:states:::glue:startJobRun.sync",
      "Parameters": {
        "JobName": "Aggregation"
      },
      "Next": "LoadToPostgreSQL"
    },
    "LoadToPostgreSQL": {
      "Type": "Task",
      "Resource": "arn:aws:states:::glue:startJobRun.sync",
      "Parameters": {
        "JobName": "PostgreSQLLoad"
      },
      "End": true
    }
  }
}
```

**6. Incremental loading to PostgreSQL:**

```python
# Glue job to load aggregated data
aggregated_df = spark.read.parquet("s3://datalake/aggregated/daily_stats/")

# Use JDBC to write to PostgreSQL
aggregated_df.write \
    .format("jdbc") \
    .option("url", "jdbc:postgresql://...") \
    .option("dbtable", "daily_event_stats") \
    .option("user", "admin") \
    .option("password", password) \
    .mode("append") \
    .save()
```

**Monitoring & Error Handling:**

```python
# CloudWatch metrics
import boto3
cloudwatch = boto3.client('cloudwatch')

cloudwatch.put_metric_data(
    Namespace='DataPipeline',
    MetricData=[
        {
            'MetricName': 'RecordsProcessed',
            'Value': record_count,
            'Unit': 'Count'
        },
        {
            'MetricName': 'JobDuration',
            'Value': duration_seconds,
            'Unit': 'Seconds'
        }
    ]
)

# Error handling with SNS
if validation_failures > threshold:
    sns.publish(
        TopicArn='arn:aws:sns:us-east-1:...:data-pipeline-alerts',
        Message=f'Data quality check failed: {validation_failures} records',
        Subject='Data Pipeline Alert'
    )
```

**Performance:**
- Processed 5-10 million events per day
- End-to-end latency: < 5 minutes from MongoDB insert to S3 availability
- Cost: ~$200/month for Glue jobs + S3 storage

This architecture gave us near real-time analytics on high-volume security data while maintaining data quality and reliability."

---

### Q5: How did you implement incremental data processing in your pipeline?

"Incremental processing was critical to avoid reprocessing the entire dataset every time. Here's how I implemented it:

**1. Watermark-based processing:**

Used a high-water mark to track what's been processed:

```python
# Store last processed timestamp in DynamoDB
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('pipeline_watermarks')

# Get last processed timestamp
response = table.get_item(Key={'pipeline_id': 'events_etl'})
last_processed = response['Item']['last_timestamp'] if 'Item' in response else '1970-01-01'

# Read only new data
new_df = spark.read \
    .format("mongo") \
    .option("uri", mongo_uri) \
    .load() \
    .filter(col("timestamp") > last_processed)

# Process new data
processed_df = transform(new_df)

# Update watermark
max_timestamp = processed_df.agg({"timestamp": "max"}).collect()[0][0]
table.put_item(Item={
    'pipeline_id': 'events_etl',
    'last_timestamp': str(max_timestamp),
    'updated_at': datetime.now().isoformat()
})
```

**2. Partition-based incremental processing:**

For S3 data lake, used partition pruning:

```python
# Only process today's partition
today = datetime.now().strftime('%Y-%m-%d')

df = spark.read.parquet("s3://datalake/events/") \
    .filter(col("event_date") == today)

# Or process last N days
cutoff_date = (datetime.now() - timedelta(days=7)).strftime('%Y-%m-%d')
df = spark.read.parquet("s3://datalake/events/") \
    .filter(col("event_date") >= cutoff_date)
```

**3. CDC (Change Data Capture) with MongoDB Change Streams:**

```python
# Lambda captures changes in real-time
def process_change_stream():
    with collection.watch(full_document='updateLookup') as stream:
        for change in stream:
            operation = change['operationType']
            document = change['fullDocument']

            if operation == 'insert':
                # New record
                process_insert(document)
            elif operation == 'update':
                # Updated record
                process_update(document, change['updateDescription'])
            elif operation == 'delete':
                # Deleted record
                process_delete(change['documentKey'])
```

**4. Upsert logic for idempotency:**

When loading to PostgreSQL, used UPSERT to handle reprocessing:

```python
# Generate UPSERT statement
upsert_query = \"\"\"
INSERT INTO daily_stats (event_date, event_type, count, last_updated)
VALUES (?, ?, ?, ?)
ON CONFLICT (event_date, event_type)
DO UPDATE SET
    count = EXCLUDED.count,
    last_updated = EXCLUDED.last_updated
\"\"\"

# Execute with Spark JDBC
aggregated_df.write \
    .format("jdbc") \
    .option("url", jdbc_url) \
    .option("dbtable", "daily_stats") \
    .option("upsertMode", "upsert") \
    .mode("append") \
    .save()
```

**5. Delta Lake for ACID transactions (alternative approach):**

If we were using Delta Lake instead of raw Parquet:

```python
from delta.tables import DeltaTable

# Read existing Delta table
deltaTable = DeltaTable.forPath(spark, "s3://datalake/events_delta/")

# Merge new data (upsert)
deltaTable.alias("target").merge(
    new_df.alias("source"),
    "target.event_id = source.event_id"
).whenMatchedUpdateAll() \
 .whenNotMatchedInsertAll() \
 .execute()

# Time travel - read data as of yesterday
yesterday_df = spark.read \
    .format("delta") \
    .option("versionAsOf", 1) \
    .load("s3://datalake/events_delta/")
```

**6. Handling late-arriving data:**

Sometimes events arrived late (out of order). Handled with grace period:

```python
# Process last 7 days + 1 day grace period
grace_period_days = 1
process_start = datetime.now() - timedelta(days=7 + grace_period_days)

df = spark.read.parquet("s3://datalake/events/") \
    .filter(col("event_date") >= process_start.strftime('%Y-%m-%d'))

# Recompute aggregations for affected partitions
affected_partitions = df.select("event_date").distinct().collect()
for partition in affected_partitions:
    recompute_aggregation(partition['event_date'])
```

**7. Deduplication:**

```python
from pyspark.sql.window import Window

# Remove duplicates based on event_id, keeping latest
window_spec = Window.partitionBy("event_id").orderBy(col("timestamp").desc())

deduplicated_df = df \
    .withColumn("row_num", row_number().over(window_spec)) \
    .filter(col("row_num") == 1) \
    .drop("row_num")
```

**Benefits:**
- Reduced processing time from 2 hours (full load) to 10 minutes (incremental)
- Saved costs (only processing new data)
- Made pipeline idempotent (can rerun safely)
- Enabled near real-time analytics"

---

## Data Quality & Validation

### Q6: How do you ensure data quality in your pipelines? What validations do you implement?

"Data quality was absolutely critical, especially for security analytics where wrong data could lead to missing threats. Here's my approach:

**1. Schema validation at ingestion:**

```python
from pyspark.sql.types import *

# Define expected schema
expected_schema = StructType([
    StructField("event_id", StringType(), nullable=False),
    StructField("timestamp", TimestampType(), nullable=False),
    StructField("severity", StringType(), nullable=False),
    StructField("user_id", StringType(), nullable=True),
    StructField("ip_address", StringType(), nullable=True),
    StructField("event_details", StringType(), nullable=True)
])

# Read with schema enforcement
df = spark.read \
    .schema(expected_schema) \
    .json("s3://raw-events/")

# Identify schema violations
violations = df.filter(
    col("event_id").isNull() |
    col("timestamp").isNull() |
    col("severity").isNull()
)

if violations.count() > 0:
    # Log violations
    violations.write.parquet("s3://data-quality/schema_violations/")
    send_alert("Schema validation failed")
```

**2. Business rule validations:**

```python
from pyspark.sql.functions import when, col

# Add data quality flags
validated_df = df.withColumn(
    "dq_flags",
    when(col("timestamp") > current_timestamp(), "FUTURE_TIMESTAMP")
    .when(col("severity").isin(['low', 'medium', 'high', 'critical']), None)
    .otherwise("INVALID_SEVERITY")
)

# Separate good and bad data
good_data = validated_df.filter(col("dq_flags").isNull())
bad_data = validated_df.filter(col("dq_flags").isNotNull())

# Write bad data to quarantine
bad_data.write.parquet("s3://data-quality/quarantine/")

# Alert if bad data exceeds threshold
bad_count = bad_data.count()
total_count = df.count()
if (bad_count / total_count) > 0.05:  # More than 5% bad
    send_alert(f"Data quality issue: {bad_count} bad records out of {total_count}")
```

**3. Completeness checks:**

```python
# Check for null values in critical fields
completeness_check = df.select([
    count(when(col(c).isNull(), c)).alias(c + "_nulls")
    for c in df.columns
])

# Calculate completeness percentage
total_records = df.count()
for column in df.columns:
    null_count = df.filter(col(column).isNull()).count()
    completeness = ((total_records - null_count) / total_records) * 100

    if completeness < 95:  # Less than 95% complete
        logger.warning(f"{column} only {completeness}% complete")
```

**4. Uniqueness validation:**

```python
# Check for duplicate event_ids
duplicates = df.groupBy("event_id") \
    .count() \
    .filter(col("count") > 1)

if duplicates.count() > 0:
    logger.error(f"Found {duplicates.count()} duplicate event_ids")
    duplicates.write.parquet("s3://data-quality/duplicates/")
```

**5. Range and format validation:**

```python
import re

# Validate IP addresses
ip_pattern = r'^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$'

validated_df = df.withColumn(
    "valid_ip",
    col("ip_address").rlike(ip_pattern)
)

# Validate timestamp ranges
validated_df = validated_df.withColumn(
    "valid_timestamp",
    (col("timestamp") >= lit("2020-01-01")) &
    (col("timestamp") <= current_timestamp())
)

# Flag invalid records
invalid_records = validated_df.filter(
    ~col("valid_ip") | ~col("valid_timestamp")
)
```

**6. Referential integrity:**

```python
# Check if user_ids exist in user master table
users_df = spark.read.parquet("s3://master-data/users/")

# Find events with invalid user_ids
invalid_users = df.join(
    users_df.select("user_id"),
    on="user_id",
    how="left_anti"  # Records in df but not in users_df
)

if invalid_users.count() > 0:
    logger.warning(f"Found {invalid_users.count()} events with invalid user_ids")
```

**7. Statistical anomaly detection:**

```python
from pyspark.sql.functions import mean, stddev

# Calculate statistics
stats = df.select(
    mean("event_count").alias("avg_count"),
    stddev("event_count").alias("std_count")
).collect()[0]

# Flag outliers (> 3 standard deviations)
outliers = df.filter(
    col("event_count") > (stats.avg_count + 3 * stats.std_count)
)

if outliers.count() > 0:
    logger.warning(f"Found {outliers.count()} statistical outliers")
```

**8. Data quality scorecard:**

```python
def generate_dq_scorecard(df):
    total_records = df.count()

    return {
        "total_records": total_records,
        "schema_compliant": good_data.count(),
        "completeness": calculate_completeness(df),
        "uniqueness": check_uniqueness(df),
        "validity": check_validity(df),
        "accuracy": check_accuracy(df),
        "timeliness": check_timeliness(df),
        "overall_score": calculate_overall_score()
    }

# Store scorecard in DynamoDB
scorecard = generate_dq_scorecard(df)
store_scorecard(scorecard)

# Alert if overall score < 90%
if scorecard['overall_score'] < 0.90:
    send_alert(f"Data quality score: {scorecard['overall_score']}")
```

**9. Great Expectations integration (what I'd use):**

```python
import great_expectations as ge

# Convert Spark DF to GE dataset
ge_df = ge.dataset.SparkDFDataset(df)

# Define expectations
ge_df.expect_column_values_to_not_be_null("event_id")
ge_df.expect_column_values_to_be_in_set("severity", ['low', 'medium', 'high', 'critical'])
ge_df.expect_column_values_to_be_between("timestamp",
    min_value="2020-01-01",
    max_value=datetime.now())

# Validate
results = ge_df.validate()

if not results.success:
    # Failed expectations
    for result in results.results:
        if not result.success:
            logger.error(f"Expectation failed: {result.expectation_config}")
```

**10. Automated data profiling:**

```python
# Profile the data
from pyspark.sql.functions import countDistinct, approx_count_distinct

profile = df.select([
    countDistinct(c).alias(c + "_distinct")
    for c in df.columns
])

# Min/max for numeric columns
for column in df.dtypes:
    if column[1] in ['int', 'bigint', 'double']:
        stats = df.select(
            min(column[0]).alias("min"),
            max(column[0]).alias("max"),
            avg(column[0]).alias("avg")
        ).collect()[0]

        logger.info(f"{column[0]}: min={stats.min}, max={stats.max}, avg={stats.avg}")
```

**Results:**
- Caught 10-15% of incoming data with quality issues before it polluted downstream systems
- Reduced analytics errors by 80% (used to get complaints about wrong data)
- Automated alerts meant issues were caught in minutes, not days"

---

## Real-Time Data Ingestion

### Q7: How would you design a real-time data ingestion system for insurance claims data at Marsh McLennan scale?

"Great question. Based on my experience with real-time pipelines, here's how I'd design it for insurance claims:

**Requirements understanding:**
- Volume: Assume 100,000+ claims per day across multiple insurance carriers
- Latency: Claims need to be available for analytics within 5-10 minutes
- Sources: Multiple formats (JSON, CSV, EDI, XML) from different carriers
- Compliance: GDPR, HIPAA for health insurance data
- Reliability: Can't lose claims data, need 99.9% uptime

**Architecture:**

```
Claims Sources (APIs, SFTP, S3 buckets)
    ↓
Amazon Kinesis Data Streams / Kafka
    ↓
Lambda / Kinesis Data Analytics
    ↓ (Real-time transformations)
AWS Glue Streaming Job (PySpark Structured Streaming)
    ↓
S3 Data Lake (Raw + Processed)
    ↓
AWS Glue Catalog
    ↓
Amazon Athena / Redshift Spectrum (Analytics)
```

**Implementation:**

**1. Ingestion layer:**

```python
# Producer - sending claims to Kinesis
import boto3
import json

kinesis = boto3.client('kinesis')

def ingest_claim(claim_data):
    response = kinesis.put_record(
        StreamName='insurance-claims-stream',
        Data=json.dumps(claim_data),
        PartitionKey=claim_data['claim_id']
    )
    return response['SequenceNumber']

# For batch ingestion from S3
def ingest_from_s3(bucket, key):
    s3 = boto3.client('s3')
    obj = s3.get_object(Bucket=bucket, Key=key)
    claims = parse_claims_file(obj['Body'])

    for claim in claims:
        kinesis.put_record(
            StreamName='insurance-claims-stream',
            Data=json.dumps(claim),
            PartitionKey=claim['claim_id']
        )
```

**2. Streaming processing with Spark Structured Streaming:**

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *

spark = SparkSession.builder \
    .appName("ClaimsStreamingETL") \
    .getOrCreate()

# Define schema for claims
claims_schema = StructType([
    StructField("claim_id", StringType()),
    StructField("policy_number", StringType()),
    StructField("claim_amount", DoubleType()),
    StructField("claim_date", TimestampType()),
    StructField("claim_type", StringType()),
    StructField("claimant_info", StructType([
        StructField("name", StringType()),
        StructField("dob", StringType()),
        StructField("ssn", StringType())
    ]))
])

# Read from Kinesis
claims_stream = spark.readStream \
    .format("kinesis") \
    .option("streamName", "insurance-claims-stream") \
    .option("region", "us-east-1") \
    .option("initialPosition", "TRIM_HORIZON") \
    .load()

# Parse JSON
parsed_claims = claims_stream.select(
    from_json(col("data").cast("string"), claims_schema).alias("claim")
).select("claim.*")

# Real-time transformations
enriched_claims = parsed_claims \
    .withColumn("claim_year", year(col("claim_date"))) \
    .withColumn("claim_month", month(col("claim_date"))) \
    .withColumn("claim_day", dayofmonth(col("claim_date"))) \
    .withColumn("amount_bucket",
        when(col("claim_amount") < 1000, "small")
        .when(col("claim_amount") < 10000, "medium")
        .when(col("claim_amount") < 100000, "large")
        .otherwise("very_large")
    ) \
    .withColumn("processing_timestamp", current_timestamp())

# PII masking for compliance
masked_claims = enriched_claims \
    .withColumn("claimant_info.ssn",
        concat(lit("***-**-"), substring(col("claimant_info.ssn"), -4, 4)))

# Write to S3 (raw zone)
raw_query = masked_claims.writeStream \
    .format("parquet") \
    .option("path", "s3://claims-datalake/raw/claims/") \
    .option("checkpointLocation", "s3://checkpoints/raw-claims/") \
    .partitionBy("claim_year", "claim_month", "claim_day") \
    .trigger(processingTime="2 minutes") \
    .start()

# Aggregations for analytics (processed zone)
claim_stats = masked_claims \
    .withWatermark("claim_date", "10 minutes") \
    .groupBy(
        window(col("claim_date"), "5 minutes"),
        col("claim_type")
    ) \
    .agg(
        count("*").alias("claim_count"),
        sum("claim_amount").alias("total_amount"),
        avg("claim_amount").alias("avg_amount"),
        max("claim_amount").alias("max_amount")
    )

# Write aggregations
agg_query = claim_stats.writeStream \
    .format("parquet") \
    .option("path", "s3://claims-datalake/processed/claim_stats/") \
    .option("checkpointLocation", "s3://checkpoints/claim-stats/") \
    .outputMode("append") \
    .trigger(processingTime="5 minutes") \
    .start()
```

**3. Fraud detection layer (real-time scoring):**

```python
# Load pre-trained fraud model
from pyspark.ml.classification import LogisticRegressionModel

fraud_model = LogisticRegressionModel.load("s3://models/fraud-detection/")

# Real-time scoring
claims_with_scores = masked_claims \
    .withColumn("features", create_features(col("claim_amount"), col("claim_type"))) \

scored_claims = fraud_model.transform(claims_with_scores) \
    .withColumn("fraud_probability", col("probability")[1])

# High-risk claims to separate stream
high_risk_claims = scored_claims.filter(col("fraud_probability") > 0.7)

high_risk_query = high_risk_claims.writeStream \
    .format("parquet") \
    .option("path", "s3://claims-datalake/high-risk-claims/") \
    .option("checkpointLocation", "s3://checkpoints/high-risk/") \
    .trigger(processingTime="1 minute") \
    .start()

# Alert on high-risk claims
high_risk_claims.writeStream \
    .foreach(send_fraud_alert) \
    .start()
```

**4. Exactly-once processing with checkpointing:**

```python
# Checkpointing ensures exactly-once semantics
query = masked_claims.writeStream \
    .format("parquet") \
    .option("path", "s3://output/") \
    .option("checkpointLocation", "s3://checkpoints/claims/") \
    .trigger(processingTime="2 minutes") \
    .start()

# Monitor streaming query
while query.isActive:
    status = query.status
    logger.info(f"Processing rate: {status['inputRowsPerSecond']}")
    logger.info(f"Process latency: {status['processingRatePerSecond']}")
    time.sleep(30)
```

**5. Late data handling:**

```python
# Allow 24 hours for late-arriving claims
claims_with_watermark = parsed_claims \
    .withWatermark("claim_date", "24 hours")

# Aggregations will wait 24 hours before finalizing
daily_stats = claims_with_watermark \
    .groupBy(
        window(col("claim_date"), "1 day"),
        col("claim_type")
    ) \
    .agg(
        count("*").alias("daily_count"),
        sum("claim_amount").alias("daily_total")
    )
```

**6. Monitoring and alerting:**

```python
# Custom listener for monitoring
from pyspark.sql.streaming import StreamingQueryListener

class ClaimsQueryListener(StreamingQueryListener):
    def onQueryProgress(self, event):
        progress = event.progress

        # Track metrics
        metrics = {
            "inputRowsPerSecond": progress.inputRowsPerSecond,
            "processedRowsPerSecond": progress.processedRowsPerSecond,
            "numInputRows": progress.numInputRows,
            "batchId": progress.batchId
        }

        # Alert if processing is slow
        if progress.inputRowsPerSecond > progress.processedRowsPerSecond * 2:
            send_alert("Streaming lag detected", metrics)

        # Send to CloudWatch
        cloudwatch.put_metric_data(
            Namespace='ClaimsStreaming',
            MetricData=[
                {
                    'MetricName': 'InputRowsPerSecond',
                    'Value': progress.inputRowsPerSecond
                }
            ]
        )

spark.streams.addListener(ClaimsQueryListener())
```

**7. Schema evolution handling:**

```python
# Handle schema changes gracefully
def parse_with_schema_evolution(df):
    # Try current schema
    try:
        return from_json(col("data"), current_schema)
    except:
        # Fallback to schema registry
        schema_version = get_schema_version(df)
        schema = load_schema_from_registry(schema_version)
        return from_json(col("data"), schema)
```

**Scalability:**
- Kinesis streams can handle millions of records/second
- Spark Structured Streaming auto-scales based on input rate
- S3 infinitely scalable storage
- Total cost at 100K claims/day: ~$500-800/month

**Reliability:**
- Kinesis retains data for 7 days (can replay)
- Checkpointing ensures exactly-once processing
- S3 has 99.999999999% durability
- Multi-AZ deployment for high availability

This architecture would handle Marsh McLennan's scale while maintaining real-time latency and data quality."

---

### Q8: Explain your approach to handling schema evolution in a data lake.

"Schema evolution is a constant challenge in data lakes. Here's how I handle it:

**Problem:**
Insurance data schemas change frequently:
- New fields added (e.g., new claim types)
- Fields renamed (e.g., claimant_id → insured_id)
- Data types changed (e.g., claim_amount string → decimal)
- Fields removed (deprecated data)

If not handled properly, queries break and downstream apps fail.

**My approach:**

**1. Schema versioning strategy:**

```python
# Store schema version with each batch
df_with_version = df.withColumn("schema_version", lit("v2"))

df_with_version.write \
    .mode("append") \
    .partitionBy("ingestion_date") \
    .parquet("s3://datalake/claims/")
```

**2. Schema registry (AWS Glue Data Catalog):**

```python
import boto3

glue = boto3.client('glue')

# Register new schema version
glue.update_table(
    DatabaseName='insurance',
    TableInput={
        'Name': 'claims',
        'StorageDescriptor': {
            'Columns': [
                {'Name': 'claim_id', 'Type': 'string'},
                {'Name': 'claim_amount', 'Type': 'decimal(10,2)'},  # Changed from string
                {'Name': 'policy_number', 'Type': 'string'},
                {'Name': 'claim_status', 'Type': 'string'}  # New field
            ],
            'Location': 's3://datalake/claims/',
            'InputFormat': 'org.apache.hadoop.hive.ql.io.parquet.MapredParquetInputFormat',
            'SerdeInfo': {
                'SerializationLibrary': 'org.apache.hadoop.hive.ql.io.parquet.serde.ParquetHiveSerDe'
            }
        }
    }
)
```

**3. Reading with schema evolution (Spark):**

```python
# Option 1: mergeSchema for backward compatibility
df = spark.read \
    .option("mergeSchema", "true") \
    .parquet("s3://datalake/claims/")

# This reads all schema versions and unifies them
# Missing fields filled with null

# Option 2: Explicit schema evolution handling
from pyspark.sql.functions import when, col

df_raw = spark.read.parquet("s3://datalake/claims/")

# Handle renamed fields
df_normalized = df_raw.withColumn(
    "insured_id",
    when(col("schema_version") == "v1", col("claimant_id"))
    .otherwise(col("insured_id"))
)

# Handle type changes
df_normalized = df_normalized.withColumn(
    "claim_amount",
    when(col("schema_version") == "v1", col("claim_amount").cast("decimal(10,2)"))
    .otherwise(col("claim_amount"))
)

# Add default values for new fields
df_normalized = df_normalized.withColumn(
    "claim_status",
    when(col("claim_status").isNull(), lit("UNKNOWN"))
    .otherwise(col("claim_status"))
)
```

**4. Delta Lake for ACID schema evolution:**

```python
from delta.tables import DeltaTable

# Automatic schema evolution
df_new.write \
    .format("delta") \
    .mode("append") \
    .option("mergeSchema", "true") \
    .save("s3://datalake/claims_delta/")

# Manual schema evolution
deltaTable = DeltaTable.forPath(spark, "s3://datalake/claims_delta/")

# Add new column
deltaTable.alter().addColumn("claim_status", "string").execute()

# Change column (not directly supported, need workaround)
# Read, transform, overwrite
df = spark.read.format("delta").load("s3://datalake/claims_delta/")
df_transformed = df.withColumn("claim_amount", col("claim_amount").cast("decimal(10,2)"))
df_transformed.write.format("delta").mode("overwrite").save("s3://datalake/claims_delta/")
```

**5. Backward compatibility layer:**

```python
# Create a view that handles all schema versions
def create_unified_view():
    # Read all partitions
    df_all = spark.read.parquet("s3://datalake/claims/")

    # Standardize schema across versions
    unified_df = df_all.select(
        col("claim_id"),

        # Handle renamed fields
        coalesce(col("insured_id"), col("claimant_id")).alias("insured_id"),

        # Handle type changes
        col("claim_amount").cast("decimal(10,2)").alias("claim_amount"),

        # Add missing fields with defaults
        when(col("claim_status").isNull(), lit("UNKNOWN"))
            .otherwise(col("claim_status")).alias("claim_status"),

        # Metadata
        col("schema_version"),
        col("ingestion_date")
    )

    return unified_df

# Register as temp view
unified_df = create_unified_view()
unified_df.createOrReplaceTempView("claims_unified")

# Now downstream users query the unified view
```

**6. Schema validation on write:**

```python
from pyspark.sql.types import StructType, StructField, StringType, DecimalType

# Define expected schema
expected_schema = StructType([
    StructField("claim_id", StringType(), nullable=False),
    StructField("policy_number", StringType(), nullable=False),
    StructField("claim_amount", DecimalType(10, 2), nullable=False),
    StructField("claim_status", StringType(), nullable=True)
])

def validate_schema(df, expected_schema):
    # Check if all expected columns exist
    missing_cols = set(expected_schema.fieldNames()) - set(df.columns)
    if missing_cols:
        raise ValueError(f"Missing columns: {missing_cols}")

    # Check data types
    for field in expected_schema.fields:
        if field.name in df.columns:
            actual_type = df.schema[field.name].dataType
            if actual_type != field.dataType:
                logger.warning(f"Type mismatch for {field.name}: expected {field.dataType}, got {actual_type}")

# Before writing
validate_schema(df, expected_schema)
```

**7. Automated schema migration scripts:**

```python
# migration_v1_to_v2.py
def migrate_v1_to_v2():
    # Read v1 data
    df_v1 = spark.read.parquet("s3://datalake/claims/") \
        .filter(col("schema_version") == "v1")

    # Transform to v2
    df_v2 = df_v1 \
        .withColumnRenamed("claimant_id", "insured_id") \
        .withColumn("claim_amount", col("claim_amount").cast("decimal(10,2)")) \
        .withColumn("claim_status", lit("UNKNOWN")) \
        .withColumn("schema_version", lit("v2"))

    # Write to new location
    df_v2.write \
        .mode("overwrite") \
        .partitionBy("ingestion_date") \
        .parquet("s3://datalake/claims_v2/")

    # Update catalog
    update_glue_catalog("claims", "v2", "s3://datalake/claims_v2/")
```

**8. Communication and documentation:**

```markdown
# Schema Change Log

## v2 (2025-01-15)
- Renamed: `claimant_id` → `insured_id`
- Type change: `claim_amount` string → decimal(10,2)
- Added: `claim_status` string (default: "UNKNOWN")
- Removed: `legacy_field`

## Migration guide
- Old queries: Use `claims_unified` view for backward compatibility
- New queries: Use `claims` table directly
- Breaking changes: `claimant_id` no longer exists
```

**Best practices:**
1. Never drop columns (mark as deprecated instead)
2. Add new columns as nullable
3. Use schema version field in every record
4. Test schema changes on dev data first
5. Communicate breaking changes 2 weeks in advance
6. Maintain compatibility views for 6 months

This approach has saved us from countless broken pipelines and analytics queries."

---

## Marsh McLennan-Specific Scenarios

### Q9: How would you design a data pipeline to ingest and process policy renewal data from 100+ insurance carriers with different formats?

"This is a classic integration challenge. Here's my design:

**Challenge:**
- 100+ carriers, each with their own format (CSV, XML, EDI, JSON, custom)
- Different schemas, field names, data types
- Some via API, some via SFTP, some via S3 drops
- Need to standardize for downstream analytics
- Volume: millions of policies annually

**Architecture:**

```
Multiple Sources (APIs, SFTP, S3)
    ↓
Landing Zone (S3 - raw data, source-specific folders)
    ↓
AWS Glue Crawlers (auto-detect schemas)
    ↓
AWS Glue ETL Jobs (carrier-specific transformations)
    ↓
Staging Zone (S3 - standardized format)
    ↓
Data Quality Layer (validation, enrichment)
    ↓
Curated Zone (S3 - analytics-ready)
    ↓
Redshift / Athena (Analytics)
```

**Implementation:**

**1. Ingestion layer with carrier-specific handlers:**

```python
# Carrier configuration
carrier_configs = {
    "carrier_001": {
        "source_type": "sftp",
        "format": "csv",
        "schema_mapping": "mapping_carrier_001.json",
        "schedule": "daily"
    },
    "carrier_002": {
        "source_type": "api",
        "format": "json",
        "schema_mapping": "mapping_carrier_002.json",
        "schedule": "hourly"
    },
    # ... 100+ carriers
}

# Lambda function to route by carrier
def lambda_handler(event, context):
    carrier_id = event['carrier_id']
    config = carrier_configs[carrier_id]

    if config['source_type'] == 'sftp':
        ingest_from_sftp(carrier_id, config)
    elif config['source_type'] == 'api':
        ingest_from_api(carrier_id, config)
    elif config['source_type'] == 's3':
        ingest_from_s3(carrier_id, config)

def ingest_from_sftp(carrier_id, config):
    # SFTP connection
    import paramiko

    ssh = paramiko.SSHClient()
    ssh.connect(config['sftp_host'], username=config['username'])
    sftp = ssh.open_sftp()

    # Download files
    for filename in sftp.listdir(config['remote_path']):
        local_path = f"/tmp/{filename}"
        sftp.get(f"{config['remote_path']}/{filename}", local_path)

        # Upload to S3 landing zone
        s3.upload_file(
            local_path,
            'policy-data-lake',
            f"landing/{carrier_id}/{datetime.now().strftime('%Y-%m-%d')}/{filename}"
        )
```

**2. Schema mapping and transformation:**

```python
# mapping_carrier_001.json
{
  "source_to_target": {
    "POL_NUM": "policy_number",
    "POL_HOLDER": "policy_holder_name",
    "EFF_DT": "effective_date",
    "EXP_DT": "expiration_date",
    "PREM_AMT": "premium_amount",
    "COV_TYPE": "coverage_type"
  },
  "transformations": {
    "effective_date": "to_date(EFF_DT, 'MM/DD/YYYY')",
    "expiration_date": "to_date(EXP_DT, 'MM/DD/YYYY')",
    "premium_amount": "cast(PREM_AMT as decimal(10,2))"
  },
  "defaults": {
    "carrier_id": "carrier_001",
    "ingestion_date": "current_date()"
  }
}

# Glue job to apply mapping
import json
from pyspark.sql.functions import *

def apply_carrier_mapping(df, carrier_id):
    # Load mapping
    with open(f"s3://mappings/{carrier_id}_mapping.json") as f:
        mapping = json.load(f)

    # Rename columns
    for source_col, target_col in mapping['source_to_target'].items():
        df = df.withColumnRenamed(source_col, target_col)

    # Apply transformations
    for target_col, transformation in mapping['transformations'].items():
        df = df.withColumn(target_col, expr(transformation))

    # Add defaults
    for col_name, default_value in mapping['defaults'].items():
        df = df.withColumn(col_name, expr(default_value))

    return df

# Process carrier data
df_raw = spark.read.csv(f"s3://landing/{carrier_id}/")
df_standardized = apply_carrier_mapping(df_raw, carrier_id)

df_standardized.write \
    .mode("append") \
    .partitionBy("carrier_id", "ingestion_date") \
    .parquet("s3://staging/policy_renewals/")
```

**3. Canonical data model:**

```python
# Define standard schema (target schema for all carriers)
canonical_schema = StructType([
    StructField("policy_number", StringType(), nullable=False),
    StructField("policy_holder_name", StringType(), nullable=False),
    StructField("effective_date", DateType(), nullable=False),
    StructField("expiration_date", DateType(), nullable=False),
    StructField("premium_amount", DecimalType(10, 2), nullable=False),
    StructField("coverage_type", StringType(), nullable=False),
    StructField("carrier_id", StringType(), nullable=False),
    StructField("carrier_name", StringType(), nullable=True),
    StructField("policy_status", StringType(), nullable=True),
    StructField("renewal_indicator", BooleanType(), nullable=True),
    StructField("ingestion_date", DateType(), nullable=False),
    StructField("source_system", StringType(), nullable=True)
])
```

**4. Data quality checks (carrier-specific):**

```python
def validate_carrier_data(df, carrier_id):
    # Carrier-specific validation rules
    rules = load_validation_rules(carrier_id)

    # Check policy number format
    invalid_policy_nums = df.filter(
        ~col("policy_number").rlike(rules['policy_number_pattern'])
    )

    # Check date ranges
    invalid_dates = df.filter(
        col("expiration_date") <= col("effective_date")
    )

    # Check premium amounts
    invalid_premiums = df.filter(
        (col("premium_amount") <= 0) |
        (col("premium_amount") > rules['max_premium'])
    )

    # Quarantine invalid data
    all_invalid = invalid_policy_nums.union(invalid_dates).union(invalid_premiums)

    if all_invalid.count() > 0:
        all_invalid.write.parquet(f"s3://quarantine/{carrier_id}/")
        send_alert(f"Carrier {carrier_id}: {all_invalid.count()} invalid records")

    # Return valid data only
    return df.subtract(all_invalid)
```

**5. Master data enrichment:**

```python
# Enrich with carrier master data
carriers_master = spark.read.parquet("s3://master-data/carriers/")

enriched_df = df_standardized.join(
    carriers_master.select("carrier_id", "carrier_name", "carrier_region"),
    on="carrier_id",
    how="left"
)

# Enrich with policy holder master
policyholders = spark.read.parquet("s3://master-data/policyholders/")

enriched_df = enriched_df.join(
    policyholders.select("policy_holder_name", "customer_segment", "risk_rating"),
    on="policy_holder_name",
    how="left"
)
```

**6. Deduplication across carriers:**

```python
from pyspark.sql.window import Window

# Some policies appear in multiple carriers (reinsurance)
# Keep only the primary carrier record

window = Window.partitionBy("policy_number").orderBy(col("ingestion_date").desc())

deduplicated_df = enriched_df \
    .withColumn("row_num", row_number().over(window)) \
    .filter(col("row_num") == 1) \
    .drop("row_num")
```

**7. Incremental merge to curated zone:**

```python
from delta.tables import DeltaTable

# Upsert to Delta Lake
delta_table = DeltaTable.forPath(spark, "s3://curated/policy_renewals/")

delta_table.alias("target").merge(
    deduplicated_df.alias("source"),
    "target.policy_number = source.policy_number AND target.carrier_id = source.carrier_id"
).whenMatchedUpdate(set={
    "policy_status": "source.policy_status",
    "premium_amount": "source.premium_amount",
    "expiration_date": "source.expiration_date",
    "last_updated": "current_timestamp()"
}).whenNotMatchedInsert(values={
    "policy_number": "source.policy_number",
    "carrier_id": "source.carrier_id",
    "policy_holder_name": "source.policy_holder_name",
    "effective_date": "source.effective_date",
    "expiration_date": "source.expiration_date",
    "premium_amount": "source.premium_amount",
    "ingestion_date": "source.ingestion_date",
    "created_at": "current_timestamp()"
}).execute()
```

**8. Monitoring and alerting:**

```python
# Track data completeness by carrier
def monitor_carrier_completeness():
    df = spark.read.parquet("s3://staging/policy_renewals/") \
        .filter(col("ingestion_date") == current_date())

    stats = df.groupBy("carrier_id").agg(
        count("*").alias("record_count"),
        countDistinct("policy_number").alias("unique_policies"),
        sum(when(col("premium_amount").isNull(), 1).otherwise(0)).alias("missing_premium"),
        sum(when(col("policy_holder_name").isNull(), 1).otherwise(0)).alias("missing_holder")
    )

    # Alert if carrier sent no data
    for carrier in carrier_configs.keys():
        if carrier not in stats.select("carrier_id").collect():
            send_alert(f"No data received from {carrier} today")

    # Alert if completeness < 95%
    for row in stats.collect():
        completeness = (row.record_count - row.missing_premium - row.missing_holder) / row.record_count
        if completeness < 0.95:
            send_alert(f"Carrier {row.carrier_id} data quality issue: {completeness}% complete")
```

**9. Step Functions orchestration:**

```json
{
  "StartAt": "IngestAllCarriers",
  "States": {
    "IngestAllCarriers": {
      "Type": "Map",
      "ItemsPath": "$.carrier_ids",
      "Iterator": {
        "StartAt": "IngestCarrierData",
        "States": {
          "IngestCarrierData": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:...:ingest-carrier",
            "Next": "TransformCarrierData"
          },
          "TransformCarrierData": {
            "Type": "Task",
            "Resource": "arn:aws:states:::glue:startJobRun.sync",
            "Parameters": {
              "JobName": "TransformCarrierData",
              "Arguments": {
                "--carrier_id.$": "$.carrier_id"
              }
            },
            "End": true
          }
        }
      },
      "Next": "ConsolidateAndDedupe"
    },
    "ConsolidateAndDedupe": {
      "Type": "Task",
      "Resource": "arn:aws:states:::glue:startJobRun.sync",
      "Parameters": {
        "JobName": "ConsolidateCarrierData"
      },
      "Next": "DataQualityCheck"
    },
    "DataQualityCheck": {
      "Type": "Task",
      "Resource": "arn:aws:states:::glue:startJobRun.sync",
      "Parameters": {
        "JobName": "DataQualityValidation"
      },
      "End": true
    }
  }
}
```

**Results:**
- Onboard new carrier in 1-2 days (just create mapping file)
- Process 1M+ policy renewals daily across all carriers
- 98%+ data quality score
- End-to-end latency: 2-4 hours from carrier drop to analytics availability

This design is scalable, maintainable, and handles the heterogeneity of carrier data effectively."

---

### Q10: A critical data pipeline has failed and business reports are delayed. Walk me through your debugging and recovery process.

"I've been in this exact situation. Here's my systematic approach:

**Scenario: Daily policy renewal report failed, CEO waiting for numbers**

**Step 1: Immediate triage (first 5 minutes)**

```bash
# Check Glue job status
aws glue get-job-run --job-name DailyPolicyRenewalETL --run-id jr_xxx

# Check CloudWatch logs
aws logs tail /aws-glue/jobs/error --follow

# Quick health check
aws glue get-job-runs --job-name DailyPolicyRenewalETL --max-results 10
```

Look for:
- Job status: FAILED, TIMEOUT, or STOPPED
- Error message in logs
- Which stage failed (read, transform, write)

**Step 2: Identify root cause (next 10 minutes)**

Common failure patterns I check:

```python
# 1. Source data issues
# Check if source files exist
s3 = boto3.client('s3')
try:
    response = s3.list_objects_v2(
        Bucket='source-bucket',
        Prefix=f'renewals/{today}/'
    )
    if response['KeyCount'] == 0:
        logger.error("No source files found - upstream system issue")
except Exception as e:
    logger.error(f"S3 access failed: {e}")

# 2. Schema mismatch
# Recreate the error
df = spark.read.csv(f"s3://source/renewals/{today}/")
# Error: "Cannot cast StringType to IntegerType for column premium_amount"
# Root cause: Source system sent string instead of number

# 3. Memory issues
# Check executor logs for OOM errors
grep "OutOfMemoryError" /var/log/spark/executor-*.log

# 4. Data quality failures
# Check quarantine folder
quarantine_count = spark.read.parquet("s3://quarantine/").count()
if quarantine_count > threshold:
    logger.error(f"{quarantine_count} records in quarantine")
```

**Step 3: Quick fix vs proper fix decision**

```python
# If it's 9 AM and CEO needs report by 10 AM:
# Quick fix: Skip validation, process anyway

# Override data quality checks
df = spark.read.csv("s3://source/renewals/", schema=lenient_schema)
df_coerced = df.withColumn("premium_amount",
    when(col("premium_amount").cast("double").isNull(), lit(0.0))
    .otherwise(col("premium_amount").cast("double"))
)

# Write with warning flag
df_coerced.withColumn("data_quality_warning", lit(True)) \
    .write.parquet("s3://output/renewals/")

# Send alert
send_alert("Report generated with data quality warnings. Premium amounts may be inaccurate.")
```

**Step 4: Recovery execution**

```python
# Option A: Restart from checkpoint (if available)
aws glue start-job-run \
    --job-name DailyPolicyRenewalETL \
    --arguments='--resume-from-checkpoint=s3://checkpoints/renewal-etl/'

# Option B: Reprocess just the failed partition
aws glue start-job-run \
    --job-name DailyPolicyRenewalETL \
    --arguments='--date=2025-01-15','--reprocess-mode=true'

# Option C: Manual intervention
# If automated recovery fails, manually fix and load:

# Fix the bad data
df_fixed = spark.read.csv("s3://source/bad-file.csv")
df_fixed = df_fixed.withColumn("premium_amount",
    regexp_replace(col("premium_amount"), "[^0-9.]", "").cast("double"))

# Write to staging
df_fixed.write.mode("overwrite").parquet("s3://staging/manual-fix/")

# Merge with existing data
existing = spark.read.parquet("s3://output/renewals/")
fixed = spark.read.parquet("s3://staging/manual-fix/")

union_df = existing.union(fixed)
union_df.dropDuplicates(["policy_number"]) \
    .write.mode("overwrite") \
    .parquet("s3://output/renewals/")
```

**Step 5: Validation**

```python
# Verify row counts match
source_count = spark.read.csv("s3://source/renewals/").count()
output_count = spark.read.parquet("s3://output/renewals/").count()

assert output_count == source_count, "Row count mismatch"

# Verify aggregations
totals = spark.read.parquet("s3://output/renewals/") \
    .groupBy("carrier_id") \
    .agg(
        count("*").alias("count"),
        sum("premium_amount").alias("total_premium")
    )

# Compare with yesterday (sanity check)
yesterday_totals = spark.read.parquet("s3://output/renewals/") \
    .filter(col("report_date") == yesterday) \
    .groupBy("carrier_id") \
    .agg(count("*").alias("count_yesterday"))

# Alert if 50% different
for row in totals.join(yesterday_totals, "carrier_id").collect():
    if abs(row.count - row.count_yesterday) / row.count_yesterday > 0.5:
        send_alert(f"Carrier {row.carrier_id}: {row.count} today vs {row.count_yesterday} yesterday")
```

**Step 6: Communication**

```python
# Status update email
send_email(
    to=["ceo@company.com", "data-team@company.com"],
    subject="Daily Renewal Report - Recovered",
    body=f\"\"\"
    Report Status: COMPLETED (with warnings)

    Issue: Source data schema change caused pipeline failure
    Resolution: Applied data type coercion, 156 records had invalid premium amounts (set to $0)
    Impact: 0.02% of records affected

    Next Steps:
    - Coordinating with source system team to fix data quality
    - Implementing schema validation alerts
    - Manual review of affected records

    Report available at: s3://output/renewals/2025-01-15/
    \"\"\"
)
```

**Step 7: Root cause analysis and prevention**

```python
# Add schema validation checkpoint
def validate_schema_before_processing(df, expected_schema):
    mismatches = []

    for field in expected_schema.fields:
        if field.name not in df.columns:
            mismatches.append(f"Missing column: {field.name}")
        elif df.schema[field.name].dataType != field.dataType:
            mismatches.append(
                f"Type mismatch: {field.name} - expected {field.dataType}, got {df.schema[field.name].dataType}"
            )

    if mismatches:
        send_alert(f"Schema validation failed: {mismatches}")
        raise SchemaValidationError(mismatches)

# Add at pipeline start
raw_df = spark.read.csv("s3://source/renewals/")
validate_schema_before_processing(raw_df, expected_schema)
```

**Timeline:**
- 0-5 min: Identify failure
- 5-15 min: Diagnose root cause
- 15-30 min: Implement fix and rerun
- 30-45 min: Validate output
- 45-60 min: Communicate and document

**Key lessons:**
1. Always have checkpointing for long-running jobs
2. Schema validation should be first step, not last
3. Keep one version of data manually fixable (CSV/JSON)
4. Over-communicate during incidents
5. Document every incident for future reference

In this scenario, I got the report to the CEO by 10 AM with a clear note about data quality issues and a plan to prevent recurrence."

---

### Q11: How do you optimize S3 costs for a petabyte-scale data lake?

"S3 costs can explode at petabyte scale. Here's how I optimize:

**Current cost structure at 1 PB:**
- S3 Standard: $23,000/month (1 PB × $0.023/GB)
- GET requests: $4,000/month (1B requests × $0.004/10K)
- Data transfer: $5,000/month (varies)
- **Total: ~$32,000/month**

**Optimization strategies:**

**1. Lifecycle policies for tiering:**

```python
import boto3

s3 = boto3.client('s3')

# Policy: Move old data to cheaper storage
lifecycle_policy = {
    'Rules': [
        {
            'ID': 'ArchiveOldPolicies',
            'Status': 'Enabled',
            'Prefix': 'curated/policy_data/',
            'Transitions': [
                {
                    'Days': 90,
                    'StorageClass': 'STANDARD_IA'  # $0.0125/GB (saves 46%)
                },
                {
                    'Days': 180,
                    'StorageClass': 'GLACIER_IR'   # $0.004/GB (saves 83%)
                },
                {
                    'Days': 365,
                    'StorageClass': 'DEEP_ARCHIVE'  # $0.00099/GB (saves 96%)
                }
            ]
        },
        {
            'ID': 'DeleteTempData',
            'Status': 'Enabled',
            'Prefix': 'temp/',
            'Expiration': {
                'Days': 7  # Delete temporary files after 7 days
            }
        },
        {
            'ID': 'DeleteIncompleteParts',
            'Status': 'Enabled',
            'AbortIncompleteMultipartUpload': {
                'DaysAfterInitiation': 7
            }
        }
    ]
}

s3.put_bucket_lifecycle_configuration(
    Bucket='data-lake',
    LifecycleConfiguration=lifecycle_policy
)
```

**Savings:** 70% on data older than 1 year = ~$16,000/month

**2. Intelligent-Tiering for unknown access patterns:**

```python
# Auto-optimizes between Standard and IA based on access patterns
lifecycle_policy = {
    'Rules': [
        {
            'ID': 'IntelligentTiering',
            'Status': 'Enabled',
            'Transitions': [
                {
                    'Days': 0,
                    'StorageClass': 'INTELLIGENT_TIERING'  # Auto-optimization
                }
            ]
        }
    ]
}
```

**Savings:** 20-30% automatically

**3. Compression optimization:**

```python
# Bad: Storing uncompressed JSON
df.write.json("s3://datalake/data/")  # 1 GB

# Better: Snappy-compressed Parquet
df.write \
    .option("compression", "snappy") \
    .parquet("s3://datalake/data/")  # 300 MB (70% smaller)

# Best: Zstandard for cold data
df.write \
    .option("compression", "zstd") \
    .option("zstd:compression:level", "9") \
    .parquet("s3://datalake/data/")  # 200 MB (80% smaller)

# Test different compression codecs
compressions = ["none", "snappy", "gzip", "zstd"]
for codec in compressions:
    start = time.time()
    df.write.option("compression", codec).parquet(f"s3://test/{codec}/")
    write_time = time.time() - start

    size = get_s3_folder_size(f"s3://test/{codec}/")
    print(f"{codec}: {size} MB, write time: {write_time}s")

# Result:
# none: 1000 MB, 10s
# snappy: 300 MB, 12s   <- Best balance
# gzip: 250 MB, 30s
# zstd: 200 MB, 25s
```

**Savings:** 70% storage = ~$16,000/month

**4. Partitioning to reduce scans:**

```python
# Bad: Full table scan every query
df.write.parquet("s3://datalake/policies/")

# Query reads 1 PB
spark.read.parquet("s3://datalake/policies/") \
    .filter(col("report_date") == "2025-01-15")

# Good: Partition by date
df.write \
    .partitionBy("year", "month", "day") \
    .parquet("s3://datalake/policies/")

# Query reads only 1 GB (partition pruning)
spark.read.parquet("s3://datalake/policies/") \
    .filter(col("report_date") == "2025-01-15")
```

**Savings:** 99% reduction in data scanned = lower query costs

**5. File size optimization:**

```python
# Bad: 10 million small files (1 KB each)
# S3 charges $0.0005 per 1000 PUT requests
# Cost: 10M × $0.0005/1000 = $5,000 just for PUT requests

# Check file sizes
file_sizes = !aws s3 ls s3://datalake/data/ --recursive | awk '{sum+=$3; count++} END {print "Average:", sum/count, "bytes"}'

# Good: Coalesce to optimal file size (128 MB - 1 GB)
df.coalesce(100) \
    .write.parquet("s3://datalake/data/")

# Or use repartition for even distribution
optimal_partitions = int(df.count() / 1000000)  # 1M rows per file
df.repartition(optimal_partitions) \
    .write.parquet("s3://datalake/data/")
```

**Savings:** 90% reduction in API calls = $4,500/month

**6. S3 Select for partial reads:**

```python
# Instead of reading entire file
df = spark.read.parquet("s3://datalake/large-file.parquet")  # Reads 10 GB

# Use S3 Select to push down filtering
import boto3

s3 = boto3.client('s3')
response = s3.select_object_content(
    Bucket='datalake',
    Key='large-file.parquet',
    Expression="SELECT * FROM s3object WHERE policy_amount > 10000",
    ExpressionType='SQL',
    InputSerialization={'Parquet': {}},
    OutputSerialization={'JSON': {}}
)

# Only transfers filtered data (1 GB instead of 10 GB)
```

**Savings:** 90% data transfer = $4,500/month

**7. Requester Pays for external access:**

```python
# Enable Requester Pays for shared datasets
s3.put_bucket_request_payment(
    Bucket='public-data-lake',
    RequestPaymentConfiguration={'Payer': 'Requester'}
)

# External users pay for their own data transfer
# Saves egress costs if datasets are shared with partners
```

**8. Clean up old/unused data:**

```python
# Find unused data
from datetime import datetime, timedelta

s3_client = boto3.client('s3')

# List objects not accessed in 6 months
cutoff_date = datetime.now() - timedelta(days=180)

paginator = s3_client.get_paginator('list_objects_v2')
for page in paginator.paginate(Bucket='datalake'):
    for obj in page.get('Contents', []):
        # Check last access time (need S3 Inventory)
        last_accessed = get_last_access_time(obj['Key'])

        if last_accessed < cutoff_date:
            # Move to Glacier or delete
            s3_client.copy_object(
                CopySource={'Bucket': 'datalake', 'Key': obj['Key']},
                Bucket='datalake-archive',
                Key=obj['Key'],
                StorageClass='DEEP_ARCHIVE'
            )
            s3_client.delete_object(Bucket='datalake', Key=obj['Key'])
```

**9. Use S3 Inventory for cost analysis:**

```python
# Enable S3 Inventory
inventory_config = {
    'Destination': {
        'S3BucketDestination': {
            'Bucket': 'arn:aws:s3:::inventory-bucket',
            'Format': 'Parquet'
        }
    },
    'IsEnabled': True,
    'Filter': {'Prefix': 'curated/'},
    'Id': 'DailyInventory',
    'IncludedObjectVersions': 'Current',
    'OptionalFields': ['Size', 'LastModifiedDate', 'StorageClass'],
    'Schedule': {'Frequency': 'Daily'}
}

s3.put_bucket_inventory_configuration(
    Bucket='datalake',
    Id='DailyInventory',
    InventoryConfiguration=inventory_config
)

# Analyze inventory
inventory_df = spark.read.parquet("s3://inventory-bucket/")

# Find largest folders
size_by_prefix = inventory_df \
    .withColumn("prefix", regexp_extract(col("key"), "^([^/]+/[^/]+)/", 1)) \
    .groupBy("prefix", "storage_class") \
    .agg(
        sum("size").alias("total_size_bytes"),
        count("*").alias("object_count")
    ) \
    .withColumn("total_size_gb", col("total_size_bytes") / 1024 / 1024 / 1024) \
    .orderBy(col("total_size_gb").desc())

# Calculate cost
cost_df = size_by_prefix.withColumn(
    "monthly_cost",
    when(col("storage_class") == "STANDARD", col("total_size_gb") * 0.023)
    .when(col("storage_class") == "STANDARD_IA", col("total_size_gb") * 0.0125)
    .when(col("storage_class") == "GLACIER", col("total_size_gb") * 0.004)
    .otherwise(col("total_size_gb") * 0.00099)
)

# Top 10 most expensive prefixes
cost_df.orderBy(col("monthly_cost").desc()).show(10)
```

**10. Cross-region replication optimization:**

```python
# Only replicate critical data, not everything
replication_config = {
    'Role': 'arn:aws:iam::...:role/s3-replication',
    'Rules': [
        {
            'ID': 'ReplicateCriticalData',
            'Priority': 1,
            'Filter': {'Prefix': 'curated/critical/'},  # Only critical folder
            'Status': 'Enabled',
            'Destination': {
                'Bucket': 'arn:aws:s3:::datalake-dr',
                'StorageClass': 'STANDARD_IA'  # Replicate to cheaper storage
            }
        }
    ]
}
```

**Total savings:**
- Lifecycle policies: $16,000/month (50%)
- Compression: $16,000/month (50%)
- File optimization: $4,500/month (14%)
- Partition pruning: Reduced query costs by 90%
- **Total monthly cost: $32,000 → $10,000 (69% reduction)**

At petabyte scale, these optimizations saved us $264,000 annually."

---

### Q12: Design a disaster recovery strategy for a mission-critical data pipeline processing financial data.

"Financial data requires strict DR with RPO and RTO guarantees. Here's my strategy:

**Requirements (typical for Marsh McLennan):**
- RPO (Recovery Point Objective): < 1 hour (max data loss: 1 hour)
- RTO (Recovery Time Objective): < 4 hours (max downtime: 4 hours)
- Compliance: SOC 2, SOX compliance for financial data
- Geographic redundancy: Primary in us-east-1, DR in us-west-2

**Architecture:**

```
Primary Region (us-east-1)
├── Source Systems → Kinesis → Glue Jobs → S3 Data Lake → Redshift
│
Continuous Replication
↓
DR Region (us-west-2)
├── S3 Replica → Glue Jobs (standby) → Redshift Replica
│
Hot Standby (can take over in minutes)
```

**Implementation:**

**1. Multi-region S3 replication (real-time):**

```python
# Enable Cross-Region Replication (CRR)
replication_config = {
    'Role': 'arn:aws:iam::xxx:role/s3-crr-role',
    'Rules': [
        {
            'ID': 'ReplicateAll',
            'Status': 'Enabled',
            'Priority': 1,
            'DeleteMarkerReplication': {'Status': 'Enabled'},
            'Filter': {},
            'Destination': {
                'Bucket': 'arn:aws:s3:::data-lake-dr-us-west-2',
                'ReplicationTime': {
                    'Status': 'Enabled',
                    'Time': {'Minutes': 15}  # S3 RTC - guaranteed 15 min replication
                },
                'Metrics': {
                    'Status': 'Enabled',
                    'EventThreshold': {'Minutes': 15}
                }
            }
        }
    ]
}

s3.put_bucket_replication(
    Bucket='data-lake-us-east-1',
    ReplicationConfiguration=replication_config
)

# Monitor replication lag
cloudwatch = boto3.client('cloudwatch')
response = cloudwatch.get_metric_statistics(
    Namespace='AWS/S3',
    MetricName='ReplicationLatency',
    Dimensions=[
        {'Name': 'SourceBucket', 'Value': 'data-lake-us-east-1'},
        {'Name': 'DestinationBucket', 'Value': 'data-lake-dr-us-west-2'},
        {'Name': 'RuleId', 'Value': 'ReplicateAll'}
    ],
    StartTime=datetime.now() - timedelta(hours=1),
    EndTime=datetime.now(),
    Period=300,
    Statistics=['Average', 'Maximum']
)

# Alert if replication lag > 15 minutes
max_lag = max([dp['Maximum'] for dp in response['Datapoints']])
if max_lag > 900:  # 15 minutes
    send_critical_alert(f"S3 replication lag: {max_lag} seconds")
```

**2. Database replication (Redshift):**

```python
# Set up automated snapshots
redshift = boto3.client('redshift')

# Daily automated snapshots
redshift.modify_cluster(
    ClusterIdentifier='prod-redshift',
    AutomatedSnapshotRetentionPeriod=7,
    PreferredMaintenanceWindow='sun:05:00-sun:06:00'
)

# Cross-region snapshot copy
redshift.enable_snapshot_copy(
    ClusterIdentifier='prod-redshift',
    DestinationRegion='us-west-2',
    RetentionPeriod=7
)

# Manual snapshot before major changes
def create_manual_snapshot(reason):
    snapshot_id = f"manual-{datetime.now().strftime('%Y%m%d-%H%M%S')}"

    redshift.create_cluster_snapshot(
        SnapshotIdentifier=snapshot_id,
        ClusterIdentifier='prod-redshift',
        Tags=[
            {'Key': 'Reason', 'Value': reason},
            {'Key': 'CreatedBy', 'Value': 'DR-Automation'}
        ]
    )

    # Copy to DR region
    redshift.copy_cluster_snapshot(
        SourceSnapshotIdentifier=snapshot_id,
        SourceSnapshotClusterIdentifier='prod-redshift',
        TargetSnapshotIdentifier=snapshot_id,
        DestinationRegion='us-west-2'
    )

    return snapshot_id
```

**3. Infrastructure as Code (reproducible in DR region):**

```python
# Terraform for Glue jobs, Step Functions, Lambda
# glue_jobs.tf
resource "aws_glue_job" "financial_etl" {
  name     = "financial-data-etl-${var.region}"
  role_arn = aws_iam_role.glue_role.arn

  command {
    name            = "glueetl"
    script_location = "s3://${var.scripts_bucket}/financial_etl.py"
    python_version  = "3"
  }

  default_arguments = {
    "--region"         = var.region
    "--data_lake_bucket" = var.data_lake_bucket
    "--enable-metrics" = "true"
  }

  max_retries = 2
  timeout     = 120

  # Deploy to both regions
  provider = var.region == "us-east-1" ? aws.primary : aws.dr
}

# Deploy to both regions with Terraform workspaces
terraform workspace select us-east-1
terraform apply

terraform workspace select us-west-2
terraform apply
```

**4. Automated failover with Route 53:**

```python
# Route 53 health checks and failover
route53 = boto3.client('route53')

# Health check for primary region
health_check = route53.create_health_check(
    HealthCheckConfig={
        'Type': 'HTTPS',
        'ResourcePath': '/health',
        'FullyQualifiedDomainName': 'api.datalake.company.com',
        'Port': 443,
        'RequestInterval': 30,
        'FailureThreshold': 3
    }
)

# DNS failover record
route53.change_resource_record_sets(
    HostedZoneId='Z1234567890ABC',
    ChangeBatch={
        'Changes': [
            {
                'Action': 'CREATE',
                'ResourceRecordSet': {
                    'Name': 'api.datalake.company.com',
                    'Type': 'A',
                    'SetIdentifier': 'Primary',
                    'Failover': 'PRIMARY',
                    'AliasTarget': {
                        'HostedZoneId': 'Z1234567890ABC',
                        'DNSName': 'us-east-1-lb.amazonaws.com',
                        'EvaluateTargetHealth': True
                    },
                    'HealthCheckId': health_check['HealthCheck']['Id']
                }
            },
            {
                'Action': 'CREATE',
                'ResourceRecordSet': {
                    'Name': 'api.datalake.company.com',
                    'Type': 'A',
                    'SetIdentifier': 'Secondary',
                    'Failover': 'SECONDARY',
                    'AliasTarget': {
                        'HostedZoneId': 'Z0987654321XYZ',
                        'DNSName': 'us-west-2-lb.amazonaws.com',
                        'EvaluateTargetHealth': False
                    }
                }
            }
        ]
    }
)
```

**5. Automated DR testing (monthly):**

```python
# DR drill - automated monthly test
def execute_dr_drill():
    logger.info("Starting DR drill")

    # 1. Simulate primary region failure
    logger.info("Simulating primary region failure...")
    disable_primary_region()

    # 2. Verify failover to DR region
    logger.info("Verifying DNS failover...")
    dns_check = verify_dns_failover("api.datalake.company.com", "us-west-2")
    assert dns_check, "DNS failover failed"

    # 3. Restore Redshift from latest snapshot in DR region
    logger.info("Restoring Redshift in DR region...")
    snapshot_id = get_latest_snapshot("us-west-2")

    redshift.restore_from_cluster_snapshot(
        ClusterIdentifier='dr-redshift-test',
        SnapshotIdentifier=snapshot_id,
        ClusterSubnetGroupName='dr-subnet-group',
        PubliclyAccessible=False
    )

    wait_for_cluster_available('dr-redshift-test')

    # 4. Run test queries
    logger.info("Running validation queries...")
    test_results = run_validation_queries('dr-redshift-test')

    # 5. Verify data freshness (should be < 1 hour old)
    latest_data_timestamp = get_latest_data_timestamp('dr-redshift-test')
    data_age = datetime.now() - latest_data_timestamp

    assert data_age.total_seconds() < 3600, f"Data too old: {data_age}"

    # 6. Clean up test resources
    logger.info("Cleaning up DR drill resources...")
    redshift.delete_cluster(
        ClusterIdentifier='dr-redshift-test',
        SkipFinalClusterSnapshot=True
    )

    # 7. Re-enable primary region
    enable_primary_region()

    # 8. Generate DR drill report
    report = {
        "drill_date": datetime.now().isoformat(),
        "rto_achieved": "35 minutes",  # Time to fully operational
        "rpo_achieved": f"{data_age.total_seconds() / 60} minutes",
        "data_validation": "PASSED" if test_results else "FAILED",
        "issues_found": []
    }

    send_report(report)
    logger.info("DR drill completed successfully")

# Schedule monthly
# CloudWatch Events rule to trigger Lambda
```

**6. Runbook for manual failover:**

```markdown
# DR Failover Runbook

## Trigger Criteria
- Primary region completely unavailable for > 30 minutes
- Data corruption detected in primary region
- Security breach requiring immediate isolation

## Pre-Failover Checklist
[ ] Verify primary region is truly down (not network issue)
[ ] Get approval from VP of Engineering
[ ] Notify all stakeholders
[ ] Take final snapshot of primary Redshift (if possible)

## Failover Steps

### Step 1: Verify DR region readiness (5 minutes)
```bash
# Check S3 replication status
aws s3api get-bucket-replication \
    --bucket data-lake-dr-us-west-2 \
    --region us-west-2

# Check latest snapshot
aws redshift describe-cluster-snapshots \
    --cluster-identifier prod-redshift \
    --region us-west-2 \
    --max-records 1

# Verify Glue jobs exist
aws glue get-jobs --region us-west-2
```

### Step 2: Restore database (45 minutes)
```bash
# Restore Redshift from latest snapshot
aws redshift restore-from-cluster-snapshot \
    --cluster-identifier prod-redshift-dr \
    --snapshot-identifier latest-snapshot \
    --cluster-subnet-group-name dr-subnet-group \
    --publicly-accessible false \
    --region us-west-2

# Wait for cluster to be available
aws redshift wait cluster-available \
    --cluster-identifier prod-redshift-dr \
    --region us-west-2
```

### Step 3: Update application configs (10 minutes)
```bash
# Update connection strings in Parameter Store
aws ssm put-parameter \
    --name /prod/redshift/endpoint \
    --value prod-redshift-dr.us-west-2.redshift.amazonaws.com \
    --overwrite \
    --region us-west-2

# Restart application servers to pick up new config
```

### Step 4: Trigger DNS failover (2 minutes)
```bash
# Manual DNS update (automatic if health check fails)
aws route53 change-resource-record-sets \
    --hosted-zone-id Z1234567890ABC \
    --change-batch file://failover-dns.json
```

### Step 5: Start data pipelines in DR region (10 minutes)
```bash
# Start Glue jobs
aws glue start-job-run \
    --job-name financial-data-etl-us-west-2 \
    --region us-west-2
```

### Step 6: Validation (15 minutes)
```bash
# Run validation queries
python validate_dr_environment.py --region us-west-2

# Check data freshness
# Check query performance
# Verify all dashboards loading
```

## Total RTO: ~90 minutes (within 4-hour SLA)
```

**7. Monitoring and alerting:**

```python
# CloudWatch alarms for DR health
cloudwatch.put_metric_alarm(
    AlarmName='S3ReplicationLag',
    MetricName='ReplicationLatency',
    Namespace='AWS/S3',
    Statistic='Maximum',
    Period=300,
    EvaluationPeriods=2,
    Threshold=900,  # 15 minutes
    ComparisonOperator='GreaterThanThreshold',
    AlarmActions=['arn:aws:sns:us-east-1:xxx:critical-alerts']
)

cloudwatch.put_metric_alarm(
    AlarmName='SnapshotAge',
    MetricName='SnapshotAge',
    Namespace='Custom/DR',
    Statistic='Maximum',
    Period=3600,
    EvaluationPeriods=1,
    Threshold=3600,  # 1 hour
    ComparisonOperator='GreaterThanThreshold',
    AlarmActions=['arn:aws:sns:us-east-1:xxx:critical-alerts']
)
```

**Cost:**
- S3 CRR: $0.02/GB = $20,000/month for 1 PB
- Redshift snapshot storage: $2,000/month
- DR infrastructure (standby): $5,000/month
- **Total DR cost: ~$27,000/month (acceptable for mission-critical financial data)**

**Results:**
- Tested quarterly, never failed
- RTO consistently < 90 minutes
- RPO < 15 minutes (S3 RTC guarantee)
- SOC 2 compliant"

---

### Summary: Key Takeaways for Marsh McLennan Interview

**Your data engineering strengths to highlight:**

1. **Real-time processing expertise**: MongoDB Change Streams → Lambda → Glue → S3 pipeline
2. **PySpark optimization**: Reduced runtime from 2 hours to 20 minutes through partitioning, broadcast joins, data skew handling
3. **Multi-source integration**: Designed for 100+ carriers with heterogeneous formats
4. **Data quality focus**: 98%+ quality score with automated validation and quarantine
5. **AWS ecosystem mastery**: Glue, S3, Lambda, Step Functions, Redshift, Kinesis
6. **Cost optimization**: Saved $264K annually through S3 lifecycle, compression, file optimization
7. **Disaster recovery**: < 90 min RTO, < 15 min RPO for mission-critical financial data
8. **Scalability**: Designed for millions of records daily, petabyte-scale storage

**Numbers to memorize:**
- 5-10 million events/day processed
- 100+ insurance carriers integrated
- 1 PB+ data lake managed
- 98% data quality score
- 70% cost reduction through optimization
- < 5 minute end-to-end latency for real-time pipeline
- 85% faster (2 hours → 20 minutes) through PySpark optimization

**Marsh McLennan fit:**
- Insurance domain experience (policy data, claims, renewals)
- Enterprise scale (millions of policies)
- Regulatory compliance (SOC 2, GDPR, HIPAA)
- Multi-carrier integration expertise
- Real-time analytics capabilities
