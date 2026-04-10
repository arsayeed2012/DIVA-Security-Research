# Finding F-03: Plaintext Credential Storage (SharedPreferences)

## Severity: 🟠 HIGH

## Location
- **File:** `InsecureDataStorage1Activity.java`
- **Lines:** 24-25
- **OWASP Category:** M2 — Insecure Data Storage

## Vulnerable Code

```java
spedit.putString("user", usr.getText().toString());
spedit.putString("password", pwd.getText().toString());
spedit.commit();
// Stored at: /data/data/jakhar.aseem.diva/shared_prefs/jakhar.aseem.diva_preferences.xml
```

## Description

User credentials are stored in Android SharedPreferences without encryption. The resulting XML file contains username and password in clear text. Combined with `android:allowBackup="true"` in the manifest, credentials can be extracted via ADB backup without root access.

## Cloud Security Impact

Maps to unencrypted S3 buckets or RDS instances storing credentials without encryption at rest.

## Remediation

- Never store passwords locally — use token-based auth (OAuth 2.0 + OIDC)
- If local storage is needed, use Android Keystore for hardware-backed encryption
- Enforce encryption at rest via AWS KMS
- Set `android:allowBackup="false"` in manifest
