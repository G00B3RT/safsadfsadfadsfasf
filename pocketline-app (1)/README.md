# Pocketline: Windows .exe and Android .apk

The player itself is `www/index.html`. Everything else just wraps it.

## Easiest way: let GitHub build both (no installs)
1. Create a free GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Open the repo's **Actions** tab. The "Build Pocketline" workflow runs on its own (or press "Run workflow").
3. When it finishes (about 5 to 10 minutes), open the run and download:
   - **Pocketline-windows**: `Pocketline-1.1.0-win.exe` (portable) and an installer
   - **Pocketline-android**: `app-debug.apk`
4. Android: copy the APK to your phone, open it, and allow "install unknown apps" when asked.

## Build on your own machine instead
Windows .exe (needs Node 20+):
    npm install
    npm run dist:win        # output in dist/

Test the desktop app without packaging:
    npm start

Android .apk (needs Node 20, JDK 17, Android SDK / Android Studio):
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
    # APK: android/app/build/outputs/apk/debug/app-debug.apk

## Notes
- The APK is a debug build signed with a debug key. That is fine for installing on your own phone.
  For the Play Store you need a release build signed with your own key.
- Windows may show a SmartScreen warning for an unsigned .exe. Choose "More info", then "Run anyway".
