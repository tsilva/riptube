<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/riptube/main/logo.png" alt="riptube" width="512"/>
  <br />
  <!-- repo-tagline:start -->
  <strong>📺 Download YouTube videos, playlists, and MP3 audio 🎵</strong>
  <!-- repo-tagline:end -->
</p>

Riptube downloads YouTube videos and playlists with yt-dlp. It selects the best available media by default and can also extract MP3 audio.

## Download a video

Use Python 3.10 or later, pipx and FFmpeg. Choose a video you have permission to download and substitute its URL below. Use an empty folder because Riptube removes existing `*.part` files in the output directory before downloading.

```sh
pipx install riptube
riptube "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
```

Look for a file named with the video ID and title in the current folder. For a playlist, omit `-o` or use a template that gives each video its own filename.

[Audio extraction, cookies, playlists and development](https://github.com/tsilva/riptube/blob/main/docs/guide.md)

## License

[MIT License](https://github.com/tsilva/riptube/blob/main/LICENSE).
