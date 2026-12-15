# EXPRESSLY – Make the Android APK with GitHub (Beginner Guide)

You do NOT need to install anything on your computer. GitHub will build the APK for you.

## What is in this folder
- `www/` – the app itself (index.html, logo, manifest)
- `assets/` – your logo prepared as the app icon and opening screen
- `package.json` and `capacitor.config.json` – settings (app name = Expressly)
- `.github/workflows/build-apk.yml` – the robot that builds the APK
- `.gitignore` – tells GitHub which files to ignore

## STEP 1 – Create a GitHub account
1. Go to https://github.com and tap **Sign up**.
2. Enter email, password, username. Verify your email.

## STEP 2 – Create the repository
1. Tap the **+** (top right) → **New repository**.
2. Name: **expressly**. Choose **Public**.
3. Tap **Create repository**.

## STEP 3 – Upload the files
1. Unzip **expressly-apk-project.zip** on your computer.
2. In your new repository tap **uploading an existing file** (or Add file → Upload files).
3. Open the unzipped folder and drag these into GitHub: **assets** folder, **www** folder, **package.json**, **capacitor.config.json**, **.gitignore**.
4. Wait until all files finish uploading, then tap **Commit changes**.

## STEP 4 – Add the APK builder file
(This is done separately because some computers hide folders that start with a dot.)
1. In the repository tap **Add file → Create new file**.
2. In the name box type exactly: `.github/workflows/build-apk.yml`
   (when you type each "/" GitHub makes a folder).
3. Open the file **build-apk.yml** from the zip, copy everything, and paste it in the big box. The full text is also at the end of this guide.
4. Tap **Commit changes**.

## STEP 5 – Build the APK
1. Tap the **Actions** tab. If you see a green button "I understand my workflows, go ahead and enable them", tap it.
2. Tap **Build Expressly APK** on the left → **Run workflow** → **Run workflow**.
   (It also starts by itself after every commit.)
3. Wait 5 to 10 minutes until you see a green tick ✅.

## STEP 6 – Download the APK
1. Tap the finished run (green tick).
2. Scroll down to **Artifacts** and tap **Expressly-APK**. A zip file downloads.
3. Unzip it. Inside is **app-debug.apk**. That is your app.

## STEP 7 – Install on your Android phone
1. Send **app-debug.apk** to your phone (WhatsApp, email, Google Drive, or USB cable).
2. Tap the file on the phone. If asked, allow **Install unknown apps** for that app (Files/Chrome/WhatsApp).
3. Tap **Install**, then **Open**.
4. You will see the name **Expressly**, your pink logo as the app icon, and the opening animation.

## STEP 8 – Test before your presentation
- Open every category and tap all 5 cards. The sentence must show and be spoken.
- Test the 🔊 repeat button and the ✕ clear button.
- Test Call Family: a ring sound, then the voice.
- Turn the phone **media volume** up. If there is no voice, install or enable **Google Speech Services (Text-to-speech)** in Settings → Accessibility → Text-to-speech output.

## Troubleshooting
- **Red ✕ in Actions:** open the run, tap the red step and read the error. Most common cause: a file or folder was not uploaded. Check that `www/index.html`, `assets/icon-only.png`, and `package.json` exist in the repository.
- **Workflow does not appear:** the file name must be exactly `.github/workflows/build-apk.yml`.
- **"App not installed":** delete any old Expressly app from the phone and try again.
- **Play Protect warning:** tap **Install anyway**. This is normal for apps not from the Play Store.
- **No sound:** raise media volume, check silent mode, check Text-to-speech settings.

## Changing the app later
Edit `www/index.html` on GitHub (pencil icon), commit, and the APK is rebuilt automatically.

## Full text of build-apk.yml
```yaml
name: Build Expressly APK

on:
  push:
    branches: [main, master]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Install packages
        run: npm install

      - name: Create Android project
        run: npx cap add android

      - name: Make app icon and opening screen from logo
        run: npx @capacitor/assets generate --android

      - name: Copy app files into Android
        run: npx cap sync android

      - name: Build APK
        working-directory: android
        run: |
          chmod +x gradlew
          ./gradlew assembleDebug

      - name: Save APK
        uses: actions/upload-artifact@v4
        with:
          name: Expressly-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
```
