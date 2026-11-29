# Android compatibility audit — HomeServices customer app

Package `com.akansho.customer`. Audit date 29 Nov 2026. This build was not uploaded to Google Play.

## Current build (16 KB launch passes)

React Native is **0.77.3** (React 18.3.1). That is the first stable line whose published Hermes and React Android binaries are aligned for 16 KB pages. The app stays on the old architecture (`newArchEnabled` false). Gradle is 8.10.2. The React Native plugin catalog supplies Android Gradle Plugin 8.7.2 and Kotlin 2.0.21. NDK for locally compiled code is 27.1.12297006. `minSdk` 24, `compileSdk` and `targetSdk` 36.

Native libraries that no longer compiled against 0.77 were moved to versions that do, and that keep the Android 11 `removeLast` fix:

- `react-native-screens` 4.10.0. Its `ScreenStack` already uses `removeAt(lastIndex)` instead of `ArrayList.removeLast()`.
- `react-native-safe-area-context` 5.1.0
- `react-native-svg` 15.11.2
- `@react-native-community/cli` 15.0.1, required by the 0.77 release bundle task

| Check | Result |
|---|---|
| versionName / versionCode | 1.0.11 / 14 |
| ELF alignment | Pass. Every arm64-v8a and x86_64 `.so` in the release APK has `PT_LOAD` alignment of at least 16384. 20 libraries, 0 failures. |
| Zip alignment | Pass. `zipalign -c -P 16 -v 4` on the release APK. |
| 16 KB launch | Pass. Emulator `Medium_Phone_API_36.1`, API 36, `getconf PAGE_SIZE` 16384. `pageSizeCompat=0`. Two cold starts left `com.akansho.customer` running. Logcat showed `Running "HomeServices"`. No `FATAL`, `InflateException`, or `removeLast`. |
| Android 11 | Pass. Emulator `Api30_compat`, SDK 30, `PAGE_SIZE` 4096. Two cold starts stayed up. JavaScript started. No splash `InflateException` and no `removeLast`. |
| Uploaded | No |

Sections below record the earlier React Native 0.73.2 investigation. The release table in section G describes that earlier build. This section is the one to ship.

## A. Original findings

Play Console, production release 1.0.8 (version code 11), reported:

- One user-perceived crash.
- 16 KB page-size warnings for native libraries.
- Android 15 edge-to-edge warning.
- Deprecated window APIs.
- An R8 / Android Gradle Plugin recommendation (AGP 9).

Crash:

```
java.lang.RuntimeException
Caused by: androidx.fragment.app.Fragment$InstantiationException
Caused by: java.lang.IllegalStateException: Screen fragments should never be restored.
  at com.swmansion.rnscreens.ScreenFragment.<init>
  at com.swmansion.rnscreens.ScreenStackFragment.<init>
  at com.homeservices.customer.MainActivity.onCreate
```

Play named these unaligned libraries:

| Library | ABIs Play listed | Source found in this repo |
|---|---|---|
| `libconceal.so` | arm64-v8a | `react-native-keychain` 8.2.0 → `com.facebook.conceal:conceal:1.1.3` |
| `libjniPdfium.so` | arm64-v8a, x86_64 | `react-native-pdf` 6.7.3 → `com.github.TalbotGooday:AndroidPdfViewer:3.1.0-beta.3` |
| `libmodpdfium.so` | arm64-v8a | same Pdfium package |
| `libmodpng.so` | arm64-v8a | same Pdfium package |

Versions before this work:

| Item | Version |
|---|---|
| React Native | 0.73.2 |
| React | 18.2.0 |
| react-native-screens | 3.35.0 (installed) |
| React Navigation | native 6.1.9, native-stack 6.9.17, bottom-tabs 6.5.11 |
| Android Gradle Plugin | 8.1.1 |
| Gradle | 8.3 |
| NDK | 25.1.8937393 |
| Kotlin | 1.8.0 |
| minSdk / targetSdk in the repo | 24 / 36 |
| Play's reported targetSdk for 1.0.8 | 35 |
| Local version before this change | versionName 1.0.9, versionCode 12 |
| R8 | already on (`minifyEnabled true`, `proguard-android-optimize.txt`) |

`RNScreensFragmentFactory` does not exist in react-native-screens 3.35.0. `ScreenFragment`'s empty constructor throws the exception above. The installed activity called `super.onCreate(savedInstanceState)`, so after process death Android restored the old screen fragments and the app died in `onCreate`.

## B. Root cause

**Startup crash.** `MainActivity.onCreate` forwarded the saved bundle into `ReactActivity`. FragmentManager then rebuilt `ScreenFragment` / `ScreenStackFragment` with the empty constructor, which 3.35.0 uses only to reject restoration. Splash setup, the launch `Intent`, and deep links do not live in that bundle. Nothing in this activity reads `savedInstanceState` for its own state.

**Play-listed native libraries.** Conceal is loaded because keychain 8.2.0 always constructs `CipherStorageFacebookConceal`, even though this app stores biometric credentials with `STORAGE_TYPE.RSA`. Pdfium is packaged because `react-native-pdf` is autolinked. No screen in `src/` imports `react-native-pdf` or `react-native-html-to-pdf`. Those packages are not a customer document viewer. `react-native-html-to-pdf` 0.12.0 also set library `abiFilters` to only `armeabi-v7a` and `x86`.

**The rest of the 16 KB failure.** Every React Native 0.73.2 prebuilt `.so` (Hermes, Fabric, Yoga, Fresco, libc++_shared, and the rest) has ELF `PT_LOAD` alignment 4096. They come from the published `react-android` / `hermes-android` AARs. Changing the NDK or adding `-Wl,-z,max-page-size=16384` does not relink those binaries. NDK r28 is not installed on this machine (newest local NDK is 27.1). Google Play's 16 KB rule needs the ELF alignment, not only zip alignment.

**Install filtering.** `ACCESS_FINE_LOCATION` implies `android.hardware.location` and `android.hardware.location.gps` as required. `CAMERA` implies autofocus. `@react-native-community/netinfo` adds `ACCESS_WIFI_STATE`, which implies `android.hardware.wifi`. Play then hides the app from devices that lack GPS, a camera, or Wi-Fi even though the customer can type an address and use mobile data. Camera and fingerprint were already `required="false"`.

**Edge-to-edge and deprecated APIs.** targetSdk 35+ forces edge-to-edge. The app did not call `WindowCompat.setDecorFitsSystemWindows(window, false)`. Deprecated `Window.setStatusBarColor` / `setNavigationBarColor` calls are inside:

- `com.facebook.react.modules.statusbar.StatusBarModule` (React Native 0.73.2)
- `com.swmansion.rnscreens.ScreenWindowTraits` (`window.navigationBarColor`)
- Material datepicker, pulled in by `@react-native-community/datetimepicker` 7.6.2 (Play's obfuscated `com.google.android.material.datepicker`)

There is no app-owned copy of those methods. R8 keeps them because the modules are registered.

**R8 / AGP 9.** Release shrinking was already enabled and the release build still succeeds. AGP 9 needs Gradle 9 and a React Native Gradle plugin newer than the 0.73.4 plugin in this app. That plugin is compiled with `allWarningsAsErrors` and language API 1.5. AGP 8.5.2 is the upgrade that still builds and that turns on 16 KB zip alignment.

## C. Implemented fixes

- `MainActivity.onCreate` now calls `super.onCreate(null)` after `installSplashScreen()`. Splash, the native poster, Fabric flag, and deep-link `Intent` are unchanged. On API 35+ the window opts into edge-to-edge and the content view is padded by the IME inset so the keyboard can move the form. System-bar padding stays with the existing `SafeAreaView` / tab-bar inset code. `values-v35/styles.xml` makes the status and navigation bars transparent and sets the cutout mode to `shortEdges`.
- Keychain no longer depends on Conceal and no longer registers `CipherStorageFacebookConceal`. RSA and AES keystore storage stay. Patch: `patches/react-native-keychain+8.2.0.patch` (applied by `postinstall`).
- Removed unused `react-native-pdf` and `react-native-html-to-pdf`. Confirmed absent from the release APK: `libconceal.so`, `libjniPdfium.so`, `libmodpdfium.so`, `libmodpng.so`.
- AGP 8.1.1 → 8.5.2, Gradle 8.3 → 8.7, Kotlin 1.8.0 → 1.8.22. The React Native Gradle plugin's catalog is patched to AGP 8.5.2 (`patches/@react-native+gradle-plugin+0.73.4.patch`). `jniLibs.useLegacyPackaging` stays false. NDK for locally compiled code is 27.1.12297006. That does not rebuild the React Native AARs.
- Manifest marks location, GPS, network location, camera autofocus, telephony, microphone, Bluetooth, NFC, and Wi-Fi as `android:required="false"`.
- `AuthHandoffScreen` imported `Linking`. A release deep link crashed with `ReferenceError: Property 'Linking' doesn't exist` before this import. The handoff screen is the deep-link destination.
- versionName **1.0.10**, versionCode **13**. `applicationId` remains `com.akansho.customer`. Signing config was not changed.

Not changed, and why:

- React Native was not upgraded. 0.77+ is the release line that ships 16 KB ELF binaries. That is a framework upgrade, not a local relink, and it was not done in this pass.
- AGP was not moved to 9.
- Deprecated window calls inside React Native, react-native-screens, and Material were not edited in `node_modules`. A patch would be overwritten by those libraries' own updates and would not match the versions Play decompiled.
- minSdk stays 24. React Native 0.73 can go down to 23, but lowering it was not verified against Firebase 18 and the current native modules. Android 7.0+ is still the supported floor.

## D. Device compatibility

| Check | Result |
|---|---|
| Minimum Android | API 24 (Android 7.0). Android 6 and older are excluded. |
| ABIs in the release | `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` (59 libraries each) |
| Hardware marked optional | camera, autofocus, fingerprint, location, GPS, network location, microphone, telephony, Bluetooth, NFC, Wi-Fi |
| Still required | `android.hardware.faketouch` (normal touch / mouse devices) |
| 16 KB devices | Not compatible yet. See section E and the 16 KB test. |
| Country, rollout %, Play device catalog | Not visible from the repo. Check the Device catalog in Play Console after upload. |

`aapt dump badging` on the release APK confirms every feature above except faketouch is `uses-feature-not-required`.

## E. Native library verification

ELF `PT_LOAD` alignment was read from the release APK and the AAB. Zip alignment of the universal release APK was checked with build-tools 36.1.0 `zipalign -c -P 16 -v 4` (verification successful). `bundletool dump config` on the AAB reports:

```
uncompressNativeLibraries.alignment = PAGE_ALIGNMENT_16K
```

Zip alignment is 16 KB. ELF alignment is 4096 for every library that is still packaged. That is a failed 16 KB check. The four libraries Play named are not in this build.

The same ELF and zip result applies to all four ABIs. 236 copies (59 × 4) were measured.

| Library | Architecture | ELF alignment | ZIP alignment | Result |
|---|---|---|---|---|
| `libc++_shared.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libfabricjni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libfb.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libfbjni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libfolly_runtime.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libglog.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libglog_init.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libhermes.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libhermes_executor.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libhermesinstancejni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libimagepipeline.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libjscinstance.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libjserrorhandler.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libjsi.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libjsijniprofiler.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libjsinspector.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `liblogger.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libmapbufferjni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libnative-filters.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libnative-imagetranscoder.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_codegen_rncore.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_config.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_debug.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_nativemodule_core.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_newarchdefaults.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_animations.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_attributedstring.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_componentregistry.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_core.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_debug.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_graphics.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_imagemanager.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_leakchecker.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_mapbuffer.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_mounting.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_runtimescheduler.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_scheduler.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_telemetry.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_templateprocessor.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_textlayoutmanager.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_render_uimanager.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreact_utils.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreactnativeblob.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreactnativejni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libreactperfloggerjni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librninstance.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_image.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_legacyviewmanagerinterop.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_native.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_root.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_scrollview.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_text.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_textinput.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_unimplementedview.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `librrc_view.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libruntimeexecutor.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libturbomodulejsijni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libuimanagerjni.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |
| `libyoga.so` | arm64-v8a, armeabi-v7a, x86, x86_64 | 4096 | 16384 (APK) | ELF fail |


## F. Testing

| Check | What ran | Result |
|---|---|---|
| Biometric unit tests | `jest src/services/__tests__/biometricAuth.test.ts` | 9 passed. These mock keychain; they do not load Conceal. |
| Release build with R8 | `bundleRelease` and `assembleRelease` | Success. `mapping.txt` was produced. |
| 4 KB device | Emulator `Medium_Tablet`, API 35, `getconf PAGE_SIZE` = 4096, arm64 | Release APK installed. Cold start left `com.akansho.customer` running. No `Screen fragments should never be restored`. |
| Android 11 | Emulator `Api30_compat`, SDK 30, `PAGE_SIZE` 4096 | Rebuilt release cold-started and the process stayed up. No `InflateException`. The first build died in `ScreenStack.drawChild` on `ArrayList.removeLast`; that call is now `removeAt(lastIndex)`. |
| Deep link | `akansho://auth/handoff?code=test` on that emulator, after the Linking import | Process stayed up. No `AndroidRuntime` crash. |
| Process death | `am kill` did not stop the process. `kill -9` is not permitted on the Play image. The release app is not debuggable. | Not reproduced on device. The crash site is the fragment restore that `super.onCreate(null)` skips; cold start no longer goes through that path. |
| 16 KB device | Emulator `Medium_Phone_API_36.1`, image `google_apis_playstore_ps16k`, API 36, `PAGE_SIZE` = 16384 | APK installed. Package Manager set `pageSizeCompat=4`. `am start` returned result -92 and the process never started. |
| Rotation, camera return, maps, payments, FCM, login OTP | Not run | No physical device was attached. These need a signed-in session and a device. |
| iOS | Not in scope | |

## G. Release details

| Item | Value |
|---|---|
| versionName | 1.0.10 |
| versionCode | 13 |
| applicationId | `com.akansho.customer` |
| AAB | `HomeServices/android/app/build/outputs/bundle/release/app-release.aab` |
| APK | `HomeServices/android/app/build/outputs/apk/release/app-release.apk` |
| R8 mapping | `HomeServices/android/app/build/outputs/mapping/release/mapping.txt` |
| Zip alignment | Pass (`PAGE_ALIGNMENT_16K`, zipalign -P 16) |
| ELF alignment | Fail. React Native 0.73.2 libraries are 4096. |
| 16 KB launch | Fail. Package installed, `pageSizeCompat=4`, app left disabled. |
| Android 11 launch | Pass after the screens `removeLast` patch. Process stayed up. |
| 4 KB launch | Pass for cold start on API 35. |
| Uploaded | No |

The table above is the React Native 0.73.2 build (1.0.10 / 13). It is not the build to ship. The 16 KB launch is fixed on 1.0.11 / 14, recorded at the top of this file.
