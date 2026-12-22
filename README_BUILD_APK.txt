STACK DASH — ANDROID APK + ADMOB BUILD GUIDE (ZERO-COST)
========================================================

Prerequisites (all free):
- Node.js (https://nodejs.org)
- Android Studio (https://developer.android.com/studio)

Step 1: Set your unique package name
- Open capacitor.config.json and change "com.yourname.stackdash" to your own unique ID (e.g., "com.rahul.stackdash").

Step 2: Install & generate the Android project
Open a terminal inside this folder and run:
  npm install
  npm run setup:android

Step 3: Add your AdMob App ID
- Open android/app/src/main/AndroidManifest.xml
- Paste the <meta-data> tag from android_manifest_snippet.xml inside <application> ... </application>.
- Keep the Google Test App ID while testing on your phone!

Step 4: Test on your phone
Run:
  npm run open:android
In Android Studio, connect your phone (or use an emulator) and press Run (▶). You will see Google Test Ads working on Banner, Interstitial (every 3rd game over), and Rewarded Continue.

Step 5: Switch to live ads & export signed APK
- In www/index.html, update ADMOB_CONFIG with your real AdMob Ad Unit IDs and set isTesting: false.
- In AndroidManifest.xml, replace the test App ID with your real AdMob App ID.
- Run: npm run sync
- In Android Studio: Build -> Generate Signed Bundle / APK -> APK -> Create new keystore (save this file safely forever!) -> Release.
- Upload the signed APK for free to Samsung Galaxy Store, Xiaomi GetApps, OPPO App Market, or VIVO App Store, and link the package name in AdMob.
