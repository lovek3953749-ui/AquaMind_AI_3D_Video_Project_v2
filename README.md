# AquaMind AI — Immersive 3D Video Presentation v2

A cinematic, browser-based 90-second presentation for **Team CodePulse, Track 2**.

## Improvements
- Animated Three.js particle field and orbit rings
- A separate animated 3D bar chart for illustrative water readings
- Dashboard mockup with metric tiles, animated spark bars, filter-life ring
- Glass-style panels, neon cyan/blue theme, transitions and floating cards
- 90-second scene timer, controls, keyboard shortcuts, fullscreen, audio cues
- Accurate progress and safety wording

## Files
- `index.html` — scenes and dashboard
- `style.css` — visual design, animations, responsive layout
- `script.js` — timeline, controls, Three.js 3D background and chart
- `README.md` — this guide

## Run
1. Extract the ZIP.
2. Open `index.html` in Chrome or another modern browser. Internet is needed for Three.js and Google Fonts CDNs.
3. Click **Play presentation**.
4. Click fullscreen and screen-record the 90-second presentation.
5. Add your voice-over using the approved script and export MP4 under 50 MB.

If opening the file directly blocks resources, run `python -m http.server 8000` in this folder and open `http://localhost:8000`.

## Controls
- Play/Pause: button or Spacebar
- Restart: ↺
- Previous/Next scene: arrow buttons
- Fullscreen: ⛶
- Keyboard arrows: seek by five seconds

## Accuracy note
The 3D chart, sample metrics (TDS 186 ppm, pH 7.2, turbidity 1.4 NTU), and 72% filter-life ring are **illustrative simulated visuals only**. They are not measured data and do not establish water safety or actual filter-life prediction. The current completed prototype represented here is the web dashboard. Hardware/sensor integration, real-world validation, predictive feature testing, and fail-safe implementation/testing are pending or planned.
