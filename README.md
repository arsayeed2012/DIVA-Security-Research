# 🔐 Cracking the Code: Reverse Engineering a Mobile Application to Expose Cloud Security Vulnerabilities

> **A hands-on security research project analyzing an Android APK through static analysis to identify vulnerabilities that create direct attack pathways to cloud infrastructure.**

---

## 📋 Project Overview

This project demonstrates a complete static analysis security assessment of [DIVA (Damn Insecure and Vulnerable App)](https://github.com/payatu/diva-android), an intentionally vulnerable Android application. The analysis was performed entirely on **Kali Linux** using industry-standard reverse engineering tools.

The goal was to think like an attacker — decompile the application, hunt for secrets, identify vulnerabilities — and then connect every finding to **cloud security concepts** and **AWS remediation strategies**.

### Why This Matters

Mobile applications are the front door to cloud infrastructure. When a mobile app communicates with AWS S3 buckets, Firebase databases, or REST APIs, any credentials embedded in that app become potential cloud attack vectors. This project demonstrates that attack chain from APK to cloud compromise.

---

## 📊 Key Metrics

| Metric | Value |
|--------|-------|
| Java source files analyzed | **21** |
| Strings extracted from binary | **17,024** |
| Hardcoded secrets discovered | **9** |
| Unique vulnerabilities documented | **7** |
| Systematic grep scans performed | **6** |
| Insecure logging points identified | **9** |
| Severity: Critical | **3** |
| Severity: High | **3** |
| Severity: Medium | **1** |

---

## 🔍 Vulnerability Findings Summary

| # | Vulnerability | Severity | File | Cloud Impact |
|---|---|---|---|---|
| F-01 | Sensitive Data in Application Logs | 🟠 HIGH | `LogActivity.java:23` | CloudWatch log data leakage |
| F-02 | Hardcoded Vendor Secret Key | 🔴 CRITICAL | `HardcodeActivity.java:19` | Source code credential exposure |
| F-03 | Plaintext Credential Storage (SharedPreferences) | 🟠 HIGH | `InsecureDataStorage1Activity.java:24-25` | Unencrypted cloud storage equivalent |
| F-04 | Hardcoded API Credentials + No Access Control | 🔴 CRITICAL | `APICredsActivity.java:14`, `APICreds2Activity.java:24` | Third-party API compromise |
| F-05 | Plaintext Credential Storage (SQLite Database) | 🟠 HIGH | `InsecureDataStorage2Activity.java:31` | Unencrypted database exposure |
| F-06 | SQL Injection + Hardcoded User Data | 🔴 CRITICAL | `SQLInjectionActivity.java:23-25,35` | Cloud backend injection attacks |
| F-07 | Exported Content Provider (No Authentication) | 🟡 MEDIUM | `NotesProvider.java`, `AndroidManifest.xml` | Unauthenticated data access |

---

## 🗝️ Hardcoded Secrets Extracted

| Secret | Type | Location | Discovery Method |
|--------|------|----------|-----------------|
| `vendorsecretkey` | Access Key | `HardcodeActivity.java:19` | JADX + grep |
| `123secretapikey123` | API Key | `APICredsActivity.java:14` | JADX + grep |
| `diva` / `p@ssword` | API Credentials | `APICredsActivity.java:14` | JADX + grep |
| `secrettveeterapikey` | API Key | `APICreds2Activity.java:24` | grep scan |
| `diva2` / `p@ssword2` | API Credentials | `APICreds2Activity.java:24` | grep scan |
| `admin` / `passwd123` | DB Credentials | `SQLInjectionActivity.java:23` | JADX + grep |
| `john` / `password123` | DB Credentials | `SQLInjectionActivity.java:25` | grep scan |
| 3 credit card numbers | Financial Data | `SQLInjectionActivity.java:23-25` | grep scan |

---

## 🛠️ Tools & Environment

| Tool | Purpose | Usage |
|------|---------|-------|
| **Kali Linux** | Analysis platform | Operating system for all testing |
| **JADX** | APK decompilation | Converted DEX bytecode → 21 Java files |
| **strings** | Binary string extraction | Extracted 17,024 strings from APK |
| **grep** | Pattern-based code search | 6 systematic scans for secrets |
| **apktool** | Resource decoding | Decoded AndroidManifest.xml |

---

## 🔎 Methodology

### Phase 1 — Reconnaissance
- Decompiled APK using JADX
- Extracted strings using `strings` command
- Analyzed AndroidManifest.xml for permissions, exported components, and attack surface

### Phase 2 — Source Code Analysis
- Manually reviewed each Java source file
- Focused on authentication logic, data storage, logging, and API credential handling
- Documented vulnerable code with exact file names and line numbers

### Phase 3 — Systematic Secret Hunting
Ran 6 targeted grep scans across the full decompiled codebase:

```bash
# Scan 1: AWS credentials
grep -ri "AKIA\|aws_\|amazonaws" sources/

# Scan 2: Passwords and secrets
grep -rni "password\|passwd\|secret\|credential" sources/

# Scan 3: API keys and tokens
grep -rni "api_key\|apikey\|token\|api key" sources/

# Scan 4: Logging statements (data leak vectors)
grep -rn "Log\.\|log\." sources/

# Scan 5: Database and storage operations
grep -rn "execSQL\|rawQuery\|putString\|SharedPreferences\|openOrCreateDatabase" sources/

# Scan 6: URLs and endpoints
grep -rni "http://\|https://\|ftp://\|jdbc:" sources/
```

### Phase 4 — Cloud Security Mapping
- Mapped every finding to OWASP Mobile Top 10 categories
- Connected each vulnerability to specific AWS services and remediation strategies
- Documented real-world attack scenarios from mobile app to cloud compromise

---

## ☁️ Cloud Security Mapping

| Finding | Cloud Security Concept | AWS Remediation Service |
|---------|----------------------|------------------------|
| Sensitive data in logs | Log management, DLP | CloudWatch data protection, Macie |
| Hardcoded secrets | Secrets management, IAM | Secrets Manager, IAM Access Analyzer |
| Plaintext storage | Encryption at rest | KMS, S3 encryption, RDS encryption |
| Exposed API credentials | API security, AuthN/AuthZ | API Gateway + WAF, Cognito |
| SQL injection | Input validation, WAF | AWS WAF, Inspector, CodeGuru |
| No access control | Least privilege | IAM policies, Security Hub |

### Attack Chain: Mobile App → Cloud Compromise

```
1. Attacker downloads APK from Play Store
2. Runs: jadx -d output app.apk → Decompiles to Java
3. Runs: grep -ri "AKIA" output/ → Finds AWS access key
4. Runs: aws sts get-caller-identity → Confirms key is valid
5. Runs: aws s3 ls → Lists all S3 buckets
6. Runs: aws iam list-users → Enumerates IAM users
7. Creates admin user → Full cloud compromise

⏱️ Time from download to breach: under 5 minutes
```

---

## 📄 Professional Report

The full security research report is available in this repository:

📎 **[FINAL_Cracking_the_Code_Security_Research_Report.docx](./report/FINAL_Cracking_the_Code_Security_Research_Report.docx)**

The report includes:
- Executive summary with key metrics
- Detailed findings with vulnerable code snippets
- Complete secrets inventory
- grep scan methodology documentation
- Cloud security mapping with AWS services
- Remediation recommendations
- OWASP Mobile Top 10 mapping
- Career relevance and interview talking points

---

## 📁 Repository Structure

```
├── README.md                          # This file
├── report/
│   └── FINAL_Security_Research_Report.docx  # Professional report
├── findings/
│   ├── F01_insecure_logging.md        # Detailed finding writeup
│   ├── F02_hardcoded_secrets.md       # Detailed finding writeup
│   ├── F03_plaintext_sharedprefs.md   # Detailed finding writeup
│   ├── F04_exposed_api_creds.md       # Detailed finding writeup
│   ├── F05_plaintext_database.md      # Detailed finding writeup
│   ├── F06_sql_injection.md           # Detailed finding writeup
│   └── F07_exported_provider.md       # Detailed finding writeup
├── methodology/
│   ├── grep_scans.md                  # All 6 grep scan commands and results
│   ├── manifest_analysis.md           # AndroidManifest.xml analysis
│   └── tools_setup.md                 # Tool installation and setup guide
└── LICENSE
```

---

## 🎯 Skills Demonstrated

| Skill | Cloud Security Application |
|-------|---------------------------|
| Static analysis & code review | Reviewing IaC templates for misconfigurations |
| Secrets discovery via grep | Implementing secrets scanning in CI/CD pipelines |
| Attacker mindset / threat modeling | Conducting threat assessments for cloud architectures |
| Professional vulnerability documentation | Writing security advisories and runbooks |
| Cloud remediation planning | Designing guardrails with Secrets Manager, KMS, IAM, WAF |

---

## 📜 Certifications This Project Supports

- **AWS Certified Security – Specialty** (Domains 1-5)
- **CompTIA Security+** (Domains 1.3, 2.3, 3.2)
- **CCSP** (Domains 4, 5)
- **Alison — Hands-on Android Security** (Completed)

---

## ⚠️ Legal Disclaimer

This project exclusively analyzes **DIVA (Damn Insecure and Vulnerable App)**, an open-source application intentionally designed for security training by [Payatu](https://github.com/payatu/diva-android). No unauthorized systems were tested. All analysis was performed through static analysis only — no running systems were attacked or compromised.

---

## 👤 Author

**Saeed** — Aspiring Cloud Security Engineer

Building hands-on security skills through practical projects. Currently pursuing cloud security certifications and expanding reverse engineering capabilities.

---

## 📬 Connect

If you're hiring for cloud security, AppSec, or SOC roles, I'd love to connect!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/YOUR-PROFILE)
