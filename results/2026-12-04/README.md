# Results: 2026-12-04

One more build of the same shop app, DartNative 1.10.1, measured on the same iPhone 12 with the same protocol as `results/2026-11-13/`. Unlike the other apps, this one was written by the DartNative team, not built by an AI from the prompt (see "The app").

DartNative was measured alone, on iOS 27.2.1 instead of 27.2, and the run was interrupted several times (see "How this run differs"). Compare it with the earlier results with that in mind.

## Summary

Median, with the interquartile range in parentheses, pooled over both rounds.

| Metric | DartNative |
|---|---|
| L1 launch → first frame (ms) | 111 (104–145) |
| L2 launch → content (ms) | 246 (206–308) |
| M1 memory after launch (MB) | 38 (37–40) |
| M2 peak memory (MB) | 93 (90–100) |
| M3 memory after journey (MB) | 79 (76–86) |
| C1 CPU time over journey (s) | 73.0 (72.8–73.5) |
| C2 avg CPU while scrolling (%) | 15.3 (15.2–15.3) |
| C2 peak CPU while scrolling (%) | 41 (40–44) |
| N1 requests per journey | 198 on a round's first journey, then 31 (44 once) ¹ |
| N1 MB per journey | 5.7 on a round's first journey, then 0.2 (0.8 once) ¹ |
| S2 `.app` size (MB) | 12.7 |
| Launches / journeys | 20 / 6 |

¹ See "Reading the numbers": journeys after a round's first fetch almost no images.

F1–F3 are in `results/2026-12-04-hitches/`. E1 was not measured (the device was charging).

## The app

`apps/dartnative/` at commit 3747613, contributed by the DartNative team in whiskerrs/benchmarks#4. It replaces the AI-built DartNative app of `results/2026-11-13/`, which was never run. Its `NOTES.md` describes it as a port of the Flutter app (`apps/flutter`) to DartNative.

- **This is not an AI build.** No prompt, transcript, wall time, or cost exists for it, and `results/ai-runs/dartnative/` still records the earlier AI build, not this app.
- The app code was not reviewed against the prompt for this run. The journey and the hitch journey both pass.
- Checkout opens Safari, not an in-app browser (`NOTES.md`, "Not met or not verified"). The journey does not reach checkout.
- **Build.** DartNative 1.10.1 with `dartnative_http` 1.1.2 and `dartnative_url_launcher` 1.0.1 (`BUILD.md` names 1.10.0, 1.1, and 1.0), Xcode 27.2. `dn build ios --release` signs with the project's configured development team, so the measured build is `dn build ios --release --config-only` followed by `xcodebuild` with our team, passed to `tools/measure.py` with `--app-path`.

## How this run differs from `results/2026-11-13/`

- iOS 27.2.1 (27.2 before), and no other app was measured in the same session.
- **`tools/bench.py` waits up to 1800 s for xctrace to save a journey trace (600 s before).** Saving a DartNative Activity Monitor trace took 6–10 minutes.
- **A leftover app process blocked a launch.** At round 1's launch 6, xctrace stayed blocked launching the app while a process of an earlier launch was still alive on the device. That process was killed by hand (`watchdog.log`) and the launch was retried once. A watchdog that kills such a process ran for the rest of the session and did not fire.
- **Round 1 was measured in two sessions.** Journey 1 was retried once after xctrace stopped recording (`activity-1-failed-1`). Journey 2's first attempt recorded a complete trace, but the save exceeded the 600 s wait and the driver stopped (`activity-2-failed-1`). Journeys 2 and 3 were then run in a resumed session without reinstalling the app.
- Round 2 was measured in one session with no retry. An earlier attempt at round 2 stopped at launch 7 when the device disconnected; it and the previous night's attempts are not part of these results.
- As before: two rounds, device charging, the app reinstalled per round and settled 180 s, 10 launches after one discarded warm-up and 3 journeys under Activity Monitor + os_log.

## Reading the numbers

- **N1 and the image cache.** DartNative's image pipeline caches on disk and serves images across launches without revalidation, even after the replay server's `max-age=60` (`apps/dartnative/NOTES.md`). The first journey after an install makes 198 requests (5.7 MB); later ones make 31 (0.2 MB), and 44 (0.8 MB) once. Whisker behaves the same way in `results/2026-11-11/`; the other apps fetch images on every journey.
- **Memory on a first journey.** The two first journeys, the ones comparable with apps that fetch every time, have M2 103 and 99 MB and M3 88 and 85 MB. The four later journeys have M2 89–94 MB and M3 76–79 MB. C1 and C2 do not differ between them.
- **L1 and L2.** L1 is 90–114 ms in 13 of 20 launches and 139–235 ms in the rest. L2 is 182–385 ms in 18 launches, with 473 ms on round 1's first launch and 873 ms on its eighth, where L1 was 104 ms.
- **Round-to-round.** Rounds agree within a few percent except L2 (250 → 227 ms).

## Files

| Path | Contents |
|---|---|
| `summary.json` | Medians and quartiles pooled over both rounds (its N1 pools first and later journeys) |
| `round-<r>/dartnative/metrics.json` | Per-trial values and the per-run summary |
| `round-<r>/dartnative/launch-<n>.log`, `activity-<n>/` | xctrace, runner, and replay logs per trial (traces are kept locally) |
| `round-1/dartnative/activity-<n>-failed-1/` | The two failed journey attempts of round 1 |
| `measure.log` | The driver run for round 1 up to the stop in journey 2 |
| `measure-resume.log` | Round 1's journeys 2 and 3 (logged as `activity-1` and `activity-2`), then the round 2 attempt that stopped at launch 7 |
| `measure-round-2.log` | The driver run for round 2 |
| `replay-round-1-part-1.log`, `replay-round-1-part-2.log`, `replay.log` | Every request the replay server answered: round 1 before and after the resume, and round 2 |
| `watchdog.log` | Leftover app processes killed on the device |

The device identifier and name are replaced with `<device-udid>` and `<device-name>` in the logs.
