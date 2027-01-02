# Browser Assistant

A Chrome Manifest V3 extension with a local Python backend for exploring multiple-choice questions and coding exercises on webpages. Built for learners reviewing answers and developers experimenting with automation on pages they own or have permission to operate.

## What it does

- Extracts page text and requests answers from Groq, with Ollama fallback for text requests.
- Captures the visible browser tab for Groq vision analysis.
- Detects requested programming languages and validates generated code syntax; model review does not prove correctness.
- Displays results in an in-page panel, offers code copying, and saves successful scans in local SQLite history.
- Includes a local practice page and automation for selecting answers, filling editors, and submitting supported forms after starting a run.
- Resumes CCBP practice from an already submitted answer through its submitted-question Next control, without generating or submitting that answer again. Delayed Submit controls are awaited for up to 15 seconds while the question and selected answer remain unchanged.
- Press **⌥A** (Alt + A) on the webpage to start automation, then press it again to pause or resume. The previous **⌥⇧A** (Alt + Shift + A) shortcut also works, including with the code editor focused, and opens QA Control. Journal automation uses the same toggle; its dedicated shortcut is **⌥J** (Alt + J). Panel chords are **⌃⇧O** (open), **⌃⇧X** (close), **⌃⇧S** (vision scan) and **⌃⇧M** (minimal mode).

AI answers can be wrong. Automation can change or submit page content: use it only where authorized, review results, and avoid restricted assessments. Site detection is heuristic; custom controls, frames, editors, and navigation can fail. The policy includes a general HTTP/HTTPS fallback, so it is not a strict site allowlist.

## First run

For a separate assistant window and supported recording setup, see the [Separate Panel Window guide](docs/SEPARATE_PANEL.md).

### Continuous coding batch

On CCBP `/problems-set`, start on page 1 and keep both **Not Attempted** and
**In Progress** visible in the status filters. Choose **QA Control → Start automation**.
The batch skips Solved rows, opens an eligible question, reads its language and
existing code, generates and submits a solution, and returns to the list only after
a confirmed passing result. It follows numbered pages within the selected filters.
Keep the browser tab and local AI server open; Pause/Resume and Stop are available.
Failed tests, unsupported layouts, or unconfirmed results stop the batch with a reason.
Reloading during solving/submission stops rather than submitting twice. Starting on
a single question still solves just that question. Batch behavior has fixture tests;
completion on the live portal has not been verified.

## Installation

Use Google Chrome, Python **3.11+**, and at least one AI provider (a Groq API key for cloud text/vision scans, an optional Google Gemini backup key, or Ollama for local/remote text fallback). Building from source or running contributor tests also requires Node.js **22.18+**. Chrome internal pages cannot run content scripts; Firefox is not supported by this manifest.

### 1. Install from this GitHub repository (recommended)

Clone the repository and move into the project folder:

```bash
git clone https://github.com/harshavrdhnrdy069-cloud/browser-assistant.git
cd browser-assistant
```

#### Build the Chrome extension

```bash
npm ci
npm run build
```

This compiles the TypeScript sources in `extension/src/` into `extension/`.

#### Set up the Python backend

**Windows PowerShell:**

```powershell
if (-not (Test-Path '.\.venv\Scripts\python.exe')) {
    py -3 -m venv .venv
}
.\.venv\Scripts\python.exe -m pip install --require-hashes -r server\requirements.lock.txt
if (-not (Test-Path 'server\.env')) {
    Copy-Item server\.env.example server\.env
}
```

**macOS / Linux:**

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install --require-hashes -r server/requirements.lock.txt
cp -n server/.env.example server/.env
```

If the Windows `py` launcher cannot find your installed Python, pass its full path instead (for example, `& 'C:\path\to\python.exe' -m venv .venv`). Always install dependencies and run the server through the same virtual environment.

#### Configure a provider in `server/.env`

Open `server/.env` and configure one or more providers:

- **Groq (recommended for text and required for Vision scans):** Set `GROQ_API_KEY` to your key from [Groq Console](https://console.groq.com/). You can optionally add backup keys in `GROQ_API_KEY_2` through `GROQ_API_KEY_7` for rate-limit fallback.
- **Google Gemini (optional backup):** Set `GEMINI_API_KEY` (and optional `GEMINI_API_KEY_2` / `GEMINI_API_KEY_3`) and `GEMINI_MODEL` (default `gemini-3-flash-preview`) to back up Groq on text/vision errors and Ask screen-share requests.
- **Local Ollama (optional text fallback):** Install [Ollama](https://github.com/ollama/ollama), run `ollama pull llama3`, ensure the Ollama service is running, and set `ENABLE_OLLAMA_FALLBACK=true` and `OLLAMA_MODEL` to your installed model. Leave all Groq keys empty if you want text inference to stay strictly on Ollama (vision scans require Groq, with optional Gemini backup).
- **Remote Ollama via Kaggle GPU + ngrok (optional):** Import [notebooks/browser-assistant-kaggle-ollama.ipynb](notebooks/browser-assistant-kaggle-ollama.ipynb) as a private Kaggle notebook (GPU T4 x2 for `qwen3-coder:30b` or GPU T4 for `qwen2.5-coder:14b`), add `NGROK_AUTHTOKEN` and `ASSISTANT_API_TOKEN` in Kaggle Secrets, run all cells, and set `ENABLE_OLLAMA_FALLBACK=true`, `OLLAMA_HOST`, `OLLAMA_MODEL`, and `OLLAMA_API_KEY` in `server/.env`. Non-loopback authenticated hosts require HTTPS.

Model IDs in `server/.env.example` match implementation defaults, not a guarantee that every model is available to your account. See [configuration and troubleshooting](docs/SETUP.md) for all environment variables.

#### Start the backend

**Windows PowerShell:**

```powershell
.\.venv\Scripts\python.exe server\main.py
```

**macOS / Linux:**

```bash
cd server
../.venv/bin/python main.py
```

Verify the server is running by opening `http://127.0.0.1:8000/health` in Chrome. A JSON response containing `"status": "ok"` confirms the backend is online (it does not test provider authentication).

#### Load the extension in Chrome

1. Open `chrome://extensions`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the `extension` folder inside your cloned `browser-assistant` directory (the folder containing `manifest.json`).
4. Open `http://127.0.0.1:8000/practice` and try the floating panel's **Text Scan**. Review the answer before trying automation with **Start**.

#### Update an existing Git clone install

```bash
git pull origin main
npm ci
npm run build
```

Then rerun the Python dependency install (in case dependencies changed):

- **Windows PowerShell:** `.\.venv\Scripts\python.exe -m pip install --require-hashes -r server\requirements.lock.txt`
- **macOS / Linux:** `.venv/bin/python -m pip install --require-hashes -r server/requirements.lock.txt`

Restart the backend (or let `server/main.py` auto-switch when run from the same terminal), click **Reload** on the extension card in `chrome://extensions` (or let idle auto-reload pick up a version bump), and refresh any open tabs where you use the extension.

### 2. Install from GitHub Releases (no build step)

Download the latest versioned extension, backend, and source ZIPs (with SHA-256 checksums) from the [GitHub Releases page](https://github.com/harshavrdhnrdy069-cloud/browser-assistant/releases):

1. Extract `browser-assistant-extension-v<version>.zip` and load the extracted folder in `chrome://extensions` via **Load unpacked**.
2. Extract `browser-assistant-backend-v<version>.zip`, create a Python 3.11+ virtual environment inside it, install `server/requirements.lock.txt`, copy `server/.env.example` to `server/.env`, configure your provider, and run `server/main.py` using the commands above.

### 3. Install with Docker

Copy `server/.env.example` to `server/.env`, configure your provider, then run from the repository root:

```bash
docker compose config --quiet
docker compose up --build -d
```

See [Docker setup details](docs/SETUP.md#docker) for host Ollama access and storage notes.

### 4. Install and update with npm (upstream package)

In a dedicated folder, run `npm init -y` and then `npm install browser-assistant`. The package includes the compiled Chrome extension and the local Python backend.

1. Open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked**, and select `node_modules/browser-assistant/extension` inside your folder.
2. Create and activate a Python 3.11+ virtual environment in your folder. Install the backend dependencies with `python -m pip install --require-hashes -r node_modules/browser-assistant/server/requirements.lock.txt`.
3. Copy `node_modules/browser-assistant/server/.env.example` to `.env` in your folder. Set `HISTORY_DB_PATH=./scan_history.db` in that copy and configure a provider as described above. Keep this file and the database beside `node_modules` so they persist across upgrades.
4. From your folder, start the backend with `python -m uvicorn --app-dir node_modules/browser-assistant/server --env-file .env --host 127.0.0.1 --port 8000 main:app`. Check `http://127.0.0.1:8000/health`.

If you're moving from a ZIP install, copy your existing `server/.env` and `server/scan_history.db`, if present, into the new folder to keep your provider settings and scan history.

To upgrade, stop the backend and run `npm install browser-assistant@latest` from the same folder. Rerun the Python dependency install, restart the backend, and click **Reload** on the extension card in `chrome://extensions`. Refresh any open tabs where you use the extension.

### Shortcuts and toolbar popup

The toolbar popup reports backend status (including backend version, Groq, Gemini, and Ollama status) and provides backend settings, Agentic settings, keyboard shortcuts, and the separate-panel launcher. In-page shortcuts are backtick (open), `]` (close), `\` (vision scan), and `[` (minimal mode), plus the Control + Shift chords **⌃⇧O / ⌃⇧X / ⌃⇧S / ⌃⇧M** for the same four actions. The same four actions are also registered as browser-level Chrome commands, so they keep working on pages that swallow key events or when focus is inside an iframe; reassign them at `chrome://extensions/shortcuts`.

## Data and permissions

The backend binds to `127.0.0.1:8000` by default and has **no authentication**. Keep it local. Its address is fixed in the extension.

The manifest requests `activeTab`, `tabs`, `scripting`, `storage`, `alarms`, `clipboardWrite`, and read-only `system.display` geometry (`bounds`, `workArea`, DPI scaling, and orientation), plus access to all URLs and localhost. Content scripts run on matching pages; scripting bridges supported page editors, tabs support capture and messaging, clipboard access supports code copying, and `system.display` lets Presentation Workspace position the dedicated window on the selected display without any screen-capture permissions. These are broad permissions; install only if you accept page access.

Text scans send extracted text and the current URL to the backend. Groq receives model prompts containing question text; vision scans capture the entire visible tab, compress the image, and send it to Groq. Sensitive content visible in a tab may therefore leave your machine. There is no screenshot redaction step. The application does not explicitly save raw screenshots to disk; request data exists in memory, and providers have their own retention policies.

Successful scans are saved by the extension through `/history`: URL, timestamp, scan type, provider, language, and answer JSON are kept in `server/scan_history.db`, capped at 100 entries. Clear History deletes rows, not a forensic secure erase. Stop the backend and remove the database and its `-wal`/`-shm` companions for file-level removal; backups may still contain data. Panel position uses the page's localStorage, and automation resume state uses its sessionStorage. Clear site data to remove those settings. Minimal/stealth controls change presentation; they do not guarantee invisibility or privacy.

## Interface design

The extension UI is transparent and monochrome. The floating panel, its cards, buttons, inputs, journal card, popup and separate window use no background fills, gradients, blur, shadows or coloured accents; the page stays visible through them, and structure comes from typography, spacing and 1px neutral rules. Theme tokens live at the top of `extension/styles.css` (`--ink`, `--muted`, `--line`, `--line-strong`). Each in-page surface reads the page behind it and switches between dark ink on light backgrounds and light ink on dark backgrounds (`data-tone`); the popup and separate window stay dark-on-white. Correct answers are green in both tones (`--correct`). Surfaces placed over photos or painted `background-image` areas cannot be sampled, so they keep the light-page default.

## Development and Docker

From the repository root:

```bash
npm ci
npm test
python scripts/check_repo.py
```

Edit the TypeScript sources in `extension/src/`. Run `npm run build` to regenerate the JavaScript used by Chrome before reloading the unpacked extension. `npm test` builds and type-checks the extension before running its tests.

Use your environment's Python for the last command. Backend checks and Docker instructions are in [CONTRIBUTING.md](CONTRIBUTING.md) and [SETUP.md](docs/SETUP.md). `server/requirements.lock.txt` pins the full dependency graph with package hashes; `requirements.txt` records the direct dependencies. Use the lockfile for installation. The [repair report](docs/REPAIR_REPORT.md) distinguishes automated checks from unverified live integrations.

## Get involved

Small, focused contributions are welcome. Start with the [contribution guide](CONTRIBUTING.md) and [roadmap](docs/ROADMAP.md). Read the [code of conduct](CODE_OF_CONDUCT.md) and [security policy](SECURITY.md) before reporting problems.

[API](docs/API.md) · [Architecture](docs/ARCHITECTURE.md) · [Changelog](CHANGELOG.md) · [Launch checklist](docs/LAUNCH.md)

Licensed under the [MIT license](LICENSE). The existing attribution is preserved; the repository owner must confirm rights to publish before launch.
