# My Keyboard — slim personal fork

Personal fork (GPL-3.0), trimmed for a single device (Redmi Note 3 Pro, Android 11, arm64-v8a). Based on the AOSP LatinIME lineage under GPL-3.0; see LICENSE.

- Languages: Ukrainian (main_uk.dict), Russian, English (US) — multilingual suggestions on
- Only arm64-v8a native code; locale filter: en, uk, ru (APK ~9 MB vs 21.4 MB upstream)
- Ukrainian layout emits the typographic apostrophe ’ (U+2019); dictionary lookup normalizes it
- No READ_CONTACTS permission
- Dictionaries: Helium314/aosp-dictionaries (GPL-3.0)
- Build: JDK 21, `.\gradlew.bat assembleRelease`. Release signing is configured via local `~/.gradle/gradle.properties` (`signingStoreFile`/`signingStorePassword`/`signingKeyAlias`/`signingKeyPassword`, keystore kept outside the repo); without those properties the release build is unsigned.
