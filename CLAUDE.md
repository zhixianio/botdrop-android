# Claude Code Development Guide

This file contains project-specific context for AI assistants working on this codebase.

## Local Development Environment

### Java/JDK Configuration

**This machine uses Homebrew-installed OpenJDK 17:**
```bash
# Java location
JAVA_HOME=/opt/homebrew/opt/openjdk@17
PATH="$JAVA_HOME/bin:$PATH"

# Version
OpenJDK 17.0.18

# Installation path
/opt/homebrew/opt/openjdk@17 -> /opt/homebrew/Cellar/openjdk@17/17.0.18
```

**For Gradle builds, set environment:**
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export PATH="$JAVA_HOME/bin:$PATH"
```

**Verify Java:**
```bash
$JAVA_HOME/bin/java -version
# Should output: openjdk version "17.0.18"
```

### Building the Project

**Debug APK:**
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
./gradlew clean assembleDebug

# Output: app/build/outputs/apk/debug/botdrop-app_<variant>-debug_arm64-v8a.apk
```

**Offline OpenClaw bundle:** Without `BOTDROP_OPENCLAW_BUNDLE_TGZ` (and `BOTDROP_QQBOT_PLUGIN_DIR`), the build still succeeds but skips the offline OpenClaw/QQ plugin assets that the app's offline setup relies on. See `README.md` → "Build from Source" for preparing them with `scripts/build-openclaw-bundle.sh` and `scripts/build-qqbot-plugin-bundle.sh`.

**Run tests:**
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
./gradlew :app:testDebugUnitTest
```

**Clean build:**
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
./gradlew clean
```

## Project Structure

- **Android App:** `app/` - Main BotDrop Android application
- **Termux Core:** `termux-shared/`, `terminal-*` - Forked from Termux
- **Version API:** `worker/` - Cloudflare Worker for version checking
- **Documentation:** `docs/` - Design docs, plans, troubleshooting guides
- **Bootstrap:** Downloaded from `zhixianio/botdrop-packages` during build

## Key Commands

```bash
# Build debug APK
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew assembleDebug

# Build release APK (requires signing keys)
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew assembleRelease

# Install on connected device
JAVA_HOME=/opt/homebrew/opt/openjdk@17 ./gradlew installDebug

# View logs from device
adb logcat | grep -E "BotDrop|Termux"
```

## Bootstrap Management

**Current strategy:** Download `bootstrap-aarch64.zip` from the `bootstrap-latest` release tag of botdrop-packages (`/releases/download/bootstrap-latest/`, see `downloadBootstrap` in `app/build.gradle`)

- The `bootstrap-latest` release should always hold a stable, tested bootstrap
- To rollback: Replace the assets on the `bootstrap-latest` release in GitHub, no code changes needed
- The download is skipped if the zip already exists (e.g. pre-fetched by CI)
- See `docs/troubleshooting/2026-02-09-slim-bootstrap-ssl-issue.md` for details

## Common Issues

### "Unable to locate a Java Runtime"

**Solution:** Set `JAVA_HOME` before running Gradle:
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export PATH="$JAVA_HOME/bin:$PATH"
```

Or add to your shell profile (`~/.zshrc` or `~/.bashrc`):
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@17
export PATH="$JAVA_HOME/bin:$PATH"
```

### Bootstrap SSL Certificate Issues

See: `docs/troubleshooting/2026-02-09-slim-bootstrap-ssl-issue.md`

**TL;DR:** Slim bootstraps may break Node.js fetch. Always test HTTPS requests after bootstrap changes.

### Telegram Bot Not Working - "fetch failed" Errors

See: `docs/troubleshooting/2026-02-09-telegram-fetch-ipv6-issue.md`

**TL;DR:** OpenClaw defaults `autoSelectFamily=false` for Node.js 22+, causing IPv6 connection failures. Fix by adding to `~/.openclaw/openclaw.json`:

```json
"channels": {
  "telegram": {
    "network": { "autoSelectFamily": true },
    ...
  }
}
```

## Related Documentation

- `CONTRIBUTING.md` - Contribution guidelines
- `README.md` - Project overview
- `docs/design.md` - Architecture design (Chinese)
- `docs/troubleshooting/` - Troubleshooting guides

---

_Last updated: 2026-12-14_
