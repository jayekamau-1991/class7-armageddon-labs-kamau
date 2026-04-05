# SEIR-I Armageddon Lab 1a — EC2 + RDS + Secrets Manager

---

## 2. Badges

![Lab Status](https://img.shields.io/badge/Lab%20Status-PASS-brightgreen)
![AWS](https://img.shields.io/badge/Platform-AWS-FF9900?logo=amazonaws)
![EC2](https://img.shields.io/badge/Compute-EC2-FF9900)
![RDS](https://img.shields.io/badge/Database-RDS%20MySQL-blue)
![Secrets Manager](https://img.shields.io/badge/Secrets-Secrets%20Manager-red)
![IAM](https://img.shields.io/badge/Identity-IAM%20Role-yellow)
![Gate](https://img.shields.io/badge/Gate%20Script-PASS-brightgreen)
![Flask](https://img.shields.io/badge/App-Flask-black?logo=flask)

---

## 3. Lab Overview

This lab connects an EC2 instance to an RDS MySQL database using AWS Secrets Manager for credential management. A Flask web application is deployed on the EC2 instance that reads database credentials from Secrets Manager at runtime — no hardcoded passwords anywhere in the code.

The lab demonstrates identity-aware infrastructure:
- The database is not publicly accessible
- Only the EC2 security group can reach the database on port 3306
- The EC2 instance uses an IAM role to authenticate to Secrets Manager
- All access is auditable

> "Secrets Manager exists so that credentials never touch your code."

---

## 4. Requirements

| Tool | Required | Purpose |
|---|---|---|
| AWS Console | ✅ | Create EC2, RDS, Secrets Manager, IAM role |
| EC2 | ✅ | Application server running Flask |
| RDS MySQL | ✅ | Managed database — private access only |
| Secrets Manager | ✅ | Store and retrieve database credentials |
| IAM Role | ✅ | Allow EC2 to call Secrets Manager |
| SSH / .pem key | ✅ | Access EC2 from Mac terminal |
| Python / Flask | ✅ | Web application on EC2 |
| PyMySQL | ✅ | MySQL connector for Python |
| Boto3 | ✅ | AWS SDK for Python — calls Secrets Manager |
| Gate Scripts | ✅ | Validate network, DB, secrets, and role |
| Terraform | ❌ | Not used in Lab 1a |
| GCP | ❌ | Not used in Lab 1a |

---

## 5. Project / Folder Structure

```
class7-armageddon-labs-kamau/
├── LAB_1/
│   ├── SEIR_Foundations/        # Study notes
│   ├── EC2_copies/              # EC2 config artifacts
│   ├── EC2_stuff/               # EC2 setup files
│   ├── Lab_1b_incident/         # Lab 1b incident documentation
│   ├── lab_1b/                  # Lab 1b files
│   ├── Lab 1a study Armageddon.md  # Lab 1a study notes
│   ├── 1b_lab.md                # Lab 1b instructions
│   └── lab-1a-verification.rtf  # Verification notes
├── gate_network_db.sh           # Gate script — network and DB check
├── gate_secrets_and_role.sh     # Gate script — secrets and IAM role check
├── gate_result.json             # Gate output
├── instance.json                # EC2 instance details
├── rds.json                     # RDS instance details
├── role-policies.json           # IAM role policy details
├── secret.json                  # Secrets Manager secret metadata
├── sg.json                      # Security group configuration
├── IAM role.png                 # Screenshot — IAM role attached
├── attached to database.png     # Screenshot — DB connection proof
├── init.png                     # Screenshot — /init endpoint success
├── list.png                     # Screenshot — /list showing notes
├── add.png                      # Screenshot — /add endpoint
└── armageddon-lab.pem           # EC2 key pair (gitignored)
```

---

## 6. Steps to Complete the Lab

### Step 1 — Create the RDS MySQL Instance
- AWS Console → RDS → Create Database
- Engine: MySQL
- Template: Free tier
- DB instance identifier: your choice
- Set master username and password
- **Disable public access** — critical
- Create a security group for RDS that only allows port 3306 from the EC2 security group

### Step 2 — Create the EC2 Instance
- AWS Console → EC2 → Launch Instance
- AMI: Amazon Linux 2023
- Instance type: t2.micro
- Create or select a key pair — save the .pem file
- Assign a security group that allows SSH (port 22) from your IP
- Do NOT open port 3306 on the EC2 security group

### Step 3 — Create the Secrets Manager Secret
- AWS Console → Secrets Manager → Store a new secret
- Secret type: RDS database credentials
- Enter the RDS username, password, host, port, and DB instance identifier
- Name the secret something identifiable

### Step 4 — Create and Attach IAM Role
- AWS Console → IAM → Roles → Create Role
- Trusted entity: EC2
- Attach policy: `secretsmanager:GetSecretValue` for your specific secret ARN
- Attach the role to your EC2 instance

### Step 5 — Fix .pem Key Permissions and SSH In
```bash
chmod 400 /path/to/armageddon-lab.pem
ssh -i /path/to/armageddon-lab.pem ec2-user@YOUR-EC2-PUBLIC-IP
```

### Step 6 — Bootstrap the EC2 Instance
```bash
sudo yum update -y
sudo yum install -y python3 python3-pip
pip3 install flask pymysql boto3
```

### Step 7 — Deploy the Flask Application
```bash
sudo mkdir -p /opt/rdsapp
sudo nano /opt/rdsapp/app.py
```

The Flask app uses Boto3 to retrieve credentials from Secrets Manager at runtime and connects to RDS using PyMySQL.

### Step 8 — Create and Enable the systemd Service
```bash
sudo nano /etc/systemd/system/rdsapp.service
sudo systemctl daemon-reload
sudo systemctl enable rdsapp
sudo systemctl start rdsapp
```

### Step 9 — Initialize the Database
```bash
curl http://localhost/init
```

Expected: database and table created successfully.

### Step 10 — Add Notes and Verify
```bash
curl "http://localhost/add?note=first note"
curl "http://localhost/add?note=second note"
curl "http://localhost/add?note=third note"
curl http://localhost/list
```

### Step 11 — Run the Gate Scripts
```bash
chmod +x gate_network_db.sh gate_secrets_and_role.sh
./gate_network_db.sh
./gate_secrets_and_role.sh
```

---

## 7. Artifacts / Screenshots

### Gate Result

| Gate | Result |
|---|---|
| Network and DB connectivity | ✅ PASS |
| Secrets Manager and IAM role | ✅ PASS |

### Screenshots

| Screenshot | Description |
|---|---|
| `IAM role.png` | IAM role attached to EC2 instance |
| `attached to database.png` | EC2 successfully connected to RDS |
| `init.png` | /init endpoint created database and table |
| `list.png` | /list endpoint showing three or more notes |
| `add.png` | /add endpoint adding a note |

### Security Group Configuration
- RDS security group: allows port 3306 from EC2 security group only
- EC2 security group: allows port 22 from engineer IP, port 80 for app
- No public access to RDS

---

## 8. Teardown

### Stop EC2 (preserve data)
- AWS Console → EC2 → Stop instance

### Delete RDS (full teardown)
- AWS Console → RDS → Delete instance
- Uncheck "Create final snapshot" if not needed

### Delete Secrets Manager Secret
- AWS Console → Secrets Manager → Delete secret
- Note: 7-day recovery window applies by default

### Detach and Delete IAM Role
- Remove role from EC2 first
- Then delete the role from IAM

> **Note:** RDS incurs charges even when stopped after 7 days. Delete it when done to avoid unexpected billing.

---

## 9. Lessons Learned

### What is relatable to the user/customer?
This pattern — EC2 calling Secrets Manager to retrieve database credentials — is used in real production applications. No developer ever sees the database password. It is retrieved at runtime by the application using IAM permissions. This is how credential management works at scale.

### Struggles encountered
- **NoCredentialsError from Boto3** — the IAM role was attached but the app was not picking up the instance metadata credentials. Fixed by verifying the role was attached and exporting the temporary credentials from the instance metadata service into environment variables.
- **SSH key permissions** — the .pem file required `chmod 400` before SSH would accept it.
- **RDS security group** — initially opened port 3306 too broadly. Corrected to allow only the EC2 security group as the source.
- **Internal Server Error on /init** — caused by the NoCredentialsError. Diagnosed using `journalctl -u rdsapp` to read the systemd service logs.

### How did you save money after teardown?
- Stopped EC2 immediately after collecting artifacts
- Deleted RDS instance to avoid the 7-day stopped billing window
- Deleted the Secrets Manager secret
- Verified no Elastic IPs or Load Balancers were left running

---

## 10. References

### AWS Documentation
- [Amazon RDS Documentation](https://docs.aws.amazon.com/rds/)
- [AWS Secrets Manager Documentation](https://docs.aws.amazon.com/secretsmanager/)
- [EC2 IAM Roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

### Class Resources
- Class Repository: https://github.com/BalericaAI/SEIR-1
- Gate Scripts: see repo root

---

## 11. Troubleshooting

### NoCredentialsError from Boto3
```bash
# Verify IAM role is attached
aws sts get-caller-identity

# Check instance metadata for credentials
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

### Cannot SSH into EC2
```bash
# Fix key permissions
chmod 400 armageddon-lab.pem

# Verify correct username and IP
ssh -i armageddon-lab.pem ec2-user@YOUR-EC2-IP
```

### Flask app not starting
```bash
# Check systemd service logs
journalctl -u rdsapp --no-pager

# Check app status
sudo systemctl status rdsapp
```

### RDS connection refused
```bash
# Verify security group allows port 3306 from EC2 SG only
# Verify RDS is in the same VPC as EC2
# Verify RDS endpoint is correct in Secrets Manager
```

### /init returns Internal Server Error
```bash
# Read the logs
journalctl -u rdsapp -n 50 --no-pager

# Most common cause: credentials not loaded
# Verify IAM role is attached to EC2
```

---

## 12. Author & Contributors

| Field | Details |
|---|---|
| **Author** | Kamau |
| **Group Leader** | Jacques |
| **Group Name** | TKO Group |
| **Program** | SEIR-I — Systems Engineering & Identity Responsibility |
| **Lab** | Armageddon Lab 1a — EC2 + RDS + Secrets Manager |
| **Version** | 1.0 |
| **Date** | January 2026 |

---

*SEIR-I Armageddon Lab 1a | EC2 + RDS + Secrets Manager | Gate: PASS | TKO Group*
