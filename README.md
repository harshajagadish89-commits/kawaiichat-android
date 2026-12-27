# KawaiiChat Android APK Builder (GitHub Actions)

This repository is pre-configured to automatically build an installable Android `.apk` for **KawaiiChat** using **Capacitor** and **GitHub Actions** — no Android Studio required!

## How to Get Your APK

1. **Replace `www/index.html`**
   - Download `index.html` from your KawaiiChat preview and overwrite `www/index.html` inside this folder.
   - Make sure `11201.png` is inside the `www/` folder (it is included here if available, otherwise copy your `11201.png` into `www/`).
2. **Upload to GitHub**
   - Create a new repository on [GitHub](https://github.com/new) (e.g., `kawaiichat-android`).
   - Upload all the files in this folder (make sure the hidden `.github/workflows/build-apk.yml` file is included).
   - Commit to the `main` branch.
3. **Download Your APK**
   - Go to the **Actions** tab in your GitHub repository.
   - Click on the **Build Android APK** workflow run.
   - Wait ~3–5 minutes for it to finish.
   - Scroll down to **Artifacts** and download **`KawaiiChat-debug-apk`**.
   - Unzip it and install `app-debug.apk` on your Android phone!
