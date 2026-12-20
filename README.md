# LuminaSub — Subtitle Extractor & Multi-Engine AI Translator (Windows `.exe`)

**LuminaSub** (`subtitle-translator-rust.exe`) is a lightweight, fast Windows desktop application for **extracting embedded subtitle tracks from videos** and **translating subtitles** using **Google Translate** (free, no API key required), **Google Gemini AI**, **OpenAI ChatGPT**, **Anthropic Claude**, or **Alibaba Qwen**, wrapped in a modern frosted **Glassmorphism UI**.

---

## Download `.exe`

- **Direct Download (Windows x64)**: [**Download `subtitle-translator-rust.exe`**](https://github.com/abhishekyadav1379/LuminaSub/raw/main/subtitle-translator-rust.exe) *(or click [`subtitle-translator-rust.exe`](./subtitle-translator-rust.exe) in this repository and press **Download raw file**)*.

### System Requirement for Video Extraction
- **Windows 10 / 11 (64-bit)** (WebView2 is built into Windows 11 and modern Windows 10).
- **FFmpeg & FFprobe** *(required only for extracting subtitles from video files; not needed if you only import `.srt` or `.vtt` files)*:
  ```powershell
  winget install Gyan.FFmpeg.Essentials
  ```
  *(Or select your `ffmpeg.exe` and `ffprobe.exe` manually inside **⚙️ Settings → FFmpeg & Behavior**.)*

---

## What LuminaSub Does

- **Direct Embedded Subtitle Extraction (No OCR)**:
  - Inspects `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, `.m4v`, `.ts`, and `.flv` containers using `FFprobe` to detect all embedded subtitle streams (`subrip`, `ass`, `ssa`, `webvtt`, `mov_text`, etc.) with **Language**, **Codec**, **Default / Forced**, and **Text vs. Bitmap** badges.
  - Extracts text-based subtitle streams directly without decoding video frames or running slow OCR.
  - Also supports dragging & dropping or importing external `.srt` and `.vtt` files directly.
- **5 Translation Engines (Google Translate, Gemini, ChatGPT, Claude & Qwen)**:
  - **Google Translate**: Works immediately out of the box with **zero setup / no API key**, using smart batching and automatic rate-limit protection (plus optional Google Cloud Translation v2 API key support).
  - **Gemini AI**: Supports `gemini-3.5-flash-lite`, `gemini-3.7-flash`, `gemini-2.5-flash`, `gemini-2.5-pro`, or custom models.
  - **ChatGPT (OpenAI)**: Supports `gpt-4o-mini`, `gpt-4.1-mini`, `gpt-4.1`, `gpt-5-mini`, `gpt-5`, or any OpenAI-compatible Base URL.
  - **Claude (Anthropic)**: Supports `claude-3-5-haiku-latest`, `claude-sonnet-4-5`, `claude-sonnet-4-6`, `claude-sonnet-5-5`, `claude-haiku-5-5`, or custom models.
  - **Qwen (Alibaba DashScope)**: Supports `qwen-plus`, `qwen-turbo`, `qwen-max`, `qwen3.6-flash`, `qwen3.7-plus`, `qwen3.8-max`, with International (Singapore) & China (Beijing) endpoints.
- **All 250+ Google Translate Languages & Hinglish Support**:
  - Searchable **From** & **To** language picker supporting **Auto Detect**, all **250 Google Translate languages** (from Afrikaans and Arabic to Bhojpuri, Chinese Simplified/Traditional, Japanese, Korean, Tamil, Telugu, Urdu, Yoruba, Zulu, etc.), plus **Hindi (Devanagari)**, **Hinglish (Devanagari)**, and **Hinglish (Romanized English script)**.
- **Interactive Subtitle Editor**:
  - Edit timestamps (`Start` / `End`), original dialogue, and translations inline.
  - Live search, filter (**All**, **Untranslated**, **Translated**), **Find & Replace**, **Add / Delete cues**, **Shift Timestamps (`+/- ms`)**, chronological **Sort**, and selective **Re-translate**.
- **5 Frosted Glassmorphism Themes**:
  - Switch live from the **Theme** button in the top bar or **Settings → Appearance**:
    - *Aurora Obsidian* • *Midnight Emerald* • *Crimson Velvet* • *Arctic Sapphire* • *Cyber Sunset*
- **UTF-8 SRT & WebVTT Export**:
  - Export **Original**, **Translated**, or **Bilingual** (original + translated stacked per cue) with pre-export timestamp validation (`Start < End`).

---

## How to Use `subtitle-translator-rust.exe`

### Step 1: Open the App
1. Download [`subtitle-translator-rust.exe`](https://github.com/abhishekyadav1379/LuminaSub/raw/main/subtitle-translator-rust.exe).
2. Double-click `subtitle-translator-rust.exe` to launch **LuminaSub**.
   - *If Windows SmartScreen appears because the `.exe` is unsigned, click **More info → Run anyway**.*
3. Check the top-right status pill:
   - **FFmpeg Ready** (green) means video extraction is ready.
   - If it says **FFmpeg Missing**, install FFmpeg (`winget install Gyan.FFmpeg.Essentials`) or browse to `ffmpeg.exe` / `ffprobe.exe` in **⚙️ Settings → FFmpeg & Behavior**.

### Step 2: Load a Video or Subtitle File
- **From a Video**: Drag and drop your video onto the dropzone (or click **Browse**). Pick a text track in the left **Subtitle Tracks** panel and click **Extract Selected Subtitles**.
- **From an SRT / VTT File**: Drag and drop `.srt` or `.vtt` directly onto the app, or click **Import External SRT / VTT**.

### Step 3: Translate (Google, Gemini, ChatGPT, Claude, or Qwen)
1. In the bottom dock, pick your engine:
   - **Google** — ready immediately with no API key.
   - **Gemini / ChatGPT / Claude / Qwen** — open **⚙️ Settings**, pick the provider tab, paste your API key, choose a model (or enter a custom model / Base URL), click **Test Connection**, and save. You can also switch models anytime from the bottom bar dropdown.
2. Choose **From** language (e.g., `Auto Detect` or `English`) and **To** language (e.g., `Hindi`, `Hinglish`, etc.).
3. Set **Batch** size (`1–200` cues) if desired.
4. Click **Translate All** (or **Missing Only** to resume/fill empty cues).

### Step 4: Edit & Export
1. Review or click any cue in the table to edit text or timestamps inline.
2. Select `.srt` or `.vtt` at the bottom right and click **Original**, **Export Translated**, or **Bilingual** to save your UTF-8 subtitle file.

---

## Privacy & Local Storage

- Your Gemini / Google API keys and preferences are stored **only on your PC** in `%LOCALAPPDATA%\LuminaSub\config.json`.
- Video files are processed locally via `FFmpeg`/`FFprobe`; only subtitle text lines are sent to Google Translate or the Gemini API when translating.
