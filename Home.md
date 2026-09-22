# OpenLap — working notes

A fork of [LaurensVR3/OpenLap](https://github.com/LaurensVR3/OpenLap), a
PyWebView desktop app that renders telemetry overlays onto motorsport video.

This wiki holds the planning and domain notes for the fork. **Tracked work
lives in [Issues](https://github.com/mafreitas/OpenLap/issues)** — not in
committed markdown, so the repository itself stays clean.

## Pages

- **[Roadmap](Roadmap)** — every open item in execution order, with the
  reasoning behind the ordering.
- **[Verified Findings](Verified-Findings)** — defects reproduced by running
  the code, with the observed numbers.
- **[Domain Notes](Domain-Notes)** — VBOX format, sync offset semantics, clip
  timelines and delta calculation. The things that are easy to get wrong.
- **[Architecture](Architecture)** — how the app fits together.
- **[Agent Setup](Agent-Setup)** — rebuild the untracked agent configuration
  after cloning.

## Ground rules

This fork is **public**. Telemetry and video from real sessions carry GPS
traces and faces, and git history is permanent, so none of it may be committed.
The full rules — and a prompt that rebuilds them in a fresh clone — are on
**[Agent Setup](Agent-Setup)**.

Agent configuration is deliberately **untracked**: it is local working setup,
not project content, and it would otherwise ride along into pull requests sent
upstream.

`upstream`'s push URL is deliberately disabled in local clones. Nothing goes to
the parent project without an explicit decision.

## Status

All work currently sits on the `integration` branch. Splitting it back into
single-purpose pull requests is
[#18](https://github.com/mafreitas/OpenLap/issues/18), and is deliberately
last.

Both suites are expected green before any commit:

```bash
python -m pytest tests/ -q     # Python
npm run test:run               # JS (Vitest + jsdom)
```

**Check the exit code, not the printed summary.** These suites have printed a
full pass line while exiting non-zero.
