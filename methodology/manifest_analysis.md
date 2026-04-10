# AndroidManifest.xml Analysis

## Permissions

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

| Permission | Risk | Why It Matters |
|-----------|------|----------------|
| WRITE_EXTERNAL_STORAGE | High | App can write to shared storage accessible by ANY other app |
| READ_EXTERNAL_STORAGE | High | Combined with write, enables data leakage to shared locations |
| INTERNET | Medium | App can transmit data to remote servers |

## Critical Configuration Flags

| Flag | Value | Security Impact |
|------|-------|----------------|
| `android:debuggable` | `true` | Anyone can attach a debugger and inspect all variables and memory |
| `android:allowBackup` | `true` | Entire app data directory extractable via `adb backup` without root |

## Exported Components (Attack Surface)

### Exported Activities
- **APICredsActivity** — accessible via `jakhar.aseem.diva.action.VIEW_CREDS`
- **APICreds2Activity** — accessible via `jakhar.aseem.diva.action.VIEW_CREDS2`

Both display API credentials and can be triggered by any app on the device.

### Exported Content Provider
- **NotesProvider** — `content://jakhar.aseem.diva.provider.notesprovider`
- No permission requirements — any app can query private notes

## Key Takeaways

1. Production apps must NEVER have `debuggable=true`
2. `allowBackup` should be `false` unless backups are encrypted
3. Activities displaying sensitive data should never be exported
4. Content Providers require permission restrictions when exported
