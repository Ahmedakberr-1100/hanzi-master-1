# Push-Up Tracker PWA — Setup & Deployment Guide

## What's Included
```
pushup-tracker/
├── index.html      ← Main app (all UI + logic)
├── manifest.json   ← PWA manifest (name, icons, theme)
├── sw.js           ← Service Worker (offline caching)
├── icon-192.png    ← App icon (home screen)
├── icon-512.png    ← App icon (splash screen)
└── README.md       ← This file
```

## Features Built
- ✅ Daily push-up logging (quick buttons: +5, +10, +20, +25 + custom)
- ✅ Animated progress ring (0–100 goal)
- ✅ Milestone highlights at 25, 50, 75, 100
- ✅ Toast notifications when milestones are hit
- ✅ Confetti animation when 100 reached
- ✅ Daily 8 PM reminder notification
- ✅ Session log (each set you do, with delete option)
- ✅ Daily history with progress bars
- ✅ Weekly & monthly totals, all-time count, streak
- ✅ 8 badges to earn
- ✅ Offline-first (Service Worker caches all assets)
- ✅ Installable on iOS & Android (PWA)
- ✅ Online/offline status indicator
- ✅ All data stored in localStorage (persists between sessions)

---

## How to Deploy (Free, takes 5 minutes)

### Option A — Netlify Drop (Easiest)
1. Go to **https://app.netlify.com/drop**
2. Drag and drop the entire `pushup-tracker/` folder
3. Your app is live instantly with a free URL like `pushup-tracker-abc123.netlify.app`
4. Open that URL on your phone → Install to home screen

### Option B — GitHub Pages
1. Create a free GitHub account at github.com
2. Create a new repository called `pushup-tracker`
3. Upload all files from this folder
4. Go to Settings → Pages → Source: main branch → Save
5. Your app will be at `https://yourusername.github.io/pushup-tracker`

### Option C — Vercel
1. Go to **https://vercel.com** → New Project
2. Import from GitHub (use Option B first) or drag-drop folder
3. Free hosting with automatic HTTPS

> ⚠️ **HTTPS Required**: PWA features (install prompt, notifications, Service Worker) only work on HTTPS. All the options above provide free HTTPS automatically.

---

## Installing on Your Phone

### Android
1. Open the app URL in **Chrome**
2. Tap the 3-dot menu → "Add to Home screen" OR
3. Watch for the yellow install banner to appear at the bottom of the app
4. Tap **INSTALL** → app icon appears on your home screen

### iPhone (iOS)
1. Open the app URL in **Safari** (must be Safari)
2. Tap the Share button (box with arrow)
3. Scroll down → tap **"Add to Home Screen"**
4. Tap **Add** → icon appears on home screen

---

## Enabling Notifications
- When you first open the app, your browser will ask for notification permission
- Tap **Allow** to receive:
  - Milestone alerts (25, 50, 75, 100 push-ups)
  - Daily 8 PM reminder showing your progress

---

## Cloud Sync (Optional Upgrade)
The app currently stores data **locally on your device** (works 100% offline).

To sync across multiple devices, you can add:
- **Firebase Firestore** (free tier) — Google's real-time database
- **Supabase** — open-source Firebase alternative
- **PocketBase** — self-hosted option

The `sw.js` file already has a `syncData()` function ready to plug into any backend.

---

## Customizing
- Change the daily goal: find `const GOAL = 100;` in index.html
- Change reminder time: find `reminder.setHours(20, 0, 0, 0);` (20 = 8 PM, 24-hour format)
- Add more quick-add buttons: add `<button class="quick-btn" data-add="N">+N</button>` in the HTML
