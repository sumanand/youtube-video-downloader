# YouTube Video Downloader

Command-line Python utilities for downloading single or multiple YouTube videos with selectable quality presets.

---

## Features

- **Single Video Downloader (`video.py`)**: Uses `pytube` to download the highest-resolution stream for a given YouTube URL.
- **Batch & Quality-Selectable Downloader (`youtube.py`)**: Uses `yt-dlp` to download multiple URLs in sequence with 5 quality options:
  1. Best Quality (Default)
  2. Best Video + Best Audio
  3. Lowest Quality
  4. Audio Only
  5. Lowest Video Quality

---

## Project Structure

```text
youtube-video-downloader/
├── video.py           # Single-video downloader using pytube
├── youtube.py         # Multi-video downloader with quality selection using yt-dlp
├── requirements.txt   # Python dependencies
└── README.md
```

---

## Installation & Usage

### 1. Clone the repository

```bash
git clone https://github.com/sumanand/youtube-video-downloader.git
cd youtube-video-downloader
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** `bestvideo+bestaudio` merging in `yt-dlp` requires `ffmpeg` installed and available on your system `PATH`.

### 3. Run a script

For batch downloading with quality selection:

```bash
python youtube.py
```

For single-video downloading:

```bash
python video.py
```

---

## Disclaimer

This project is intended for personal and educational use only. Respect copyright laws and YouTube's Terms of Service when downloading content.
