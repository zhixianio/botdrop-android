# Firebase Crashlytics & Analytics

This project supports Firebase Crashlytics (release crash reporting) and Firebase Analytics (setup-funnel and UI usage events) with open-source-safe defaults.

## Setup

1. Create a Firebase Android app for package `app.botdrop`.
2. Download `google-services.json` from Firebase.
3. Place it at `app/google-services.json` (do not commit this file).
4. Build as usual:

```bash
./gradlew assembleDebug
./gradlew assembleRelease
```

If `app/google-services.json` is missing, the Firebase Gradle plugins are not applied and app builds continue without Firebase integration.

## Collection behavior

Crashlytics and Analytics share the same defaults:

- Debug builds default to `disabled`.
- Release builds default to `enabled`.
- Runtime toggles are available in:
  - `Settings -> BotDrop -> Debugging -> Firebase Crashlytics`
  - `Settings -> BotDrop -> Debugging -> Firebase Analytics`

## Privacy notes

- Firebase Crashlytics and Firebase Analytics SDKs are integrated.
- Analytics events and their allowed parameters are listed in [analytics/2026-03-12-botdrop-ga4-events.md](analytics/2026-03-12-botdrop-ga4-events.md). Event parameters are limited to low-cardinality values (such as `step`, `platform`, `provider`, `reason`).
- No user IDs, emails, API keys, bot tokens, or other custom PII fields are set by app code.
- You are responsible for updating your app privacy policy and store disclosures before distribution.

## Mapping files

When Firebase is configured (`app/google-services.json` exists), release builds enable Crashlytics mapping file upload for deobfuscated stack traces.
