# AgentProof

- Start: `cp .env.example .env`, `docker compose up -d`, `python scripts/seed_dashboard.py`. Dashboard at http://localhost:5173, health at http://localhost:8000/health. Overwatch also uses port 8000, so stop it first.
- Check Python: `python -m pytest -q` in `sdk/`, `server/` and `demo_agent/`, one at a time. `sdk/tests` and `demo_agent/tests` share a package name and cannot run together. The server's integration tests skip without Postgres, so read the skip count before you call them passed.
- Lint from the root: `ruff check sdk/ server/ demo_agent/ scripts/`, with the version pinned in `.github/workflows/ci.yml`. The repo has never used `ruff format`, so do not run it.
- Check the dashboard, in `dashboard/`: `npm test`, `npx tsc -b`, `npx eslint . --ext ts,tsx`.
- Check the running, seeded app: `python scripts/demo_check.py` fails if a page breaks its rules. `python scripts/ui_audit.py` reports overflow, console errors and contrast at 1440 and 390 px, but always exits 0, so read its table.
- Replay mode of the demo agent needs no API key. The fixtures record a real run, so never edit them by hand.
- What the dashboard says is part of the product. An unmeasured metric is never shown as passing, `degraded` is never counted as `failed`, and generated data is never pooled with measured data. `PROGRESS.md` has the reasons.
