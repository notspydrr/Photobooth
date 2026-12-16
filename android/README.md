# Snap Shack Photo Booth for Android

This Android wrapper packages the existing photo booth page as a local WebView app. It includes the page in the APK, requests camera permission when needed, and saves captured photos to `Pictures/Snap Shack` on Android 10 and newer.

## Build

Open this `android` folder in Android Studio and build the `app` debug variant, or run `gradlew.bat assembleDebug`. The Android SDK platform 35 and build tools 36.0.0 are required.

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. It is signed with Android's debug key and is suitable for direct testing, not Play Store publication.
