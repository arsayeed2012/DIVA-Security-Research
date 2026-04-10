# Finding F-02: Hardcoded Vendor Secret Key

## Severity: 🔴 CRITICAL

## Location
- **File:** `HardcodeActivity.java`
- **Line:** 19
- **OWASP Category:** M1 — Improper Platform Usage

## Vulnerable Code

```java
// HardcodeActivity.java:19
if (hckey.getText().toString().equals("vendorsecretkey")) {
    Toast.makeText(this, "Access granted! See you on the other side :)", 0).show();
}
```

## Description

The vendor access key `vendorsecretkey` is hardcoded as a string literal and used for authentication comparison. Anyone who decompiles the APK with JADX or runs the `strings` command can extract this key instantly.

## Discovery Method

```bash
# Found via JADX decompilation AND grep scan:
grep -rni "secret" sources/jakhar/aseem/diva/HardcodeActivity.java

# Also discoverable via strings:
grep -i "vendor" extracted_strings.txt
```

## Cloud Security Impact

In production apps, developers hardcode:
- **AWS Access Keys** (`AKIA...`) — full cloud account access
- **Firebase API keys** (`AIzaSy...`) — database read/write access
- **Database passwords** — direct backend access
- **JWT signing secrets** — ability to forge authentication tokens

A single hardcoded AWS key can grant an attacker full account access including S3, DynamoDB, IAM, and billing.

## Remediation

1. **Remove all secrets from source code** immediately
2. **Use AWS Secrets Manager** for runtime secret injection
3. **Implement CI/CD secret scanning** (git-secrets, truffleHog, detect-secrets)
4. **Use short-lived credentials** via AWS STS AssumeRole
5. **Monitor with CloudTrail + GuardDuty** to detect stolen credential usage
