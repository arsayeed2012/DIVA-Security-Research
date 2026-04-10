# Finding F-07: Exported Content Provider Without Authentication

## Severity: 🟡 MEDIUM

## Location
- **File:** `NotesProvider.java` (lines 47-52), `AndroidManifest.xml`
- **OWASP Category:** M6 — Insecure Authorization

## Manifest Configuration

```xml
<provider
    android:name="jakhar.aseem.diva.NotesProvider"
    android:enabled="true"
    android:exported="true"
    android:authorities="jakhar.aseem.diva.provider.notesprovider"/>
```

## Description

The NotesProvider is exported with no permission requirements. It contains private notes including corporate schedules and personal data. Any app on the device can query all notes without authentication:

```bash
adb shell content query --uri content://jakhar.aseem.diva.provider.notesprovider/notes/
```

## Cloud Security Impact

This mirrors cloud APIs with no authentication — public S3 buckets, unsecured API Gateway endpoints, or Firebase databases with open security rules.

## Remediation

- Set `android:exported="false"` or add signature-level permissions
- Enforce authentication on all API endpoints
- Use AWS Config rules to detect publicly accessible resources
