# ytmp3

Download any YouTube video as an MP3 on macOS, then open it in Finder.

## Install

```sh
brew install yt-dlp ffmpeg && curl -fsSL https://raw.githubusercontent.com/JohnSang16/ytmp3/main/ytmp3 -o "$(brew --prefix)/bin/ytmp3" && chmod +x "$(brew --prefix)/bin/ytmp3"
```

## Use

```sh
ytmp3 <url>                                     # saves to ~/Downloads
ytmp3 <url> ~/Music/somewhere                   # custom folder
ytmp3 "ytsearch1:paramore the only exception"   # search instead of a url
```

Best audio quality, named after the video title, single video only. If downloads break: `brew upgrade yt-dlp`.

## Claude Code skill

Lets Claude handle "download this as an mp3" for you:

```sh
mkdir -p ~/.claude/skills/ytmp3 && curl -fsSL https://raw.githubusercontent.com/JohnSang16/ytmp3/main/skills/ytmp3/SKILL.md -o ~/.claude/skills/ytmp3/SKILL.md
```
