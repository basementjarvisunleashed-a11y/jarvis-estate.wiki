# Watchtower

Honest uptime monitoring for a personal AI estate. One script, one manifest, one status page.

## The idea

Most status pages answer "is it up?" Watchtower answers the more useful question: *what is each service doing, and is that what the operator asked for?*

A service the operator deliberately paused reads as **paused** — a decision, not an outage. A service that cannot be observed reads as **unknown** — insufficient observation, not a guess. That distinction is the whole point.

## How it works

- `watchtower.py` — stdlib-only Python, no dependencies.
- `services.yaml` — the service manifest: what is watched and how.
- An hourly sweep regenerates `status.json` (machine-readable) and `STATUS.md` (human-readable), with real timestamps and real service states.
- The sweep is silent unless something is degraded. Exit code is 0 unless something is `degraded`.

## States

- **operational** — running as the operator expects.
- **paused** — stopped by operator intent. Rendered as paused, never down.
- **degraded** — observed impairment threatening an outcome. This is the only state that makes noise.
- **unknown** — cannot be established through observation. A check limitation, not a verdict.

## Run it

```bash
python3 watchtower.py --services services.yaml --out .
```

← [Home](Home)