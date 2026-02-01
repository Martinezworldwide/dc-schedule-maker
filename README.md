# Schedule Maker — Eastern DC & Sri Lanka

Vanilla JavaScript schedule maker for GitHub Pages. Compares **Eastern (Washington DC)** time with **Sri Lanka (Asia/Colombo)** and lets you build work schedules, compare both timezones, and export a PDF for employers.

## Timezones

- **Eastern (Washington DC):** `America/New_York` (EST/EDT)
- **Sri Lanka:** `Asia/Colombo` (UTC+5:30; same for Western Province and nationwide)

## Features

- Live clocks for both timezones
- Pick a week (Monday start)
- Add work blocks: day, start/end time, and whether the time is in Eastern or Sri Lanka
- Each block is shown in **both** timezones
- Optional label per block (e.g. "Shift 1")
- Remove blocks as needed
- **Save as PDF:** use **Save as PDF / Print schedule** then choose "Save as PDF" in the print dialog to send to employers

## GitHub Pages

1. Push this repo to GitHub.
2. **Settings → Pages → Source:** "Deploy from a branch".
3. **Branch:** `main` (or your default), folder **/ (root)**.
4. Save. The site will be at `https://<username>.github.io/<repo>/` (e.g. `https://<username>.github.io/estusasrilanka-schedule-maker/`).

Only `index.html` is required; no build step.

## Local run

Open `index.html` in a browser, or serve the folder (e.g. `npx serve .`) and open the URL given.

## PDF export

Click **Save as PDF / Print schedule**, then in the print dialog select **Save as PDF** (or your system’s PDF printer). The printed view shows the schedule table and week; forms and buttons are hidden.
