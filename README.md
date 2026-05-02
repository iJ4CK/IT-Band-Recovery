# Helvetia Plan — Installable Android App

A 7-week ITBS recovery and Helvetia Half Marathon training plan, packaged as an installable web app (PWA) that runs on Android like a native app.

## What's in this folder

```
index.html              ← entry page (open this first)
schedule.html           ← the 7 weeks of workouts
anatomy.html            ← what happened to your knee
recovery.html           ← week 1 protocol
strength.html           ← strength program (4 phases)
mobility.html           ← mobility & foam rolling
course.html             ← Helvetia course breakdown
form.html               ← form fixes
race-day.html           ← race-day execution
prevention.html         ← long-term prevention

manifest.json           ← PWA app metadata (name, icons, theme)
sw.js                   ← service worker (offline support)
icon-192.png            ← app icons (the pink-mauve star)
icon-512.png
icon-192-maskable.png   ← Android adaptive-icon variants
icon-512-maskable.png
apple-touch-icon.png    ← iOS home-screen icon
favicon-32.png          ← browser tab icon
```

## How to install on Android (the easy way: GitHub Pages)

The service worker requires HTTPS, so the files need to be hosted somewhere. GitHub Pages is free and takes ~3 minutes.

1. Create a new GitHub repo (public). Name doesn't matter — `helvetia-plan` works.
2. Upload all the files in this folder to the repo root.
3. In repo Settings → Pages → set "Source" to `main` branch, `/ (root)`.
4. Wait ~30 seconds. GitHub gives you a URL like `https://yourname.github.io/helvetia-plan/`.
5. On your Android phone, open that URL in **Chrome**.
6. Tap the three-dot menu → **Install app** (or "Add to Home Screen"). Chrome will detect the manifest and offer a real install.
7. Done — it lives on your home screen with the pink star icon, opens fullscreen, and works offline.

## How to install on iOS (bonus)

Same hosted URL, open in Safari, tap Share → **Add to Home Screen**. The app icon and standalone display work; service-worker offline support is partial on iOS but the localStorage data persistence still works.

## How your data persists

All progress (workout completions, pain logs, decision-gate marks) lives in browser **localStorage**. It is scoped to the URL you installed from. As long as you:

- don't uninstall the app, and
- don't clear Chrome's site data for that origin,

your data stays. Switching pages does not clear it. Closing and reopening the app does not clear it. Phone restarts do not clear it.

## Want a real .apk instead of a PWA?

Two options if you want an actual Android package:

### Option A — TWA via PWABuilder (10 minutes, no code)

1. Visit [pwabuilder.com](https://www.pwabuilder.com/).
2. Paste your GitHub Pages URL.
3. It scans the manifest and lets you download a signed Android `.apk` (or `.aab` for Play Store).
4. Sideload onto your phone, or publish to Play Store if you want.

This wraps the PWA in a Trusted Web Activity — it's a real APK that Android treats as a native app.

### Option B — Capacitor wrap (an hour, more control)

```bash
npm install -g @capacitor/cli
mkdir helvetia-app && cd helvetia-app
npm init -y
npm install @capacitor/core @capacitor/android
npx cap init "Helvetia Plan" com.yourname.helvetia
mkdir www && cp /path/to/helvetia-plan/* www/
npx cap add android
npx cap sync
npx cap open android   # opens Android Studio — Build → Generate APK
```

Capacitor wraps the web app in an Android native shell and lets you build a real APK from Android Studio. Useful if you ever want to add native features (push notifications, calendar integration, etc.).

## How to update the app after launch

- Edit any HTML file, push to GitHub, and bump the cache version in `sw.js` (change `'helvetia-plan-v1'` to `'helvetia-plan-v2'`).
- The service worker will automatically fetch and serve the new version on next open.
- Existing localStorage data is **not** affected by updates.

## Troubleshooting

- **"Add to Home Screen" instead of "Install app"** — Chrome only offers full PWA install if it detects a valid manifest, an HTTPS origin, and a registered service worker. If it shows "Add to Home Screen" instead, you're getting a basic shortcut (still works, slightly less app-like). Most often this means the page wasn't served over HTTPS.
- **Icon doesn't appear** — Make sure all the icon PNGs uploaded to GitHub. Check the repo file list.
- **Updates not showing** — Bump the cache version in `sw.js`, or in Chrome on Android: Settings → Apps → Helvetia Plan → Storage → Clear cache (this preserves localStorage data).
