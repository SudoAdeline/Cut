# Cut — AI Video Editor

> Edit like your favorite YouTubers. Drop footage, add reference videos, get a styled edit back.

## Vision

Cut analyzes the editing style of YouTube creators you admire — their cut pacing, zoom patterns, transitions, text overlays, color grading — and applies that style to your raw footage automatically.

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                  Frontend (HTML/JS)              │
│  Upload footage · Paste YT references · Preview  │
└──────────────────────┬──────────────────────────┘
                       │ REST API
┌──────────────────────▼──────────────────────────┐
│               Backend (Python / Flask)           │
│                                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │  yt-dlp    │  │ Claude API │  │  FFmpeg     │ │
│  │  Download  │  │  Vision    │  │  Editor     │ │
│  │  references│  │  Analysis  │  │  Pipeline   │ │
│  └────────────┘  └────────────┘  └────────────┘ │
└──────────────────────────────────────────────────┘
```

## Pipeline

### 1. Reference Analysis
- User pastes YouTube video links as style references
- **yt-dlp** downloads the reference videos
- Sample keyframes at regular intervals (e.g. every 2 seconds)
- Detect scene changes to measure **cut frequency and pacing**
- Analyze audio for beat alignment, music presence, silence patterns
- Use **Claude Vision API** to identify:
  - Text overlay style (font, position, animation type)
  - Zoom/crop patterns (talking head zoom-ins, b-roll framing)
  - Transition types (hard cut, fade, swipe, etc.)
  - Color grading / mood (warm, cool, high contrast, muted)
  - Content structure (hook → intro → body → outro)

### 2. Style Profile Generation
- Aggregate analysis across all reference videos into a **style profile**:
  ```json
  {
    "pacing": {
      "avg_cut_duration_sec": 2.4,
      "cuts_per_minute": 25,
      "uses_jump_cuts": true
    },
    "zooms": {
      "frequency": "high",
      "scale": 1.3,
      "triggers": ["emphasis", "punchline"]
    },
    "text_overlays": {
      "style": "bold_sans_serif",
      "position": "center",
      "frequency": "on_key_phrases"
    },
    "transitions": {
      "primary": "hard_cut",
      "secondary": "zoom_transition"
    },
    "color": {
      "mood": "warm_saturated",
      "contrast": "high"
    },
    "audio": {
      "background_music": true,
      "music_mood": "upbeat_lofi",
      "beat_synced_cuts": true
    }
  }
  ```

### 3. Raw Footage Analysis
- User uploads their raw video files
- **Whisper** (or Claude audio) transcribes speech
- Detect silence gaps and filler words ("um", "uh", "like")
- Identify key moments, emphasis points, and natural cut boundaries
- Scene/shot boundary detection via frame differencing
- Audio energy analysis for high/low energy segments

### 4. Edit Decision List (EDL) Generation
- Claude receives the **style profile** + **footage analysis**
- Generates a timestamped edit decision list:
  ```
  KEEP   00:00.0 - 00:03.2   (hook)
  CUT    00:03.2 - 00:05.8   (silence/filler)
  KEEP   00:05.8 - 00:08.1   (content)
  ZOOM   00:08.1 - 00:09.0   (emphasis, scale: 1.3x)
  TEXT   00:08.1 - 00:10.0   "This is important" (center, bold)
  CUT    00:10.0 - 00:12.5   (dead air)
  KEEP   00:12.5 - 00:18.3   (content)
  ...
  ```

### 5. FFmpeg Execution
- Parse the EDL into FFmpeg filter chains
- Execute cuts, trims, concatenation
- Apply zoom/crop keyframes
- Burn in text overlays (ASS/SRT subtitles or drawtext filter)
- Apply color grading via LUT or FFmpeg eq/colorbalance filters
- Mix in background music at appropriate levels
- Encode final output (H.264, web-optimized)

### 6. Preview & Export
- Stream preview to the frontend video player
- User can approve, adjust settings, or re-run
- Download final edited video

---

## Tech Stack

| Layer       | Tech                          |
|-------------|-------------------------------|
| Frontend    | HTML / CSS / Vanilla JS       |
| Backend     | Python 3.11+ / Flask          |
| AI          | Claude API (claude-sonnet-4-6 for vision + reasoning) |
| Transcription | Whisper (openai-whisper or faster-whisper) |
| Video       | FFmpeg (via ffmpeg-python)     |
| YT Download | yt-dlp                        |
| Storage     | Local filesystem (./temp, ./output) |

## API Endpoints

| Method | Route                  | Description                     |
|--------|------------------------|---------------------------------|
| POST   | `/api/upload`          | Upload raw footage              |
| POST   | `/api/references`      | Add YouTube reference links     |
| POST   | `/api/analyze`         | Analyze references + footage    |
| POST   | `/api/run`             | Generate edit & render video    |
| GET    | `/api/status/:job_id`  | Poll job progress               |
| GET    | `/api/preview/:job_id` | Stream preview video            |
| GET    | `/api/download/:job_id`| Download final output           |

## Directory Structure

```
Cut/
├── autocut.html          # Frontend UI
├── PLAN.md               # This file
├── server/
│   ├── app.py            # Flask application
│   ├── analyzer.py       # Reference video style analysis
│   ├── transcriber.py    # Whisper transcription
│   ├── editor.py         # EDL generation via Claude
│   ├── renderer.py       # FFmpeg execution pipeline
│   └── downloader.py     # yt-dlp wrapper
├── temp/                  # Working files (gitignored)
├── output/                # Rendered videos (gitignored)
└── requirements.txt
```

## Requirements

- Python 3.11+
- FFmpeg installed on system
- yt-dlp installed on system
- Anthropic API key (for Claude Vision)
- ~2GB disk space for temp video processing

## Getting Started (TODO)

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-...
python server/app.py
# Open http://localhost:8000/autocut.html
```

---

## Milestones

- [x] **M0** — Frontend UI with reference video input
- [ ] **M1** — Backend scaffold (Flask + file upload + yt-dlp download)
- [ ] **M2** — Reference analysis (keyframe extraction + Claude Vision)
- [ ] **M3** — Style profile generation
- [ ] **M4** — Raw footage analysis (Whisper + silence detection)
- [ ] **M5** — EDL generation via Claude
- [ ] **M6** — FFmpeg render pipeline
- [ ] **M7** — Preview & download flow
- [ ] **M8** — Polish & iterate
