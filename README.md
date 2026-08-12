# Rally Stopwatch

A single-file, offline-first web page for manually logging the time an event occurs — built for a rally official pressing a button to snapshot the current system time.

No build step, no dependencies, no internet connection required. Open `rally-stopwatch.html` in any modern mobile browser and it works.

## Features

- **Live digital clock** — updates every tenth of a second
- **STOP button** — large, thumb-friendly button that snapshots the current system time
- **Notes** — optional free-text note per recorded time (e.g. car number, checkpoint name)
- **Delete protection** — deleting a time with a note attached requires confirmation; times without notes delete instantly
- **Automatic local persistence** — recorded times and notes are saved to the browser's `localStorage` and reload automatically if the page is refreshed or reopened on the same device
- **CSV export** — download the full list (sequence, time, date, ISO timestamp, note) as a `.csv` file at any point during or after the event
- **Mobile-optimized layout** — single-column, large touch targets, safe-area aware for notched devices


## Data & privacy

- All data stays on-device. Nothing is sent over a network — the page works fully offline and never makes external requests.
- Recorded times are stored in the browser's `localStorage`, which is specific to that browser and device. Clearing browser data, using a different browser, or switching devices will not carry the list over — export a CSV if you need a durable, portable record.
- Because storage is local, it's good practice to export a CSV periodically during a long event rather than relying solely on the on-page list.


## Files

| File | Purpose |
|---|---|
| `rally-stopwatch.html` | The complete application — HTML, CSS, and JavaScript in a single file |

