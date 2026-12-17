# MangaHub

MangaHub is a terminal app for finding manga, tracking your reading progress, getting new-chapter alerts and chatting with other readers. It stores manga metadata only, not manga pages.

Final project for Net-Centric Programming (IT096IU), International University, VNU-HCM.

**Team 1:** Le Huynh Thien (ITCSIU23036), Nguyen The Binh (ITCSIU23003)

## Architecture

```text
            HTTP, TCP, UDP, WebSocket              gRPC
  TUI  <------------------------------>  Backend  ------>  Catalog
cmd/tui                                cmd/backend       cmd/catalog
                                        backend.db        catalog.db
```

| Protocol | Port | What it does |
|---|---|---|
| HTTP | 8080 | Register, log in, search manga, save library and reading progress |
| TCP | 9090 | Push a progress update to the same user's other open TUIs |
| UDP | 9091 | Send new-chapter alerts to subscribed TUIs (best effort) |
| WebSocket | 8080 (`/ws`) | Live chat rooms |
| gRPC | 9092 | Backend asks the catalog to search, get details and release chapters |

## Run it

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
3. In the TUI, choose **Register** to create an account. Passwords need 8-72 characters with an upper-case letter, a lower-case letter and a digit.

The catalog adds 35 manga on its first start. Data is kept in `var/`.

## Keys

| Key | Action |
|---|---|
| `1` / `2` / `3` / `4` / `5` | Browser / Library / Discussion / Notifications / Status and help |
| `/` | Search manga |
| `a` | Add the selected manga to your library |
| `u` / `s` | In Library: update chapter / change status |
| `s` | In Notifications: turn chapter alerts off or on |
| `Ctrl+C` | Quit |

## Try every protocol

With the catalog and backend running, create the demo users `alice` / `Alice1234`, `bob` / `Bob12345` and `charlie` / `Charlie123`:

```bash
scripts/demo-accounts.sh
```

- **HTTP and gRPC:** log in and search for a manga.
- **TCP:** log in as `alice` in two TUIs and add a manga. Press `r` in the second Library, then update the chapter in the first. The second updates by itself.
- **WebSocket:** log in as `alice` and `bob`, then join the same room in Discussion.
- **UDP:** TUIs subscribe when you log in. Open Notifications, then release a chapter as admin:
  ```bash
  set -a; source .env; set +a
  scripts/release.sh one-piece
  ```

## Test

```bash
make test    # all tests
make race    # with the race detector
```

## Optional

- **Redis cache** for manga details: start Redis and set `REDIS_ENABLED=true` in `.env`.
- **Other settings** (ports, database paths, timeouts) are explained in `.env.example`.
- **Reset:** `scripts/reset-data.sh` stops programs started with `scripts/dev-up.sh` and deletes all local data.

## Known limits

- There is no TLS, so use it on a local network only.
- UDP alerts can be lost. The server counts alerts sent, not delivered.
- Chat history is kept in memory and is lost when the backend restarts.
