# Finding F-04: Hardcoded API Credentials with No Access Control

## Severity: 🔴 CRITICAL

## Location
- **Files:** `APICredsActivity.java:14`, `APICreds2Activity.java:24`
- **OWASP Category:** M6 — Insecure Authorization

## Vulnerable Code

```java
// APICredsActivity.java:14
apicview.setText("API Key: 123secretapikey123\nAPI User name: diva\nAPI Password: p@ssword");

// APICreds2Activity.java:24
apicview.setText("TVEETER API Key: secrettveeterapikey\nAPI User name: diva2\nAPI Password: p@ssword2");
```

## Secrets Extracted

| Type | Set 1 | Set 2 |
|------|-------|-------|
| API Key | `123secretapikey123` | `secrettveeterapikey` |
| Username | `diva` | `diva2` |
| Password | `p@ssword` | `p@ssword2` |

## Double Vulnerability

1. **Hardcoded secrets** — credentials baked into source code
2. **Exported activities** — AndroidManifest.xml has intent-filters allowing any app to trigger these screens without authentication

```xml
<activity android:name="jakhar.aseem.diva.APICredsActivity">
    <intent-filter>
        <action android:name="jakhar.aseem.diva.action.VIEW_CREDS"/>
        <category android:name="android.intent.category.DEFAULT"/>
    </intent-filter>
</activity>
```

## Remediation

- Remove credentials from source code
- Set `android:exported="false"` on sensitive activities
- Implement backend proxy — mobile app never handles API keys
- Use AWS API Gateway + Cognito for authenticated access
