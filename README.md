# Premium Bubble Pop — Android source project

A native Android Java starter project for a portrait bubble shooter.

## Build
1. Open this folder in Android Studio.
2. Let Gradle sync (Android Gradle Plugin 8.7.3; JDK 17).
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. Install the generated APK on your Android phone.

Minimum Android: 6.0 (API 23). Target SDK: 35.

## Controls
Tap the playfield to aim and shoot. Tap the overlay to restart after game over.
The top-right header area can be tapped to pause.

## Note
This is a first playable prototype. It includes a custom Canvas interface, colored bubbles,
matching groups, score, levels, next bubble, and pause/restart. Further polishing can add
true trajectory collision physics, persistent high scores, sound assets, and refined level balancing.

## Build APK automatically with GitHub Actions
1. Upload the complete project contents (including the hidden `.github` folder) to a GitHub repository.
2. Push to the `main` or `master` branch, or open the **Actions** tab and run **Build Android APK** using **Run workflow**.
3. Open the completed workflow run and download the `Bubble-Pop-debug-apk` artifact.
4. Extract the downloaded artifact ZIP to get `app-debug.apk`.

This workflow creates a debug APK for testing. It is not a signed Play Store release APK.
