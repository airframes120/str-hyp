# FORGE — 12-week upper/lower training

A responsive, dependency-free training dashboard implementing the four-day program: Monday lower strength, Tuesday upper strength, Thursday lower hypertrophy, Friday upper hypertrophy. Includes 12 selectable weeks, 48 workouts, prescribed sets/reps/RPE, deloads (4 and 8), submaximal assessment (12), calculated squat/bench loads, set logs, notes, rest timer, progress, CSV export and JSON backup/restore.

## Run locally
Open `index.html` in a modern browser. In Settings, enter your current estimated squat and bench 1RM. Data stays in localStorage; no backend is required. Local-file storage behavior varies between browsers, so use the JSON export to back up your records.

## GitHub Pages
1. Create a new GitHub repository (e.g. `forge-upper-lower`).
2. Upload `index.html` and this README to its default branch.
3. Under **Settings → Pages**, choose **Deploy from a branch**, then the default branch and `/ (root)`.
4. Open the Pages URL displayed by GitHub.

No build command or external libraries are needed.

## Programming
Original implementation informed by NSCA *Essentials of Strength Training and Conditioning*, 5th ed., Chapter 18, Table 18.6, and Chapter 22. Primary loading uses the conservative end of the prescribed range; current estimated maxes are not prefilled. Accessory sets reduce on recovery weeks and in the later mesocycle. Week 12 uses a triple at RPE 8 and two back-off sets. If a movement provokes pain or radiating symptoms, modify or stop it. This is not a rehabilitation protocol.

## Privacy and portability
No analytics or network calls. Records are stored in the current browser/origin and do not sync across devices. Export JSON for backups; export CSV for analysis. Logged load × reps is based on entered loads and reps for checked sets, not a biomechanical measure of total work. For unilateral or dumbbell exercises, use a consistent recording convention.
