# Hupomnemata

My self-hosted productivity system: a to-do server and web app, plus a macOS menu bar companion that turns "today's list" into focus sessions and keeps distracting sites closed while I work.

![Hupomnemata: the menu bar popover beside the web app](docs/0-hero.png)

> Inspired by projects in the community. The server and web app build on an AGPL-3.0 open-source to-do app; my additions are listed in [NOTICE.md](NOTICE.md). All screenshots use made-up tasks.

*Hupomnemata* is the Greek word for the personal notebooks people kept to collect what they'd read and planned, a place to come back to rather than a feed. That was the brief.

## The problem

My tasks lived in one app, my focus timer in another, a site blocker in a third, and none of them knew about each other. Starting a focus session meant opening three things; the record of what I'd actually worked on was nowhere. I also wanted my task data on a server I control, with backups I hold the keys to.

## What it does

**On the server and web (self-hosted, local-first):** tasks, projects, a Today view, calendar and board, habits, time tracking, calendar feeds, offline sync, encrypted backups, and an MCP endpoint for AI assistants.

**What I added:**
- **Menu bar app (macOS):** the Today list with one-click check-off and Undo; a scratchpad that sends one task per line; a pomodoro that writes each stretch of focus back to the server as a time entry (even if the Mac slept or was offline); a breathing exercise logged as a daily habit; Spotify focus playlists that play on focus and pause on breaks; meditation reminders on a schedule.
- **Site blocking:** groups of sites blocked during focus, on a schedule, or after a daily allowance. The groups live on the server (REST routes, export and import), so they follow you between Macs. Blocked tabs, in every Chrome process, land on a calm "blocked" page served by the server.
- **Calendar fix:** cancelled Outlook meetings, which Outlook publishes as free events titled "Canceled:", no longer clutter subscribed calendars.
- **Brand layer:** Newsreader headings and IBM Plex Mono, self-hosted.

## How it works

```mermaid
flowchart LR
  subgraph Mac
    MB[Menu bar app<br/>Tauri + React] -- Apple Events --> CH[Chrome tabs]
    MB -- Keychain --> TK[(API token)]
    MB -- AppleScript --> SP[Spotify]
  end
  MB -- REST API --> S[Go server]
  W[Web app / PWA<br/>React] -- sync --> S
  S --> DB[(SQLite)]
  S -- encrypted --> B[(S3-compatible backups)]
  S -- serves --> BP[Blocked page]
  CH -. redirected to .-> BP
  F[Calendar feeds] --> S
```

The server is one Go binary with one SQLite file. The web app keeps a full local copy and syncs changes when it's online.

The menu bar app is a small Tauri 2 shell around a React popover. Requests leave from Rust through Tauri's HTTP plugin, and a capability allowlist means the popover can only reach the configured server or `localhost`. Focus sessions go into a local ledger first and drain to the server with derived idempotency keys, so a session finished offline is written once, never twice. The blocker checks every running Chrome by process id over Apple Events, so a second profile or a headless Chrome can't slip past it. The Today rule is a port of the web app's, and a shared test vector runs in both packages so the two can't drift apart.

## Screenshots

| | | |
|---|---|---|
| ![Today, dark](docs/1-menubar-today.png) | ![Today, light, two done](docs/2-menubar-today-light.png) | ![Scratchpad](docs/3-menubar-scratchpad.png) |
| Menu bar: Today, focus and sound | Check-off with Undo, light theme | Scratchpad: one line, one task |
| ![Settings](docs/4-menubar-settings.png) | ![Sign in](docs/5-menubar-signin.png) | ![Web: Today](docs/6-web-today.png) |
| Focus, sound and meditation settings | Sign in with a server and an API token | Web app: Today |
| ![Web: calendar](docs/7-web-calendar.png) | ![Web: board](docs/8-web-board.png) | |
| Web app: week plan | Web app: board | |

## Stack

| Part | Choice |
|---|---|
| Server | Go, SQLite (modernc), REST + sync API, MCP endpoint |
| Web | React, TypeScript, Vite, Tailwind, service worker (PWA) |
| Menu bar | Tauri 2 (Rust), React, Vitest; Keychain, Apple Events, LaunchAgent |
| Tests | Go tests, Vitest (web: 1,000+ files; menu bar: 441 tests in three time zones), Rust unit tests |
| Deploy | One container or binary; I run it on a small VM with daily encrypted backups to object storage |

## How to run

**Server + web app** (Go 1.26+, Node 22+):

```bash
cp .env.example .env      # every variable is optional
make build                # web bundle + server binary
make run                  # http://localhost:8080; the first account becomes the owner
```

Or with Docker: `docker compose up -d`. Hosting guides for Fly.io, Render, Railway, Unraid, Kubernetes and more are in `docs/self-hosting/`.

**Menu bar app** (macOS, Node 24, Rust):

```bash
cd menubar
npm ci
npm run typecheck && npm test
npm run app               # dev build
npm run build             # Hupomnemata.app in src-tauri/target/release/bundle
```

The app only talks to one server. Set yours by replacing `todo.example.com` in `menubar/src/ot/client.ts`, `menubar/src-tauri/capabilities/default.json`, `menubar/src-tauri/tauri.conf.json` (CSP) and `menubar/src-tauri/src/blocker.rs`; `localhost` works out of the box for development. Sign in with the server's address and a full-scope API token from Settings → Integrations → API tokens; the token is kept in the macOS Keychain. `menubar/scripts/make-signing-cert.sh` creates a local signing identity so Automation permissions survive rebuilds.

## What I learned

- **Build on a good base.** Writing a sync engine, an offline PWA and a calendar from scratch would have taken months. Extending a well-tested open-source server let me spend the time on the part I actually wanted: the menu bar workflow.
- **Keep the diff small and named.** New code lives in `hupo*` files; edits to upstream files are a handful of lines, each listed. Merging upstream releases stays boring.
- **Offline is a correctness problem, not a UI one.** A focus session that ends while the laptop sleeps has to be written exactly once. Idempotency keys derived from the session, plus a server test that pins the behavior, made that reliable.
- **Pin shared rules with shared test vectors.** The Today list exists in two codebases; one JSON file of cases run by both test suites caught every drift.
- **Browsers are many processes.** The first blocker talked to "Chrome" and missed a second instance. Addressing each process by pid fixed it.

## License

AGPL-3.0-only. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
