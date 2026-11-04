# LEVEL GYM — MVP prototype

## Quick test on Windows
1. Extract `level-gym-prototype.zip`.
2. Open `index.html` in Chrome or Edge.
3. Create your character, tap **Start Workout**, enter weight + reps, mark sets.
4. Finish workout to see estimated 1RM and updated levels.

## Test on iPhone
To use on iPhone, host the folder on a static HTTPS host (e.g. GitHub Pages or Netlify), open the URL in Safari, then choose **Share → Add to Home Screen**. A file opened on Windows is not automatically available on iPhone.

## Data
- Stored in browser localStorage on that device.
- Settings → Export JSON backs up data.
- Reset clears local data.
- No account, backend, or cloud sync.

## MVP limitations
- Fixed list of 10 exercises and default targets.
- Brzycki estimate is limited to 1–36 reps; estimates are most useful for lower rep ranges.
- Weight/reps are logged; estimated 1RM is calculated from valid sets.
- Prestige, true XP, configurable exercise catalog, full workout detail, and native iOS packaging are not implemented yet.
- Exercise targets are simplified to kg 1RM targets.
