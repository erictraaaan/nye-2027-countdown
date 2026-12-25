# New Year’s Eve 2027 Countdown

An interactive, self-contained countdown web app to New Year’s Day 2027 with global timezones, click-to-launch fireworks, synthesized Web Audio chimes, a live 2026 year progress meter, a 10-second midnight finale preview, and a locally saved 2027 wishes list.

## Features

- **Live Countdown & Global Timezones** — Displays days, hours, minutes, and seconds with DST-aware timezone switching (Local device time, Toronto/New York, Vancouver/LA, Chicago/Winnipeg, London, Paris/Berlin, Tokyo, Sydney, Auckland, and Honolulu).
- **Interactive Fireworks Canvas** — Twinkling starfield with ambient bursts; click or tap anywhere in the sky to launch custom fireworks, or use the **Launch Fireworks** button for a volley.
- **Preview Midnight (10s)** — Trigger a 10-to-0 countdown finale and the **Happy New Year 2027** celebration screen anytime.
- **Synthesized Web Audio** — Muted by default; toggle **Sound On** for chimes, final-10-second ticks, and firework pops with no external audio files.
- **2026 Year Progress & Share** — Live year progress bar to 5 decimal places, current/target clock readouts, and a one-click **Copy Countdown** button.
- **2027 Wishes & Intentions** — Add and manage personal intentions for 2027, persisted in `localStorage`.

## Running Locally

Open `index.html` directly in any modern web browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```
