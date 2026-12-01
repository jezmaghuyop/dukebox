# Third-party software in DukeBox

DukeBox is built on the projects below. This file ships inside the app.

## Included in the installer

| Component | What it does | Licence |
| --- | --- | --- |
| [Electron](https://www.electronjs.org) | The app window | MIT |
| [React](https://react.dev) | The screens | MIT |
| [FFmpeg](https://ffmpeg.org), as built by [ffmpeg-static](https://github.com/eugeneware/ffmpeg-static) | Reads the song, burns in the lyrics, writes the video | GPL-3.0-or-later. FFmpeg's source code is at [ffmpeg.org/download.html](https://ffmpeg.org/download.html). |
| [jassub](https://github.com/ThaUnknown/jassub), which contains libass, FreeType, HarfBuzz, FriBidi and others | Draws the lyrics in the preview | LGPL-2.1-or-later AND (FTL OR GPL-2.0-or-later) AND MIT AND MIT-Modern-Variant AND ISC AND NTP AND Zlib AND BSL-1.0 |
| [audio-separator](https://github.com/nomadkaraoke/python-audio-separator) | Runs the vocal separation | MIT |
| [PyTorch](https://pytorch.org) | Runs both models | Apache-2.0, BSD-2-Clause, BSD-3-Clause, BSL-1.0, ISC, MIT and Zlib, as listed in its package |
| [torchaudio](https://github.com/pytorch/audio) | The lyric timing pipeline | BSD-2-Clause |

## Downloaded by the app on first use

These are not in the installer. The app fetches them the first time they are needed.

| Component | What it does | Licence |
| --- | --- | --- |
| BS-Roformer-SW model by jarredou | Separates the vocals | Its weights are listed under CC BY-NC-SA 4.0, a non-commercial licence |
| MMS forced-alignment model, from *Scaling Speech Technology to 1,000+ Languages* | Times the lyrics | CC BY-NC 4.0, a non-commercial licence |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Downloads a video from a link | The Unlicense. Its standalone build contains other software under their own licences. |

Both models are for non-commercial use. DukeBox is free. If you build something to sell from this code, replace both models with commercially licensed ones.
