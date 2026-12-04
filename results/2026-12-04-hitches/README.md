# Results: 2026-12-04, hitches

F1–F3 for DartNative on the same iPhone 12 (iOS 27.2.1, 60 Hz), complementing `results/2026-12-04/` and measured as in `results/2026-11-13-hitches/`.

Two of the six recorded runs could not be read, so the table has four runs from two installs instead of three from one (see "Method").

## Summary

Median of four runs, with each run in brackets: the first and second valid run of attempt 1, then of attempt 2.

| Metric | DartNative |
|---|---|
| F1 hitch time while scrolling (ms/s) | 0.1 [0.1, 0.2, 0.0, 0.0] |
| F2 hitches while scrolling | 0 or 1 [1, 1, 0, 0] |
| F3 hitch time on Product push/pop (ms/s) | 3.0 [3.5, 0.9, 2.6, 3.5] |

Apple's guidance for the hitch time ratio: under 5 ms/s good, 5–10 warning, over 10 critical.

## Method

- The same `testHitches` journey and Hitches + os_log recording as `results/2026-11-12-hitches/README.md`.
- **Two attempts.** Each installed the app alone, settled 180 s, ran three times, and uninstalled. In each, one trace was saved with a different set of tables and no `hitches` table, about twice the size of the others, and `tools/extract.py` cannot read it: run 2 of attempt 1 (`attempt-1/round-1/dartnative/hitches-2-failed-1`, where xctrace also reported lost log messages) and run 3 of attempt 2 (`round-1/dartnative/hitches-3-failed-1`). The journey itself completed in both. Why xctrace saved them this way is not known.
- **The first run of each attempt is the one comparable with the other apps.** It fetches the images (90 requests); the later runs read them from DartNative's disk cache (9 requests), as described in `results/2026-12-04/README.md`. The first runs are the first and third values in the brackets.
- `tools/bench.py` waited up to 1800 s for a trace to save, as in `results/2026-12-04/`. The watchdog for leftover app processes ran and did not fire.

## Files

| Path | Contents |
|---|---|
| `summary.json` | Median and quartiles of F1–F3 over the four valid runs |
| `round-1/dartnative/metrics.json` | Per-run values and phase durations of attempt 2 |
| `round-1/dartnative/hitches-<n>/` | Runner, xctrace, and replay logs per run (traces are kept locally) |
| `attempt-1/` | The same for attempt 1, with its own `measure.log` and `replay.log` |
| `measure.log`, `replay.log` | The driver run of attempt 2, and every request the replay server answered |

The device identifier and name are replaced with `<device-udid>` and `<device-name>` in the logs.
