---
name: ytmp3
description: Download a YouTube video (by URL or song name) as an MP3 to ~/Downloads or a folder the user names, then reveal it in Finder. Use when the user says "mp3 it", or asks to download a YouTube video, song, or audio as mp3.
---

1. If `ytmp3` is not on PATH, install it: `brew install yt-dlp ffmpeg && curl -fsSL https://raw.githubusercontent.com/JohnSang16/ytmp3/main/ytmp3 -o "$(brew --prefix)/bin/ytmp3" && chmod +x "$(brew --prefix)/bin/ytmp3"`
2. Run `ytmp3 "<url>" [folder]`. With no URL, search: `ytmp3 "ytsearch1:<artist> <song> official"`. Folder defaults to ~/Downloads.
3. Reveal the result: `open -R "$(ls -t <folder>/*.mp3 | head -1)"`
4. If the download fails, run `brew upgrade yt-dlp` and retry once.
