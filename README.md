# Gym Tracker — Android APK

Gym Tracker app (Arabic RTL, English toggle) wrapped with Capacitor so it installs as a
real Android app. The web app lives in `www/` (single self-contained page, all 73
exercise photos embedded) and is bundled into the APK — it works fully offline.
All data (workouts, weights, steps, body weight, days, routines, language) is saved
in localStorage on the device.

- Package id: `com.mostafa231s.gymtracker`
- App name: Gym Tracker
- Version: 1.0.0

## Build

Pushing to `main` triggers the GitHub Actions workflow
(`.github/workflows/build-apk.yml`), which builds the debug APK and publishes
it to the `v1.0.0` GitHub Release. Download the `.apk` from the Release and
install it on an Android phone (allow install from unknown sources when asked).

## Local build (needs Android SDK)

```sh
npm ci
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
