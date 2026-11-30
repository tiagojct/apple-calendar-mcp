# apple-calendar-mcp

Stdio MCP server (JSON-RPC, one JSON per line) over EventKit: Apple Calendar + Apple Reminders.
Single file `main.swift`, Swift, no packages. User-facing docs: `README.md`; changes: `CHANGELOG.md`.
Machine-specific notes (install path, local calendars) go in `CLAUDE.local.md` (gitignored).

## Build / run
- `./build.sh` — `swiftc -O -licucore` (ICU maps Windows TZ names), embeds `Info.plist`, ad-hoc signs with
  identifier `local.apple-calendar-mcp` and designated requirement `identifier "local.apple-calendar-mcp"`
  (not cdhash), so TCC grants survive rebuilds. Keep the identifier.
- After a rebuild, restart Claude Desktop and Claude Code (server `apple-calendar`, user scope) so they respawn the server.
  Claude Code uses the binary in this folder. The agenda skill and plugin/scripts/agenda-status depend on it.
- The binary re-execs itself with `responsibility_spawnattrs_setdisclaim` so Calendar/Reminders
  permission belongs to this binary, not to the host app. Don't remove that block.
- `store.reset()` runs before every tools/call: without a run loop the EventKit cache goes stale
  (e.g. a calendar created in Calendar.app stays invisible until restart).
- A cached Calendar/Reminders denial is re-requested on the next call (`needEvents`/`needReminders`),
  so granting access in System Settings works without a restart.

## Smoke test (read-only)
```sh
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_events","arguments":{"days":3}}}' \
  | timeout 20 ./apple-calendar-mcp
```

## Conventions
- Dates: `YYYY-MM-DD HH:MM` local time, or `YYYY-MM-DD` (all-day / whole day). POSIX-locale formatters.
- Calendar names: exact title, `Title (Source)` for duplicates (e.g. `Work (iCloud)`), or case-insensitive.
  Several writable matches for a write → error asking for `Title (Source)`.
- Recurring events share one `eventIdentifier`; tools take `occurrence_start` to target an occurrence
  and `span: this|future`. A detached (edited) occurrence gets its own id `<series id>/RID=<n>`,
  `recurring: false`; deleting the series with span=future removes it too.
- Every tool returns a text summary; event tools also set the global `structured` → `structuredContent`.
- Errors: throw `Err("...")`, surfaced as `isError: true`.
- Bump `serverInfo.version` in `main.swift` and add a `CHANGELOG.md` entry for each release.

## Sync
- `sync` is a command line mode in `main.swift`, not an MCP tool. README has the options. launchd runs it, one agent for each source (`quarterdeck-calendar-sync` for TJ UP, `quarterdeck-calendar-sync-google` for TJ Google, `tiago-calendar-sync-rcp` for RISI GH to RCP Profissional with `--match` and `--join`; plists in `~/Developer/dotfiles/launchd`).
- A copy from another source counts as an existing event, so an invite in two sources gives one copy.
- The key of a copy includes `occurrenceDate`, so a moved event is a delete and a create. A hand edit stays in a copy until its source changes.

## peleg
- `availability`, `meet-apply` and `peleg-sync` are command line modes for apps/peleg (meet.tiagojacinto.eu). README has the rules and the config. launchd runs `peleg-sync` (`quarterdeck-calendar-sync-peleg`, template in `~/quarterdeck/templates/launchd`). The program must be this binary, not a wrapper script, or the job may lose the calendar permission.
- Busy rule (Tiago, 2026-11-21): every all-day or multi-day event of a busy calendar blocks its whole local days, free or busy. Timed events block only when not marked free. This differs from `free_slots`, where all-day events do not block.
- Only start and end times go to the app. Do not add a title, note, location or attendee to the availability body.
- meet-apply finds the event of a request only by the exact last line of the notes, `[qd-meet:<request_id>]`. The subject is user text in the notes and may hold a fake tag, so never match by substring. The `qd_marker` field (list/search/get) is a substring test, for display only.
- The token file must be mode 600; peleg-sync refuses it otherwise and never prints the token.

## Testing
- Write tests only in a scratch calendar `MCP Test`, never in real calendars. Create it with
  `osascript -e 'tell application "Calendar" to make new calendar with properties {name:"MCP Test"}'`
  and delete the test events afterwards. The first osascript call to Calendar from a new terminal app can wait on
  an Automation prompt: ask the user to look for it before a retry.
- `tccutil reset Calendar <id>` does not work for this binary (not an app bundle); re-grant access in
  System Settings > Privacy & Security > Calendars.
- v0.5.0 changes (free_slots, conflicts, reminder recurrence and overdue) were tested by hand in `MCP Test` and in the Inbox list; test data deleted.
- v0.6.0 `sync` was tested by hand from `TJ UP` to `MCP Test` (create, no change, update, stale delete, other source kept, manual event kept, duplicate skip, stop guard, undo); test data deleted. `MCP Test` is a local calendar, so iCloud storage was not tested.
- v0.7.0 `availability`, `meet-apply` and `peleg-sync` were tested by hand in `MCP Test` (local, source "Default") with TJ Eventos and Feriados read only, and against a local peleg app (put, put again, update, fake tag in the subject, bad notes, put and remove in one batch, remove, remove with no event, approve and cancel end to end, token and HTTP errors); test data deleted. HTTPS and the launchd run were not tested.
- v0.8.0 `sync --match --join` was tested by hand from RISI GH (read only) to `MCP Test` (create, no change, update of a joined copy, bad regex, undo); plain sync of TJ UP unchanged; test data deleted. The window start a day earlier (a night copy after midnight) was not tested live.
- Last full manual pass (v0.4.0): all event, search, import_ics (incl. 6 Windows TZIDs, EXDATE,
  BYSETPOS/BYMONTH) and reminder paths. Not covered: access re-request after a real denial,
  time-zone change while the server runs, EXDATE removal failure, read-only reminder lists.
