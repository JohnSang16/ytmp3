# ytmp3

Download any YouTube video as an MP3, then reveal it in Finder.

## Install

```sh
brew install yt-dlp ffmpeg
chmod +x ytmp3 && ln -s "$PWD/ytmp3" ~/.local/bin/ytmp3
```

## Use

```sh
ytmp3 <url>                          # saves to ~/Downloads
ytmp3 <url> ~/Music/somewhere        # saves to a custom folder
ytmp3 "ytsearch1:paramore the only exception"   # search instead of a url
```

Best audio quality, named after the video title, single video only (no playlists).

If downloads break, run `brew upgrade yt-dlp`.
