# Domain notes

Things that are easy to get wrong, and were.

## Racelogic VBOX coordinates

Latitude and longitude are **signed minutes of arc** — not NMEA
`DDMM.MMMMM`, and not decimal degrees.

```
degrees = minutes / 60.0
```

Positive latitude is **North**. Positive longitude is **West** — the opposite
of the usual convention, so a European circuit has a *negative* longitude in a
VBO file.

Decoding this as NMEA puts a North American circuit in Saudi Arabia. Some
dialects additionally write a hemisphere letter, in which case the value is
unsigned and the letter carries the sign — applying both gives a double
negation.

Verified by cross-checking a dashcam's burned-in GPS against the telemetry:
two independent receivers, agreeing to within 0.5 m.

## Sync offset semantics

```
vid_t = sync_offset + telemetry_elapsed
```

The offset is **the video time at telemetry t = 0**. It is not the video time
at the start of lap 1, and telemetry t = 0 is usually pit-out — the start of an
outlap that never crosses the line.

This distinction caused real confusion: an offset near 120 s and a "lap 1
start" near 250 s are both correct and describe different instants.

Note also that a lap-timing gate in the telemetry rarely coincides with the
painted start/finish line. A gate roughly 86 m from the line accounts for a
couple of seconds of apparent disagreement.

## Multi-clip recordings

Dashcams split a session into sequential clips. `ClipTimeline` maps a virtual
timeline onto `(clip index, local time)`.

Two traps:

1. **Replacing `src` fires `abort` for the *old* resource** (per the HTML
   spec). An `abort` listener intended to clean up a failed swap therefore
   fires at *every* clip boundary and breaks continuous playback. jsdom cannot
   catch this because `load()` is mocked — it only shows up in the real app.
2. **`vid.play()` returns `undefined` in jsdom**, so `vid.play().catch(...)`
   throws there while working in a browser. Guard it:
   `const p = vid.play(); if (p && p.catch) p.catch(...)`.

## Delta time

Delta is **distance-based**, not time-based: it compares elapsed time at the
same cumulative distance along the lap.

The distance is measured along the car's *own* driven line, which is why a
wider line reads as further round the lap than a tighter one — see
[#13](https://github.com/mafreitas/OpenLap/issues/13).

When there is nothing to compare against, the delta is **0.0, never `None`**.
Four gauge styles (Numeric, Bar, Line, Dial) do arithmetic on the value and
raise `TypeError` on `None`; `overlay_worker` catches that and silently drops
the gauge, so a `None` delta makes gauges vanish rather than show an error.

Delta is meaningful only for timed laps. An outlap starts in the pits and a
trailing part-lap stops partway round, so neither is comparable to a flying
lap — measuring them produced tens of seconds of nonsense.

## Dual rendering stacks

Every gauge exists **twice**:

| Stack | Location | Used for |
|---|---|---|
| JS Canvas | `frontend/js/gauges/*.js` | live preview |
| Python/matplotlib | `styles/*.py` | video export |

Changing one without the other makes the preview lie about what the export will
produce. This is the single most load-bearing rule in the project, and
[#1](https://github.com/mafreitas/OpenLap/issues/1) is an active violation of
it.

## Testing traps

- **Check the exit code.** Both suites have printed a full pass line while
  exiting non-zero. `| tail -1` hides this; so does reading the summary.
- **Never resolve a stash or rebase conflict with `git checkout --theirs .`**
  It silently destroyed nine test classes here, and the suite stayed green
  afterwards *because the assertions were gone*.
- **zsh does not word-split unquoted variables** the way bash does. A linter
  invoked as `ruff $FILES` receives one giant path and cheerfully reports "all
  checks passed".
