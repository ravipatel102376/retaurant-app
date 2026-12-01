# Launch Planner: Android + iOS app (Capacitor)

The app is your planner (www/index.html) inside a native shell. It works offline and keeps data on the device.
You can change the app id in capacitor.config.json (use your own, e.g. com.yourname.launchplanner) before the first build.

## Easiest: build the Android APK free on GitHub (no installs)
1. Create a free account at github.com and a new repository.
2. Upload every file in this folder (including the hidden .github folder).
3. Open the Actions tab > "Build Android APK" > Run workflow.
4. After a few minutes, download "launch-planner-debug-apk" from the run page. Unzip it to get app-debug.apk.
5. Copy the APK to an Android phone and open it (allow "install unknown apps"). This is a test build.

## Build on your own computer
Requires Node 20+. Android needs Android Studio; iOS needs a Mac with Xcode.
    npm install
    npx cap add android      # and/or: npx cap add ios
    npx cap sync
    npx cap open android     # opens Android Studio > Run
    npx cap open ios         # opens Xcode > Run

## Publish to the stores
- Google Play: needs a signed release bundle (Android Studio > Build > Generate Signed Bundle) and a Google Play developer account (one-time fee; check current price).
- Apple App Store: needs a Mac, Xcode and an Apple Developer Program membership (annual fee; check current price) and Apple review.
- Add a privacy policy page; the app stores data only on the device.

## Update the app
Replace www/index.html with the new version, run `npx cap sync`, rebuild, and raise the version number.
