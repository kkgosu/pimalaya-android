---
cairn: log
change: windows-aapt2-verification
landed: 2026-11-29
---

# Verify the Windows AAPT2 artifact

After merging upstream master through 82011a62, the Windows debug build failed because Gradle's verification metadata covered Linux AAPT2 but not `aapt2-8.13.2-14304508-windows.jar`. The failure was a missing checksum, not a mismatched one.

The metadata now pins that Windows artifact to SHA-256 `5dc730c3dc454b76d779a46036c06fd9c874039a31e22214434ecdbe64c3300a`. The cached artifact and a fresh HTTPS download from `https://dl.google.com/dl/android/maven2/com/android/tools/build/aapt2/8.13.2-14304508/aapt2-8.13.2-14304508-windows.jar` produced the same digest. Existing checksums and dependency verification remain enabled. This is a trivial platform metadata fix, with no separate proposal.

Validation: `gw ./android/gradlew.bat -p android :app:assembleDebug --console=plain` passed in 12 seconds on the second attempt. The first attempt compiled the native bridge but failed resource processing on the missing checksum. Unit tests remain unverified because the Nix-provided host SQLite environment is unavailable.

Capabilities moved: development. CHANGELOG.md records the Windows build fix.
