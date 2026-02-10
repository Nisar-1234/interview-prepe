# Interview Prep: Deployment & AWS

## Cloud Deployment & Infrastructure

### Q1: How would you deploy this FastAPI application to production on AWS?

"For Marsh McLennan, I'd use a containerized ECS deployment. Here's the strategy:

**Docker container:**
- Build FastAPI app into Docker image
- Push to Amazon ECR (Elastic Container Registry)
- Deploy to ECS Fargate (serverless containers)
- Use ALB (Application Load Balancer) for traffic distribution

**Architecture:**
Internet → Route 53 → CloudFront → ALB → ECS Fargate (3+ containers) → VPC → MongoDB Atlas

**CI/CD:** GitHub Actions builds Docker image on commit to main, pushes to ECR, triggers ECS service update. Zero-downtime rolling deployment."

---

### Q2: What's your auto-scaling strategy?

"Scale based on two metrics:

1. **CPU utilization**: If average CPU > 70%, add containers
2. **SQS queue depth**: If messages > 100 per container, scale up

Minimum 3 containers (high availability), maximum 10 containers (cost control). Scale-out in 60s, scale-in in 300s (prevent thrashing)."

---

### Q3: How do you handle secrets in production?

"AWS Secrets Manager for all credentials:
- MongoDB password
- Azure OpenAI API key
- JWT secret key

Never in code or environment variables. ECS task role has IAM permission to read secrets. Secrets rotated automatically every 90 days."

---

### Q4: What's your disaster recovery plan?

"Multi-region deployment:
- Primary: us-east-1
- DR: us-west-2
- MongoDB Atlas auto-replicates across regions
- S3 cross-region replication for files
- Route 53 health checks with automatic failover

RTO: 30 minutes, RPO: 15 minutes. Quarterly DR drills."

---

### Q5: Cost optimization strategies?

"Several approaches:

1. **Right-size containers**: Start small (1 vCPU, 2GB RAM), monitor, adjust
2. **S3 lifecycle policies**: Move old files to Glacier after 90 days
3. **Spot instances**: Use for non-critical batch processing (70% savings)
4. **CloudFront caching**: Cache API responses where appropriate
5. **Reserved MongoDB capacity**: 1-year commit (30% savings)

Monthly cost for 50,000 docs: ~$900 (vs $450,000 in analyst labor saved)."

---

### Q6: Monitoring and alerting?

"AWS CloudWatch for everything:

- **Metrics**: Documents processed, error rate, latency (P50/P90/P99), queue depth
- **Logs**: Structured JSON logs sent to CloudWatch Logs
- **Traces**: AWS X-Ray for distributed tracing
- **Alarms**: Alert if error rate > 10%, latency > 5min, queue > 1000

Dashboards show real-time health. PagerDuty for critical alerts."

---

### Q7: How do you ensure zero-downtime deployments?

"ECS rolling updates:
- Deploy new containers while old ones still running
- Health checks verify new containers are healthy
- Traffic gradually shifts to new version
- Old containers terminated only after new ones stable

Blue-green deployment for major changes. Can rollback instantly if issues detected."

---

### Q8: What about compliance and security?

"Full AWS security best practices:

- **Network**: VPC with private subnets, security groups, NACLs
- **Encryption**: TLS in transit, KMS encryption at rest (S3, EBS)
- **IAM**: Least-privilege roles, no long-lived credentials
- **Logging**: CloudTrail for audit logs (all API calls)
- **Compliance**: SOC 2, ISO 27001 attestations from AWS

Regular security audits and penetration testing."

---
