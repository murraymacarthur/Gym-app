# GYM. Workout Tracker

A mobile-first workout tracker. Push/Pull/Legs + Arms & Shoulders sessions, localStorage history, weight tracking, and export.

## Features
- Push / Pull / Legs / Arms & Shoulders sessions
- Exercise picker — deselect anything before starting
- Weight + reps tracking per set
- "Last time" reference on every exercise
- Auto rest timer (60s between sets, 90s between exercises)
- Full session history stored locally in the browser
- Export as plain text — copy or download

## Deploy to Vercel (2 minutes)

### Option A — Vercel CLI
```bash
npm i -g vercel
vercel
```
Follow the prompts. Done.

### Option B — GitHub + Vercel Dashboard
1. Push this repo to GitHub
```bash
git init
git add .
git commit -m "init"
gh repo create gym-tracker --public --push
```

2. Go to [vercel.com](https://vercel.com) → New Project → Import your repo
3. Framework preset: **Other**
4. Click Deploy

Your app will be live at `https://gym-tracker-xxx.vercel.app`

## Use on iPhone
1. Open your Vercel URL in Safari
2. Tap Share → "Add to Home Screen"
3. It'll run as a full-screen app with no browser chrome

## Data
All data is stored in `localStorage` on your device. It persists between visits but is tied to that browser. Clear browser data = clear history (use Export first if you want to keep it).
