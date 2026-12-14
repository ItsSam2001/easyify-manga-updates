# Easyify Manga — installer and updates

Releases of the Easyify Manga panel for Adobe Premiere Pro (Windows).

## Install
1. Download **MangaBubbles-Setup-x.y.z.exe** from the latest release ([Releases](../../releases/latest)).
2. Close Premiere Pro and run the installer. If Windows shows "Windows protected your PC",
   click **More info → Run anyway** (the installer is not code-signed).
3. Open Premiere Pro: **Window ▸ Extensions ▸ Easyify Manga v3**.
4. Speech model: in the panel, **Settings ▸ Updates ▸ Download model (638 MB)** — once. It comes
   from Hugging Face ([ggml-org/parakeet-GGUF](https://huggingface.co/ggml-org/parakeet-GGUF)).

## Updates
The panel checks this page when it opens. When a new version is out, a bar at the top says
**Update available → Install**; it downloads, checks and installs the update, then reloads.

## Third-party
The installer includes parakeet-cli from [whisper.cpp](https://github.com/ggml-org/whisper.cpp)
(MIT licence) and FFmpeg (GPL), from https://www.gyan.dev/ffmpeg/builds/ — source code:
https://ffmpeg.org/download.html
