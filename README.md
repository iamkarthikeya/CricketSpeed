# Cricket Speed Tracker

Measure cricket bowling speed with a phone camera. Private by design: no accounts, no history, no uploads, no stored video. All analysis runs on the device.

## Features
- **Live bowling test**: camera detects motion in a release zone and a batter zone and times the gap.
- **Recorded video analysis**: auto-scan an uploaded clip, or mark release and arrival frames by hand.
- Pitch distance from standard presets, GPS walk, or step count. Speed shown in km/h.
- Installable as an app (PWA) and works offline after the first load.

## Run it
Plain static files, no build step.

**GitHub Pages (recommended)**
1. Create a repo and upload every file in this folder.
2. Settings > Pages > Deploy from branch > `main` / root.
3. Open `https://<your-username>.github.io/<repo>/` on your phone and choose Add to Home Screen (or Install app).

Camera access needs HTTPS (or `localhost`), which GitHub Pages provides. Opening `index.html` straight from a file won't give camera access; use Analyse a video there, or serve locally with `python3 -m http.server`.

## Accuracy
Speed = distance between zones / time between detections. Error grows with a low frame rate: at 30 fps expect several km/h of error, so film at 60 fps or more where possible. Use a steady phone, a side-on view and a plain background. Not a calibrated radar gun.

## Files
`index.html` app, `manifest.webmanifest` and `sw.js` for install and offline, `icon*` app icons.
