# Devin Office

Local-first dashboard of active Devin CLI/Desktop sessions and subagents: reads `sessions.db` read-only and renders live activity as a browser dashboard (animated circuit board).

## Why it exists

Watching agents work shouldn't require tunneling or a cloud account. Office is a single `daemon.py` — stdlib only, no pip install — serving `/api/state` plus the dashboard locally.

## Install

```bash
# no install needed — stdlib only
python3 daemon.py
# open http://localhost:4444
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `python3 daemon.py` | standalone mode: read store, serve dashboard |
| `/api/state` | JSON state endpoint the dashboard polls |

## What it touches

**Reads:** `sessions.db` read-only.
**Writes:** nothing; serves on localhost.

## Limitations

- Read-only observer; it never writes to Devin's stores.
- Localhost only — expose it through a tunnel only deliberately.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
