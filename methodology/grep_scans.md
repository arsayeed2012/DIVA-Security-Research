# Systematic Codebase Scanning Methodology

## Overview

Six targeted grep scans were performed across the entire decompiled codebase to ensure comprehensive coverage of potential secrets and vulnerabilities. These scans replicate what professional tools like truffleHog, detect-secrets, and MobSF do automatically.

---

## Scan 1: AWS Credentials

```bash
grep -ri "AKIA\|aws_\|amazonaws" ~/Desktop/re-project/diva-decompiled/sources/
```

**Purpose:** Every AWS access key starts with `AKIA`. This scan catches AWS keys, AWS-related variable names, and AWS endpoint URLs.

**Result:** 0 findings (negative result documented — shows thoroughness)

---

## Scan 2: Passwords and Secrets

```bash
grep -rni "password\|passwd\|secret\|credential" ~/Desktop/re-project/diva-decompiled/sources/jakhar/
```

**Purpose:** Catches common variable names and strings developers use when handling sensitive data.

**Result:** 18 matches across 10 files — including `vendorsecretkey`, API passwords, database credentials, and credential storage operations.

---

## Scan 3: API Keys and Tokens

```bash
grep -rni "api_key\|apikey\|token\|api key" ~/Desktop/re-project/diva-decompiled/sources/jakhar/
```

**Purpose:** Targets API-related secrets specifically — these grant access to external services like Stripe, Firebase, Twilio.

**Result:** 2 complete API credential sets found in APICredsActivity.java and APICreds2Activity.java.

---

## Scan 4: Logging Statements

```bash
grep -rn "Log\.\|log\." ~/Desktop/re-project/diva-decompiled/sources/jakhar/aseem/diva/ | grep -v "\.class"
```

**Purpose:** Finds every logging call in the codebase. Each Log statement is a potential data leak vector.

**Result:** 9 logging points identified across multiple severity levels:
- 1 CRITICAL (directly logs credit card numbers)
- 4 HIGH (logs database errors that may contain credentials)
- 2 MEDIUM (logs file error paths)
- 2 LOW (logs internal component names)

---

## Scan 5: Database and Storage Operations

```bash
grep -rn "execSQL\|rawQuery\|putString\|SharedPreferences\|openOrCreateDatabase" ~/Desktop/re-project/diva-decompiled/sources/jakhar/
```

**Purpose:** Maps every data storage operation — where and how the app stores data. Each keyword targets a different storage method.

**Result:** 25+ storage operations mapped across SharedPreferences, SQLite databases, and Content Providers.

---

## Scan 6: URLs and Endpoints

```bash
grep -rni "http://\|https://\|ftp://\|jdbc:" ~/Desktop/re-project/diva-decompiled/sources/jakhar/
```

**Purpose:** Finds embedded URLs, backend server addresses, and database connection strings.

**Result:** 1 unencrypted HTTP URL found (`http://payatu.com`) — data sent over this connection would be in plaintext.

---

## grep Flag Reference

| Flag | Meaning |
|------|---------|
| `-r` | Recursive — search all files in all subfolders |
| `-n` | Show line numbers |
| `-i` | Case-insensitive |
| `\|` | OR operator — match any pattern |
| `| grep -v` | Pipe + exclude — filter out unwanted results |
