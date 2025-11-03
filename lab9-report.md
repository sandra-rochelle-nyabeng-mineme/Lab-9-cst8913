# Cloud Migration & Cost Analysis Report – ShopPro International

Sandra Nyabeng Mineme - 041268641
<br>
<br>

## 1. Cost Estimate Report

---

## 1.1 Migration Cost Estimate (One-Time Cost)

During the migration phase, ShopPro International requires temporary tools and services to transfer data, replicate databases, and stage workloads before cutover.

### Migration Components

- **Data Transfer**  
  Azure does not charge inbound data transfers. ShopPro will migrate **55 TB** of application, VM, and database data into Azure at no cost.

- **Azure Database Migration Service (DMS)**  
  Used to migrate the following:
  - Primary SQL database (5 TB = 5120 GB)  
  - Analytics NoSQL DB (10 TB = 10,240 GB × $0.02)  
  - Data warehouse (charged by migration instance/hour)  
  **Estimated total DMS cost:** $504.80  
  **Data warehouse migration:** $150

- **Temporary Migration VMs**  
  Used for replication, staging, and validation.  
  Cost formula:  
  `VM Hourly Price × Hours × VM Count`  
  Example:  
  `0.30 × 168 × 3 = $151.20`

- **Cosmos DB & Synapse Data Seeding**  
  Initial ingestion billed at **$0.02 per GB**.  
  Approximatively 10.25 TB = ~$205.

- **Temporary Staging Storage**  
  2 TB Hot tier for 7 days:  
  `2 TB × (7/30) ≈ $9.55`

### Migration Cost Summary

| Component | Estimated Cost (USD) |
|----------|------------------------|
| Data Transfer | $0 |
| Azure Database Migration Service | $504.80 |
| Temporary Migration VMs | $152 |
| Cosmos DB / Synapse Data Seeding | $205 |
| Temporary Storage | $9.55 |
| **Total Estimated Migration Cost** | **$871.35** |

---

## 1.2 Operational Cost (Monthly)

### Monthly Infrastructure Cost Breakdown

| Service Category | Service Type | Region | Description | Monthly Cost (USD) |
|------------------|--------------|--------|-------------|---------------------|
| Compute | Virtual Machines | North Central US | 10× D4s v5 (4 vCPU, 16GB RAM), 730h, Windows, 10× P1 disks | $2,752.00 |
| Networking | Load Balancer | North Central US | Standard Tier, 3 rules, 5 TB processed | $43.25 |
| Networking | Azure Front Door | Global | 30 TB NA/EMEA + 30 TB APAC outbound, 15 TB inbound, WAF + CAPTCHA | $12,107.95 |
| Compute | Virtual Machines | North Europe | 10× D4s v5 (4 vCPU, 16GB), 10× P10 disks | $3,102.50 |
| Compute | Virtual Machines | East Asia | 10× D4s v5 (4 vCPU, 16GB), 10× P10 disks | $3,487.20 |
| Networking | Load Balancer | North Europe | Standard Tier | $43.25 |
| Networking | Load Balancer | East Asia | Standard Tier | $43.25 |
| Compute | Back-End VMs | North Central US | 20× D4s v5 | $5,490.32 |
| Databases | Azure Cosmos DB | North Central US | 3000 RU/s, 10.24 TB | $2,910.40 |
| Databases | Azure Synapse | North Central US | DWU 500 + 15 TB GRS + ingestion | $7,519.08 |
| Databases | Azure SQL MI | North Central US | General Purpose, 8 vCores, 5 TB storage | $2,057.97 |
| Compute | ML/Analytics VM | North Central US | 1× ND96isr H100 v5, 200h, Linux | $23,602.69 |
| Support | Enterprise Support | — | Support cost | $1,000.00 |
| **Total** | | | | **$64,159.86** |

---

## 1.3 Management Cost

| Category | Description | Monthly Cost (USD) |
|----------|-------------|---------------------|
| Monitoring & Logging | 85 VMs, 10GB logs per VM, 30-day retention | $2,057 |
| Security Management | Defender for Cloud for ~100 resources | $1,500 |
| Backup & Disaster Recovery | Geo-redundant storage for 30 TB | $1,800 |
| Auto-Scaling Management | Alerts + orchestration | $205 |
| Cost Governance | Tagging, budgets, alerts | Included |
| **Total Management & Ops Cost** |  | **$5,562** |

---

# Auto-Scaling Cost Calculations

### Back-End API Auto-Scaling

- Base workload: **20 VMs**
- Peak load: **30 VMs (1.5× growth)**

### Cost Comparison

| Scenario | VM Count | Monthly Cost |
|---------|----------|---------------|
| No Auto-Scaling | 30 | 30 × $274.48 = **$8,244** |
| With Auto-Scaling | Avg 22–24 | **$6,100–$6,600** |

✅ **Savings:** $1,400–$2,000 per month  
✅ **Reduction:** 15–25%

---
<br>
<br>

# 2. Cost Optimization Strategy
This section provides a detailed analysis of how ShopPro International can significantly reduce recurring cloud costs by using Azure pricing models, workload optimization, and governance policies. 


## 2.1 Compute Resource Optimization
Pay-As-You-Go pricing lets you run Virtual Machines without any long-term commitment, but it also means you always pay the highest hourly rate. Reserved Instances work differently: you agree to use a specific VM type for one or three years, and in return Azure gives you a large discount—often 40% for a one-year term and up to 60% for a three-year term. Because ShopPro International keeps its front-end and back-end Virtual Machines running all day, every day, these systems are perfect candidates for long-term reservations. For example, a D4s v5 VM costs about 274 USD per month with Pay-As-You-Go, but roughly 102 USD per month with a three-year reservation.

### Reserved Instances vs Pay-As-You-Go
- 1-year reservation ≈ 40% off Pay-As-You-Go compute.
- 3-year reservation ≈ 60% off Pay-As-You-Go compute.

Windows VM compute (front + back) = $14,832.02 / month

If you reserve (3-year) and get 60% discount on compute portion, then the compute portion (70% of that line) and license portion (30%) are treated separately (see combined section below). For a simple reference, a 60% cut of that line would be ~$8,899.21 saved if applied uniformly (but we show a more precise combined approach below).

### Auto-Scaling
- Implement VM Scale Sets to scale API workloads dynamically.
- **Savings: 20–30%**

### Right-Sizing
Front + Back combined = $14,832.02

Potential saving at 10% = $1,483.20 / month

---

## 2.2 Database & Storage Optimization

Databases total = $12,487.45 / month

1-year reserved (40%) → saving = $4,994.98 / month

3-year reserved (60%) → saving = $7,492.47 / month
---

## 2.3 Licensing & Discounts

- Apply **Azure Hybrid Benefit** for Windows/SQL.
  - Saves **$1,000–$2,000/month**
- Use **3-year reserved commitments** for stable workloads

---

## 2.4 Networking Optimization

- Optimize Azure Front Door caching
- Reduce cross-region egress
- Consolidate load balancers

---

## 2.5 Monitoring & Governance

- Enforce tagging
- Auto-shutdown dev/test VMs
  - ~20% compute savings

---
<br>
<br>

# 3. Future Growth & Budget Plan (3-Year Projection)

### Three-Year Cost Projection

| Component | Year 1 | Year 2 | Year 3 | Notes |
|----------|--------|--------|--------|-------|
| Front-End VMs & Load Balancers | 30,000 | 33,000 | 36,000 | +10% yearly traffic |
| Back-End API VMs | 55,000 | 60,500 | 66,500 | Auto-scaling |
| Payment Processing VMs | 12,000 | 12,500 | 13,000 | Minimal growth |
| Primary SQL Database | 2,100 | 2,500 | 2,900 | Storage growth |
| NoSQL Analytics DB | 2,900 | 3,500 | 4,100 | +20% data growth |
| Data Warehouse / ML | 7,500 | 8,500 | 9,500 | More ML workloads |
| Storage / DR | 1,500 | 1,800 | 2,200 | More backups |
| Networking (CDN/AFD) | 17,800 | 19,500 | 21,500 | More traffic |
| Management Tools | 2,000 | 2,200 | 2,500 | Logs increase |
| **Total Monthly Cost** | **131,800** | **144,500** | **158,700** | — |

---
<br>
<br>

# Conclusion

By adopting reserved instances, hybrid benefits, optimized storage tiers, and auto-scaling policies, ShopPro International can reduce cloud operational costs by **30–50%** over three years while delivering global performance, reliability, and scalability.

