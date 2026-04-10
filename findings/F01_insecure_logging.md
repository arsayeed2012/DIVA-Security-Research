# Finding F-01: Sensitive Data in Application Logs

## Severity: 🟠 HIGH

## Location
- **File:** `LogActivity.java`
- **Line:** 23
- **OWASP Category:** M4 — Insecure Authentication

## Vulnerable Code

```java
// LogActivity.java:23
Log.e("diva-log", "Error while processing transaction with credit card: "
    + cctxt.getText().toString());
```

## Description

The application writes user-entered credit card numbers directly to the Android system log using `Log.e()`. The `processCC()` method deliberately throws a `RuntimeException`, causing the catch block to execute and log the sensitive data.

The system log (logcat) is accessible to:
- Any app with `READ_LOGS` permission (Android < 4.1)
- Anyone with USB/ADB access (`adb logcat`)
- Crash reporting and analytics services that collect logs

## Attack Scenario

1. Attacker publishes a free app (game/flashlight) on Play Store
2. That app requests `READ_LOGS` permission
3. In the background, it monitors logcat for credit card number patterns
4. When victim uses the vulnerable banking app and hits an error, their card number appears in logs
5. Malicious app captures and exfiltrates the data

## Cloud Security Impact

When mobile app logs are aggregated into cloud logging services:
- **AWS CloudWatch Logs** — credit card numbers end up in log storage
- **Firebase Crashlytics** — crash reports include surrounding log data
- **Datadog / Splunk / New Relic** — third-party monitoring tools collect these logs

If the log bucket IAM policies are overly permissive, the sensitive data is exposed.

## Remediation

1. **Never log user input directly** — log only error codes and transaction IDs
2. **Implement log sanitization** — strip/mask data matching credit card patterns
3. **Use AWS CloudWatch data protection policies** to detect and redact PII
4. **Deploy AWS Macie** to scan for accidentally logged sensitive data
5. **Set strict IAM policies** on log groups
