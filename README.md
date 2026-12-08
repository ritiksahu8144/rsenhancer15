# Rs Enhancer – PWA (GitHub Pages + PWABuilder)

Files: `index.html` (the app), `manifest.json`, `sw.js` (offline), `icons/` (192, 512, maskable 512, Apple, favicon).

## 1) Put it online with GitHub Pages
1. Create a new GitHub repository (Public). Upload **everything inside this folder** to the `main` branch (keep the `icons` folder).
2. Repo -> **Settings -> Pages** -> Source: *Deploy from a branch* -> Branch: `main`, folder `/ (root)` -> Save.
3. After a minute your app is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`
4. Privacy Policy URL (for Play Store): `https://YOUR-USERNAME.github.io/YOUR-REPO/#privacy`

## 2) Make an Android app with PWABuilder
1. Open **pwabuilder.com**, paste your GitHub Pages URL, press *Start*.
2. Fix anything it flags, then **Package for stores -> Android**.
3. Set Package ID (e.g. `com.rs.enhancer`), let it generate the signing key, download the zip. **Back up the key file and passwords.**
4. The zip contains an `.aab` for Google Play and an `.apk` for testing.

## AdMob: important
PWABuilder's Android app is a Trusted Web Activity (a browser window). The AdMob SDK cannot run inside it, so
**AdMob ads will NOT show in the PWA or the PWABuilder app.**
To show your AdMob ads use the native project `rs-enhancer-android-admob.zip` instead (it has your IDs already set).
Do not use the PWA package and the AdMob package as the same Play Store app: pick one.
