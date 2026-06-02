# AWS Project 3: Database Layer (RDS + DynamoDB)

## Overview

This project implements a **dual-database architecture** on AWS, combining a relational database (Amazon RDS MySQL) and a NoSQL database (Amazon DynamoDB). It demonstrates when and why to use each database type, secure database networking, and the separation of compute and storage layers.

**Key Concept:** Persistence — data survives even when application servers are terminated or replaced.

---

## Architecture

```
                    ┌─────────────────────────┐
                    │   Application Layer     │
                    │   (EC2 in VPC)          │
                    └───────────┬─────────────┘
                                │
              ┌─────────────────┴─────────────────┐
              │                                   │
              ▼                                   ▼
    ┌──────────────────┐              ┌──────────────────┐
    │  RDS (MySQL)     │              │  DynamoDB        │
    │  ───────────     │              │  ───────────     │
    │  Relational      │              │  NoSQL           │
    │  Private subnet  │              │  Serverless      │
    │  Port 3306       │              │  Pay-per-request │
    │  Structured data │              │  Flexible schema │
    └──────────────────┘              └──────────────────┘
         │                                   │
    ┌────┴────┐                         ┌────┴────┐
    │ ACID    │                         │ Auto    │
    │ JOINs   │                         │ Scaling │
    │ Complex │                         │ Fast KV │
    └─────────┘                         └─────────┘
```

**Security Model (RDS):**
```
Internet ──✗──> RDS (Public Access = No)
EC2 (in VPC) ──✓──> RDS (Security Group allows port 3306)
```

---

## Part 1: Amazon RDS (MySQL)

### What Was Built
- MySQL 8.0.46 database instance
- Single-AZ deployment (Free Tier eligible)
- db.t3.micro instance class
- 20 GB General Purpose SSD (gp3) storage
- Private (no public access) for security
- Dedicated security group allowing port 3306 from application tier only

### Key Configuration Decisions

| Setting | Choice | Reasoning |
|---------|--------|-----------|
| Engine | MySQL 8.0 | Free Tier, stable, supports t3.micro |
| Deployment | Single-AZ | Free Tier; Multi-AZ doubles cost |
| Instance | db.t3.micro | Free Tier eligible (750 hrs/month) |
| Storage | gp3, 20 GB | Free Tier; io2 requires larger instances |
| Public Access | No | Security — DB not exposed to internet |
| Credentials | Self-managed | Avoid Secrets Manager extra cost |

### Connection Flow
1. RDS deployed in private subnet (no public IP)
2. Security group allows MySQL (port 3306) from EC2 security group
3. SSH into EC2 instance (which has a public IP)
4. From EC2, connect to RDS via MySQL client
5. Execute SQL: CREATE TABLE, INSERT, SELECT

### SQL Operations Demonstrated (CRUD)
```sql
CREATE TABLE benutzer (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100)
);

INSERT INTO benutzer (name, email) VALUES ('Mehdi', 'mehdi@example.com');

SELECT * FROM benutzer;
```

---

## Part 2: Amazon DynamoDB (NoSQL)

### What Was Built
- DynamoDB table `projekt3-spieler` (players)
- Partition key: `spieler_id` (String)
- On-Demand capacity mode (pay-per-request)
- Items with flexible schema (attributes vary per item)

### Key Concepts Learned

**Partition Key:** The primary identifier. DynamoDB hashes it to distribute and locate data across partitions. Enables ultra-fast lookups by key.

**Schemaless Flexibility:** Each item can have different attributes (only the partition key is mandatory). Example:
```
player1 → { name: "Mehdi", punkte: 100 }
player2 → { name: "Anna", punkte: 250 }
player3 → { name: "Tom", punkte: 175, level: "Gold" }  ← extra attribute!
```

**Real-World Gotcha Discovered:** Inconsistent attribute naming (e.g., "name" vs "Name") creates SEPARATE attributes instead of throwing an error. This is a key danger of schemaless databases — strict naming conventions and application-layer validation are essential.

### Scan vs Query
- **Query:** Targeted lookup by partition key — fast, efficient, reads only relevant items
- **Scan:** Reads the ENTIRE table then filters — slow and expensive at scale
- Best practice: Always prefer Query; use Scan only for full-table analysis

---

## RDS vs DynamoDB: When to Use Which

| Aspect | RDS (SQL) | DynamoDB (NoSQL) |
|--------|-----------|------------------|
| Data Model | Relational (tables + relationships) | Key-Value / Document |
| Schema | Fixed | Flexible / schemaless |
| Queries | Complex (JOINs, aggregations) | Simple (key-based) |
| Scaling | Vertical / manual | Horizontal / automatic |
| Consistency | Strong (ACID) | Eventual (configurable) |
| Setup Complexity | High (VPC, EC2, SG) | Low (console only) |
| Pricing | Per instance-hour | Per request (on-demand) |
| Best For | Banking, e-commerce, complex relations | Gaming, sessions, IoT, high-scale |

**Rule of thumb:** 
- Known, simple access patterns + scale → DynamoDB
- Complex ad-hoc queries + transactions → RDS

---

## AWS Services Used

| Service | Purpose | Cost |
|---------|---------|------|
| RDS (MySQL) | Relational database | Free Tier (db.t3.micro) |
| DynamoDB | NoSQL database | Pay-per-request (~$0 idle) |
| EC2 | Bastion/application tier | Free Tier (t2.micro) |
| VPC | Network isolation | Free |
| Security Groups | Database firewall | Free |

---

## Key Learnings

### 1. Compute-Storage Separation
The application tier (EC2) is stateless and replaceable. The data tier (RDS/DynamoDB) persists independently. Servers can fail or scale without data loss — a foundational cloud principle.

### 2. Database Security (Defense in Depth)
A production database should NEVER be publicly accessible. Layers:
- Private subnet (no public IP)
- Public Access = No
- Security Group restricting access to the application tier only (security-group-to-security-group rules)

### 3. SQL vs NoSQL Trade-offs
Neither is universally "better" — the choice depends on access patterns, consistency needs, and scale requirements.

### 4. Schemaless Risks
DynamoDB's flexibility is powerful but dangerous — inconsistent naming silently creates data fragmentation. Application-layer discipline is required.

### 5. Cost Awareness
- RDS Free Tier: 750 hrs/month db.t3.micro + 20 GB storage (first 12 months)
- The AWS cost estimator shows ON-DEMAND prices, not Free Tier credits
- DynamoDB On-Demand costs ~$0 when idle
- RDS can only be stopped temporarily (7 days max) — for permanent: snapshot + delete

---

## Common Pitfalls (and Solutions)

| Pitfall | Cause | Solution |
|---------|-------|----------|
| db.t3.micro not selectable | MySQL 8.4 or io2 storage selected | Use MySQL 8.0 + gp3 storage |
| Sandbox template forced io2 | Template defaults | Verify storage type manually |
| Connection timeout | Used private IP for SSH | Use public IP; ensure instance has one |
| ASG keeps relaunching servers | Desired capacity > 0 | Set ASG min/desired/max to 0 |
| Duplicate DynamoDB columns | Inconsistent attribute names | Strict naming conventions |

---

## Connection Architecture Explained

Why connect to a private RDS through an EC2 server instead of directly?

A private RDS is not reachable from the internet (no public access) for security. Access happens through a resource inside the VPC — typically an EC2 server (application tier or bastion host). This is defense-in-depth: the database is isolated, and only authorized internal resources can connect. In production, this is the standard pattern — databases never face the public internet directly.

---

## Interview Questions Covered

This project prepared answers for 50 interview questions, including:
- When to use RDS vs DynamoDB
- What is a Partition Key
- Difference between Scan and Query
- Why databases should not be public
- What is Multi-AZ in RDS
- SQL vs NoSQL trade-offs
- Compute-storage separation rationale
- DynamoDB schemaless risks
- RDS connection patterns (bastion host)

---

## Next Steps (Project 4: Serverless)

This data layer prepares for:
1. **Lambda functions** reading/writing to DynamoDB
2. **API Gateway** exposing database operations as REST APIs
3. **RDS Proxy** for Lambda connection pooling
4. **DAX** (DynamoDB Accelerator) for caching

---

## Repository Structure
```
aws-project-3-database-layer/
├── README.md
├── architecture-diagram.svg
├── sql/
│   └── schema.sql
└── docs/
    ├── rds-setup.md
    └── dynamodb-setup.md
```

---

## Author

**Mehdi Mohammadi**
- AWS SAA-C03 Certified
- Portfolio: [GitHub](https://github.com/mehdi-mohammadi-tech)
- LinkedIn: [mehdi-mohammadi-347704393](https://linkedin.com/in/mehdi-mohammadi-347704393/)

---

**Status:** ✅ Complete | **Databases:** RDS MySQL + DynamoDB | **Region:** eu-central-1 (Frankfurt)

**Last Updated:** June 2, 2026
