# iOS 7 Emulator as an Android app

A thin WebView shell (`MainActivity.java`) that serves the emulator page (`app/src/main/assets/index.html`) from inside the app on a local https address, so the Camera, storage and location features work normally.

## Get the .apk without a computer (GitHub Actions)
1. Create a new GitHub repo and upload everything in this folder (keep `.github/workflows/build-apk.yml`).
2. Open the repo's **Actions** tab, choose **Build APK**, tap **Run workflow**.
3. When it finishes, open the run and download the **iOS7Emulator-apk** artifact. Unzip it to get `app-debug.apk`.

## Build it locally
Open the folder in Android Studio and run **Build > Build APK(s)**, or run `gradle assembleDebug` (Gradle 8.7, JDK 17, Android SDK 34). The file is `app/build/outputs/apk/debug/app-debug.apk`.

## Install it
Copy the .apk to your phone, open it, and allow "Install unknown apps" for your file manager or browser when asked. It is signed with Android's debug key, which is fine for installing on your own devices (not for the Play Store).

## Updating the emulator
Replace `app/src/main/assets/index.html` with a new version of the page and rebuild.

## Note
Written without access to the Android SDK, so it has not been built or run on a device.
