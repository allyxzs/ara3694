# Cartography & Map Making Field Practice Coach · ARA 3694

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Plans a gentle field-practice routine for map sheets: sessions, waypoints, review time and a 4-week goal.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Plans a gentle field-practice routine for map sheets: sessions, waypoints, review time and a 4-week goal. The demo is offline and deterministic: same input, same output, every time.

- Short sessions you repeat beat heroic sessions you skip.
- Review is where map memory actually gets built: redraw the route from memory.
- Count waypoints found and checked, not hours guessed.
- End each session choosing tomorrow's first waypoint.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:36940> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Practice sessions per week** = `3.0`
- **Minutes per session** = `65.0`
- **Waypoints per session** = `8.0`
- **Review share (%)** = `25.0`

Outputs:

- **Practice hours per week**: `3.25`
- **Waypoints per week**: `24.0`
- **Review minutes per week**: `48.75`
- **4-week sessions goal**: `12.0`

```console
$ ./bin/ara3694 demo
Cartography & Map Making Field Practice Coach
{"agent": "ara3694", "name": "Cartography & Map Making Field Practice Coach", "inputs": [3.0, 65.0, 8.0, 25.0], "result": [3.25, 24.0, 48.75, 12.0]}
$ ./bin/ara3694 calculate 3.0 65.0 8.0 25.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3694","port":36940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not navigation: this agent has no external map, no GPS and no live data - every distance, scale, offset and declination is a number you type from your own map or plan. Route, bearing and effort math is exact for the stated model (flat local offsets, Naismith-style effort), but real terrain, weather, closures and your condition decide the day. Always carry a real map and compass and check official sources before going.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
