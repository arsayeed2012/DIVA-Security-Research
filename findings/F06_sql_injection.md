# Finding F-06: SQL Injection + Hardcoded User Data

## Severity: 🔴 CRITICAL

## Location
- **File:** `SQLInjectionActivity.java`
- **Lines:** 23-25 (hardcoded data), 35 (SQL injection)
- **OWASP Category:** M7 — Client Code Quality

## Hardcoded User Data in Source Code

```java
this.mDB.execSQL("INSERT INTO sqliuser VALUES ('admin', 'passwd123', '1234567812345678');");
this.mDB.execSQL("INSERT INTO sqliuser VALUES ('diva', 'p@ssword', '1111222233334444');");
this.mDB.execSQL("INSERT INTO sqliuser VALUES ('john', 'password123', '5555666677778888');");
```

| Username | Password | Credit Card |
|----------|----------|-------------|
| admin | passwd123 | 1234567812345678 |
| diva | p@ssword | 1111222233334444 |
| john | password123 | 5555666677778888 |

## SQL Injection Vulnerability

```java
// Line 35 — user input concatenated directly into query
Cursor cr = this.mDB.rawQuery(
    "SELECT * FROM sqliuser WHERE user = '" + srchtxt.getText().toString() + "'", null);
```

**Attack input:** `' OR '1'='1`
**Resulting query:** `SELECT * FROM sqliuser WHERE user = '' OR '1'='1'`
**Result:** Returns ALL rows — every username, password, and credit card number.

## Secure Alternative

```java
// Parameterized query — input can never become SQL code
Cursor cr = this.mDB.rawQuery(
    "SELECT * FROM sqliuser WHERE user = ?",
    new String[]{srchtxt.getText().toString()});
```

## Cloud Security Impact

SQL injection is one of the most common cloud attack vectors affecting Lambda functions, API Gateway endpoints, and cloud-hosted APIs.

## Remediation

- Use parameterized queries (prepared statements) for ALL database operations
- Deploy AWS WAF with SQL injection detection rules
- Use Amazon Inspector to scan for injection vulnerabilities
- Never hardcode test data in production source code
