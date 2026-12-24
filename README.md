# Avenza AI

Avenza is a general-purpose AI assistant delivered as a Progressive Web App. The existing app includes multiple assistant modes, an illustrated animated avatar, voice features, and a privacy page.

## Web app and AI requests

The PWA is deployed to GitHub Pages at <https://avenza0.github.io/Avenza-/>. Its static app shell can be cached for offline access, but live AI requests require internet access and a GitHub token configured by the user. The browser sends those requests directly to GitHub Models; Avenza does not operate an AI server.

## Android testing build

`android/` is a native WebView wrapper for the same GitHub Pages app. It uses the package ID `com.avenza.ai` for release builds and `com.avenza.ai.debug` for debug builds. The wrapper requires internet access to load the app and use live AI features.

The reproducible GitHub Actions workflow is `.github/workflows/android-debug-apk.yml`. It builds `:app:assembleDebug`, checks the APK package ID, and uploads an artifact named `avenza-ai-android-debug` when the workflow runs. The artifact is available from that workflow run; it is not present in the repository beforehand.

To build locally, install JDK 17 and Android SDK platform 35/build-tools 35.0.0, then run:

```sh
cd android
./gradlew :app:assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`. This debug build is for testing, not a Play Store release. Before any store release, the owner must confirm that `com.avenza.ai` is the permanent app ID and configure release signing and Play Console access.
