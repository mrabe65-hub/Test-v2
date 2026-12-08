# OpenDash v3 Deployment Guide

## 1. Web / PWA Deployment (pwa/OpenDashPWA/)
1. Upload the contents of `pwa/OpenDashPWA/` (`index.html`, `manifest.json`, `sw.js`, and `icons/`) to your GitHub Pages repository root or `/docs` folder.
2. Ensure the site is served over **HTTPS** so Service Worker caching, Geolocation, Web Bluetooth, and PWA installation prompts work.
3. Open the URL on your device, tap **Install App** (or **Add to Home Screen**), and use **Customize Grid** to reorder, resize (`W-`/`W+`, `H-`/`H+`), and stack (`+ Stack`) widgets.

## 2. Native Android Launcher Deployment (launcher/OpenDashLauncher/)
1. Open `launcher/OpenDashLauncher/` in **Android Studio**.
2. Connect your Android device/head unit via USB/ADB and click **Run 'app'**, or build an APK via **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
3. Grant **Location**, **Microphone**, and **Bluetooth** permissions, set **OpenDash** as your home launcher if desired, and use **`+ Stack`**, **`+ Widget`**, **`‹` / `›`**, and **`H+` / `H-`** on the right rail to manage native Android widget stacks.
