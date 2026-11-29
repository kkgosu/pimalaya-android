---
cairn: log
id: ide-library-source-verification
date: 2026-11-29
capabilities:
  - development
---

# Trust IDE-only library source and javadoc jars in dependency verification

Android Studio Gradle Sync requests `-sources.jar` and `-javadoc.jar` archives across buildscript and app configurations (including `debugAndroidTestCompileClasspath`). Pinning every IDE source archive individually caused repeated sync failures as Studio resolved each new configuration.

Gradle's `verification-metadata.xml` now trusts `.*-sources\.jar` and `.*-javadoc\.jar` under `<trusted-artifacts>`, while keeping strict SHA-256 verification enabled for all executable jars, AARs, POMs, Gradle module metadata, Windows AAPT2 and `gradle-8.13-src.zip`.

Validation: `:app:compileDebugAndroidTestJavaWithJavac` and `:app:assembleDebug` passed with the updated verification metadata. The development specification and CHANGELOG.md record the rule.
