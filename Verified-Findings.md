# Verified findings

Defects reproduced by running the code, with the numbers observed. Recorded
here because several were first written up from reading, and three of those
write-ups turned out to be wrong.

## Lap durations are one sample short — [#2](https://github.com/mafreitas/OpenLap/issues/2)

`_assign_laps_from_gate` assigns the gate-crossing sample to the *next* lap,
but a lap is timed `pts[-1] - pts[0]` over its own bucket. Every lap loses
exactly one sample interval.

Measured across a real 25 Hz session, all 15 laps:

```
 lap   reported  start->start     diff
   1    115.240       115.280    0.040
   2    112.960       113.000    0.040
  10    107.440       107.480    0.040
  13    151.440       151.480    0.040
```

Systematic, and always in the flattering direction.

## Divergent tag-convention votes — [#3](https://github.com/mafreitas/OpenLap/issues/3)

The scanner votes over the folder; auto-sync votes again over the session.
A 2-clip session where one clip was copied off the card (losing its mtime, so
it abstains) drops below `_CLOSE_TIME_MIN_CLIPS` and flips the verdict:

```
scanner   (14 clips, whole folder) -> True
auto_sync ( 2 clips, this session) -> False

correct verdict (close=True)   -> gap inserted =  0.00s
auto_sync's verdict (False)    -> gap inserted = 29.00s
```

29 s of phantom gap is about a third of a lap.

## GPS-less delta depends on export scope — [#5](https://github.com/mafreitas/OpenLap/issues/5)

The fallback normalises by `job.duration` rather than the lap's. Same frame,
120 s lap against a 100 s reference, at lap-elapsed 60 s:

```
lap export      (job.duration=120)  -> +10.000s
clip export     (job.duration=300)  -> +40.000s
full session    (job.duration=1800) -> +56.667s
```

## Distance along the driven line ≠ track position — [#13](https://github.com/mafreitas/OpenLap/issues/13)

Two circular laps, identical duration, identical angular progress, radius
differing by 1%. At half distance the delta reads **−0.500 s** — neither car is
ahead.

## OSM selection picks the pit lane — [#16](https://github.com/mafreitas/OpenLap/issues/16)

`auto_select` compares centroids only. Against the cached candidates for a real
circuit:

```
   osm_id                         name    median err
434816924   Mid-Ohio Sports Car Course       159.1 m
444205375   Motor Raceway (partial)           54.3 m
444205379   Pit Lane          <-- selected   296.9 m
1315957511  The Keyhole                      706.5 m
1315957514  Carousel                         475.4 m
```

No candidate fits well. OSM splits the circuit across partial ways, so
selection alone cannot fix this.

## Corrections to earlier write-ups

Three entries were wrong when first written from reading rather than running:

| Claim as written | Actual |
|---|---|
| OSM ways a median **29 m** from the racing line | **296.9 m**, and it is the *pit lane* |
| Close-time vote "requires all clips" to agree | Requires **80%** (`_CLOSE_TIME_AGREEMENT = 0.8`) |
| ffmpeg/exiftool always make mtime == creation_time | Neither reliably does; both normally stamp mtime at operation time |

A fourth was understated: four editor lifetime issues were filed as "latent,
none currently reachable". All four reproduce.

The lesson is cheap to state and was expensive to learn: **a diagnosis written
from reading the code is a hypothesis, not a finding.**
