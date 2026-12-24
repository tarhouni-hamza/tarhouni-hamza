# YouTube MP3 Downloader

A small Python command-line script that downloads audio from a YouTube video as an MP3 file. It uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg](https://ffmpeg.org/).

## Requirements

- Python 3.9+
- FFmpeg installed and available in `PATH`

Install FFmpeg:

| OS | Command |
|---|---|
| Windows | `winget install ffmpeg` |
| macOS | `brew install ffmpeg` |
| Ubuntu | `sudo apt install ffmpeg` |

## Setup

```bash
git clone https://github.com/tarhouni-hamza/YTMP3.git
cd YTMP3
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Run

```bash
python main.py
```

Paste a video URL when prompted. The audio is saved in the `downloads/` folder.

## Notes

- If FFmpeg is not found, install it and restart the terminal.
- If downloads stop working after a YouTube change, update yt-dlp with `pip install -U yt-dlp`.

## Responsible use

Use this only for content you own or have permission to download. Downloading copyrighted material without permission may violate copyright law and platform terms. You are responsible for how you use it.

## License

MIT. See [LICENSE](LICENSE).
