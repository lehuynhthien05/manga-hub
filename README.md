# MangaHub

A terminal app to find manga, track your reading progress, get new-chapter alerts and chat with other readers. It stores manga metadata only, not manga pages.

Final project for Net-Centric Programming (IT096IU), International University, VNU-HCM.

**Team 1:** Le Huynh Thien (ITCSIU23036), Nguyen The Binh (ITCSIU23003)

## Architecture

Three Go programs run as separate processes. Each protocol has one job.

```mermaid
flowchart LR
    TUI["TUI<br/>cmd/tui"]
    Backend["Backend<br/>cmd/backend"]
    Catalog["Catalog<br/>cmd/catalog"]
    BDB[("backend.db<br/>users, library")]
    CDB[("catalog.db<br/>manga")]

    TUI -->|"HTTP :8080"| Backend
    Backend -->|"TCP :9090"| TUI
    Backend -->|"UDP :9091"| TUI
    TUI <-->|"WebSocket :8080/ws"| Backend
    Backend -->|"gRPC :9092"| Catalog
    Backend --- BDB
    Catalog --- CDB
```

| Protocol | What it does |
|---|---|
| HTTP | Register, log in, search manga, save library and reading progress |
| TCP | Push a progress update to the same user's other open TUIs |
| UDP | Send new-chapter alerts to subscribed TUIs (best effort) |
| WebSocket | Live chat rooms |
| gRPC | Backend asks the catalog to search, get details and release chapters |

## Run

You need Go 1.26+ and a C compiler (for SQLite).

1. Create the config file, then set `JWT_SECRET` (16+ characters) and `ADMIN_PASSWORD` in it:
   ```bash
   cp .env.example .env
   ```
2. Start each program in its own terminal, in this order:
   ```bash
   make run-catalog
   make run-backend
   make run-tui
   ```
3. In the TUI, choose **Register** to create an account:
   - Username: 3-32 letters, digits, `_` or `-`
   - Password: 8-72 characters with an upper-case letter, a lower-case letter and a digit

The catalog adds 35 manga on its first start. Data is kept in `var/`.

## Demo

With the catalog and backend running, create the demo users `alice` / `Alice1234`, `bob` / `Bob12345` and `charlie` / `Charlie123`:

```bash
scripts/demo-accounts.sh
```

| Protocol | Try this | You should see |
|---|---|---|
| HTTP, gRPC | Log in, search for a manga and press `a` to add it | Results from the catalog, then the manga in your library |
| TCP | Open Library as `alice` in two TUIs, then update a chapter in one | The other TUI updates by itself |
| WebSocket | Join the same room as `alice` and `bob`, then send a message | Both users see it |
| UDP | Log in, open Notifications, then release a chapter (below) | A new-chapter alert |

Release a chapter as admin:

```bash
set -a; source .env; set +a         # loads ADMIN_PASSWORD
scripts/release.sh one-piece        # next chapter
scripts/release.sh one-piece 1200   # or a chosen chapter, higher than the current one
```

## Keys

| Key | Action |
|---|---|
| `1` `2` `3` `4` `5` | Browser, Library, Discussion, Notifications, Status and help |
| `/` | Browser: search |
| `a` | Browser: add the selected manga to your library |
| `u` / `s` / `r` | Library: update chapter / change status / refresh |
| `s` | Notifications: turn alerts off or on |
| `Ctrl+C` | Quit |

## Project layout

| Path | Contents |
|---|---|
| `cmd/` | The three programs |
| `internal/backend/` | REST API, TCP hub, UDP notifier, WebSocket chat, gRPC client, cache |
| `internal/catalog/` | gRPC catalog service |
| `internal/tui/` | Terminal screens and network clients |
| `proto/` | gRPC contract and generated code |
| `pkg/protocol/` | Message formats shared by the programs |
| `data/` | Seed data (35 manga) |
| `scripts/` | Demo and development scripts |

## Test

```bash
make test    # all tests
make race    # with the race detector
```

## Options

- **Redis cache** for manga details: start Redis and set `REDIS_ENABLED=true` in `.env`.
- **Ports, database paths and timeouts:** see `.env.example`.
- **Reset:** stop the programs, then run `make reset-data`. This deletes all users, libraries and catalog changes.

## Known limits

- There is no TLS, so tokens travel in clear text.
- UDP alerts can be lost. The server counts alerts sent, not delivered.
- Chat history is kept in memory and is lost when the backend restarts.
- Opening the library asks the catalog once per manga (up to 8 calls at a time), so a very large library loads slowly.
