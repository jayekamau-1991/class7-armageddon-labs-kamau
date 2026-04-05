# SEIR-I Armageddon Lab 1b — GCP VM + Managed Database + Identity Control

---

## 2. Badges

![Lab Status](https://img.shields.io/badge/Lab%20Status-Complete-brightgreen)
![GCP](https://img.shields.io/badge/Platform-Google%20Cloud-blue)
![Cloud SQL](https://img.shields.io/badge/Database-Cloud%20SQL-4285F4?logo=googlecloud)
![Identity](https://img.shields.io/badge/Identity-Entra%20ID%20Federation-0078D4)
![IAM](https://img.shields.io/badge/Access-Least%20Privilege-yellow)
![Network](https://img.shields.io/badge/Network-Private%20IP%20Only-red)
![Audit](https://img.shields.io/badge/Logs-Audit%20Enabled-orange)
![Trust](https://img.shields.io/badge/Trust-Identity%20Aware-purple)

---

## 3. Lab Overview

Lab 1b extends Lab 1a by adding a Google-managed database to the existing GCP infrastructure without breaking identity discipline. This lab is not about database performance — it is about control.

Two trust boundaries are enforced:
- **Human → VM** — identity controlled via Azure AD and GCP Workforce Identity Federation
- **VM → Database** — network and service identity controlled via VPC and service account

> "Data is a trust multiplier. More data access = larger blast radius."

**Prerequisite:** Lab 1a must be complete before starting this lab.

---

## 4. Requirements

| Tool | Required | Purpose |
|---|---|---|
| GCP Console | ✅ | Deploy and configure Cloud SQL |
| GCP VM (from Lab 1a) | ✅ | Only allowed connection to the database |
| Cloud SQL (PostgreSQL or MySQL) | ✅ | Managed database — private IP only |
| Service Account | ✅ | VM-to-database authentication |
| VPC Private Access | ✅ | Database reachable only inside VPC |
| GCP IAM | ✅ | Least privilege roles on service account |
| Cloud Logging | ✅ | Audit trail for all database access |
| Azure AD / Entra ID | ✅ | Human identity — federation from Lab 1a |
| PowerShell | ✅ | Inspect Azure AD groups (read-only) |
| Python | ✅ (optional) | Validate DB connectivity, parse logs |
| Terraform | ❌ | Not required |
| Public database endpoint | ❌ | Forbidden — automatic lab failure |
| Hardcoded credentials | ❌ | Forbidden — automatic lab failure |

---

## 5. Project / Folder Structure

```
LAB_1/
├── Lab_1b_incident/          # Incident documentation
│   └── [incident reports]
├── lab_1b/                   # Lab 1b deliverables
│   ├── architecture_diagram  # Updated architecture diagram
│   ├── db_access_justification.md
│   ├── audit_logs/           # GCP audit log evidence
│   ├── scripts/              # PowerShell and Python scripts
│   └── reflection.md         # What you were tempted to shortcut
└── 1b_lab.md                 # Lab instructions
```

---

## 6. Steps to Complete the Lab

### Step 1 — Verify Lab 1a Prerequisites
Confirm all of the following exist and are working:
- GCP project exists
- VM is running and accessible
- Azure AD federation is configured
- Access is group-based
- Cloud Logging is enabled

### Step 2 — Deploy Cloud SQL (Private IP Only)
- GCP Console → SQL → Create Instance
- Choose PostgreSQL or MySQL
- **Disable public IP** — enable private IP only
- Select the same VPC as your existing VM
- Enable database flags for audit logging
- Document why this database was chosen

### Step 3 — Configure VPC Private Service Access
- GCP Console → VPC Network → Private Service Access
- Enable private service connection for Cloud SQL
- This allows the VM to reach the database over private IP
- No public endpoint is created

### Step 4 — Create and Configure Service Account
```bash
# Create service account for VM-to-DB authentication
gcloud iam service-accounts create vm-db-service \
  --description="VM to database service account" \
  --display-name="vm-db-service"

# Assign least privilege roles only
gcloud projects add-iam-policy-binding YOUR-PROJECT-ID \
  --member="serviceAccount:vm-db-service@YOUR-PROJECT-ID.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"
```

### Step 5 — Attach Service Account to VM
- GCP Console → Compute Engine → Edit VM
- Change service account to `vm-db-service`
- Verify no other roles are assigned beyond what is needed

### Step 6 — Install Database Client on VM
```bash
# SSH into the VM
# Install PostgreSQL client (if using PostgreSQL)
sudo apt-get install -y postgresql-client

# Or MySQL client (if using MySQL)
sudo apt-get install -y mysql-client
```

### Step 7 — Verify Connectivity from VM
```bash
# Test read
psql -h YOUR-PRIVATE-DB-IP -U YOUR-DB-USER -d YOUR-DB -c "SELECT 1;"

# Test write
psql -h YOUR-PRIVATE-DB-IP -U YOUR-DB-USER -d YOUR-DB \
  -c "CREATE TABLE test (id SERIAL, note TEXT);"
psql -h YOUR-PRIVATE-DB-IP -U YOUR-DB-USER -d YOUR-DB \
  -c "INSERT INTO test (note) VALUES ('lab 1b proof of access');"
```

### Step 8 — Collect Audit Log Evidence
- GCP Console → Logging → Log Explorer
- Filter for: `resource.type="cloudsql_database"`
- Export log entries showing who accessed, from where, and what was allowed

### Step 9 — PowerShell Identity Inspection (Read Only)
```powershell
# Connect to Azure AD (read only)
Connect-AzureAD

# List group members — inspection only, no changes
Get-AzureADGroupMember -ObjectId YOUR-GROUP-ID | Select-Object DisplayName, UserPrincipalName
```

### Step 10 — Python Validation (Optional)
```python
# Validate DB connectivity
import psycopg2

conn = psycopg2.connect(
    host="YOUR-PRIVATE-DB-IP",
    database="YOUR-DB",
    user="YOUR-USER",
    password="YOUR-PASSWORD"
)
print("Connection successful")
conn.close()
```

---

## 7. Artifacts / Screenshots

### Architecture Diagram (Updated for Lab 1b)

```
User
  ↓
Azure AD (Entra ID) — Trust Plane
  ↓
GCP Workforce Identity Federation
  ↓
GCP VM — Compute Plane
  ↓
Cloud SQL (Private IP Only) — Data Plane
```

Two trust boundaries:
- Human → VM (identity boundary)
- VM → Database (network + service identity boundary)

### Evidence Collected

| Artifact | Description |
|---|---|
| Architecture diagram | Updated with data plane added |
| `db_access_justification.md` | Why this VM, this service account, these permissions |
| GCP audit logs | DB audit entries showing access |
| VM access evidence | Network flow confirmation |
| PowerShell script | Read-only identity inspection |
| `reflection.md` | What you were tempted to shortcut and why you did not |

### Endpoints Verified

| Check | Result |
|---|---|
| Database private IP only | ✅ No public endpoint |
| VM is only allowed connection | ✅ VPC controls enforced |
| Service account used | ✅ No human credentials |
| Successful read from DB | ✅ |
| Successful write to DB | ✅ |
| Audit logs enabled | ✅ |

---

## 8. Teardown

### Delete Cloud SQL Instance
- GCP Console → SQL → Delete instance
- Confirm deletion

### Remove Service Account Bindings
```bash
gcloud projects remove-iam-policy-binding YOUR-PROJECT-ID \
  --member="serviceAccount:vm-db-service@YOUR-PROJECT-ID.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"
```

### Delete Service Account
```bash
gcloud iam service-accounts delete \
  vm-db-service@YOUR-PROJECT-ID.iam.gserviceaccount.com
```

> **Note:** Cloud SQL instances incur charges immediately. Delete as soon as artifacts are collected.

---

## 9. Lessons Learned

### What is relatable to the user/customer?
A database that is not publicly accessible is meaningfully more secure than one that is. This pattern — VM as the only gateway to data, authenticated by service identity not human credentials — is standard in production environments. The database never appears on the internet. Access is controlled at the network level and the identity level simultaneously.

### Struggles encountered
- Configuring VPC Private Service Access for Cloud SQL requires enabling the Service Networking API and allocating an IP range — steps not always obvious in the console.
- Service account roles must be assigned at the project level for Cloud SQL client access. Assigning at the wrong resource level causes silent access failures.
- Audit logs must be explicitly enabled on Cloud SQL — they are not on by default for all log types.

### What were you tempted to shortcut?
- Enabling a public IP on Cloud SQL to simplify connectivity — refused because it violates the lab requirement and the SEIR-1 principle of least exposure.
- Using owner-level permissions on the service account — refused because least privilege is not a suggestion.
- Skipping audit log collection because "the connection worked" — refused because if it is not logged, it did not happen.

### How did you save money after teardown?
- Deleted Cloud SQL immediately — it is the most expensive resource in this lab
- Verified no private service access IP ranges were left allocated
- Stopped the VM after collecting all artifacts

---

## 10. References

### GCP Documentation
- [Cloud SQL Documentation](https://cloud.google.com/sql/docs)
- [VPC Private Service Access](https://cloud.google.com/vpc/docs/private-services-access)
- [GCP Service Accounts](https://cloud.google.com/iam/docs/service-accounts)
- [Cloud Logging for Cloud SQL](https://cloud.google.com/sql/docs/postgres/audit-logging)

### Class Resources
- Class Repository: https://github.com/BalericaAI/SEIR-1
- Class 7.5 Notes: https://docs.google.com/document/d/1AXLe73cjz__BX4gmC6zgimqMlsiT4QREZwzQ7D70RTc

---

## 11. Troubleshooting

### If Database Access Fails

**First signal of failure:**
Connection timeout or refused when the VM tries to reach the database IP.

**How to diagnose:**
```bash
# From the VM — test connectivity to DB private IP
ping YOUR-PRIVATE-DB-IP
telnet YOUR-PRIVATE-DB-IP 5432

# Check VPC firewall rules
gcloud compute firewall-rules list

# Check Cloud SQL logs in GCP Console
# Logging → Log Explorer → filter cloudsql_database
```

**Which logs matter:**
- Cloud SQL audit logs — show connection attempts and whether they were allowed
- VPC flow logs — show network traffic between VM and DB IP
- GCP IAM logs — show whether the service account was used

**How to restore access safely:**
1. Verify the service account is attached to the VM
2. Verify the `cloudsql.client` role is assigned
3. Verify the VPC private service access connection is active
4. Do not add public IP as a shortcut — diagnose the private path

**What you would not automate:**
Recovery of database access. Restoring trust boundaries must be a deliberate human action with evidence at each step.

### Service Account Has No Access
```bash
# Verify role assignment
gcloud projects get-iam-policy YOUR-PROJECT-ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:vm-db-service"
```

### Cloud SQL API Not Enabled
```bash
gcloud services enable sqladmin.googleapis.com
gcloud services enable servicenetworking.googleapis.com
```

---

## 12. Author & Contributors

| Field | Details |
|---|---|
| **Author** | Kamau |
| **Group Leader** | Jacques |
| **Group Name** | TKO Group |
| **Program** | SEIR-I — Systems Engineering & Identity Responsibility |
| **Lab** | Armageddon Lab 1b — GCP VM + Managed Database |
| **Version** | 1.0 |
| **Date** | January 2026 |

---

*SEIR-I Armageddon Lab 1b | GCP VM + Cloud SQL + Identity Control | TKO Group*
