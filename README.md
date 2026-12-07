# iOS 7 Emulator

A browser-based recreation of an iPhone running iOS 7. It is one HTML file with no build step, no dependencies and no server, and it works offline once loaded.

**Live site:** `https://YOUR-USERNAME.github.io/REPO-NAME/` (see "Publish it" below)

> A fan-made recreation for fun and nostalgia. Not affiliated with or endorsed by Apple. iPhone and iOS are trademarks of Apple Inc.

## What's in it

- Lock screen, paged home screen with dock, app switcher, Notification Center and Control Center
- On-screen keyboard, sleep/wake and volume buttons
- Apps: Messages, Phone, Mail, Safari, Calendar, Clock, Reminders, Notes, Photos, Camera, Maps, Weather, Stocks, Compass, Calculator, Music, Passbook, App Store, iTunes Store and Settings
- A simulated jailbreak (Leaflet), a respring, and Cydia with sources and installable tweaks

## Files

| File | What it does |
| --- | --- |
| `index.html` | The whole emulator |
| `manifest.webmanifest`, `sw.js` | Install-to-home-screen and offline support |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `404.html` | Sends wrong addresses back to the emulator |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Run it locally
Open `index.html` in a browser. (Offline install needs https, so it only turns on once the site is online.)

## Publish it (GitHub Pages)
1. Make sure the repo is **Public**.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set **Branch** to `main` and the folder to `/ (root)`, then tap **Save**.
5. Wait a minute or two. Your link appears at the top of that page.

To use your own domain later, add it under **Settings > Pages > Custom domain**.

## Update it
Replace `index.html` with the new version, then change `CACHE` in `sw.js` (for example to `ios7-emulator-v2`) so returning visitors get the update.

## License
Add a license here (for example MIT) before sharing widely.
