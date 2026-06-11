# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About

fsTimer is a GTK 3 / Python 3 desktop application for race timing: managing registrations, assigning bib numbers, recording finish times, and generating results in CSV/HTML formats.

## Setup & Running

```bash
# macOS: install GTK dependencies first
brew install gtk+3 pygobject3 adwaita-icon-theme

# Install Python dependencies
uv sync

# Run the app
uv run python fstimer.py
```

If PyGObject build fails on macOS:
```bash
PKG_CONFIG_PATH="/opt/homebrew/lib/pkgconfig:/opt/homebrew/opt/libffi/lib/pkgconfig" uv sync
```

There is no test suite and no linter configured. Testing is manual/interactive.

## Architecture

### Entry point & orchestrator

`fstimer.py` initializes `fstimer.timer.PyTimer` and starts the GTK main loop. `PyTimer` (522 lines) is the central state machine — it holds all project state and manages every window transition by passing callbacks between windows.

Key state on `PyTimer`:
- `self.path` — project directory (absolute)
- `self.fields` / `self.fieldsdic` — registration field names and metadata
- `self.divisions` / `self.rankings` — race division definitions and result ranking criteria
- `self.projecttype` — `'standard'` or `'handicap'`
- `self.numlaps` / `self.variablelaps` — single-lap vs. multi-lap race modes
- `self.timing` — `Dict[racer_id][lap] → time` (defaultdict, populated live during timing)
- `self.rawtimes` — `{'times': [...], 'ids': [...]}` raw input buffer
- `self.timedict` — `Dict[racer_id] → registration info` (compiled before timing starts)

### Module layout

```
fstimer/
  timer.py           # PyTimer orchestrator
  time_ops.py        # time_format(), time_parse(), time_diff(), time_sum()
  fslogger.py        # stderr → log.txt
  gui/               # One file per window/dialog (~25 files)
  printer/           # Output generation
    formatter.py     # Main results logic — processes timing + registration → CSV/HTML
    printcsv.py / printhtml.py / printcsvlaps.py / printhtmllaps.py
```

### Race-day workflow

1. **Project setup** (one-time): define fields → divisions → print fields → rankings → saved as `{project}.reg` (JSON)
2. **Registration**: import pre-reg CSV or enter manually → one JSON file per batch
3. **Compile**: merge JSON batches, resolve duplicate IDs → `{project}_registration_compiled.json` and `{project}_timing_dict.json`
4. **Timing**: `timing.py` records raw times in real-time; IDs are assigned post-finish or during timing
5. **Results**: `printer/formatter.py` joins timing data with registration to produce `_alltimes` and `_divtimes` outputs

### Data files

| Extension | Purpose |
|-----------|---------|
| `{name}.reg` | Project config (JSON) |
| `_registration_*.json` | Individual registration batches |
| `_registration_compiled.json` | Merged, deduped registrations |
| `_timing_dict.json` | ID → racer info (pre-timing snapshot) |
| `_alltimes.csv/html` | Full results |
| `_divtimes.csv/html` | Per-division results |

### GUI pattern

Windows are shown/hidden (not destroyed) and pass callbacks to `PyTimer` for state transitions. Ignored GTK callback parameters are named `jnk_unused` by convention. The `fstimer_demo/` directory contains sample project data for manual testing.
