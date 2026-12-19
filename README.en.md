# Desktop Organizer (AI + Ollama)

[English](README.en.md) · [Português](README.md)

A Desktop organizer that uses **Ollama** (local or Cloud) to understand *what each file is* and which project it belongs to. The AI only **proposes**; the program controls safety, validation, moving and recovery.

- Never deletes files (only `os.rename`; the only removal is `rmdir` of **empty** folders it created, during undo).
- Always builds a **plan** first, asks for **confirmation**, writes a **journal** of everything and supports **undo**.
- `--dry-run` simulates without touching anything.
- Python standard library only (3.9+). `pypdf` is optional (PDF text reading).

The base was created with AI (Claude); the remaining development was done by hand.

## Demo

[![Desktop Organizer window with an organisation plan and fictional data](docs/demo/desktop-organizer-01.jpg)](docs/demo/desktop-organizer-demo.mp4)

13-second video of the real app window analysing a synthetic Desktop: plan, confirmation and execution with fictional data. [Open the video](docs/demo/desktop-organizer-demo.mp4) · [Portfolio case with player](https://maraltostudios.pages.dev/en/work/desktop-organizer/)

## Architecture

The interface is a **CLI**. The critical flow — see plan → confirm → execute → undo — has less error surface in a CLI, runs on any system and is easy to automate and test. A GUI can sit on top of the same modules later (nothing in the logic depends on the terminal).

```
scanner  ->  classifier (Ollama)  ->  planner  ->  [plan + confirmation]  ->  executor (journal)  ->  undo
```

What the AI **does not** decide: paths, whether anything moves, file protection or limits. It returns only category names; the program sanitises them (no `..`, `/`, `\`, `:`, Windows reserved names) and validates every destination inside the target folder.

## Installation

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install pypdf                                      # optional (PDFs)
python -m desktop_organizer --help
```

## Configuring Ollama

**Local**
1. Install Ollama and pull a model: `ollama pull llama3.2` (or another; see `python -m desktop_organizer models`).
2. The server listens on `http://localhost:11434` (no authentication).
3. Adjust `ollama.model_local` in `config.json` if you use another model.

**Cloud direct** (`https://ollama.com/api`)
1. Create a key at https://ollama.com/settings/keys.
2. Export it as an environment variable (the key is **not** stored in `config.json`): `export OLLAMA_API_KEY=...` (Windows: `setx OLLAMA_API_KEY ...`).
3. Use `--mode cloud` (or `ollama.mode: "cloud"`) and `ollama.model_cloud`.

**Cloud through local server**: run `ollama signin` and use a model ending in `-cloud` in local mode.

The documentation states **Ollama Cloud does not support structured outputs** (JSON Schema in `format`), so the schema is only sent in local mode; in the cloud the program uses prompt instructions and validates everything.

## Usage

```bash
python -m desktop_organizer                      # analyse, show plan, ask, execute
python -m desktop_organizer --dry-run            # simulate only
python -m desktop_organizer --detailed           # plan as file/category/confidence/action/destination
python -m desktop_organizer plan --plan-file p.json   # build plan only
python -m desktop_organizer apply p.json         # execute a saved plan (with confirmation)
python -m desktop_organizer undo                 # undo the last organisation (--dry-run to preview)
python -m desktop_organizer history              # recorded runs
python -m desktop_organizer duplicates           # duplicates by size + SHA-256 (never deletes)
python -m desktop_organizer models               # server models
python -m desktop_organizer --mode cloud --model gpt-oss:120b --dir "D:/Downloads"
```

Useful flags: `--yes` (no confirmation; never moves protected files), `--ask-protected`, `--move-protected`, `--no-cache`, `--config`.

## GUI

```bash
python -m desktop_organizer gui            # uses the default config
python -m desktop_organizer gui --config my_config.json
```

Requires Tkinter (bundled with Windows and macOS Python; on Linux: `sudo apt install python3-tk`). The window follows the same flow as the CLI in four cards: AI engine, folder to organise, plan review (only checked items move; protected items start unchecked) and execution with progress and journal. The **History / Undo** button lets you simulate or undo any previous run.

## Safety and behaviour

| Situation | Behaviour |
|---|---|
| Confidence below `confidence_threshold` (0.75) | Goes to `_Revisar` (or stays with `low_confidence_action: "keep"`) |
| Executables, scripts, hidden/temporary files, project folders (`.git`, `package.json`…), symlinks, files changed in the last 30 s | **Protected**: stay in place; only move with `--ask-protected` / `--move-protected` |
| Shortcuts (`.lnk`, `.url`, `.desktop`) | Pointers only: organised by default by the program/game they open (`scan.move_shortcuts`) into `Programas/<type>` |
| Destination already exists | Never overwrites: `name (1).ext` |
| File changed between analysis and execution | Skipped (may be in use) |
| Error on one item | Logged; the rest continues |
| Ctrl+C during execution | Stops safely; items already moved can be undone |
| Ollama offline / 401 / missing model | Warning and extension-only heuristic with 0.5 confidence, landing in `_Revisar` |
| Invalid AI response | Item becomes a failure (→ `_Revisar`); retries with smaller batches first |
| Content of `.env`, `*senha*`, `*.pem`, `*.key`… | Content is **never** sent to the AI |
| Duplicates | Listed only |

## Tests

```bash
python -m unittest discover -s tests -v      # ~25 s, no real Ollama (uses tests/mock_ollama.py)
```

See `QA_REPORT.md` for what was and **was not** validated.

## Known limitations

- Images/video/audio: metadata only; no visual analysis. `.rar`/`.7z` are not read (extra libraries).
- Only the top level of the directory is scanned (not recursive); folders move as a unit.
- Moving folders or files can break shortcuts/programs that store absolute paths; project folders and shortcuts are protected by default.
- Duplicates are hashed only up to `max_hash_bytes` (512 MiB).
- A power loss that corrupts the whole journal is not automatically recoverable.
