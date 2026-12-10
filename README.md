# Kraft-Brooke (Android)

A WebView app that bundles the Kraft-Brooke lessons page (`app/src/main/assets/index.html`).
It needs no internet and no extra libraries.

## No computer setup: build the APK on GitHub

1. Create a free GitHub account and a new empty repository.
2. Upload every file in this folder to it, including the hidden `.github` folder.
3. Open the repository's Actions tab and wait for "Build Kraft-Brooke APK" to finish (about 3 to 5 minutes). If it did not start, choose the workflow and press Run workflow.
4. Open the finished run and download `Kraft-Brooke-APK`. Unzip it to get `app-debug.apk`.
5. Open the APK on your phone and allow "Install unknown apps" when asked.

## Build the APK with Android Studio

1. Install Android Studio (https://developer.android.com/studio).
2. Choose File > Open and pick this `KraftBrooke` folder. If Android Studio asks about Gradle, accept its suggested version (8.7 or newer). Let the sync finish.
3. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Click "locate" in the popup. The file is `app/build/outputs/apk/debug/app-debug.apk`.
5. Copy it to your phone, open it, and allow "Install unknown apps" for your file manager or browser when asked.

## Or from a terminal

With the Android SDK installed (set `ANDROID_HOME`), JDK 17 and Gradle 8.7 or newer:

    gradle assembleDebug

## Changing the lessons

Edit the `CRAFTS` list near the bottom of `app/src/main/assets/index.html`, then rebuild.
