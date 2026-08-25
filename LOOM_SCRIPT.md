# Loom script — Gitea local setup (about 2.5 minutes)

Speak at a normal pace. Do not rush the error stories; those are the learning.

---

**[0:00–0:25 | Overview — show http://localhost:3000 signed in]**

Hi — this is Task 1: Gitea running locally from source, with no Docker.

Gitea is a self-hosted Git service. I compiled it on Windows, stored data in SQLite, and it is listening on port 3000. What you are looking at is the admin dashboard after the first-run installer.

The point of the exercise is not clicking Docker Compose. It is: discover the machine, install the real toolchain, use the project’s Makefile, and keep secrets and binaries out of git.

**[0:25–1:05 | Structure — briefly scroll NOTES.md / repo folders]**

The repo is a normal Go + frontend monorepo.

`main.go` starts the process. `cmd/web.go` is the HTTP server. Routes live in `routers/`, business logic in `services/`, database code in `models/`. Frontend source is `web_src/`; Vite writes CSS and JS into `public/assets/`. Runtime files go under `custom/conf/app.ini` and `data/` — those are gitignored.

Dependencies only flow one way: command line, then routers, then services, then models, then modules. That is why a CSS change and a database change are not the same kind of PR.

SQLite is compiled in by default. This version uses a pure-Go driver, so I did not need gcc.

**[1:05–2:05 | Setup steps — show SETUP_LOG.md headings]**

Phase 0 was inventory. Git and Node were already fine. Missing: Go 1.27, GNU Make, and pnpm. Gitea’s `go.mod` pins Go 1.27. Winget only had 1.26.7, so I installed the official 1.27 zip instead of the wrong version.

Make came from winget. pnpm could not be enabled into Program Files — permission error — so Corepack wrote shims into my user folder.

Then `make frontend` and `make backend`. Frontend took about three and a half minutes. Backend was a cold compile, about sixteen minutes, and produced `gitea.exe`.

`gitea.exe web` bound to `0.0.0.0:3000`. First visit was the Initial Configuration page. I completed that in the browser with SQLite. Database file is `data/gitea.db`. After that, `INSTALL_LOCK` is on, and the dashboard loads.

**[2:05–2:35 | Learnings]**

Three things I would repeat in a team setting:

One — match the version in `go.mod`, not “whatever winget calls latest.”

Two — on Windows, GNU Make still needs Unix tools (`sh`, `rm`, `touch`). Git for Windows already has them; you put them on PATH. That is not a container workaround.

Three — check `.gitignore` before you commit. The binary, `data/`, `*.db`, and `app.ini` stay off the remote. Documentation goes to my personal GitHub repo, never to upstream `go-gitea/gitea`.

That is the local setup. Thanks.

---

**On-screen checklist while recording**

1. Browser: http://localhost:3000 (dashboard).
2. Terminal: `go version` → `go1.27.0`.
3. File tree: `cmd/`, `routers/`, `web_src/`, `data/` (do not open `app.ini` on camera — it has secrets).
4. Close on GitHub PR tab for `task1-gitea-local-setup`.
