# Snap Shack Photo Booth (PWA)

A fun, modern browser-based photo booth with filters, effects, and instant captures.

**Now a Progressive Web App.**

## Quick Start

1. Simply click on the link below
2. enjoy our own photobooth!!

The app will open in standalone mode (no browser bar).

Link for the photobooth:- https://notspydrr.github.io/snap-shack-photo-booth/?v=20261024-unmirror-2

## Android app

The `android/` folder contains an Android WebView wrapper that packages the photo booth for offline use. It asks Android for camera permission and saves photos to the device.

Open `android/` in Android Studio and build the debug APK, or run `android/gradlew.bat assembleDebug` after installing Android SDK platform 35 and build tools 36.0.0. The APK is created at `android/app/build/outputs/apk/debug/app-debug.apk`.

This local checkout also includes `snap-shack-photo-booth-debug.apk`, a debug-signed APK for direct testing.
