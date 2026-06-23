# Resonance — breathwork app

A resonance-breathing timer. Set your inhale length, exhale length, and total
session time; a soft singing-bowl strike (high pitch) opens each inhale and a
lower strike opens each exhale, while a pixel-art blue mandala expands on the
inhale and shrinks on the exhale.

It's a single self-contained web app (a PWA) — no app store, no build step.

## Files
- `index.html` — the entire app (HTML + CSS + JavaScript, no external assets).
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` — PWA bits so
  it installs to your home screen and works offline.

## Try it on your computer
Just open `index.html` in any modern browser (Chrome, Edge, Safari, Firefox)
and press **Begin**. Make sure the volume is up — the cues are synthesized.

## Put it on your Android 16 phone (recommended)
A PWA only "installs" when it's served over http(s), so pick one of these:

### Option A — quick local server (same Wi‑Fi)
On your computer, in this folder:
```bash
cd ~/ResonanceBreath
python3 -m http.server 8080
```
Find your computer's local IP (e.g. `192.168.1.42`), then on the phone open
Chrome and go to `http://192.168.1.42:8080/`. Tap the **⋮** menu →
**Add to Home screen** / **Install app**. Launch it from the new icon — it runs
full‑screen. (The server only needs to be running for the install; after that it
works offline.)

### Option B — free static hosting (works anywhere)
Upload this folder to any static host and open the URL on your phone:
- **GitHub Pages**: create a repo, upload these files, enable Pages → open the
  `…github.io/…/` URL in Chrome → **Add to Home screen**.
- Or **Netlify Drop** (drag-and-drop the folder at app.netlify.com/drop),
  **Cloudflare Pages**, **Vercel**, etc.

Once added to the home screen, it launches like a native app and runs offline
(airplane mode is fine — all sound is generated on-device).

## Tuning (optional)
Everything lives in `index.html`:
- Cue pitches: `INHALE_FREQ` / `EXHALE_FREQ` (default 512 Hz / 256 Hz).
- Bowl timbre/decay: the `PARTIALS` array and the reverb in `initAudio()`.
- Mandala look: `renderMandala()` — `petals`, palette hue, `R` (pixel grid size).
- Limits for the steppers: the `LIM` object (inhale/exhale 1–20 s, session 1–60 min).

## Later: native Android app
If you ever outgrow the PWA (e.g. you want audio to keep playing with the screen
off, or lock-screen controls), this same `index.html` can be wrapped into a real
APK with Capacitor or a Trusted Web Activity — no rewrite needed.
