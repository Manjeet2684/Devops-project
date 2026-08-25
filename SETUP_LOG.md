# SETUP_LOG.md — Gitea local (no Docker)

Date: 2026-08-25
Machine: Windows NT 10.0.26200, AMD64
Repo path: `C:\Users\manme\Desktop\Devops\gitea`
Gitea commit inspected: `1680ac24e6` (`main`)

Honest record: commands, exact errors, root cause, fix, verification. Architecture: [NOTES.md](NOTES.md).

**Never committed:** `gitea.exe`, `data/`, `*.db`, `custom/conf/app.ini`, tokens, passwords.

---

## Environment audit (final)

| Tool | Installed | Required | Status |
| --- | --- | --- | --- |
| OS + arch | Windows NT 10.0.26200, AMD64 | 64-bit Windows | OK |
| Git | 2.55.0.windows.3 | current 2.x | OK |
| Go | go1.27.0 windows/amd64 | go 1.27 / toolchain go1.27.0 (`go.mod`) | OK |
| GOROOT | `C:\Users\manme\sdk\go1.27.0` | same as installed toolchain | OK |
| Node | v24.18.0 | >= 22.18.0 | OK |
| npm | 11.16.0 | not required (pnpm is) | OK |
| pnpm | 11.22.0 | >= 11.0.0 / lockfile `pnpm@11.22.0` | OK |
| gcc/clang | not installed | not required for default SQLite | OK (skipped) |
| GNU Make | 4.4.1 (ezwinports, Windows32) | GNU Make | OK |
| Git LFS | 3.7.1 | tests only | OK |

PATH used for `make` (this session):

```
C:\Users\manme\sdk\go1.27.0\bin
C:\Users\manme\AppData\Local\pnpm
C:\Users\manme\AppData\Local\Microsoft\WinGet\Packages\ezwinports.make_Microsoft.Winget.Source_8wekyb3d8bbwe\bin
C:\Program Files\Git\usr\bin
```

`SHELL=C:\Program Files\Git\usr\bin\sh.exe` so Makefile recipes can run `rm` / `touch`.

---

## Phase 0 recap

Before installs: Go missing, Make missing, pnpm missing. Node/Git already new enough. gcc not needed (default driver is `modernc.org/sqlite`).

---

## Installs (no Docker)

### 1. GNU Make — succeeded (PATH catch)

**Command:** `winget install --id ezwinports.make -e --accept-source-agreements --accept-package-agreements --disable-interactivity`

**Why:** [docs/build-setup.md](docs/build-setup.md) says MSYS2 or Chocolatey. Chocolatey was not installed. `ezwinports.make` 4.4.1 is real GNU Make (GnuWin32 3.81 is too old).

**Binary:** `C:\Users\manme\AppData\Local\Microsoft\WinGet\Packages\ezwinports.make_Microsoft.Winget.Source_8wekyb3d8bbwe\bin\make.exe`

**Error:** `make` not found in the same PowerShell session after install.

**Root cause:** winget updated the *user* PATH; the current process keeps the old PATH.

**Fix:** Prepend the WinGet package `bin` directory for this session.

**Verify:** `GNU Make 4.4.1` / `Built for Windows32`

### 2. pnpm — Corepack EPERM

**Attempt:** `corepack enable`

**Exact error:**

```
Internal Error: EPERM: operation not permitted, open 'C:\Program Files\nodejs\pnpm'
Error: EPERM: operation not permitted, open 'C:\Program Files\nodejs\pnpm'
```

**Root cause:** default Corepack shims write under `C:\Program Files\nodejs\` (Administrator).

**Fix:**

```
corepack enable --install-directory C:\Users\manme\AppData\Local\pnpm
corepack prepare pnpm@11.22.0 --activate
```

**Verify:** `pnpm -v` → `11.22.0`

### 3. Go 1.27.0 — winget too old

**Finding:** `winget show GoLang.Go --versions` latest is **1.26.7**. `go.mod` needs **1.27.0**.

**Fix:** official zip `https://dl.google.com/go/go1.27.0.windows-amd64.zip` (78,924,880 bytes) extracted under `C:\Users\manme\sdk\`.

**Error:** PowerShell `Expand-Archive` left PID 23656 running ~7+ minutes after `go.exe` already worked.

**Root cause:** `Expand-Archive` is slow/sticky on a toolchain zip with thousands of small files. Files were already on disk.

**Fix:** stop that process, rename `sdk\go` → `sdk\go1.27.0`, add `bin` to user PATH.

**Verify:** `go version go1.27.0 windows/amd64`

### 4. Make needs Git’s Unix tools

Makefile recipes use `rm`, `touch`, bash-style syntax.

**Fix:** Git for Windows `usr\bin` on PATH; `SHELL` set to `sh.exe`. Not Docker.

**Verify:** `make help` lists `build`, `frontend`, `backend`, …

---

## Phase 1 — Inspect

Workspace already cloned. Did not clone again. Inspected remotes, `go.mod`, `package.json`, Makefile, `docs/build-setup.md`, `docs/development.md`, `main.go`, `cmd/web.go`, SQLite driver.

Wrote [NOTES.md](NOTES.md). No errors.

---

## Phase 2 — Build

### `make frontend` — exit 0 (~3.5 min)

22:49:56 → 22:53:29 (+05:30). pnpm 916 packages, Vite `✓ built in 1m 7s`.

**Warning (not a failure):**

```
[WARN] Tarball download average speed 47 KiB/s (size 48 KiB) is below 50 KiB/s: https://registry.npmjs.org/vanilla-colorful/-/vanilla-colorful-0.7.2.tgz (GET)
```

**Verify:** `public/assets/.vite/manifest.json` exists.

### `make backend` — exit 0 (~16 min)

22:53:59 → 23:10:01 (+05:30). Cold `go generate` + `go build -v`.

**Verify:** `gitea.exe` 116,049,408 bytes. `gitea.exe help` → `1.28.0+dev-411-g1680ac24e6 built with go1.27.0`.

---

## Phase 3 — Run, SQLite, port binding

### Pre-install start

Port 3000 free. No `app.ini`. No `data/`.

**Command:** `.\gitea.exe web` (repo root)

**Log (verbatim):**

```
Starting Gitea on PID: 7760
Gitea version: 1.28.0+dev-411-g1680ac24e6 built with go1.27.0
* RunMode: prod
* AppPath: C:/Users/manme/Desktop/Devops/gitea/gitea.exe
* WorkPath: C:\Users\manme\Desktop\Devops\gitea
* CustomPath: C:\Users\manme\Desktop\Devops\gitea\custom
* ConfigFile: C:\Users\manme\Desktop\Devops\gitea\custom\conf\app.ini
Prepare to run install page
Listen: http://0.0.0.0:3000
AppURL(ROOT_URL): http://localhost:3000/
Starting new Web server: tcp:0.0.0.0:3000 on PID: 7760
```

**Port binding:** process listens on **all interfaces** `0.0.0.0:3000` (IPv4). Browser uses `http://localhost:3000/`.

**HTTP before installer submit:** status 200, title `Installation - Gitea: Git with a cup of tea`, body contains `Initial Configuration` and `sqlite3`. CSS/JS from the frontend build were referenced.

### After installer (admin dashboard verified by operator)

Installer wrote `custom/conf/app.ini` (`INSTALL_LOCK = true`). Non-secret settings only:

| Setting | Value |
| --- | --- |
| `APP_NAME` | Gitea: Git with a cup of tea |
| `RUN_USER` | manme |
| `WORK_PATH` | `C:\Users\manme\Desktop\Devops\gitea` |
| `RUN_MODE` | prod |
| `database.DB_TYPE` | **sqlite3** |
| `database.PATH` | `C:\Users\manme\Desktop\Devops\gitea\data\gitea.db` |
| `server.HTTP_PORT` | **3000** |
| `server.DOMAIN` | localhost |
| `server.ROOT_URL` | http://localhost:3000/ |
| `server.APP_DATA_PATH` | `...\gitea\data` |
| `repository.ROOT` | `...\gitea\data\gitea-repositories` |
| `security.INSTALL_LOCK` | true |

SQLite still has a leftover `HOST = 127.0.0.1:3306` in `app.ini` (MySQL-shaped default). Gitea uses **`PATH`** for sqlite3, not HOST.

**DB file:** `data\gitea.db` present (about 2.1 MB after first use).

Secrets in `app.ini` (`INTERNAL_TOKEN`, JWT secrets, etc.) were **not** copied here and will **not** be committed.

Operator confirmed the **admin dashboard** at http://localhost:3000 after login.

---

## `.gitignore` verification (before any commit)

| Path | Ignored by | Why |
| --- | --- | --- |
| `gitea.exe` | `.gitignore:39` `*.exe` | Windows binary |
| `./gitea` | `.gitignore:57` `/gitea` | Unix binary name |
| `data/` | `.gitignore:64` `/data` | runtime repos + DB dir |
| `data/gitea.db` | `/data` (and `*.db` at line 53) | SQLite file |
| `custom/conf/app.ini` | `.gitignore:62` `/custom/*` | generated config + secrets |
| `node_modules/` | `.gitignore:73` `/node_modules` | frontend deps |

`git check-ignore -v` confirmed each of the above. No ignore-rule change was required.

---

## Git remotes and docs branch

Intended layout (never push to Gitea upstream):

| Remote | URL |
| --- | --- |
| `upstream` | https://github.com/go-gitea/gitea.git |
| `origin` | https://github.com/Manjeet2684/Devops-project |

Branch: `task1-gitea-local-setup` — documentation files only (`README.md`, `NOTES.md`, `SETUP_LOG.md`, `LOOM_SCRIPT.md`). Not the Gitea source tree, not `gitea.exe`, not `data/`.

---

## What we did not do

- No Docker / Compose / container workaround.
- No gcc (default SQLite is pure Go).
- No push to `go-gitea/gitea`.
- No commit of secrets, `app.ini`, `*.db`, or binaries.

## Restart later

```
cd C:\Users\manme\Desktop\Devops\gitea
.\gitea.exe web
```

Open http://localhost:3000
