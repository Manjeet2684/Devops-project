# Task 1 — Gitea local setup (no Docker)

Gitea built **from source** on Windows and running at **http://localhost:3000** with **SQLite**. Admin dashboard verified. Docker was not used.

## What this task produced

| File | What it is |
| --- | --- |
| [NOTES.md](NOTES.md) | Project structure and architecture walkthrough |
| [SETUP_LOG.md](SETUP_LOG.md) | Commands, errors, SQLite config, port binding, environment audit |
| [LOOM_SCRIPT.md](LOOM_SCRIPT.md) | 2–3 minute speaking script (overview, structure, setup, learnings) |

## How it was built

1. Inventory the machine against `go.mod` (Go **1.27**) and `package.json` (Node >= 22.18, pnpm).
2. Install Go 1.27.0 (official zip; winget only had 1.26.7), GNU Make 4.4.1, pnpm 11.22.0.
3. `make frontend` then `make backend` (Gitea Makefile, not ad-hoc `go build` only).
4. `gitea.exe web` → listen `0.0.0.0:3000` → installer → SQLite `data/gitea.db` → dashboard.

## Git

- **upstream:** https://github.com/go-gitea/gitea.git — official project, never pushed.
- **origin:** https://github.com/Manjeet2684/Devops-project — this documentation.
- **branch:** `task1-gitea-local-setup` → PR into `main` on origin.

`.gitignore` already excludes `gitea.exe` (`*.exe`), `./gitea`, `data/`, `*.db`, and `custom/conf/app.ini`. Those stay on the laptop.

## Restart the server

```text
cd C:\Users\manme\Desktop\Devops\gitea
.\gitea.exe web
```

Then open http://localhost:3000
