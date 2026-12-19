<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/riptube/main/logo.png" alt="riptube" width="512"/>
  <br />
  <!-- repo-tagline:start -->
  <strong>📺 Download YouTube videos, playlists, and MP3 audio 🎵</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/riptube/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/riptube/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://pypi.org/project/riptube/"><img src="https://img.shields.io/pypi/v/riptube?label=PyPI" alt="Latest riptube version on PyPI" /></a>
  <a href="https://github.com/tsilva/riptube/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.10-blue" alt="Python 3.10 or newer" /></a>
  <a href="https://github.com/tsilva/riptube/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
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
