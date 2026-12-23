# TEKKEN Mobile 1.5 — Unlimited offline APK with Android 14–16 compatibility fixes

Download the APK from the [v1.5-a16fix release](../../releases/tag/v1.5-a16fix).

Unofficial compatibility rebuild of the TEKKEN Mobile 1.5 **Unlimited** offline-patched APK (original offline patch by GooglyBlox / notaspider archive). Built for 32-bit-capable Android devices on Android 14–16 (target: Galaxy A16 5G / Exynos 1330).

- Source: https://archive.notaspider.dev/details/tekken-mobile-offline
- Package `eu.bandainamcoent.tekkenmobile`, version 1.5 (498080), minSdk 21, targetSdk 28
- Engine: Unity 2017.4.1f1 (Mono backend), `armeabi-v7a` only
- Output: `TekkenMobile-1.5-unlimited-a16fix.apk` — 953,221,329 bytes
- SHA-256: `94e0cb95776cbf72a446fa13d8ac9f42bc8f35f1241e5508ff25e62fc0d6a366`

## Changes vs. the original offline APK
- Manifest: added `android:allowNativeHeapPointerTagging="false"`, `android:memtagMode="off"`, `android:gwpAsanMode="never"`; kept `usesCleartextTraffic="true"` + cleartext `networkSecurityConfig`.
- `bitter.jnibridge.JNIBridge$a` (`classes.dex`): `JNIBridge->invoke` wrapped with `unityfix_invoke` (`NoSuchMethodError` handler + Android 16 `onServiceConnected` 3-arg → 2-arg fallback).
- `com.google.android.gms.common.internal.BaseGmsClient$zza` (`classes2.dex`): fatal `DEVELOPER_ERROR` throw replaced with `return-void`.
- No native-lib changes (32-bit APK; arm64 `libunity.so` allocator patch not applicable).
- Only `AndroidManifest.xml`, `classes.dex`, `classes2.dex` replaced in the original offline APK; all assets/libs byte-identical; re-signed (v1/v2/v3, debug key) and zip-aligned.

See [ANALYSIS.md](ANALYSIS.md) in the release assets for full analysis and verification details.

## Install
1. Uninstall any existing TEKKEN Mobile install (signature differs).
2. Disable Samsung Auto Blocker if needed.
3. Install the APK (OBB/game data is bundled; no separate OBB needed).
4. Requires a 32-bit-capable phone (`armeabi-v7a`), Android 5.0+. Not for 64-bit-only phones.

## Checksums
- Original Unlimited offline APK: `f17674277c6d8513b3045abb878d3aef5d64fb0306642b1d8cb6f6a1a4b2380c`
- This build: `94e0cb95776cbf72a446fa13d8ac9f42bc8f35f1241e5508ff25e62fc0d6a366`

## Notes
- Not tested on physical hardware by the builder. If it crashes, capture `adb logcat -b crash -d`.
- Original game © BANDAI NAMCO Entertainment Inc.; offline patch by GooglyBlox. Preservation build only.
