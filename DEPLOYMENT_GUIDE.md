# WeightLog PWA — Complete Deployment Guide

## What's in this folder
```
weightlog-pwa/
├── index.html          ← Your app (PWA-ready)
├── manifest.json       ← PWA metadata (name, icons, colors)
├── sw.js               ← Service Worker (offline support)
├── icons/              ← App icons (all sizes)
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png
│   ├── icon-384.png
│   └── icon-512.png
└── .github/
    └── workflows/
        └── deploy.yml  ← Auto-deploy to GitHub Pages
```

---

## STEP 1 — Deploy to GitHub Pages (Free Hosting)

### 1.1 Create a GitHub account
Go to https://github.com and sign up (free).

### 1.2 Create a new repository
- Click the green "New" button
- Repository name: `weightlog` (or any name)
- Set to **Public**
- Click "Create repository"

### 1.3 Upload your files
**Option A — Using the GitHub website (easiest):**
1. In your new repo, click "uploading an existing file"
2. Drag and drop ALL files from the `weightlog-pwa/` folder
3. Also upload the `icons/` folder contents
4. Click "Commit changes"

**Option B — Using Git (command line):**
```bash
cd weightlog-pwa
git init
git add .
git commit -m "WeightLog PWA initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/weightlog.git
git push -u origin main
```

### 1.4 Enable GitHub Pages
1. Go to your repo → **Settings** tab
2. Scroll to **Pages** in the left sidebar
3. Under "Source", select **Deploy from a branch**
4. Branch: `main`, Folder: `/ (root)`
5. Click **Save**
6. Wait 2 minutes, then your app is live at:
   `https://YOUR_USERNAME.github.io/weightlog/`

---

## STEP 2 — Install on Android (Add to Home Screen)

### Method A — Chrome (recommended)
1. Open Chrome on your Android phone
2. Go to `https://YOUR_USERNAME.github.io/weightlog/`
3. Wait for the **install banner** to appear at the bottom (auto-shows after 3 seconds)
4. Tap **Install** → Done! ✅

### Method B — Manual
1. Open Chrome → tap the **⋮** menu (top right)
2. Tap **"Add to Home screen"**
3. Tap **Add**
4. The WeightLog icon appears on your home screen like a real app!

**What you get:** Full-screen app, no browser bar, works offline, loads instantly.

---

## STEP 3 — Install on iPhone (Safari)

1. Open **Safari** (must be Safari, not Chrome) on iPhone
2. Go to `https://YOUR_USERNAME.github.io/weightlog/`
3. Tap the **Share button** (box with arrow, bottom center)
4. Scroll down and tap **"Add to Home Screen"**
5. Tap **Add** (top right)
6. WeightLog icon appears on your home screen ✅

---

## STEP 4 — Publish to Google Play Store (TWA Method)

PWAs can be published to the Play Store using **Trusted Web Activity (TWA)**.
This is the official Google method — no Android coding needed.

### Requirements
- Google Play Developer account ($25 one-time fee)
  → https://play.google.com/console/signup
- Android Studio (free) → https://developer.android.com/studio
- Java JDK 17+ → https://adoptium.net

### 4.1 Install Bubblewrap CLI
```bash
npm install -g @bubblewrap/cli
# or
npx @bubblewrap/cli init
```

### 4.2 Generate Android APK from your PWA
```bash
mkdir weightlog-twa && cd weightlog-twa

bubblewrap init --manifest https://YOUR_USERNAME.github.io/weightlog/manifest.json
# Answer the prompts:
# Package ID: com.yourname.weightlog
# App name: WeightLog
# Version: 1
```

This downloads your manifest and creates a complete Android project.

### 4.3 Build the APK/AAB
```bash
bubblewrap build
```
Output files:
- `app-release-signed.apk` — for testing on your phone
- `app-release-bundle.aab` — for Play Store submission

### 4.4 Test on your phone
```bash
adb install app-release-signed.apk
```
Or just copy the APK to your phone and install it.

### 4.5 Submit to Play Store
1. Go to https://play.google.com/console
2. Create app → **WeightLog**
3. Fill in:
   - App name: WeightLog — Weight & BMI Tracker
   - Short description: Track weight, BMI and body fat daily
   - Category: Health & Fitness
4. Upload `app-release-bundle.aab`
5. Add screenshots (take them from your phone)
6. Set content rating (Everyone)
7. Submit for review (takes 3–7 days for first submission)

### 4.6 IMPORTANT — Digital Asset Links (required for Play Store TWA)
Add this file to your GitHub Pages site:

Create file: `.well-known/assetlinks.json`
```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.yourname.weightlog",
    "sha256_cert_fingerprints": ["YOUR_SHA256_FROM_BUBBLEWRAP_OUTPUT"]
  }
}]
```
Bubblewrap prints your SHA256 fingerprint during the build. Use that value here.

---

## STEP 5 — Publish to Microsoft Store (Windows)

Use PWABuilder (easiest path):
1. Go to https://www.pwabuilder.com
2. Enter your URL: `https://YOUR_USERNAME.github.io/weightlog/`
3. Click **Start** → it analyzes your PWA automatically
4. Click **Package for stores** → select **Windows**
5. Download the MSIX package
6. Upload to https://partner.microsoft.com/dashboard

---

## Quick Reference — What each file does

| File | Purpose |
|------|---------|
| `index.html` | Your complete app |
| `manifest.json` | Tells browsers/OS the app name, icon, colors |
| `sw.js` | Caches app for offline use |
| `icons/*.png` | App icons for all screen densities |
| `.github/workflows/deploy.yml` | Auto-deploys on every git push |

---

## Troubleshooting

**App not installable on Chrome?**
- Must be served over HTTPS (GitHub Pages is HTTPS ✅)
- Must have a valid manifest.json linked in HTML ✅
- Service worker must be registered ✅

**Icons not showing?**
- Ensure all icon files are uploaded to the `icons/` folder
- Check paths in manifest.json match exactly

**Offline not working?**
- Open DevTools → Application → Service Workers → check if registered
- Try unregistering and refreshing once

**Play Store rejection?**
- Ensure Digital Asset Links file is in place
- App must pass PWA quality checks (Lighthouse score >80)
- Run: `npx lighthouse https://YOUR_USERNAME.github.io/weightlog/`
