# Run.Go

A running tracker for phone and desktop browsers: live distance, pace and time, voice feedback, run history.
No build step and no backend. Settings and history stay in the browser (localStorage).

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `manifest.webmanifest`, `icon-*.png` | Install to the home screen |
| `sw.js` | Offline support |

## Run locally
    python -m http.server 8000
Open http://localhost:8000

## Deploy to Vercel
1. Push these files to the root of a GitHub repository.
2. On https://vercel.com/new, import the repository.
3. Framework Preset: **Other**. Leave the build settings empty. Click **Deploy**.

Later commits to the main branch redeploy automatically.

## Background running
- **Pocket mode** (recommended): black screen, stray touches ignored, screen stays unlocked, GPS keeps working.
- **Background setting**: plays a near-silent sound to help keep the page alive. Not guaranteed. It may pause music.
- Phone browsers, especially on iPhone, can stop GPS when locked or switched away. Guaranteed
  background tracking needs a native app.
