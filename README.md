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

- **Node.js** `22+`
- **FFmpeg & FFprobe** (on system `PATH`)
- **Google Chrome** (or Chromium / Edge; override via `CHROME=/path/to/chrome`)
- **Python** `3.10+` (or `uv`)
- **~0.9 GB disk space** for one-time free model downloads (`kokoro-v1.0.onnx` + `voices-v1.0.bin` + Whisper `small.en`)

---

## Quick Start

1. **Install dependencies & download local models** (via Git Bash on Windows, or macOS/Linux terminal):

   ```bash
   bash scripts/setup.sh
   ```

   Builds `~/.faceless-shorts/venv` (`numpy`, `scipy`, `kokoro-onnx`, `faster-whisper`) and downloads models once, printing `All set` when ready.

2. **Verify all 6 styles end-to-end:**

   ```bash
   bash scripts/selftest.sh
   ```

   Prints `SELFTEST PASSED` after checking voice timing, scene rendering, audio mixing, QA contact sheets, and draft video clips across every style.

3. **Create a new video project from a template:**

   ```bash
   bash scripts/new_video.sh deep-dive my-short --dir ./projects
   cd ./projects/my-short
   ```

4. **Generate voiceover, align words, verify visuals, mix audio, and render:**

   ```bash
   # From repository root: generate narration & word timestamps
   bash ../../scripts/py ../../scripts/voice.py .
   bash ../../scripts/py ../../scripts/words.py .

   # Validate shot code, generate sound cues, mix soundtrack, inspect full QA contact sheet
   node tools/capture.mjs check
   node tools/capture.mjs cues
   bash ../../scripts/py tools/mix.py .
   node tools/capture.mjs sheet review/all.jpg 0.5 10

   # Render final vertical MP4 (set FPS=24 for Deep Dive 3D)
   FPS=24 node tools/capture.mjs video renders/output.mp4
   ```

   > **Note on machines without GPU acceleration:** Pass `SOFTWARE_GL=1 QS='&res=0.6&aa=0&shadow=1024'` when running `node tools/capture.mjs` for 3D styles.

---

## Repository Structure

```text
FacelessShorts/
├── SKILL.md                  # Full workflow specification, script guidelines, QA checklist & render rules
├── README.md                 # Project overview, pipeline architecture & usage guide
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
