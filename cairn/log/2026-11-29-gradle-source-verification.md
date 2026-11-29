---
cairn: log
id: gradle-source-verification
date: 2026-11-29
capabilities:
  - development
---

# Verify the Gradle source archive requested by Android Studio

Android Studio's Gradle source download failed dependency verification because `gradle:gradle:8.13` / `gradle-8.13-src.zip` had no checksum entry. The metadata now pins that artifact to SHA-256 `21414d6e543139c962ea95a4c61a585eb77b7a8fd45aa16f281234ae4b02c661`.

The cached archive's digest matches the checksum published at `https://services.gradle.org/distributions/gradle-8.13-src.zip.sha256`. The fix adds only this artifact's checksum; dependency verification and existing entries remain unchanged.

Validation: `gw ./android/gradlew.bat -p android :app:assembleDebug --console=plain` passed. Android Studio Sync was not retriggered. The development specification and CHANGELOG.md record the fix.
