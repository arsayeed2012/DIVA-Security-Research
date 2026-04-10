# Finding F-05: Plaintext Credential Storage (SQLite Database)

## Severity: 🟠 HIGH

## Location
- **File:** `InsecureDataStorage2Activity.java`
- **Lines:** 19-31
- **OWASP Category:** M2 — Insecure Data Storage

## Vulnerable Code

```java
// Database creation
this.mDB = openOrCreateDatabase("ids2", 0, null);
this.mDB.execSQL("CREATE TABLE IF NOT EXISTS myuser(user VARCHAR, password VARCHAR);");

// Credential insertion — plaintext, string concatenation
this.mDB.execSQL("INSERT INTO myuser VALUES ('" + usr.getText().toString()
    + "', '" + pwd.getText().toString() + "');");
// Stored at: /data/data/jakhar.aseem.diva/databases/ids2
```

## Description

Credentials are inserted into a SQLite database in plaintext using string concatenation. The database is unencrypted on disk. The string concatenation is also vulnerable to SQL injection in the insert statement itself. Error logging may leak credentials if the insert fails.

## Cloud Security Impact

Mirrors unencrypted RDS/DynamoDB tables storing credentials without hashing.

## Remediation

- Hash passwords with bcrypt or Argon2
- Encrypt database using SQLCipher
- Use parameterized queries instead of string concatenation
- Enforce encryption at rest via AWS Config rules
