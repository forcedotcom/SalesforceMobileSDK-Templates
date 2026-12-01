# Mobile SDK Consumer Skills

Agent skills for autonomous coding agents that build apps with the Salesforce Mobile SDK. The skills synced to <https://github.com/forcedotcom/SalesforceMobileSDK-Templates> live here; from the public repo they are installable via:

```bash
npx skills add forcedotcom/SalesforceMobileSDK-Templates
```

## Available Skills

| Skill | Description |
|---|---|
| [`ios-mobile-sdk/`](./ios-mobile-sdk/) | Integrate the Mobile SDK into iOS Swift apps: create a new app, add SDK auth, SmartStore, MobileSync, biometric auth (Face ID / Touch ID), DPoP refresh-token migration. Upgrade an existing app 12.x → 13.2.1 → 14.0. |
| [`android-mobile-sdk/`](./android-mobile-sdk/) | Integrate the Mobile SDK into Android Kotlin apps: create a new app, add SDK auth, SmartStore, MobileSync, biometric auth (fingerprint / face / iris), DPoP refresh-token migration for existing users. Upgrade an existing app 12.x → 13.2.1 → 14.0. |

## Skill Layout

Each skill follows the same shape:

```
<skill-name>/
├── SKILL.md                       # Thin router: scenarios, detection rules, invariants
└── references/
    ├── create-new-app.md          # Bootstrap a project from scratch
    ├── add-mobile-sdk.md          # Wire OAuth login into an existing project
    ├── add-biometric-auth.md      # Add biometric session locking
    ├── add-smartstore.md          # Add encrypted local DB
    ├── add-mobilesync.md          # Add cloud sync on top of SmartStore
    ├── api-reference.md           # Class/symbol map
    ├── troubleshooting.md         # Symptom → cause → fix table
    ├── upgrade-<from>-to-<to>.md  # Upgrade an existing app one major SDK version
    └── upgrade-<from>-to-<to>-*.md  # Per-upgrade API changes + troubleshooting
```

`SKILL.md` is the entry point an agent loads. Each scenario file is self-contained — the agent reads exactly one reference per task.

## Testing a Consumer Skill

Skills must build a working app end-to-end before merging. The evaluation harness runs in the source skills repository and is not included in this public distribution. It exercises the agent path that consumes these skills and checks that the generated project builds.

Use the source repository's evaluation documentation for setup, environment configuration, per-domain commands, and how to add new domains.
