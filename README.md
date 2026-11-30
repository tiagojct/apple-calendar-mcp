# apple-calendar-mcp

A [Model Context Protocol](https://modelcontextprotocol.io) server that gives AI assistants such as
Claude Desktop native access to **Apple Calendar** and **Apple Reminders** on macOS.

It talks to EventKit directly — no AppleScript, no Calendar.app automation, no network, no
dependencies. One Swift file, one small binary.

## Features

- Every account Calendar.app knows: iCloud, Google, Exchange, CalDAV, local, subscribed.
- Full event support: all-day and timed events, locations, notes, URLs, alerts, recurrence (RRULE),
  editing or deleting a single occurrence or "this and all future" ones, moving events between calendars.
- Search by title, location or notes (case- and accent-insensitive).
- `.ics` import without any dialog: time zones including Outlook/Teams Windows names, all-day events,
  recurrence with `EXDATE`, alarms, organizer, Teams/Zoom/Meet join links, duplicate detection, dry run.
- Reminders: lists, due dates with alerts, priority, completion, moving between lists.
- Machine-readable `structuredContent` alongside text for event tools.

## Requirements

- macOS 14 (Sonoma) or later
- Xcode Command Line Tools (`xcode-select --install`) to build

## Installation

```sh
git clone https://github.com/Puhavik/apple-calendar-mcp.git
cd apple-calendar-mcp
./build.sh
```

`build.sh` compiles `main.swift`, embeds `Info.plist` (the Calendar/Reminders usage descriptions) and
ad-hoc signs the binary.

### Claude Desktop

Add the server to `~/Library/Application Support/Claude/claude_desktop_config.json`, using the
absolute path of the binary you just built:

```json
{
  "mcpServers": {
    "apple-calendar": {
      "command": "/absolute/path/to/apple-calendar-mcp/apple-calendar-mcp"
    }
  }
}
```

Restart Claude Desktop. On first use macOS asks for Calendar and Reminders access for
`apple-calendar-mcp`; choose **Allow Full Access**.

Any other MCP client that launches stdio servers works the same way: run the binary, speak JSON-RPC
over stdin/stdout.

## Permissions

The server re-launches itself so macOS attributes the Calendar/Reminders permission to
`apple-calendar-mcp` itself, not to the app that started it. Access is managed in
**System Settings → Privacy & Security → Calendars / Reminders**. If you deny access and enable it
later, the next tool call picks it up — no restart needed.

## Tools

| Tool | What it does |
| --- | --- |
| `list_calendars` | Calendars with account, read-only and default flags |
| `list_events` | Events in a range (default: today + 7 days); recurring events expanded into occurrences |
| `search_events` | Find events by text in title, location or notes (default: 30 days back, 120 days span) |
| `get_event` | Full details: notes, URL, RRULE, alerts, organizer, attendees |
| `create_event` | New event; `all_day`, `recurrence`, `alarms_minutes`, `url`, `location`, `notes`. Reports overlapping events (`conflicts`) |
| `update_event` | Change any field, one occurrence or `span: future`, move to another calendar |
| `delete_event` | Delete an event, one occurrence, or this and future occurrences |
| `import_ics` | Import an `.ics` file or text; `dry_run`, `skip_duplicates`, `alarms_minutes` override |
| `list_reminder_lists` | Reminder lists |
| `free_slots` | Free intervals inside working hours per day; all-day and free-marked events do not block |
| `list_reminders` | Reminders, incomplete by default; filter by list, due window or `overdue`; returns `structuredContent` |
| `create_reminder` | New reminder with optional due date, alert, priority, list, recurrence |
| `update_reminder` | Change any field, mark completed, move to another list |
| `delete_reminder` | Delete a reminder |

### Conventions

- **Dates** are local time: `YYYY-MM-DD HH:MM`, or `YYYY-MM-DD` for all-day events and whole days.
- **Calendar and list names** match exactly, case-insensitively, or as `Title (Account)` when two
  calendars share a title, e.g. `Work (iCloud)`. A write to an ambiguous name is refused.
- **Recurring events**: `list_events` shows an `occurrence_start` for each occurrence. Pass it to
  `get_event`, `update_event` or `delete_event` to target that occurrence; add `span: "future"` to
  include all later ones.
- **Recurrence** takes an RRULE: `FREQ`, `INTERVAL`, `COUNT`, `UNTIL`, `BYDAY`, `BYMONTHDAY`,
  `BYMONTH`, `BYSETPOS`. Example: last weekday of every month —
  `FREQ=MONTHLY;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1`.

## Quick check

```sh
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"list_events","arguments":{"days":3}}}' \
  | ./apple-calendar-mcp
```

## One-way calendar sync

The binary also has a command line mode, for launchd. It is not an MCP tool.

```sh
./apple-calendar-mcp sync --from "Work" --to "Shared" --days 90 --dry-run
```

- It copies each occurrence as a single event: title, times, location, notes, URL, alerts.
- It keeps a marker `[qd-sync:...]` in the notes of each copy. It changes only the events with the marker of that source.
- It updates or deletes a copy when the source changes. It leaves earlier copies alone.
- It skips a source event if the target has an event with the same title and start, or the same identifier. This includes copies from another source.
- It stops with exit code 2 if the source is empty or if most copies would be deleted. `--force` overrides this.
- `--undo` deletes the copies of that source from one year ago to two years ahead.
- Attendee data is often missing on read-only calendars, so it cannot skip declined invitations.
- `--match <regex>` copies only the events whose title matches.
- `--join <regex>` joins an event whose title matches and that starts exactly when an earlier copied timed event ends: the copy runs to its end. If both titles hold a time range `(HH:MM -> HH:MM)`, the copy gets the joined range. A join event with nothing before it is copied on its own only if it matches `--match`. With `--join`, the window starts one day earlier and the source is read one day past the end, so a night shift across midnight stays one event.

```sh
./apple-calendar-mcp sync --from "Shifts" --to "Work" --match '^(M|T|N) \(' --join '^D \('
```

## Meeting requests (peleg)

Three more command line modes connect the calendar to peleg, a meeting request app. They are not MCP tools. Only start and end times leave the Mac: no title, note, location or attendee.

```sh
./apple-calendar-mcp availability --blocks "Available" --busy "Work" --busy "Home" --holidays "Holidays" --days 28
./apple-calendar-mcp meet-apply --calendar "Work" < jobs.json
./apple-calendar-mcp peleg-sync --config ~/.config/peleg/config.json
```

`availability` prints the body of `PUT /api/availability`: `{"generated_at", "blocks": [{"start", "end"}], "busy": [...]}`, all times ISO 8601 UTC, from the start of today to the end of day `--days` (default 28).

- Blocks: each timed event of the blocks calendar. All-day events there are ignored.
- Busy: timed events shorter than 24 hours that are not marked free, with their exact times. Every all-day or multi-day (24 hours or more) event gives its whole local days, also when it is marked free. Every event of the holidays calendar gives its whole days. Overlapping busy times are merged.
- Cancelled events are skipped. Each calendar name must match one calendar (use `Title (Source)` for a duplicate title).

`meet-apply` reads `{"jobs": [...]}` (the answer of `GET /api/calendar-jobs`) on stdin and prints `{"done": [job_id, ...], "errors": [...]}`. Exit code 1 when a job fails.

- `put` creates the event of the request, or updates it: title, start, end, location, URL, notes.
- `remove` deletes it. No event is not an error.
- The event of a request is the one whose last line of notes is exactly `[qd-meet:<request_id>]`. A tag elsewhere in the notes (for example in the subject) does not count. A put job whose notes do not end with that tag fails.
- It looks for the event from one year back to two years ahead, so an event moved by hand is still found.

`peleg-sync` does one round: availability, `PUT /api/availability`, `GET /api/calendar-jobs`, meet-apply, `POST /api/calendar-jobs/ack` with the done job ids. It prints one log line with counts (`blocks= busy= jobs= done= errors=`), or one error line, and exits 1 on any error. If the PUT fails it stops there. The config is JSON:

```json
{"base_url": "https://meet.example.org", "token_file": "~/.config/peleg/token",
 "blocks": "Available", "busy": ["Work", "Home"], "holidays": "Holidays", "target": "Work", "days": 28}
```

- `holidays` and `days` are optional.
- `token_file` holds the bearer token on one line. It must have mode 600: the command refuses a file that the group or others can read. The token is never printed.
- `base_url` must be `https`, or `http` to `127.0.0.1` or `localhost` for a local test. Redirects are not followed. Each HTTP call times out after 30 seconds.
- Run it from launchd with the binary itself as the program, not from a wrapper script, so that the job keeps the calendar permission.

`list_events`, `search_events` and `get_event` show `qd_marker: "meet"` for an event whose notes contain `[qd-meet:`, and `"sync"` for `[qd-sync:`.

## Limitations

- macOS only (EventKit).
- `.ics` import skips cancelled events and single overridden instances (`RECURRENCE-ID`) of a series.
- Attendees and organizer are read-only (EventKit does not allow sending invitations).

## License

[GPL-3.0-or-later](LICENSE) © 2026 Vikentiy Pukhaev
