# Health-Log

Personal 5-habit, 50-day tracker. Single file `index.html`, served by GitHub Pages from `main` (/ root) at https://kaleycap.github.io/Health-Log/.

## Workflow
- Small changes (tweaks, fixes, copy/style changes): commit and push straight to `main`. They deploy automatically.
- Bigger changes (new features, anything touching saved data): use a branch and open a pull request for review.

## Data
- Habit data lives in the browser's localStorage under the key `habit50.v1`, not in the repo.
- Never break compatibility with existing saved data. If the shape must change, migrate old data on load.
