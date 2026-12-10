# Kagaz – Android app (WebView wrapper)

The whole app lives in `app/src/main/assets/index.html`. Replace that file any time and rebuild.

## Option A – Android Studio (easiest)
1. Install Android Studio. File > Open > select this folder. Wait for Gradle sync.
2. Build > Build APK(s). Output: `app/build/outputs/apk/debug/app-debug.apk`.
3. Copy the APK to your phone and install (allow "install unknown apps").

## Option B – No install, build online (GitHub Actions)
1. Create a new GitHub repo and upload everything in this folder (including the hidden `.github` folder).
2. Open the Actions tab > "Build APK" > Run workflow (it also runs on every push).
3. When finished, download the `Kagaz-apk` artifact, unzip, install `app-debug.apk`.
