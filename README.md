# TITANIUM — Android Java/XML starter

## Build with GitHub Actions
1. Upload the contents of this folder to a GitHub repository (keep folder structure).
2. Open **Actions** → **Build TITANIUM APK** → **Run workflow**.
3. Open the completed run and download **TITANIUM-debug-apk** from Artifacts.

## Build locally
Open this folder in Android Studio (JDK 17, Android SDK 35), then run `assembleDebug`.

## Important implementation status
This is a working project foundation, not a finished implementation of every requested feature:
- Included: Java + XML Android project, dark dashboard, first-run 6-digit PIN flow, local study journal entries, Usage Access settings/report (last 24 hours), private-file import to app storage, package-install broadcast timestamp storage, basic notification receiver.
- Not complete: app selection/block enforcement, full daily/weekly/monthly/yearly analytics, repeating reminder scheduling, internal PDF/image viewer and folder manager, PDF export, secure PIN key derivation/biometric hardening.
- PIN hashing here is a basic SHA-256 starter and is not production-grade. Do not use it to protect sensitive files.
- Android reports app foreground time only after Usage Access is granted. It cannot reliably identify exact pages, videos, reels or in-app actions.
- Package install events can record package/time, but Android may restrict visibility and installer-source details.
- Accessibility is optional and user-enabled in Android Settings. This starter service does not collect screen content or enforce blocking.

All data is stored locally. Uninstalling the app removes its private app data. Export/backup is not implemented yet.
