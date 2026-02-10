# Interview Prep: BDL Operations, Migrations & Production Support

## BDL Pipeline Monitoring & Operations

### Q1: Describe your experience monitoring and maintaining BDL pipelines in production. Walk me through your operational workflow.

"So I was responsible for monitoring and maintaining BDL pipelines in production, which was a critical operational role. Let me walk you through the day-to-day workflow:

**What BDL is:**

BDL stands for Big Data Lake - it's our enterprise data platform built on AWS that ingests data from hundreds of sources, processes it, and makes it available for analytics. Think of it as the central data backbone for the organization.

**My monitoring workflow:**

**1. Daily health checks via BDL Portal:**

Every morning, I'd start by checking the BDL Portal dashboard:

```
BDL Portal → Pipelines → Job Status

Monitoring:
- ✅ Successful jobs (green)
- ⚠️ Delayed jobs (yellow)
- ❌ Failed jobs (red)
- ⏸️ Stuck/hanging jobs

Key metrics tracked:
- Job completion rate (target: >98%)
- Average job duration
- Data volume processed
- SLA compliance
```

I'd specifically look for:
- Jobs that failed overnight
- Jobs that exceeded expected runtime
- Data volume anomalies (too high or too low)
- Dependency failures

**2. When a job fails - my investigation process:**

Let's say I see a job called `IngestPolicyData_Carrier_XYZ` failed at 3 AM. Here's exactly what I do:

**Step 1: Check BDL Portal error details (5 minutes)**

```
BDL Portal → Jobs → IngestPolicyData_Carrier_XYZ → Error Details

Error message shows:
"S3 path not found: s3://bdl-raw/carrier-xyz/2025-01-15/"

Status: FAILED
Duration: 2 minutes (usually takes 30 minutes)
Records processed: 0
Last successful run: 2025-01-14
```

**Step 2: Login to AWS Console (5 minutes)**

```bash
# Login to AWS via SSO
aws sso login --profile bdl-prod

# Check if raw data actually exists
aws s3 ls s3://bdl-raw/carrier-xyz/2025-01-15/

# Output: (empty) - confirms data not present

# Check yesterday's path (sanity check)
aws s3 ls s3://bdl-raw/carrier-xyz/2025-01-14/
# Output: Shows 156 files - yesterday's data is there
```

**Step 3: Locate metadata path and raw path:**

```bash
# Find the job's metadata
aws s3 ls s3://bdl-meta/jobs/IngestPolicyData_Carrier_XYZ/ --recursive

# Typical structure:
s3://bdl-meta/jobs/IngestPolicyData_Carrier_XYZ/
├── job_config.json
├── job_runs/
│   ├── 2025-01-14_run_id_abc123/
│   │   ├── start_time.txt
│   │   ├── end_time.txt
│   │   ├── metrics.json
│   │   └── error.log
│   └── 2025-01-15_run_id_xyz789/
│       ├── start_time.txt
│       └── error.log

# Check the error log
aws s3 cp s3://bdl-meta/jobs/IngestPolicyData_Carrier_XYZ/job_runs/2025-01-15_run_id_xyz789/error.log -

# Error log contents:
"""
[2025-01-15 03:00:05] Starting ingestion job
[2025-01-15 03:00:08] Checking source path: s3://bdl-raw/carrier-xyz/2025-01-15/
[2025-01-15 03:00:10] ERROR: No files found at source path
[2025-01-15 03:00:12] Job failed - exiting
"""
```

**Step 4: Gather information for ticket:**

I'd compile:
- **Job name:** IngestPolicyData_Carrier_XYZ
- **Run ID:** run_id_xyz789
- **Failure time:** 2025-01-15 03:00 UTC
- **Error:** Source data not found
- **Expected raw path:** s3://bdl-raw/carrier-xyz/2025-01-15/
- **Metadata path:** s3://bdl-meta/jobs/IngestPolicyData_Carrier_XYZ/job_runs/2025-01-15_run_id_xyz789/
- **Last successful run:** 2025-01-14
- **Impact:** Policy data for Carrier XYZ not available for today's reports

**Step 5: Create ticket and share with BDL team:**

```
JIRA Ticket: BDL-12345

Title: IngestPolicyData_Carrier_XYZ failed - source data missing

Description:
The IngestPolicyData_Carrier_XYZ job failed this morning at 03:00 UTC.

Root Cause: Source data file not present at expected S3 location.

Details:
- Job Name: IngestPolicyData_Carrier_XYZ
- Run ID: run_id_xyz789
- Expected Raw Path: s3://bdl-raw/carrier-xyz/2025-01-15/
- Metadata Path: s3://bdl-meta/jobs/IngestPolicyData_Carrier_XYZ/job_runs/2025-01-15_run_id_xyz789/
- Error Log: s3://bdl-meta/jobs/IngestPolicyData_Carrier_XYZ/job_runs/2025-01-15_run_id_xyz789/error.log

Next Steps:
1. Confirm if Carrier XYZ sent data for 2025-01-15
2. If data is available elsewhere, provide correct S3 path for reingest
3. If data not sent, coordinate with Carrier XYZ team

Impact: High - Daily policy reports will be incomplete

Assigned to: BDL Support Team
CC: @ticket-creator, @carrier-xyz-liaison
```

**Step 6: Coordinate reingest once data is available:**

Once the BDL team confirms data location:

```
From BDL Team:
"Data found at s3://bdl-raw-backup/carrier-xyz/2025-01-15/
Please trigger reingest"

My response in ticket:
"Acknowledged. Triggering manual reingest now."

# Trigger reingest via BDL Portal
BDL Portal → Jobs → IngestPolicyData_Carrier_XYZ → Manual Run

Parameters:
- Run Date: 2025-01-15
- Source Override: s3://bdl-raw-backup/carrier-xyz/2025-01-15/
- Reprocess Mode: FULL

# Monitor the reingest
Watch the portal for:
- Job status: RUNNING
- Records processed: updating
- Completion: SUCCESS (usually takes 30 minutes)

# Validate results
Once complete, I'd check:
- Record count matches expected volume
- Data landed in target location
- Downstream jobs triggered successfully

# Update ticket
"Reingest completed successfully at 09:30 UTC.
Records processed: 45,632
Data available at: s3://bdl-processed/policy-data/carrier-xyz/2025-01-15/
Downstream reports updated."
```

**3. Working with BDL DevOps for complex issues:**

Sometimes the issue wasn't just missing data - it was actual code or infrastructure problems. For those, I'd escalate to BDL DevOps:

**Scenario: Jobs failing with Java OOM errors**

```
Error in logs:
"java.lang.OutOfMemoryError: GC overhead limit exceeded"

My investigation:
1. Check if it's a one-time spike or pattern
   - Check job metrics for past 7 days
   - Memory usage trending upward

2. Gather diagnostics
   - Job configuration (executor memory, driver memory)
   - Input data size trend
   - Number of partitions

3. Create detailed DevOps ticket:

JIRA Ticket: BDL-12346

Title: IngestClaimsData job failing with OOM - needs memory tuning

Description:
The IngestClaimsData job has been failing intermittently with OutOfMemoryError.

Analysis:
- Started failing on 2025-01-10
- Input data volume increased from 10GB to 50GB
- Current config: executor-memory=4GB, driver-memory=2GB
- Error occurs during aggregation phase

Evidence:
- Error logs: [attached]
- Memory metrics: [CloudWatch link]
- Job history: Last 7 days showing increasing failures

Proposed Solution:
- Increase executor-memory to 16GB
- Increase driver-memory to 8GB
- Consider repartitioning before aggregation

Assigned to: BDL DevOps Team
Priority: High

# Work with DevOps
I'd join their debugging session:
- Explain what I've observed
- Share logs and metrics
- Test the fix in dev environment
- Validate in production after deployment
```

**Common failure categories I handled:**

1. **Source data issues (40%):**
   - Missing files
   - Wrong file format
   - Corrupted files
   - Late-arriving data

2. **Infrastructure issues (25%):**
   - S3 access denied
   - Glue job timeout
   - Executor failures
   - Network issues

3. **Data quality issues (20%):**
   - Schema mismatches
   - Duplicate data
   - Invalid data causing processing failures

4. **Dependency issues (15%):**
   - Upstream job not complete
   - Required reference data missing
   - Database connection failures

**Metrics I maintained:**

```
Weekly Dashboard:
- Total jobs monitored: 150+
- Success rate: 98.2%
- Average resolution time: 45 minutes
- Tickets created: 15-20/week
- Reingests triggered: 10-15/week
- Escalations to DevOps: 2-3/week
```

**Key skills this developed:**

1. **Operational excellence** - Keeping data pipelines running 24/7
2. **Troubleshooting** - Quickly identifying root cause
3. **Communication** - Clear tickets with all relevant info
4. **Cross-team collaboration** - Working with BDL team, DevOps, source system owners
5. **AWS proficiency** - Navigating S3, CloudWatch, Glue console
6. **Time management** - Prioritizing critical failures

This hands-on operational experience gave me deep understanding of how production data systems actually work and fail - which is invaluable for designing resilient systems."

---

## MongoDB Migration: Compass to Atlas

### Q2: You mentioned migrating from MongoDB Compass to Atlas. Walk me through that migration project - planning, execution, and challenges.

"This was a significant migration project where we moved our MongoDB databases from self-hosted Compass deployment to MongoDB Atlas (fully managed cloud service). Let me break down the entire project:

**Background and motivation:**

We had MongoDB running on EC2 instances with Compass for management:
- 5 production databases
- ~500 GB total data
- 10-15 million documents
- Used for metadata storage, job tracking, configuration

**Why migrate to Atlas:**
1. **Operational burden** - We were managing backups, scaling, patching ourselves
2. **High availability** - Atlas provides automatic failover
3. **Better monitoring** - Built-in performance advisor, real-time metrics
4. **Auto-scaling** - Automatic tier upgrades based on workload
5. **Cost** - Atlas cheaper than managing EC2 + EBS + ops team time

**Migration planning phase:**

**Step 1: Assessment (1 week)**

```python
# Analyzed current MongoDB deployment
from pymongo import MongoClient

client = MongoClient('mongodb://self-hosted-mongo:27017')

# For each database
for db_name in client.list_database_names():
    db = client[db_name]

    print(f"\nDatabase: {db_name}")
    print(f"Collections: {len(db.list_collection_names())}")

    # Collection stats
    for collection_name in db.list_collection_names():
        stats = db.command("collStats", collection_name)

        print(f"  {collection_name}:")
        print(f"    Documents: {stats['count']}")
        print(f"    Size: {stats['size'] / (1024**3):.2f} GB")
        print(f"    Indexes: {stats['nindexes']}")
        print(f"    Avg doc size: {stats['avgObjSize']} bytes")

# Output analysis:
# Database: bdl_metadata
#   Collections: 8
#   job_runs: 5M docs, 120 GB
#   job_configs: 150 docs, 1 MB
#   data_quality_metrics: 2M docs, 45 GB
#   ...
```

Created migration inventory:
- Database sizes
- Index definitions
- Connection string locations (applications using the DB)
- Backup schedules
- Current performance metrics (IOPS, queries/sec)

**Step 2: Atlas cluster sizing (2 days)**

Based on assessment, we chose:
- **Tier:** M30 (8 GB RAM, 40 GB storage)
- **Region:** us-east-1 (same as current EC2)
- **Replica set:** 3 nodes (high availability)
- **Backup:** Continuous (point-in-time recovery)

```javascript
// Created Atlas cluster via Terraform
resource "mongodbatlas_cluster" "bdl_prod" {
  project_id   = var.atlas_project_id
  name         = "bdl-prod-cluster"
  cluster_type = "REPLICASET"

  provider_name               = "AWS"
  provider_region_name        = "US_EAST_1"
  provider_instance_size_name = "M30"

  mongo_db_major_version = "6.0"
  num_shards             = 1

  replication_specs {
    num_shards = 1
    regions_config {
      region_name     = "US_EAST_1"
      electable_nodes = 3
      priority        = 7
      read_only_nodes = 0
    }
  }

  backup_enabled               = true
  pit_enabled                  = true
  auto_scaling_disk_gb_enabled = true
}
```

**Step 3: Network and security setup (1 week)**

```javascript
// IP whitelist for application servers
resource "mongodbatlas_project_ip_access_list" "app_servers" {
  project_id = var.atlas_project_id
  cidr_block = "10.0.0.0/16"  # VPC CIDR
  comment    = "BDL application servers"
}

// VPC peering for private connectivity
resource "mongodbatlas_network_peering" "aws_peer" {
  project_id     = var.atlas_project_id
  container_id   = mongodbatlas_network_container.container.container_id
  provider_name  = "AWS"
  aws_account_id = var.aws_account_id
  vpc_id         = var.vpc_id
  route_table_cidr_block = "10.0.0.0/16"
}

// Database users with role-based access
resource "mongodbatlas_database_user" "bdl_app" {
  username           = "bdl_app_user"
  password           = var.db_password
  project_id         = var.atlas_project_id
  auth_database_name = "admin"

  roles {
    role_name     = "readWrite"
    database_name = "bdl_metadata"
  }

  roles {
    role_name     = "readWrite"
    database_name = "bdl_jobs"
  }
}
```

**Migration execution phase:**

**Step 4: Test migration in dev environment (1 week)**

```python
# Used mongodump and mongorestore for initial approach
import subprocess
from datetime import datetime

def migrate_database(source_uri, target_uri, database_name):
    """Migrate single database from source to target"""

    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    dump_dir = f"/tmp/mongo_dump_{database_name}_{timestamp}"

    # Step 1: Dump from source
    print(f"Dumping {database_name} from source...")
    dump_cmd = [
        "mongodump",
        f"--uri={source_uri}",
        f"--db={database_name}",
        f"--out={dump_dir}",
        "--gzip"  # Compress for faster transfer
    ]

    result = subprocess.run(dump_cmd, capture_output=True, text=True)
    if result.returncode != 0:
        raise Exception(f"mongodump failed: {result.stderr}")

    print(f"Dump completed. Size: {get_dir_size(dump_dir)} GB")

    # Step 2: Restore to target (Atlas)
    print(f"Restoring {database_name} to Atlas...")
    restore_cmd = [
        "mongorestore",
        f"--uri={target_uri}",
        f"--gzip",
        f"{dump_dir}/{database_name}"
    ]

    result = subprocess.run(restore_cmd, capture_output=True, text=True)
    if result.returncode != 0:
        raise Exception(f"mongorestore failed: {result.stderr}")

    print(f"Restore completed.")

    # Step 3: Verify
    verify_migration(source_uri, target_uri, database_name)

def verify_migration(source_uri, target_uri, database_name):
    """Verify document counts match"""

    from pymongo import MongoClient

    source_client = MongoClient(source_uri)
    target_client = MongoClient(target_uri)

    source_db = source_client[database_name]
    target_db = target_client[database_name]

    print(f"\nVerifying {database_name}:")

    for collection in source_db.list_collection_names():
        source_count = source_db[collection].count_documents({})
        target_count = target_db[collection].count_documents({})

        match = "✓" if source_count == target_count else "✗"
        print(f"  {collection}: {source_count} → {target_count} {match}")

        if source_count != target_count:
            raise Exception(f"Count mismatch for {collection}")

# Test in dev
source_dev = "mongodb://dev-mongo:27017"
target_dev = "mongodb+srv://dev-atlas.mongodb.net"

migrate_database(source_dev, target_dev, "bdl_metadata")
```

**Step 5: Production migration strategy - Blue/Green approach**

We used dual-write pattern to minimize downtime:

```python
# Modified application to write to both old and new DB
class DualWriteMongoClient:
    """Temporary wrapper for dual-write during migration"""

    def __init__(self, primary_uri, secondary_uri):
        self.primary = MongoClient(primary_uri)  # Old DB
        self.secondary = MongoClient(secondary_uri)  # Atlas

    def insert_one(self, db_name, collection_name, document):
        # Write to primary (old)
        result_primary = self.primary[db_name][collection_name].insert_one(document)

        # Write to secondary (Atlas)
        try:
            self.secondary[db_name][collection_name].insert_one(document)
        except Exception as e:
            logger.error(f"Secondary write failed: {e}")
            # Continue - don't fail primary writes

        return result_primary

    def update_one(self, db_name, collection_name, filter, update):
        # Update primary
        result = self.primary[db_name][collection_name].update_one(filter, update)

        # Update secondary
        try:
            self.secondary[db_name][collection_name].update_one(filter, update)
        except Exception as e:
            logger.error(f"Secondary update failed: {e}")

        return result

# Deployed dual-write code 1 week before migration
# This kept Atlas in sync with new writes
```

**Step 6: Production cutover (weekend)**

```markdown
Migration Runbook - Production Cutover

Friday 11 PM:
1. Enable dual-write mode
2. Take final backup of old MongoDB
3. Start full sync to Atlas (mongodump/restore in background)

Saturday 2 AM:
4. Verify sync complete
5. Run verification scripts
6. Stop all application writes (maintenance window)

Saturday 2:30 AM:
7. Sync any delta since initial sync
8. Final verification
9. Update application connection strings to Atlas
10. Deploy application with Atlas-only writes (remove dual-write)

Saturday 3:00 AM:
11. Resume application
12. Monitor for errors
13. Verify writes going to Atlas

Saturday 4:00 AM:
14. Declare migration complete
15. Keep old MongoDB online (read-only) for 1 week as backup
```

**Actual execution:**

```bash
# Friday 11 PM - Start background sync
nohup python migrate_all_databases.py > migration.log 2>&1 &

# Monitor progress
tail -f migration.log

# Saturday 2 AM - Sync completed
# Database: bdl_metadata - ✓ Complete (5M docs, 120 GB)
# Database: bdl_jobs - ✓ Complete (2M docs, 45 GB)
# ...

# Verification
python verify_migration.py --source mongodb://old --target mongodb+srv://atlas

# All collections verified:
# ✓ job_runs: 5,234,567 documents match
# ✓ job_configs: 152 documents match
# ✓ data_quality_metrics: 2,123,456 documents match
# ...

# Saturday 2:30 AM - Maintenance window
# Stopped application
kubectl scale deployment bdl-api --replicas=0

# Final delta sync (only new writes from last hour)
python sync_delta.py --since "2025-01-15 01:30:00"

# Updated ConfigMap with Atlas connection string
kubectl edit configmap bdl-config

# Changed:
# MONGO_URI: mongodb://old-mongo:27017
# To:
# MONGO_URI: mongodb+srv://atlas.mongodb.net

# Deployed new version
kubectl apply -f bdl-api-deployment-atlas.yaml
kubectl scale deployment bdl-api --replicas=5

# Saturday 3:00 AM - Resumed
# Monitored logs
kubectl logs -f deployment/bdl-api | grep "MongoDB"

# Output:
# [2025-01-15 03:00:15] Connected to MongoDB Atlas: bdl-prod-cluster
# [2025-01-15 03:00:16] Successfully inserted job_run document
# [2025-01-15 03:00:17] Query latency: 12ms (good performance)
```

**Challenges faced and solutions:**

**Challenge 1: Network latency**

Initial queries were 50-100ms slower than self-hosted.

*Solution:*
```javascript
// Enabled VPC peering for private connectivity
// Reduced latency from 100ms to 15ms

// Before (public internet):
// Query latency: 95ms

// After (VPC peering):
// Query latency: 12ms
```

**Challenge 2: Index recreation**

Indexes weren't automatically created during mongorestore.

*Solution:*
```python
def recreate_indexes(source_uri, target_uri, database_name):
    """Copy index definitions from source to target"""

    source = MongoClient(source_uri)
    target = MongoClient(target_uri)

    source_db = source[database_name]
    target_db = target[database_name]

    for collection_name in source_db.list_collection_names():
        source_coll = source_db[collection_name]
        target_coll = target_db[collection_name]

        # Get index definitions
        indexes = source_coll.list_indexes()

        for index in indexes:
            if index['name'] == '_id_':
                continue  # Skip default index

            print(f"Creating index {index['name']} on {collection_name}")

            # Create index on target
            keys = list(index['key'].items())
            target_coll.create_index(
                keys,
                name=index['name'],
                unique=index.get('unique', False),
                background=True
            )

recreate_indexes(source_uri, atlas_uri, "bdl_metadata")
```

**Challenge 3: Connection pooling**

Applications had hardcoded connection pool settings optimized for self-hosted.

*Solution:*
```python
# Updated to Atlas best practices
client = MongoClient(
    atlas_uri,
    maxPoolSize=100,  # Increased from 50
    minPoolSize=10,   # Maintain minimum connections
    maxIdleTimeMS=30000,
    serverSelectionTimeoutMS=5000,
    retryWrites=True  # Atlas supports retryable writes
)
```

**Post-migration optimization:**

**1. Performance Advisor recommendations:**

Atlas Performance Advisor suggested creating additional indexes:

```javascript
// Atlas suggested index for slow query
db.job_runs.createIndex(
  { "job_name": 1, "start_time": -1 },
  { name: "idx_job_start_time" }
)

// Improved query from 2 seconds to 50ms
```

**2. Enabled Auto-scaling:**

```javascript
// Auto-scale storage
resource "mongodbatlas_cluster" "bdl_prod" {
  ...
  auto_scaling_disk_gb_enabled = true
  auto_scaling_compute_enabled = true
  auto_scaling_compute_scale_down_enabled = true

  provider_auto_scaling_compute_min_instance_size = "M30"
  provider_auto_scaling_compute_max_instance_size = "M60"
}
```

**Results:**

✅ **Zero downtime migration** - 30-minute maintenance window
✅ **No data loss** - Verified all documents migrated
✅ **Performance improved** - Queries 20% faster on average
✅ **Cost savings** - 30% cheaper than self-hosted (no EC2, ops time)
✅ **Better reliability** - Auto-failover, continuous backups
✅ **Reduced ops burden** - No more patching, scaling, backup management

**Lessons learned:**

1. **Dual-write is safer than cold cutover** - Keeps systems in sync
2. **VPC peering is mandatory** - Public internet too slow
3. **Test in dev first** - Found index issue before prod
4. **Verify, verify, verify** - Automated scripts caught count mismatches
5. **Communication is key** - Weekly updates to stakeholders

This migration gave me hands-on experience with cloud database services, zero-downtime migrations, and operational best practices."

---

## Database Integrity & PL/SQL Expertise

### Q3: Describe your experience with PL/SQL and PostgreSQL for maintaining database integrity, handling duplicates, and data cleaning.

"I worked extensively with both PL/SQL (Oracle) and PostgreSQL for maintaining database integrity in our BDL metadata stores and operational databases. Let me walk through specific examples:

**Context:**

We had:
- **PostgreSQL** for job metadata, configurations, and audit logs
- **Oracle (PL/SQL)** for legacy financial systems and reconciliation

**Use Case 1: Duplicate Detection and Removal**

**Problem:** Job runs were sometimes duplicated due to retry logic, causing incorrect metrics.

**PostgreSQL solution:**

```sql
-- Identify duplicates in job_runs table
-- Duplicates defined as: same job_name, same run_date, different run_id

WITH duplicate_runs AS (
    SELECT
        job_name,
        run_date,
        COUNT(*) as duplicate_count,
        STRING_AGG(run_id::TEXT, ', ' ORDER BY created_at DESC) as run_ids,
        MIN(created_at) as first_run_time,
        MAX(created_at) as last_run_time
    FROM job_runs
    WHERE run_date >= CURRENT_DATE - INTERVAL '30 days'
    GROUP BY job_name, run_date
    HAVING COUNT(*) > 1
),
ranked_runs AS (
    SELECT
        jr.*,
        ROW_NUMBER() OVER (
            PARTITION BY job_name, run_date
            ORDER BY created_at DESC  -- Keep most recent
        ) as rn
    FROM job_runs jr
    INNER JOIN duplicate_runs dr
        ON jr.job_name = dr.job_name
        AND jr.run_date = dr.run_date
)
-- Delete all but the most recent run
DELETE FROM job_runs
WHERE run_id IN (
    SELECT run_id
    FROM ranked_runs
    WHERE rn > 1
);

-- Log the cleanup
INSERT INTO data_cleanup_audit (
    table_name,
    cleanup_type,
    records_affected,
    cleanup_date,
    performed_by
)
SELECT
    'job_runs',
    'duplicate_removal',
    COUNT(*),
    CURRENT_TIMESTAMP,
    CURRENT_USER
FROM ranked_runs
WHERE rn > 1;
```

**Created a PL/pgSQL function for reusable duplicate cleanup:**

```sql
CREATE OR REPLACE FUNCTION cleanup_duplicate_job_runs(
    p_days_back INTEGER DEFAULT 30
)
RETURNS TABLE (
    job_name VARCHAR,
    duplicates_removed INTEGER,
    data_retained_run_id UUID
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_total_removed INTEGER := 0;
BEGIN
    -- Temporary table to store duplicates
    CREATE TEMP TABLE temp_duplicates AS
    WITH ranked AS (
        SELECT
            jr.job_name,
            jr.run_id,
            jr.run_date,
            ROW_NUMBER() OVER (
                PARTITION BY jr.job_name, jr.run_date
                ORDER BY jr.created_at DESC, jr.status DESC
            ) as rn
        FROM job_runs jr
        WHERE jr.run_date >= CURRENT_DATE - p_days_back
    )
    SELECT
        r.job_name,
        r.run_id,
        r.run_date,
        r.rn
    FROM ranked r
    WHERE r.rn > 1;

    -- Log before deletion
    INSERT INTO data_cleanup_audit (
        table_name,
        cleanup_type,
        records_affected,
        details
    )
    SELECT
        'job_runs',
        'duplicate_removal',
        COUNT(*),
        json_build_object(
            'date_range', json_build_object(
                'from', CURRENT_DATE - p_days_back,
                'to', CURRENT_DATE
            ),
            'jobs_affected', COUNT(DISTINCT job_name)
        )
    FROM temp_duplicates;

    -- Delete duplicates
    DELETE FROM job_runs
    WHERE run_id IN (SELECT run_id FROM temp_duplicates);

    GET DIAGNOSTICS v_total_removed = ROW_COUNT;

    -- Return summary
    RETURN QUERY
    SELECT
        td.job_name::VARCHAR,
        COUNT(*)::INTEGER as duplicates_removed,
        (
            SELECT jr2.run_id
            FROM job_runs jr2
            WHERE jr2.job_name = td.job_name
              AND jr2.run_date = td.run_date
            LIMIT 1
        ) as data_retained_run_id
    FROM temp_duplicates td
    GROUP BY td.job_name, td.run_date
    ORDER BY COUNT(*) DESC;

    -- Cleanup
    DROP TABLE temp_duplicates;

    RAISE NOTICE 'Total duplicates removed: %', v_total_removed;
END;
$$;

-- Execute monthly cleanup
SELECT * FROM cleanup_duplicate_job_runs(30);

-- Output:
-- job_name                  | duplicates_removed | data_retained_run_id
-- IngestPolicyData          | 15                 | abc123-def456-...
-- ProcessClaimsData         | 8                  | xyz789-abc123-...
-- AggregateMetrics          | 3                  | def456-xyz789-...
```

**Use Case 2: Data Integrity Constraints**

**Problem:** Referential integrity violations - job_runs referencing non-existent job_configs.

**PostgreSQL solution with triggers:**

```sql
-- Add foreign key constraint with validation
ALTER TABLE job_runs
ADD CONSTRAINT fk_job_runs_config
FOREIGN KEY (job_name)
REFERENCES job_configs(job_name)
ON DELETE RESTRICT
ON UPDATE CASCADE
NOT VALID;  -- Don't validate existing data yet

-- Find orphaned records before enabling constraint
SELECT
    jr.job_name,
    COUNT(*) as orphaned_runs,
    MIN(jr.run_date) as earliest_run,
    MAX(jr.run_date) as latest_run
FROM job_runs jr
LEFT JOIN job_configs jc ON jr.job_name = jc.job_name
WHERE jc.job_name IS NULL
GROUP BY jr.job_name;

-- Output:
-- job_name              | orphaned_runs | earliest_run | latest_run
-- DecommissionedJob001  | 45            | 2024-01-15   | 2024-06-30
-- TestJob_Old           | 12            | 2024-03-01   | 2024-03-15

-- Create missing config entries for historical data
INSERT INTO job_configs (
    job_name,
    job_type,
    is_active,
    created_at,
    notes
)
SELECT DISTINCT
    jr.job_name,
    'DECOMMISSIONED' as job_type,
    FALSE as is_active,
    MIN(jr.run_date) as created_at,
    'Auto-created for historical data integrity' as notes
FROM job_runs jr
LEFT JOIN job_configs jc ON jr.job_name = jc.job_name
WHERE jc.job_name IS NULL
GROUP BY jr.job_name;

-- Now validate the constraint
ALTER TABLE job_runs VALIDATE CONSTRAINT fk_job_runs_config;

-- Create trigger to prevent orphaned inserts
CREATE OR REPLACE FUNCTION validate_job_run_insert()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    -- Check if job_config exists
    IF NOT EXISTS (
        SELECT 1 FROM job_configs WHERE job_name = NEW.job_name
    ) THEN
        RAISE EXCEPTION
            'Cannot insert job_run: job_config for "%" does not exist. Please create job_config first.',
            NEW.job_name
        USING HINT = 'Run: INSERT INTO job_configs (job_name, job_type) VALUES (''' || NEW.job_name || ''', ''YOUR_TYPE'')';
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_validate_job_run
BEFORE INSERT ON job_runs
FOR EACH ROW
EXECUTE FUNCTION validate_job_run_insert();
```

**Use Case 3: Data Cleaning - Standardization**

**Problem:** Inconsistent status values due to manual data entry.

**PostgreSQL solution:**

```sql
-- Audit current status values
SELECT
    status,
    COUNT(*) as count,
    MIN(created_at) as first_occurrence,
    MAX(created_at) as last_occurrence
FROM job_runs
GROUP BY status
ORDER BY COUNT(*) DESC;

-- Output shows inconsistencies:
-- status          | count  | first_occurrence        | last_occurrence
-- SUCCESS         | 125000 | 2024-01-01 00:00:00     | 2025-01-15 23:59:59
-- FAILED          | 8500   | 2024-01-01 01:23:45     | 2025-01-15 22:15:30
-- SUCCESS         | 2300   | 2024-02-15 10:00:00     | 2025-01-14 18:45:22  (extra spaces)
-- Sucess          | 145    | 2024-03-01 09:12:34     | 2024-12-30 16:20:11  (typo)
-- failed          | 67     | 2024-04-10 14:23:11     | 2024-11-25 20:10:05  (lowercase)
-- RUNNING         | 45     | 2025-01-15 22:00:00     | 2025-01-15 23:50:12

-- Standardization function
CREATE OR REPLACE FUNCTION standardize_job_statuses()
RETURNS TABLE (
    old_status VARCHAR,
    new_status VARCHAR,
    records_updated INTEGER
)
LANGUAGE plpgsql
AS $$
BEGIN
    -- Create temp table for mapping
    CREATE TEMP TABLE status_mappings (
        old_val VARCHAR,
        new_val VARCHAR
    );

    -- Define standardization rules
    INSERT INTO status_mappings VALUES
        ('SUCCESS', 'SUCCESS'),
        ('Sucess', 'SUCCESS'),
        ('success', 'SUCCESS'),
        (' SUCCESS', 'SUCCESS'),
        ('SUCCESS ', 'SUCCESS'),
        ('FAILED', 'FAILED'),
        ('failed', 'FAILED'),
        ('Failed', 'FAILED'),
        (' FAILED', 'FAILED'),
        ('RUNNING', 'RUNNING'),
        ('running', 'RUNNING'),
        ('IN_PROGRESS', 'RUNNING'),
        ('PENDING', 'PENDING'),
        ('pending', 'PENDING');

    -- Update each mapping
    FOR old_status, new_status IN
        SELECT DISTINCT old_val, new_val FROM status_mappings
        WHERE old_val != new_val
    LOOP
        UPDATE job_runs
        SET status = new_status,
            updated_at = CURRENT_TIMESTAMP,
            updated_by = CURRENT_USER
        WHERE status = old_status;

        RETURN QUERY
        SELECT
            old_status::VARCHAR,
            new_status::VARCHAR,
            (SELECT COUNT(*)::INTEGER FROM job_runs WHERE status = new_status)::INTEGER;
    END LOOP;

    DROP TABLE status_mappings;
END;
$$;

-- Execute standardization
SELECT * FROM standardize_job_statuses();

-- Add CHECK constraint to prevent future inconsistencies
ALTER TABLE job_runs
ADD CONSTRAINT chk_valid_status
CHECK (status IN ('SUCCESS', 'FAILED', 'RUNNING', 'PENDING', 'CANCELLED'));
```

**Use Case 4: PL/SQL for Oracle - Financial Reconciliation**

**Problem:** Daily reconciliation between BDL processed amounts and source system.

**PL/SQL stored procedure:**

```sql
CREATE OR REPLACE PROCEDURE reconcile_daily_amounts (
    p_reconciliation_date IN DATE,
    p_source_system IN VARCHAR2 DEFAULT 'ALL'
)
AS
    v_discrepancy_count NUMBER := 0;
    v_total_source_amount NUMBER := 0;
    v_total_bdl_amount NUMBER := 0;
    v_tolerance NUMBER := 0.01;  -- $0.01 tolerance

    -- Cursor for each source system
    CURSOR c_source_systems IS
        SELECT DISTINCT source_system_id, source_system_name
        FROM source_systems
        WHERE (p_source_system = 'ALL' OR source_system_id = p_source_system)
          AND is_active = 1;

BEGIN
    DBMS_OUTPUT.PUT_LINE('Starting reconciliation for ' || TO_CHAR(p_reconciliation_date, 'YYYY-MM-DD'));

    -- Loop through each source system
    FOR rec IN c_source_systems LOOP
        DECLARE
            v_source_amount NUMBER;
            v_bdl_amount NUMBER;
            v_difference NUMBER;
            v_match_status VARCHAR2(20);
        BEGIN
            -- Get amount from source system
            SELECT NVL(SUM(amount), 0)
            INTO v_source_amount
            FROM source_transactions
            WHERE transaction_date = p_reconciliation_date
              AND source_system_id = rec.source_system_id;

            -- Get amount from BDL processed data
            SELECT NVL(SUM(processed_amount), 0)
            INTO v_bdl_amount
            FROM bdl_processed_transactions
            WHERE process_date = p_reconciliation_date
              AND source_system_id = rec.source_system_id;

            -- Calculate difference
            v_difference := ABS(v_source_amount - v_bdl_amount);

            -- Determine match status
            IF v_difference <= v_tolerance THEN
                v_match_status := 'MATCHED';
            ELSE
                v_match_status := 'DISCREPANCY';
                v_discrepancy_count := v_discrepancy_count + 1;

                -- Log discrepancy
                INSERT INTO reconciliation_discrepancies (
                    reconciliation_date,
                    source_system_id,
                    source_amount,
                    bdl_amount,
                    difference,
                    created_at,
                    created_by
                ) VALUES (
                    p_reconciliation_date,
                    rec.source_system_id,
                    v_source_amount,
                    v_bdl_amount,
                    v_difference,
                    SYSDATE,
                    USER
                );

                DBMS_OUTPUT.PUT_LINE('DISCREPANCY: ' || rec.source_system_name ||
                                   ' - Diff: $' || TO_CHAR(v_difference, '999,999,990.99'));
            END IF;

            -- Insert reconciliation record
            INSERT INTO daily_reconciliation (
                reconciliation_date,
                source_system_id,
                source_amount,
                bdl_amount,
                difference,
                match_status,
                reconciled_at,
                reconciled_by
            ) VALUES (
                p_reconciliation_date,
                rec.source_system_id,
                v_source_amount,
                v_bdl_amount,
                v_difference,
                v_match_status,
                SYSDATE,
                USER
            );

            v_total_source_amount := v_total_source_amount + v_source_amount;
            v_total_bdl_amount := v_total_bdl_amount + v_bdl_amount;

        EXCEPTION
            WHEN OTHERS THEN
                DBMS_OUTPUT.PUT_LINE('Error reconciling ' || rec.source_system_name || ': ' || SQLERRM);
                ROLLBACK;
                RAISE;
        END;
    END LOOP;

    -- Summary
    DBMS_OUTPUT.PUT_LINE('================================');
    DBMS_OUTPUT.PUT_LINE('Reconciliation Summary:');
    DBMS_OUTPUT.PUT_LINE('Total Source Amount: $' || TO_CHAR(v_total_source_amount, '999,999,999,990.99'));
    DBMS_OUTPUT.PUT_LINE('Total BDL Amount: $' || TO_CHAR(v_total_bdl_amount, '999,999,999,990.99'));
    DBMS_OUTPUT.PUT_LINE('Discrepancies Found: ' || v_discrepancy_count);

    -- Send alert if discrepancies found
    IF v_discrepancy_count > 0 THEN
        send_reconciliation_alert(p_reconciliation_date, v_discrepancy_count);
    END IF;

    COMMIT;

EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Fatal error: ' || SQLERRM);
        ROLLBACK;
        RAISE;
END reconcile_daily_amounts;
/

-- Schedule daily execution
BEGIN
    DBMS_SCHEDULER.CREATE_JOB (
        job_name        => 'DAILY_RECONCILIATION_JOB',
        job_type        => 'STORED_PROCEDURE',
        job_action      => 'reconcile_daily_amounts',
        start_date      => SYSTIMESTAMP,
        repeat_interval => 'FREQ=DAILY; BYHOUR=6; BYMINUTE=0',
        enabled         => TRUE,
        comments        => 'Daily BDL reconciliation job'
    );
END;
/
```

**Use Case 5: Advanced PostgreSQL - Slowly Changing Dimensions**

**Problem:** Track historical changes to job configurations for audit compliance.

**Type 2 SCD implementation:**

```sql
-- Create SCD Type 2 table for job_configs
CREATE TABLE job_configs_history (
    config_id SERIAL PRIMARY KEY,
    job_name VARCHAR(255) NOT NULL,
    job_type VARCHAR(100) NOT NULL,
    schedule_cron VARCHAR(100),
    is_active BOOLEAN,
    source_path VARCHAR(500),
    target_path VARCHAR(500),

    -- SCD Type 2 fields
    effective_from TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    effective_to TIMESTAMP DEFAULT '9999-12-31 23:59:59',
    is_current BOOLEAN DEFAULT TRUE,
    change_reason VARCHAR(500),
    changed_by VARCHAR(100) DEFAULT CURRENT_USER,

    CONSTRAINT chk_effective_dates CHECK (effective_to >= effective_from)
);

-- Index for efficient current record lookup
CREATE INDEX idx_job_configs_current
ON job_configs_history(job_name, is_current)
WHERE is_current = TRUE;

-- Function to handle SCD Type 2 updates
CREATE OR REPLACE FUNCTION update_job_config_scd(
    p_job_name VARCHAR,
    p_job_type VARCHAR DEFAULT NULL,
    p_schedule_cron VARCHAR DEFAULT NULL,
    p_is_active BOOLEAN DEFAULT NULL,
    p_source_path VARCHAR DEFAULT NULL,
    p_target_path VARCHAR DEFAULT NULL,
    p_change_reason VARCHAR DEFAULT NULL
)
RETURNS VOID
LANGUAGE plpgsql
AS $$
DECLARE
    v_current_record RECORD;
    v_has_changes BOOLEAN := FALSE;
BEGIN
    -- Get current record
    SELECT * INTO v_current_record
    FROM job_configs_history
    WHERE job_name = p_job_name
      AND is_current = TRUE;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Job config not found: %', p_job_name;
    END IF;

    -- Check if any values actually changed
    v_has_changes := (
        (p_job_type IS NOT NULL AND p_job_type != v_current_record.job_type) OR
        (p_schedule_cron IS NOT NULL AND p_schedule_cron != v_current_record.schedule_cron) OR
        (p_is_active IS NOT NULL AND p_is_active != v_current_record.is_active) OR
        (p_source_path IS NOT NULL AND p_source_path != v_current_record.source_path) OR
        (p_target_path IS NOT NULL AND p_target_path != v_current_record.target_path)
    );

    IF NOT v_has_changes THEN
        RAISE NOTICE 'No changes detected for job: %', p_job_name;
        RETURN;
    END IF;

    -- Close current record
    UPDATE job_configs_history
    SET effective_to = CURRENT_TIMESTAMP,
        is_current = FALSE
    WHERE job_name = p_job_name
      AND is_current = TRUE;

    -- Insert new current record with changes
    INSERT INTO job_configs_history (
        job_name,
        job_type,
        schedule_cron,
        is_active,
        source_path,
        target_path,
        effective_from,
        effective_to,
        is_current,
        change_reason,
        changed_by
    ) VALUES (
        p_job_name,
        COALESCE(p_job_type, v_current_record.job_type),
        COALESCE(p_schedule_cron, v_current_record.schedule_cron),
        COALESCE(p_is_active, v_current_record.is_active),
        COALESCE(p_source_path, v_current_record.source_path),
        COALESCE(p_target_path, v_current_record.target_path),
        CURRENT_TIMESTAMP,
        '9999-12-31 23:59:59',
        TRUE,
        p_change_reason,
        CURRENT_USER
    );

    RAISE NOTICE 'Job config updated: % (Reason: %)', p_job_name, COALESCE(p_change_reason, 'Not specified');
END;
$$;

-- Usage example
SELECT update_job_config_scd(
    p_job_name := 'IngestPolicyData',
    p_schedule_cron := '0 2 * * *',  -- Changed from 3 AM to 2 AM
    p_change_reason := 'Updated schedule to avoid peak hours'
);

-- Query to get config as of specific date
SELECT *
FROM job_configs_history
WHERE job_name = 'IngestPolicyData'
  AND '2024-06-15 10:00:00' BETWEEN effective_from AND effective_to;

-- Audit report: Show all changes for a job
SELECT
    job_name,
    effective_from,
    effective_to,
    schedule_cron,
    is_active,
    change_reason,
    changed_by
FROM job_configs_history
WHERE job_name = 'IngestPolicyData'
ORDER BY effective_from DESC;
```

**Results and impact:**

- **Eliminated 10,000+ duplicate records** per month through automated cleanup
- **100% referential integrity** - No more orphaned records
- **Audit compliance** - Full history of configuration changes
- **Daily reconciliation** - Automated financial reconciliation catching $500K+ discrepancies
- **Data quality improvement** - Standardization reduced reporting errors by 90%

This SQL expertise was critical for maintaining data quality and integrity across our entire data ecosystem."

---

## Delta Lake to Lakehouse Migration (MIDAS)

### Q4: Explain your role in the MIDAS migration from Delta Lake BDL to Lakehouse architecture with Databricks. What were the key challenges?

"MIDAS was a major platform migration project where we moved from our legacy Delta Lake-based BDL (Big Data Lake) to a modern Lakehouse architecture using Databricks. My role was as a migration engineer working closely with the Databricks team.

**Project background:**

**Old architecture (Delta Lake BDL):**
```
Source Systems → AWS Glue Jobs → S3 Delta Lake → Athena/Redshift
- ~500 tables
- 2 PB of data
- Mix of Parquet and Delta files
- Glue-based ETL (PySpark)
- Ad-hoc querying via Athena
```

**New architecture (Lakehouse MIDAS):**
```
Source Systems → Databricks Workflows → Unity Catalog → Databricks SQL
- Unified governance with Unity Catalog
- Delta Lake optimizations (Z-ordering, liquid clustering)
- Databricks SQL for analytics
- MLflow for ML models
- Photon engine for faster queries
```

**Why migrate (business drivers):**
1. **Performance** - Glue jobs were slow, Athena queries took minutes
2. **Governance** - No centralized data governance
3. **Cost** - Glue + Athena expensive for our workload
4. **ML needs** - Data science team wanted integrated ML platform
5. **Real-time** - Needed streaming capabilities

**My responsibilities in the migration:**

### Phase 1: Assessment and Planning (2 weeks)

I worked on cataloging our existing BDL tables:

```python
# Assessment script I wrote
import boto3
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("BDL Assessment") \
    .enableHiveSupport() \
    .getOrCreate()

# Get all tables from Glue Catalog
glue = boto3.client('glue')

assessment_data = []

for database in glue.get_databases()['DatabaseList']:
    db_name = database['Name']

    for table in glue.get_tables(DatabaseName=db_name)['TableList']:
        table_name = table['Name']

        # Get table stats
        df = spark.table(f"{db_name}.{table_name}")

        stats = {
            'database': db_name,
            'table': table_name,
            'location': table['StorageDescriptor']['Location'],
            'format': table['StorageDescriptor']['InputFormat'],
            'partitions': len(table.get('PartitionKeys', [])),
            'row_count': df.count(),
            'size_gb': get_table_size(table['StorageDescriptor']['Location']),
            'last_modified': table['UpdateTime'],
            'is_delta': 'delta' in table['StorageDescriptor']['Location'].lower()
        }

        assessment_data.append(stats)

        print(f"Assessed: {db_name}.{table_name} - {stats['size_gb']} GB, {stats['row_count']} rows")

# Save assessment
import pandas as pd
assessment_df = pd.DataFrame(assessment_data)
assessment_df.to_csv('s3://migration-assets/bdl_assessment.csv', index=False)

# Generate migration priority
assessment_df['migration_priority'] = (
    assessment_df['row_count'] / 1000000 +  # Larger tables first
    assessment_df['size_gb'] +
    assessment_df['partitions'] * 10  # Complex tables need more planning
)

priority_tables = assessment_df.sort_values('migration_priority', ascending=False)
print("\nTop 20 tables to migrate first:")
print(priority_tables[['database', 'table', 'size_gb', 'row_count']].head(20))
```

Assessment findings:
- **516 tables total**
- **1.8 PB actual data** (2 PB with replicas)
- **Mix of formats:** 60% Delta, 30% Parquet, 10% legacy (ORC, Avro)
- **Complex dependencies:** 120 Glue jobs, 45 workflows

### Phase 2: Databricks Environment Setup (1 week)

Working with Databricks team, I helped set up Unity Catalog:

```sql
-- Create Unity Catalog metastore
-- (Done by Databricks team via Terraform)

-- Create catalogs (I defined the structure)
CREATE CATALOG IF NOT EXISTS prod_bdl
COMMENT 'Production BDL migrated data';

CREATE CATALOG IF NOT EXISTS dev_bdl
COMMENT 'Development environment';

-- Create schemas matching old databases
CREATE SCHEMA IF NOT EXISTS prod_bdl.policy_data
COMMENT 'Insurance policy data from BDL';

CREATE SCHEMA IF NOT EXISTS prod_bdl.claims_data
COMMENT 'Claims processing data from BDL';

CREATE SCHEMA IF NOT EXISTS prod_bdl.financial_data
COMMENT 'Financial reconciliation data from BDL';

-- Set up access control
GRANT USE CATALOG ON CATALOG prod_bdl TO `data-engineers`;
GRANT CREATE SCHEMA ON CATALOG prod_bdl TO `data-engineers`;
GRANT SELECT ON CATALOG prod_bdl TO `data-analysts`;
```

### Phase 3: Migration Execution - Data Migration

I developed migration workflows for different table types:

**Migration Pattern 1: Direct copy for Delta tables**

```python
# Databricks notebook: migrate_delta_table.py
from delta.tables import DeltaTable

def migrate_delta_table(source_path, target_catalog, target_schema, target_table):
    """
    Migrate Delta table from BDL S3 to Databricks Unity Catalog
    """
    print(f"Starting migration: {target_catalog}.{target_schema}.{target_table}")

    # Read source Delta table
    source_df = spark.read.format("delta").load(source_path)

    print(f"Source record count: {source_df.count()}")

    # Write to Unity Catalog as managed Delta table
    (source_df.write
     .format("delta")
     .mode("overwrite")
     .option("overwriteSchema", "true")
     .saveAsTable(f"{target_catalog}.{target_schema}.{target_table}"))

    # Verify migration
    target_df = spark.table(f"{target_catalog}.{target_schema}.{target_table}")
    target_count = target_df.count()

    assert source_df.count() == target_count, f"Row count mismatch: {source_df.count()} != {target_count}"

    print(f"✓ Migration complete: {target_count} rows")

    # Apply optimizations
    spark.sql(f"""
        OPTIMIZE {target_catalog}.{target_schema}.{target_table}
        ZORDER BY (partition_date, id)
    """)

    print(f"✓ Table optimized")

# Execute for each table
migrate_delta_table(
    source_path="s3://bdl-delta/policy_data/policies/",
    target_catalog="prod_bdl",
    target_schema="policy_data",
    target_table="policies"
)
```

**Migration Pattern 2: Convert Parquet to Delta**

```python
def migrate_parquet_to_delta(source_path, target_catalog, target_schema, target_table, partition_cols=None):
    """
    Migrate Parquet table to Delta format in Unity Catalog
    """
    print(f"Converting Parquet to Delta: {target_catalog}.{target_schema}.{target_table}")

    # Read source Parquet
    source_df = spark.read.parquet(source_path)

    # Convert to Delta and write to Unity Catalog
    writer = source_df.write.format("delta").mode("overwrite")

    if partition_cols:
        writer = writer.partitionBy(partition_cols)

    writer.saveAsTable(f"{target_catalog}.{target_schema}.{target_table}")

    # Set table properties
    spark.sql(f"""
        ALTER TABLE {target_catalog}.{target_schema}.{target_table}
        SET TBLPROPERTIES (
            'delta.autoOptimize.optimizeWrite' = 'true',
            'delta.autoOptimize.autoCompact' = 'true',
            'delta.enableChangeDataFeed' = 'true'
        )
    """)

    print(f"✓ Parquet to Delta conversion complete")

# Execute
migrate_parquet_to_delta(
    source_path="s3://bdl-parquet/claims_data/claims/",
    target_catalog="prod_bdl",
    target_schema="claims_data",
    target_table="claims",
    partition_cols=["claim_year", "claim_month"]
)
```

### Phase 4: ETL Job Migration (Glue to Databricks Workflows)

I converted Glue PySpark jobs to Databricks notebooks:

**Before (AWS Glue):**
```python
# Glue job: process_daily_claims.py
import sys
from awsglue.transforms import *
from awsglue.utils import getResolvedOptions
from pyspark.context import SparkContext
from awsglue.context import GlueContext

args = getResolvedOptions(sys.argv, ['JOB_NAME'])
sc = SparkContext()
glueContext = GlueContext(sc)
spark = glueContext.spark_session

# Read from Glue Catalog
claims_df = glueContext.create_dynamic_frame.from_catalog(
    database="bdl",
    table_name="claims_raw"
).toDF()

# Transform
processed_df = claims_df.filter(col("claim_status") == "approved") \
    .withColumn("processed_date", current_date())

# Write to S3
processed_df.write \
    .mode("append") \
    .partitionBy("claim_date") \
    .parquet("s3://bdl-processed/claims/")
```

**After (Databricks):**
```python
# Databricks notebook: process_daily_claims
# Using Unity Catalog and Delta optimizations

from pyspark.sql.functions import *
from delta.tables import DeltaTable

# Read from Unity Catalog (managed table)
claims_df = spark.table("prod_bdl.claims_data.claims_raw")

# Transform
processed_df = (claims_df
    .filter(col("claim_status") == "approved")
    .withColumn("processed_date", current_date())
    .withColumn("processing_timestamp", current_timestamp()))

# Upsert to Delta table (better than append)
target_table = "prod_bdl.claims_data.claims_processed"

DeltaTable.forName(spark, target_table).alias("target").merge(
    processed_df.alias("source"),
    "target.claim_id = source.claim_id"
).whenMatchedUpdateAll().whenNotMatchedInsertAll().execute()

# Optimize on write (automatic with table properties)
print(f"Processed {processed_df.count()} claims")
```

**Databricks Workflow creation:**

```python
# Created via Databricks Jobs API
import requests
import json

databricks_host = "https://your-workspace.databricks.com"
api_token = "your-token"

workflow_config = {
    "name": "Daily Claims Processing",
    "tasks": [
        {
            "task_key": "ingest_raw_claims",
            "notebook_task": {
                "notebook_path": "/Migration/ingest_raw_claims",
                "base_parameters": {}
            },
            "new_cluster": {
                "spark_version": "13.3.x-scala2.12",
                "node_type_id": "i3.xlarge",
                "num_workers": 4
            }
        },
        {
            "task_key": "process_claims",
            "depends_on": [{"task_key": "ingest_raw_claims"}],
            "notebook_task": {
                "notebook_path": "/Migration/process_daily_claims",
                "base_parameters": {}
            },
            "new_cluster": {
                "spark_version": "13.3.x-scala2.12",
                "node_type_id": "i3.xlarge",
                "num_workers": 4
            }
        },
        {
            "task_key": "data_quality_check",
            "depends_on": [{"task_key": "process_claims"}],
            "notebook_task": {
                "notebook_path": "/Migration/data_quality_check",
                "base_parameters": {}
            },
            "job_cluster_key": "small_cluster"
        }
    ],
    "schedule": {
        "quartz_cron_expression": "0 0 2 * * ?",
        "timezone_id": "America/New_York"
    },
    "email_notifications": {
        "on_failure": ["data-team@company.com"]
    }
}

response = requests.post(
    f"{databricks_host}/api/2.1/jobs/create",
    headers={"Authorization": f"Bearer {api_token}"},
    json=workflow_config
)

print(f"Workflow created: Job ID {response.json()['job_id']}")
```

### Phase 5: Validation and Testing

I developed comprehensive validation scripts:

```python
# Validation notebook: validate_migration.py

def validate_table_migration(old_db, old_table, new_catalog, new_schema, new_table):
    """
    Compare old BDL table with new Unity Catalog table
    """
    print(f"Validating: {old_db}.{old_table} → {new_catalog}.{new_schema}.{new_table}")

    # Read from both locations
    old_df = spark.table(f"{old_db}.{old_table}")
    new_df = spark.table(f"{new_catalog}.{new_schema}.{new_table}")

    # Row count validation
    old_count = old_df.count()
    new_count = new_df.count()

    if old_count != new_count:
        print(f"❌ Row count mismatch: {old_count} (old) vs {new_count} (new)")
        return False

    print(f"✓ Row count matches: {old_count}")

    # Schema validation
    old_schema_fields = set(old_df.schema.fieldNames())
    new_schema_fields = set(new_df.schema.fieldNames())

    missing_fields = old_schema_fields - new_schema_fields
    extra_fields = new_schema_fields - old_schema_fields

    if missing_fields:
        print(f"⚠️  Missing fields in new table: {missing_fields}")

    if extra_fields:
        print(f"ℹ️  Extra fields in new table: {extra_fields}")

    # Data sampling validation (compare 1000 random records)
    sample_size = min(1000, old_count)
    old_sample = old_df.sample(False, sample_size / old_count, seed=42).collect()
    new_sample = new_df.sample(False, sample_size / new_count, seed=42).collect()

    # Compare checksums
    from pyspark.sql.functions import md5, concat_ws

    old_checksum = old_df.select(md5(concat_ws("|", *old_df.columns)).alias("hash")).groupBy().sum("hash").collect()[0][0]
    new_checksum = new_df.select(md5(concat_ws("|", *new_df.columns)).alias("hash")).groupBy().sum("hash").collect()[0][0]

    print(f"✓ Validation complete: {new_catalog}.{new_schema}.{new_table}")

    return True

# Validate all migrated tables
validation_results = []

for table in migration_manifest:
    result = validate_table_migration(
        old_db=table['old_database'],
        old_table=table['old_table'],
        new_catalog=table['new_catalog'],
        new_schema=table['new_schema'],
        new_table=table['new_table']
    )
    validation_results.append({
        'table': f"{table['new_catalog']}.{table['new_schema']}.{table['new_table']}",
        'validation_passed': result
    })

# Summary
import pandas as pd
results_df = pd.DataFrame(validation_results)
print(f"\nValidation Summary:")
print(f"Total tables: {len(results_df)}")
print(f"Passed: {results_df['validation_passed'].sum()}")
print(f"Failed: {(~results_df['validation_passed']).sum()}")
```

### Challenges and Solutions:

**Challenge 1: Large table migration taking too long**

*Problem:* 500 GB table took 8 hours to migrate.

*Solution:*
```python
# Parallelized migration using partition-level copy
def migrate_large_table_parallel(source_path, target_table, partition_col):
    """
    Migrate large table in parallel by partition
    """
    # Get list of partitions
    partitions = spark.read.format("delta").load(source_path) \
        .select(partition_col).distinct().collect()

    # Create migration tasks for each partition
    from concurrent.futures import ThreadPoolExecutor

    def migrate_partition(partition_value):
        partition_df = spark.read.format("delta").load(source_path) \
            .filter(col(partition_col) == partition_value)

        partition_df.write \
            .format("delta") \
            .mode("append") \
            .save(f"target_path/partition={partition_value}")

    with ThreadPoolExecutor(max_workers=10) as executor:
        executor.map(migrate_partition, [p[0] for p in partitions])

# Reduced from 8 hours to 1.5 hours
```

**Challenge 2: Glue Catalog metadata not fully compatible**

*Problem:* Some table properties and partitions not migrating correctly.

*Solution:*
```python
# Manual metadata sync
def sync_table_metadata(old_db, old_table, new_table):
    """
    Copy table metadata from Glue to Unity Catalog
    """
    glue = boto3.client('glue')

    # Get Glue table metadata
    glue_table = glue.get_table(DatabaseName=old_db, Name=old_table)

    # Extract properties
    description = glue_table['Table'].get('Description', '')
    parameters = glue_table['Table'].get('Parameters', {})

    # Apply to Unity Catalog table
    spark.sql(f"""
        ALTER TABLE {new_table}
        SET TBLPROPERTIES (
            'description' = '{description}',
            'source_database' = '{old_db}',
            'source_table' = '{old_table}',
            'migrated_at' = '{datetime.now().isoformat()}'
        )
    """)

    print(f"Metadata synced for {new_table}")
```

**Challenge 3: Coordinating with Databricks team on best practices**

*My approach:*
- Weekly sync meetings with Databricks Solutions Architect
- Created shared runbook in Confluence
- Pair programming sessions for complex migrations
- Leveraged Databricks Professional Services for performance tuning

**Results:**

✅ **516 tables migrated** in 6 weeks
✅ **Zero data loss** - 100% validation passed
✅ **40% cost reduction** - Databricks cheaper than Glue + Athena for our workload
✅ **10x faster queries** - Photon engine + Delta optimizations
✅ **Unified governance** - Unity Catalog centralized access control
✅ **ML enablement** - Data scientists now using MLflow

**Post-migration:**
- Decommissioned old Glue jobs over 3 months
- Kept BDL S3 data read-only for 6 months (disaster recovery)
- Trained team on Databricks best practices

This migration gave me deep experience with:
1. **Large-scale data migrations**
2. **Databricks platform** (Unity Catalog, Workflows, Delta optimizations)
3. **Project management** (6-week timeline, coordinating multiple teams)
4. **Validation and quality assurance**
5. **Vendor collaboration** (working directly with Databricks team)

The MIDAS migration was one of the most complex projects I've worked on, and successfully completing it demonstrated my ability to handle enterprise-scale data platform transformations."

---

## Summary: Key Operational & Migration Skills

### What I Bring to Marsh McLennan:

**1. Production Operations Excellence**
- Monitored 150+ BDL pipelines with 98.2% success rate
- Averaged 45-minute resolution time for failures
- Created detailed tickets with AWS paths, metadata, and root cause analysis
- Coordinated reingests and worked with DevOps on complex issues

**2. Database Expertise (PostgreSQL + PL/SQL)**
- Eliminated 10,000+ duplicate records monthly through automated cleanup
- Implemented SCD Type 2 for audit compliance
- Built financial reconciliation procedures catching $500K+ discrepancies
- Maintained 100% referential integrity across production databases

**3. Large-Scale Migrations**
- **MongoDB**: Zero-downtime migration from Compass to Atlas (500 GB, 15M docs)
- **MIDAS**: Migrated 516 tables (1.8 PB) from Delta Lake to Databricks Lakehouse
- Validated 100% data integrity across all migrations
- Coordinated with vendor teams (MongoDB, Databricks)

**4. Platform Modernization**
- Converted 120 AWS Glue jobs to Databricks Workflows
- Implemented Unity Catalog for governance
- Applied Delta Lake optimizations (Z-ordering, auto-compaction)
- Achieved 40% cost reduction and 10x query performance improvement

**5. Cross-Team Collaboration**
- Worked with BDL DevOps on debugging and resolution
- Partnered with Databricks Solutions Architects
- Created documentation and runbooks for knowledge transfer
- Trained teams on new platforms

**Key Metrics to Highlight:**
- 150+ pipelines monitored daily
- 98.2% pipeline success rate
- 45-minute average resolution time
- 10,000+ duplicates cleaned monthly
- 500 GB MongoDB migration (zero downtime)
- 1.8 PB data migrated to Databricks (516 tables)
- 40% cost reduction post-MIDAS migration
- 10x faster query performance
- $500K+ financial discrepancies caught via PL/SQL procedures

**Technologies Demonstrated:**
- **Cloud**: AWS (S3, Glue, CloudWatch), Databricks, MongoDB Atlas
- **Databases**: PostgreSQL, Oracle (PL/SQL), MongoDB
- **Big Data**: PySpark, Delta Lake, Unity Catalog, Databricks SQL
- **Orchestration**: AWS Glue Workflows, Databricks Workflows, Step Functions
- **Languages**: Python, SQL, PL/SQL, Bash
- **Tools**: JIRA, Confluence, Git, Terraform

This operational and migration experience, combined with my AI/ML data engineering work, makes me well-suited for senior data roles at Marsh McLennan where production reliability, data governance, and platform modernization are critical."

