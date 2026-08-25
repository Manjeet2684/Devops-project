# Gitea — project structure and architecture walkthrough

This is the meeting / Loom version of how Gitea is put together, and how we run it **from source on Windows without Docker**.

## What Gitea is

Gitea is a self-hosted Git service: repositories, pull requests, issues, wiki, packages, and Actions-style CI. It is not GitHub. It is a Go program you **compile and run**, the same way you would run any other backend.

## Mental model

```
Browser  →  gitea.exe (Go HTTP server on :3000)
                │
                ├─ HTML from templates/
                ├─ CSS/JS from public/assets/   (built from web_src/)
                ├─ SQLite file  data/gitea.db
                └─ Git repos    data/gitea-repositories/
```

Two build products have to exist before the UI looks right:

1. **Frontend** — Vite compiles `web_src/` into `public/assets/`.
2. **Backend** — `go build` produces `gitea.exe` (Unix: `./gitea`).

Skip the frontend and the server still starts; the pages are unstyled / broken.

## How a request is handled

Gitea’s own backend guidelines (`docs/guidelines-backend.md`) lock dependencies in one direction:

```text
cmd → routers → services → models → modules
```

| Layer | Folder | Job |
| --- | --- | --- |
| Process / CLI | `main.go`, `cmd/` | Parse flags, start `web`, `doctor`, … |
| HTTP | `routers/` | Map URL → handler. `routers/install` is the first-run wizard. |
| Business logic | `services/` | “What should happen?” (create repo, merge PR). |
| Persistence | `models/`, `modelmigration/` | Database structs, queries, schema migrations. |
| Shared libs | `modules/` | Config (`modules/setting`), Git, logging. |

A UI-only change usually lives in `web_src/` + `templates/`. A database change lives in `models/` + a new file under `modelmigration/`. That split is why the folders exist.

## Directory map

| Path | Role |
| --- | --- |
| `main.go` | Entrypoint. Hands off to `cmd/`. |
| `cmd/web.go` | Starts the HTTP server. If `INSTALL_LOCK` is false, serves the installer. |
| `routers/` | Routes: `web`, `api`, `install`, `private`. |
| `services/` | Business logic between routers and models. |
| `models/` | XORM models. Default SQLite driver: `models/db/driver_sqlite_modernc.go`. |
| `modules/setting` | Reads `custom/conf/app.ini`. Default HTTP port **3000**. |
| `templates/` | Go HTML templates. |
| `web_src/` | Frontend source (JS/TS, CSS, Vue). |
| `public/` | Static files + compiled assets. |
| `custom/conf/` | Runtime config. `app.example.ini` is the template. Real `app.ini` is gitignored. |
| `data/` | SQLite DB, repos, LFS. Gitignored. |
| `docs/` | Official developer docs we followed. |
| `Makefile` | Official build recipes (`make help`). |
| `go.mod` | Go module. **Go 1.27** / toolchain `go1.27.0`. |
| `package.json` | Frontend. Node `>= 22.18.0`, pnpm `>= 11.0.0`. |

## SQLite without a C compiler

Older Gitea used `mattn/go-sqlite3` (CGO → need gcc). This tree defaults to **`modernc.org/sqlite`** (pure Go). The Makefile sets `CGO_ENABLED=1` only if you pass tags like `sqlite_mattn`.

Local demo: no gcc, no Docker, one file on disk (`data/gitea.db`).

## First run vs every run after

1. `make frontend` then `make backend` (or `make build`).
2. `.\gitea.exe web` from the repo root.
3. **No `app.ini` yet** → installer at http://localhost:3000 (`Prepare to run install page`).
4. Submit the wizard (SQLite + admin user) → Gitea writes `custom/conf/app.ini` with `INSTALL_LOCK = true` and creates `data/gitea.db`.
5. Later starts skip the wizard and serve the real site (dashboard after login).

`app.ini`, `data/`, `*.db`, and `gitea.exe` are gitignored. They are **this machine’s runtime**, not source.

## Official commands (from this repo’s docs)

```text
make help          # list targets
make frontend      # pnpm install + vite
make backend       # go generate + go build
make build         # both
.\gitea.exe web    # listen on :3000
```

Docs: [docs/build-setup.md](docs/build-setup.md), [docs/development.md](docs/development.md).

## Git remotes (this working copy)

| Remote | URL | Purpose |
| --- | --- | --- |
| `upstream` | https://github.com/go-gitea/gitea.git | Official Gitea. **Never push.** |
| `origin` | https://github.com/Manjeet2684/Devops-project | Personal repo. Docs and PRs go here. |

Source inspected at `1680ac24e6` on Gitea `main`.

Windows Make note: the Makefile expects a Unix shell. We used GNU Make 4.4.1 plus Git for Windows `usr\bin` (`sh`, `rm`, `touch`). That is not Docker.

Full command log: [SETUP_LOG.md](SETUP_LOG.md). Spoken version: [LOOM_SCRIPT.md](LOOM_SCRIPT.md).
