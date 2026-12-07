Title: `task search` fails on pinned shape "pool": CLI rejects a valid board response (vapi-network 0.12.0, Ubuntu 24.04, Node v24.22.1)

Hi — I re-ran a small CLI check today, 2026-12-08, against the locally installed vAPI CLI. I made no paid call in this pass. One fresh breakage currently stops Tasks discovery completely; here is what worked, what broke first, and a fix suggestion.

## Environment

- OS: Ubuntu 24.04.5 LTS (Linux 7.0.0-44-generic x86_64)
- Node: v24.22.1
- Package: `vapi-network@0.12.0`
- The installed README Quickstart tells a new user to run `npm i -g vapi-network`, then `vapi setup`, `vapi fund`, `vapi search "weather"`. For Tasks, `vapi task --help` documents `vapi task search [--open] [--tab trending|new|closing|paid] [--limit <n>] [--json]` as the discovery entry point.

## What worked

The install is present and healthy. `./vapi.sh --help` prints a complete, readable usage list including the full `vapi task ...` family, and `./vapi.sh task --help` gives clear task usage, duration rules, exit codes, and signing notes. It was obvious which command should list open work.

The public board API also works fine in a browser: `GET /api/board` returns data, so the Tasks board itself is up. The failure below is therefore not “the marketplace is down” — it is a client-side validation problem in the CLI path.

## First thing that broke (reproduced 2026-12-08)

Every Tasks search variant fails the same way:

```bash
./vapi.sh task search --open --limit 20 --json
./vapi.sh task search --tab trending --limit 10 --json
./vapi.sh task search --limit 5 --json
```

All return:

```json
{"ok":false,"error":{"code":"http_200","message":"Invalid task response at pinned.shape: Invalid option: expected one of \"task\"|\"open-bounty\""}}
```

The HTTP call succeeded (`http_200`), but the CLI rejects the whole response during schema validation. The board’s pinned task now has `shape: "pool"` (the Phantom referral pool task `637a03b4`), while the CLI schema only accepts `"task"` or `"open-bounty"` at `pinned.shape`. Because the pinned item is validated with the response, one new pinned shape takes down every `task search`, even searches that do not care about the pinned task.

Workaround: skip the CLI for discovery and read `GET /api/board` directly, then filter locally. That works, but loses the CLI’s `--open`, `--tab`, and `--json` conveniences.

## One concrete suggestion

Accept `"pool"` in the `pinned.shape` enum, and degrade gracefully on unknown pinned shapes: return the rest of the results with a warning (or omit the pinned entry) instead of failing the entire response. A forward-compatible fallback would have kept Tasks discovery usable while the pool format rolled out.

Happy to retest once a fix lands — help and the board API already feel solid; this one enum is blocking the front door to Tasks.
