# FacelessShorts

Code-first vertical short generator (**YouTube Shorts / TikTok / Reels**, `9:16`) built 100% locally with **zero AI video APIs, zero cloud credits, and zero paid subscriptions**.

From a single script, the pipeline generates local AI voiceover (**Kokoro-82M**), extracts word-level timestamps (**faster-whisper**), renders animated 3D/2D scenes in **Three.js / HTML5 Canvas** via headless Chrome, synthesizes procedural sound effects and music in **Python (`numpy` / `scipy`)**, and compiles the final MP4 with **FFmpeg**.

---

## Styles Included

Each style in [`styles/`](./styles) includes a `style-sheet.png`, a detailed `STYLE.md` visual/technical manual, and a complete self-contained `example/` project:

| Style | Directory | Description | Format |
| :--- | :--- | :--- | :--- |
| **Deep Dive 3D** *(Flagship)* | [`styles/deep-dive`](./styles/deep-dive) | Stylized sculpted 3D humans, glowing X-ray cutaways, micro/macro camera journeys, shallow depth of field (`three.js`). Example: *What Happens If You Hold Your Breath?* | `1080×1920` · `24 fps` · `9:16` |
| **Night File 3D** | [`styles/night-file`](./styles/night-file) | Unsolved mysteries & true crime in dark 3D rooms with single-source lighting, faceless red-glowing subjects, typewriter dates, and case-file inserts. Example: *D.B. Cooper (1971)* | `9:16` · `30–45 s` |
| **Inside Out** | [`styles/inside-out`](./styles/inside-out) | Fast flat 2D X-ray "What happens if…?" explainers with punchy cuts and bold lower-third captions. Example: *What If You Swallow Gum?* | `9:16` · `25–40 s` |
| **Stick Story** | [`styles/stick-story`](./styles/stick-story) | Tension/survival explainers with expressive stick figures, day/night room sets, and numbered gold step cards. Example: *What If the Power Went Out for 3 Days?* | `9:16` · `30–45 s` |
| **Paper Atlas** | [`styles/paper-atlas`](./styles/paper-atlas) | Tactile history shorts using cut-paper layered textures, parchment maps, crimson routes, and gold date ribbons. Example: *Great Fire of London* | `9:16` · `30–45 s` |
| **Tall Tale 3D** | [`styles/tall-tale`](./styles/tall-tale) | Humorous storytime shorts placing 2D illustrated characters into a sunlit 3D small-town world with continuous camera movement. Example: *Mailed to Grandma* | `9:16` · `40–60 s` |

---

## Architecture & Pipeline

```text
script.json
   │
   ├──▶ scripts/voice.py      Local Kokoro-82M TTS ─▶ data/narration.wav + data/lines.json
   ├──▶ scripts/words.py      Local faster-whisper small.en ─▶ data/words.json
   │                          (or scripts/estimate.py for captions-only timing)
   │
   ├──▶ src/shots.js          Frame-accurate Three.js / Canvas animation synced to L(i) & Wd()
   ├──▶ tools/capture.mjs     Headless Chrome CDP capture (`check`, `cues`, `sheet`, `frames`, `video`)
   ├──▶ tools/mix.py          Procedural numpy/scipy SFX & ducked music bed ─▶ data/mix.wav
   │
   └──▶ FFmpeg                Lossless frame pipe + 48 kHz stereo mix ─▶ renders/<name>.mp4
```

---

## Prerequisites

| Dependency | Requirement | Why It Is Needed | Install |
| :--- | :--- | :--- | :--- |
| **Node.js** | `22+` *(zero `npm` packages needed)* | Runs `tools/capture.mjs` (uses built-in `WebSocket`, `fetch`, `http`) | [nodejs.org](https://nodejs.org) · `winget install OpenJS.NodeJS.LTS` · `brew install node` |
| **FFmpeg & FFprobe** | Latest on `PATH` | Compiles rendered frames + audio mix into MP4 and inspects timing/streams | `winget install Gyan.FFmpeg` · `brew install ffmpeg` · `sudo apt install ffmpeg` |
| **Google Chrome** | Chrome / Chromium / Edge | Headless Three.js & Canvas rendering (`CHROME=/path/to/chrome` overrides path) | [google.com/chrome](https://www.google.com/chrome/) |
| **Python** | `3.10+` (or `uv`) | Runs Kokoro TTS (`voice.py`), Whisper alignment (`words.py`), and audio mixing (`mix.py`) | [python.org](https://www.python.org) · `winget install Python.Python.3.12` · `brew install python` |
| **Disk Space** | `~0.9 GB` free | One-time local download for Kokoro (`~340 MB`) + Whisper `small.en` (`~0.5 GB`) | Stored in `~/.faceless-shorts/` (override with `FACELESS_HOME`) |

---

## Python Modules Required

All Python dependencies are listed in [`requirements.txt`](./requirements.txt):

| Package | Used By | Purpose |
| :--- | :--- | :--- |
| **`numpy`** | `scripts/voice.py`, `tools/mix.py` | Audio buffer processing & procedural SFX/music waveform synthesis |
| **`scipy`** | `tools/mix.py` | Signal filtering (Butterworth low/high/band-pass) and `.wav` export |
| **`kokoro-onnx`** | `scripts/voice.py` | Local Apache-2.0 Kokoro-82M text-to-speech (`am_michael`, `af_heart`, etc.) |
| **`faster-whisper`** | `scripts/words.py` | Word-level audio alignment (`small.en` int8 on CPU) for synced captions |

> Note: `scripts/estimate.py` uses only the Python standard library if you want to test captions-only cuts before downloading TTS/Whisper models.

---

## Installation Guide

### Step 1: Clone the Repository

```bash
git clone https://github.com/PABITRA-420/FacelessShorts.git
cd FacelessShorts
```

### Step 2: Install Python Modules & Local Models

Choose **Option A** (automatic script) or **Option B** (manual setup).

#### Option A — Automatic Setup *(Recommended)*

Run `setup.sh` (on Windows, use **Git Bash** included with Git for Windows):

```bash
bash scripts/setup.sh
```

What `setup.sh` does automatically:
1. Checks `node` (`22+`), `ffmpeg`/`ffprobe`, `chrome`, and Python (`3.10+`).
2. Creates an isolated virtual environment at `~/.faceless-shorts/venv` (uses `uv` if available, else `python -m venv`).
3. Installs `numpy`, `scipy`, `kokoro-onnx`, and `faster-whisper`.
4. Downloads Kokoro-82M (`kokoro-v1.0.onnx` and `voices-v1.0.bin`) into `~/.faceless-shorts/kokoro/` and caches Whisper `small.en`.
5. Prints **`All set`** when ready. It is safe to re-run anytime.

#### Option B — Manual Python Virtual Environment Setup

If you prefer creating the environment manually:

**Windows (PowerShell):**

```powershell
python -m venv "$env:USERPROFILE\.faceless-shorts\venv"
& "$env:USERPROFILE\.faceless-shorts\venv\Scripts\python.exe" -m pip install --upgrade pip
& "$env:USERPROFILE\.faceless-shorts\venv\Scripts\python.exe" -m pip install -r requirements.txt
& "$env:USERPROFILE\.faceless-shorts\venv\Scripts\python.exe" scripts/voice.py --download
```

**macOS / Linux (Bash):**

```bash
python3 -m venv ~/.faceless-shorts/venv
~/.faceless-shorts/venv/bin/python -m pip install --upgrade pip
~/.faceless-shorts/venv/bin/python -m pip install -r requirements.txt
~/.faceless-shorts/venv/bin/python scripts/voice.py --download
```

*(Optionally pre-cache Whisper `small.en`: `python -c "from faster_whisper import WhisperModel; WhisperModel('small.en', device='cpu', compute_type='int8')"`.)*

### Step 3: Verify Every Style (`selftest.sh`)

```bash
bash scripts/selftest.sh
```

Or run without voice/Whisper models first (`--no-voice` uses estimated word timing):

```bash
bash scripts/selftest.sh --no-voice
```

When all 6 styles pass scene validation, audio mixing, contact-sheet capture, and 4 s draft MP4 export, it prints **`SELFTEST PASSED`**.

---

## Quick Start: Creating & Rendering a Short

1. **Scaffold a new project** from any of the 6 style templates (`--list` shows all styles):

   ```bash
   bash scripts/new_video.sh deep-dive my-short --dir ./projects
   cd ./projects/my-short
   ```

2. **Edit `script.json` & `src/shots.js`** (follow that style's `STYLE.md`).

3. **Generate narration & word timestamps:**

   - **Git Bash / macOS / Linux:**
     ```bash
     bash ../../scripts/py ../../scripts/voice.py .
     bash ../../scripts/py ../../scripts/words.py .
     ```
   - **Windows PowerShell:**
     ```powershell
     $py = "$env:USERPROFILE\.faceless-shorts\venv\Scripts\python.exe"
     & $py ..\..\scripts\voice.py .
     & $py ..\..\scripts\words.py .
     ```
   - *Custom voice recording:* `& $py ../../scripts/words.py . --audio path/to/recording.m4a`
   - *Captions-only (no audio):* `& $py ../../scripts/estimate.py .`

4. **Check scenes, synthesize SFX/music & inspect the QA contact sheet:**

   ```bash
   node tools/capture.mjs check
   node tools/capture.mjs cues
   bash ../../scripts/py tools/mix.py .       # PowerShell: & $py tools/mix.py .
   node tools/capture.mjs sheet review/all.jpg 0.5 10
   ```

5. **Render the final vertical MP4:**

   ```bash
   # Deep Dive 3D uses 24 fps (Bash):
   FPS=24 node tools/capture.mjs video renders/output.mp4

   # Windows PowerShell:
   $env:FPS = '24'; node tools/capture.mjs video renders/output.mp4
   ```

   Other helpful `capture.mjs` commands:
   - `node tools/capture.mjs frames review/frames "1.2,8.4"` — export full-size JPEGs for specific timestamps
   - `node tools/capture.mjs preview` — start a local preview server at `http://127.0.0.1:8765/`
   - `node tools/capture.mjs video renders/draft.mp4 --draft` — fast lower-quality test render

---

## Troubleshooting

- **No GPU / cloud sandbox (3D styles slow or WebGL fails):** Run with software SwiftShader and reduced 3D resolution:
  - Bash: `SOFTWARE_GL=1 QS='&res=0.6&aa=0&shadow=1024' FPS=24 node tools/capture.mjs video renders/out.mp4`
  - PowerShell: `$env:SOFTWARE_GL='1'; $env:QS='&res=0.6&aa=0&shadow=1024'; $env:FPS='24'; node tools/capture.mjs video renders/out.mp4`
- **Chrome not found:** Install Chrome or point `CHROME` explicitly (`export CHROME="/path/to/chrome"` or `$env:CHROME="C:\Program Files\Google\Chrome\Application\chrome.exe"`).
- **Available AI voices:** Run `bash scripts/py scripts/voice.py --list` (`am_michael`, `am_puck`, `am_fenrir`, `af_heart`, `bm_george`, etc.).

---

## Repository Structure

```text
FacelessShorts/
├── SKILL.md                  # Full workflow specification, script guidelines, QA checklist & render rules
├── README.md                 # Project overview, Python setup, installation guide & usage
├── requirements.txt          # Python packages (numpy, scipy, kokoro-onnx, faster-whisper)
├── LICENSE                   # MIT License
├── .gitignore                # Excludes generated MP4/WAV renders, QA sheets, local venv & downloaded models
├── scripts/
│   ├── setup.sh              # One-time environment setup & local model downloader
│   ├── selftest.sh           # End-to-end verification across all 6 styles
│   ├── new_video.sh          # Scaffolds a new project from any style template
│   ├── py                    # Wrapper executing Python inside ~/.faceless-shorts/venv
│   ├── voice.py              # Kokoro-82M sentence-aware TTS & line start/end detector
│   ├── words.py              # faster-whisper word-level timestamp aligner (or user recording sync)
│   └── estimate.py           # Captions-only timing estimator when no audio is used
└── styles/
    ├── deep-dive/            # Deep Dive 3D engine, style-sheet.png, STYLE.md, example/
    ├── night-file/           # Night File 3D engine, style-sheet.png, STYLE.md, example/
    ├── inside-out/           # Inside Out 2D engine, style-sheet.png, STYLE.md, example/
    ├── stick-story/          # Stick Story 2D engine, style-sheet.png, STYLE.md, example/
    ├── paper-atlas/          # Paper Atlas engine, style-sheet.png, STYLE.md, example/
    └── tall-tale/            # Tall Tale 3D/2D hybrid engine, style-sheet.png, STYLE.md, example/
```

---

## Licenses & Third-Party Components

- Repository code, style kits, procedural sound synthesis, and example assets are licensed under the **MIT License** (see [`LICENSE`](./LICENSE)).
- Bundled vendor libraries (`three.js` in [`styles/deep-dive/example/vendor`](./styles/deep-dive/example/vendor)) carry their upstream MIT license; **Inter** font files are licensed under **SIL Open Font License 1.1**.
- Local runtime models downloaded by `scripts/setup.sh`: **Kokoro-82M** (Apache-2.0) via `kokoro-onnx` (MIT) and **faster-whisper / Whisper small.en** (MIT).
