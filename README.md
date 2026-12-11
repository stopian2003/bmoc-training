# Big Man on Campus — iPhone PWA

A personal workout and running tracker built around the agreed three-day hybrid plan.

## Included
- Monday Workout A, Wednesday Workout B, Saturday Workout C
- Per-set weight, reps/time and completion tracking
- Basic progression prompts based on previous logged sessions
- Workout history and latest working weights
- Running log with distance, time, pace and notes
- Local browser storage plus JSON export/import backup
- Offline caching and iPhone Home Screen support

## Publish it so your iPhone can install it
The app must be served from an HTTPS website for service-worker/offline support.

A simple route:
1. Create a free GitHub repository and upload the contents of this folder (keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` at the repository root).
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for GitHub Pages to provide the HTTPS site URL.
5. On your iPhone, open that URL in **Safari**.
6. Tap **Share → Add to Home Screen → Add**.

You can also host the folder on any static HTTPS host. If you use a subfolder path, the relative asset paths are already configured.

## Important data note
Workout and running records are stored in local browser storage on the device. They do not automatically sync to iCloud or another device. Use **Backup → Export backup** regularly and keep the JSON file somewhere safe. To move data, open the app on the new device and use **Import backup**.

## Training note
The app is a tracker, not a coach or medical device. Keep main lifts around 1–3 reps in reserve, increase only after clean completed sets, and modify movements if knee/calf symptoms return.
