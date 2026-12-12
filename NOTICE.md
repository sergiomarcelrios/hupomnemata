# Notice

Hupomnemata is a modified version of OpenTodo, free software licensed under the
GNU Affero General Public License v3.0 (see `LICENSE`). OpenTodo's copyright
notices are kept unchanged in the source. Hupomnemata is distributed under the
same license, AGPL-3.0-only.

## Modifications (Sergio Rios, December 2026)

| Change | Where |
| --- | --- |
| macOS menu bar app: Today list with check-off and Undo, scratchpad (one task per line), pomodoro focus and breathing sessions written to the server as time entries, Spotify focus sound, meditation reminders, site blocking | `menubar/` (new) |
| Site block groups kept on the server: REST routes, export and import | `internal/sync/hupo_blockgroup.go`, `internal/httpapi/blockgroups.go`, `docs/site-blocking.md` |
| Blocked page served by the server, and the service worker leaves it to the server | `web/public/hupo/`, `web/src/lib/hupo/`, `web/src/sw.ts` (+3 lines) |
| Cancelled Outlook meetings hidden in calendar feeds | `internal/calfeed/hupo_cancelled.go`, `internal/calfeed/fetch.go` (+1 line) |
| Time-entry idempotency pinned by a test | `internal/httpapi/hupo_timeentry_idempotency_test.go` |
| Brand fonts (Newsreader headings, IBM Plex Mono) | `web/src/brand/`, one import in `web/src/main.tsx` |
| Settings › Source code points to this repository | `web/src/app/SettingsView.tsx` |

Each change also has an entry in `changelog.d/`. Files and folders named
`hupo*`, `menubar/` and `docs/contributing/hupomnemata-*.md` are new in
Hupomnemata; the rest is OpenTodo's code, with upstream releases merged in and
the small edits to upstream files noted above.
