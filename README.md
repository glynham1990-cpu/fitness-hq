# Fitness HQ

A private, offline-first personal fitness tracker designed for iPhone.

## Features in this first build
- Light/dark theme switch
- Workout templates for Upper 1, Upper 2, Lower 1 and Lower 2
- Custom workout logging with sets, weight, reps and RIR
- Workout history and session notes
- Bodyweight entries, seven-day average and trend chart
- Progress photo gallery with date and pose labels
- Training phase and target-weight settings
- Full JSON backup and restore, including photo files
- Local-first IndexedDB storage and installable PWA shell

## Deploy to GitHub Pages
1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository root.
3. In repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. Open the published HTTPS URL on your iPhone in Safari.
5. Tap Share → Add to Home Screen.

## Important data note
Data is stored in the browser's IndexedDB on the device. Browser data clearing, device loss or some storage-management actions can remove it. Use **More → Export full backup** regularly. Backups contain personal data and photos; keep them somewhere private. This app does not upload data to a server.

## Development
This is a static web app; no build step or package installation is required. `index.html` contains the application, `manifest.webmanifest` describes the PWA, and `sw.js` provides the offline app shell.
