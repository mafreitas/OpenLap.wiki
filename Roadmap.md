# Roadmap

Open work in execution order. Severity:

- **P1** — wrong output a user would trust
- **P2** — visible defect
- **P3** — feature or refinement

`verified` means the behaviour was reproduced by running the code rather than
inferred by reading it. See [Verified Findings](Verified-Findings).

## P1 — wrong numbers

| # | Item | Notes |
|---|------|-------|
| [1](https://github.com/mafreitas/OpenLap/issues/1) | Preview ignores the configured delta reference mode | `verified` · hits the **default** config |
| [2](https://github.com/mafreitas/OpenLap/issues/2) | VBOX lap durations one sample short | `verified` · 0.040 s per lap, always flattering |
| [3](https://github.com/mafreitas/OpenLap/issues/3) | Auto-sync and scanner vote separately on tag convention | `verified` · 29 s phantom gap |

## P2 — visible defects

| # | Item | Notes |
|---|------|-------|
| [4](https://github.com/mafreitas/OpenLap/issues/4) | Outlier clip still corrected with the majority | do alongside #3 |
| [5](https://github.com/mafreitas/OpenLap/issues/5) | GPS-less delta depends on export scope | `verified` · non-GPS sources only |
| [6](https://github.com/mafreitas/OpenLap/issues/6) | Out-of-order lap requests revert the preview | `verified` · **must precede #7** |
| [7](https://github.com/mafreitas/OpenLap/issues/7) | Prefetch session telemetry | needs #6 |
| [8](https://github.com/mafreitas/OpenLap/issues/8) | Reference ghost path invisible in editor | falls out of #7; reference from #1 |
| [9](https://github.com/mafreitas/OpenLap/issues/9) | Preview supplies no sector or reference data | `verified` · wider than #8 |
| [10](https://github.com/mafreitas/OpenLap/issues/10) | File-meta cache mutated outside its lock | |
| [11](https://github.com/mafreitas/OpenLap/issues/11) | Camera clock offset solved but never shown | reduces #15 and #17 |

## P3 — features and refinements

| # | Item | Notes |
|---|------|-------|
| [12](https://github.com/mafreitas/OpenLap/issues/12) | Ideal-lap reference from best sectors | |
| [13](https://github.com/mafreitas/OpenLap/issues/13) | Delta keys off own line, not track position | `verified` · −0.500 s on identical pace |
| [14](https://github.com/mafreitas/OpenLap/issues/14) | Editor lifetime cleanups | four reproduced |
| [15](https://github.com/mafreitas/OpenLap/issues/15) | Close-time vote rejects a DST-spanning session | |
| [16](https://github.com/mafreitas/OpenLap/issues/16) | OSM auto-selection picks the pit lane | `verified` · 296.9 m error |
| [17](https://github.com/mafreitas/OpenLap/issues/17) | mtime == creation_time ambiguity | `verified` |
| [18](https://github.com/mafreitas/OpenLap/issues/18) | Re-split integration into pull requests | **last** |

## Why this order

The three P1s produce numbers a driver would act on, so they come first
regardless of how cheap the P2s are.

**#1 leads** because it is the only defect that misfires on a *default*
install, and because #8 and #9 both need it to define what "the reference lap"
means. **#6 must precede #7** — prefetch multiplies concurrent requests and
converts that race from unlikely into routine.

**#18 is last by construction.** Splitting earlier means re-splitting after
every subsequent fix.

## Closed

- **Rotation balance gauge** — removed rather than repaired (`639a108`). It
  measured balance in world axes rather than relative to the turn, so identical
  handling read as oversteer in one direction and understeer in the mirror
  (+4.765 vs −4.765 °/s). Separately, four of the five loaders hard-code
  `gyro_z = 0.0`, so it painted a constant −20.235 °/s understeer that no
  sensor had measured. Judged not worth fixing. The VBOX gyroscope mapping
  stays — `gyro_z` feeds `compute_lean_angle`.
