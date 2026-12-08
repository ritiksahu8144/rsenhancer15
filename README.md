# Rs Enhancer (Android + AdMob)

Photo enhancer app (native Android with AdMob). `store-assets/icon-512.png` is your Play Store icon. AdMob IDs are already set:
- App ID: `AndroidManifest.xml`
- Banner ad unit: `app/src/main/java/com/rs/enhancer/MainActivity.kt`

## Build on GitHub (no Android Studio needed)
1. Create a new repository on GitHub, then upload **all files and folders of this project**
   (including the hidden `.github` folder) to the `main` branch.
2. Open the **Actions** tab -> "Build Android app" -> it runs automatically (or press *Run workflow*).
3. When it finishes (about 5 minutes), open the run and download **rs-enhancer-debug-apk** from *Artifacts*.
   Unzip it and install the APK on your phone. Debug builds show Google **test ads** (safe for testing).

## Real ads + Play Store (release build)
1. Create a keystore once on any computer with Java:
   `keytool -genkeypair -v -keystore release.jks -alias rs -keyalg RSA -keysize 2048 -validity 10000`
   **Back up this file and its passwords. If you lose it you cannot update your app.**
2. Convert it to text: `base64 -w0 release.jks` (Mac: `base64 -i release.jks`).
3. GitHub repo -> Settings -> Secrets and variables -> Actions -> add 4 secrets:
   `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (rs), `KEY_PASSWORD`.
4. Run the workflow again. Download **rs-enhancer-release**: the `.aab` goes to Play Console, the `.apk` shows your real ads.

Never click your own real ads. Do not commit the keystore file to GitHub (it is in .gitignore).
Before Play Store: host the Privacy Policy on a permanent URL, fill Data safety (Advertising ID shared with AdMob), and add UMP consent if you serve the EEA/UK.
