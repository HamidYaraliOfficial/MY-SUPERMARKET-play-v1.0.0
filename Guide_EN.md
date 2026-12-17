# English guide — My Supermarket (سوپرمارکت من)

Developers: **Hamid Yarali & Hamed Yarali** · package `com.hamidyarali.mysupermarket` · version 1.0.0 (code 10000)

## 1. What is in this folder

| path | content |
|---|---|
| `APK/MySupermarket-1.0.0.apk` | **Release build** (no ads, no purchases, no permissions) for Cafe Bazaar and Myket |
| `APK/MySupermarket-1.0.0-test.apk` | TEST build showing clearly labelled ad/purchase dialogs — not for publishing |
| `APK/*.sha256`, `CERTIFICATE-*.txt` | file hash and signing-certificate details |
| `Keystore/` | release signing key + `KEYSTORE_INFO.txt` (password) — **secret** |
| `Source/` | full project source (GitHub-ready; contains no key) |
| `Screenshots/fa`, `Screenshots/en` | 1600×900 screenshots (12 scenes + a promo poster per language) |
| `Logo/` | logo and icon PNGs (1024, 512, 1600×500 banner) and `logo.svg` |
| `Store/` | listing texts: `Bazaar_FA/EN.txt`, `Myket_FA/EN.txt` |
| `GitHub/` | the same `Source` as a ZIP ready to upload to GitHub |

## 2. Install on a phone (for testing)

1. Copy `MySupermarket-1.0.0.apk` to the phone.
2. Allow "install unknown apps" for the app that opens the file (browser / file manager).
3. Open the file and install. The game runs in **landscape** only; Android 7.0 or newer.
4. Or from a computer: `adb install MySupermarket-1.0.0.apk`

**Important — this build has not been tested on a physical phone.** It was tested in desktop Chromium with phone-sized viewports, and the APK's structure and signature were verified with Android build tools. The WebView shell is hand-written (smali) and has never run on Android. Before publishing, please try at least one real phone (ideally an old Android 7–9 and a recent one):

- [ ] the app opens and shows the main menu (if a diagnostics/"error" page appears, send us its text)
- [ ] fullscreen works, navigation buttons don't get in the way, notch/status bar are fine
- [ ] rotate, switch to another app and come back
- [ ] Android back button: closes dialogs → pause menu → leaves only from the main menu
- [ ] save and load: close the app and reopen
- [ ] touch controls and joystick, sound, Persian and English
- [ ] performance (if slow, choose LOW graphics in the game settings)

## 3. Publishing on Cafe Bazaar and Myket

1. Create a new app in each developer panel with package name `com.hamidyarali.mysupermarket`.
2. Upload `APK/MySupermarket-1.0.0.apk` (the same file for both stores).
3. Copy the texts from `Store/Bazaar_FA.txt` (or `Myket_FA.txt`); English versions are included too.
4. Use the images from `Screenshots/fa` (1600×900) and the icon `Logo/icon-512.png`.
5. Paste the "note for the reviewer". The game has no ads, purchases or permissions.
6. Bazaar review can take up to 3 working days (Thursday and Friday are not working days). Store rules can change — check the panel itself.

## 4. Signing key — very important

- `Keystore/mysupermarket-release.jks` is the release key; its password is only in `Keystore/KEYSTORE_INFO.txt`. **Never** put them on GitHub, in a chat or in a public archive.
- A store accepts updates only if they are signed with the **same key**. If you lose it you can no longer update the app. Keep **at least 2 backups** (e.g. a USB stick and a private cloud).
- Honest note: this key was generated in a cloud sandbox, not on your computer. If you want more certainty before the **first publication**, create your own key on your machine (command in `Source/docs/BUILD.md`) and rebuild the APK with it. After the first publication the key can no longer be changed.
- This whole package contains the key, so keep it private. `GitHub/MySupermarket-GitHub.zip` contains no key.

## 5. Rebuilding the APK

- Needs: Node ≥ 18, JDK 17+, `unzip`, Linux x86-64 (offline path) and the two pinned tools (see `Source/docs/BUILD.md`).
- `cd Source && npm ci && npm test && npm run build:apk` → output goes to the `APK/` folder next to `Source`.
- Version: `version` and `build` in `package.json` (`build` must increase with every new upload).
- The **Gradle/Android Studio** and **GitHub Actions** paths are written but **have not been run** (no Android SDK/Gradle access in the build environment).

## 6. Limitations and honesty

- Not tested on a physical phone or an Android emulator; the smali WebView shell has never been executed on Android.
- Real ad / billing SDKs (Bazaar, Myket) are not integrated. The release build has none; the TEST build only simulates the dialogs.
- Screenshots are frames of the running game rendered on a computer (simulation) from a state prepared with the game's own simulator; they are not photos of a real phone.
- Of the 12 staff roles, 7 work visibly in the 3D store and 5 are back-office roles with calculated effects (ordering, transport, accountant, marketer, branch manager).
- Long-run balance (weeks of play) has only been exercised in a limited way.
- Test details: `Source/docs/TESTING.md`.

## 7. License

All rights reserved by Hamid & Hamed Yarali (`Source/LICENSE`). Change the license yourself if you want to open-source the project.
