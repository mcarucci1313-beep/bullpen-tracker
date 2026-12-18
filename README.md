# Bullpen Tracker

A pitch-by-pitch bullpen charting app for pitching coaches. It tracks:

- pitch type
- exact location
- velo
- hit spot or missed
- a note on any pitch

It works with no internet once it's installed on a tablet.

## Install on a tablet (one time, with internet)

**iPad**

1. Open the app's link in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**.
3. Open it once from the new home screen icon while you still have signal.

**Android tablet**

1. Open the app's link in **Chrome**.
2. Tap the **⋮** menu, then **Install app** or **Add to Home screen**.
3. Open it once from the new icon while you still have signal.

After that, the icon opens the app with no signal. Charting, history and reports all work offline.

## Strike zone view

The zone is drawn from the **pitcher's view**, standing behind the mound. For a right-hander, arm side is on the right. The History heat map and the printed reports use the same view. CSV exports keep their x/y numbers in catcher's view, the same as before, so older data lines up.

## Pitch sequences

**Sequences tab:** build and save sequences. They aren't tied to any pitcher.

- Tap a **count** (0-0 through 3-2), then tap a **pitch** to add it. Repeat for each pitch.
- **BB · Breaking ball** means "his breaking ball". During the pen it selects that pitcher's SL, SW, CB or KC.
- Name it and tap **★ Save sequence**.
- Each saved sequence has **Use**, **Edit** and **Delete** buttons.
- Sequences from past pens that you never saved show under **Recent, not saved**. Tap **★ Save** to keep one.

**Chart screen:** saved sequences show as buttons. Tap one, pick the pitcher and tap **Start charting**.

- The sequence stays picked for the next pitcher.
- During the pen, the top bar and a colored box at the top of the pitch entry card show the current count and pitch, and the app picks that pitch type for you.

## Where the data lives

- Every pitch is saved on the tablet it was charted on.
- To move or combine data between tablets, go to **Staff → Backup & share**:
  - **Save backup file** sends a file to Files, Google Drive or email.
  - **Load backup file** on another tablet adds those bullpens. Nothing already on that tablet is removed.
- Save a backup every so often. Deleting the app or clearing the browser's data erases what's on that tablet.

## Reports

- **Print / save PDF** on a bullpen makes the Bullpen Summary report: logo, stat lines, location chart and every pitch.
- Use the print screen's **Save as PDF** or **Save to Files**, then drop the PDF in your Bullpen Summaries folder.
- **Export CSV** makes a spreadsheet of every pitch.

## Updating the app

Changes pushed to this repository reach the tablets the next time each one opens the app with internet. Close it and open it again to load the new version.

When you change any file, bump `VERSION` in `sw.js` so tablets download the new files.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `sw.js` | Offline cache |
| `manifest.webmanifest`, `icons/` | Home screen install |
| `roster.json` | Staff list loaded the first time a tablet opens the app |
| `fonts/` | Fonts, stored locally so they work offline |
| `logo.png`, `tiger.png`, `logo-doc.png` | Logos for the app and reports |
