# Orbit Gunship for Android

This folder is the game plus everything GitHub needs to turn it into an Android app (an APK).
Nothing has to be installed on your computer or phone: GitHub builds it for you.

## Steps

1. Make a new repository on github.com (private is fine).
2. Upload everything in this folder, keeping the folders as they are (`www`, `assets`, `.github`).
   - The `.github` folder starts with a dot, so some file managers hide it. If it did not upload,
     open the repository, choose Add file > Create new file, type `.github/workflows/build-apk.yml`
     as the name, and paste in the text from `build-apk.workflow.txt`.
3. Open the Actions tab. Choose "Build Android APK" and press Run workflow.
   (It also runs by itself every time you upload a change to the main branch.)
   The first build takes about 5 to 10 minutes.
4. When the run turns green, open it. At the bottom, under Artifacts, download `orbit-gunship-apk`.
   It is a zip with `app-debug.apk` inside.
5. Copy `app-debug.apk` to the phone and open it. Android will ask to allow installs from this source.

## Good to know

- This is a debug build. It installs and runs normally, but it is signed with a debug key, so it is for
  your own phone and not for the Play Store. A Play Store build needs a release key.
- The game's fonts come from Google Fonts, so the first launch should be online. Offline, the game
  works and just uses plain system fonts.
- Saves and best scores are kept inside the app on the phone. They do not sync to an account in the app.
- Gyro: the app asks Android for the tilt sensor. If a phone does not pass it on, the game says so and stays on Touch.
- To change the game later, replace `www/index.html` and upload it again. A new build starts by itself.
