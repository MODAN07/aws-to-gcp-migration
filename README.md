AWS to GCP Cloud Migration 🚚
> Full infrastructure migration from AWS to GCP — static content, databases, DNS, and compute — with zero-downtime cutover and post-migration performance optimisation.
![AWS](https://img.shields.io/badge/From-AWS-232F3E?style=flat&logo=amazonaws)
![GCP](https://img.shields.io/badge/To-GCP-4285F4?style=flat&logo=googlecloud)
---
🗺️ Migration Scope
Component	AWS Source	GCP Target
Web server	EC2 (NGINX)	Compute Engine / Cloud Run
Static content	S3	Cloud Storage
Database	RDS (MySQL)	Cloud SQL (MySQL)
DNS	Route 53	Cloud DNS
Load balancing	ALB	Cloud Load Balancing
SSL	ACM	Google-managed certs
---
🔄 Migration Phases
Phase 1 — Assessment: Inventory AWS resources, map to GCP equivalents, design target architecture, define rollback plan.
Phase 2 — GCP Setup: VPC, subnets, firewall rules, IAM, Terraform-provisioned infrastructure, parallel Cloud DNS zones.
Phase 3 — Data Migration:
```bash
# Static content: S3 → Cloud Storage
gsutil -m rsync -r s3://source-bucket gs://target-bucket
# Verified: object count + checksums matched

# Database: mysqldump → Cloud SQL import → replication for live cutover
```
Phase 4 — App Migration: Deploy on GCE/Cloud Run, migrate secrets to Secret Manager, run integration tests.
Phase 5 — DNS Cutover:
```
1. Reduce Route 53 TTL to 60s (24hrs before)
2. Create matching records in Cloud DNS
3. Update registrar NS records → Cloud DNS
4. Monitor propagation + health checks
5. Decommission AWS after 48hr stabilisation
```
---
📊 Post-Migration Results
Metric	Before (AWS)	After (GCP)	Change
Page load time	~1.8s	~1.4s	22% faster
Monthly cost	Baseline	-18%	Cost reduction
Availability (30d)	99.7%	99.95%	Improved
---
🔐 Security Improvements Post-Migration
Workload Identity replaced IAM users with long-lived keys
Cloud SQL moved from public to private IP
Cloud Armor WAF added (not present on AWS deployment)
Secrets centralised in Secret Manager with audit logging
---
📚 Lessons Learned
Reduce DNS TTL minimum 24 hours before cutover
Monitor replication lag during database cutover window
Hardcoded S3 bucket URLs in application code need finding and updating
Cloud SQL Auth Proxy simplifies secure connectivity significantly
---
👤 Author
Moses Gnamisan Daniel — Cloud Security & DevSecOps Engineer
![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin)
