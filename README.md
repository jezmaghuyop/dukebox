<p align="center">
  <img src="icon.png" width="128" alt="DukeBox icon: a microphone above a lyric line that is half lit">
</p>

# DukeBox

A free desktop app for Mac and Windows that turns a song into a karaoke video. Give it a music video or an MP3, and it removes the singing, times your lyrics to the song, and saves a video with the words lighting up as they are sung.

Everything runs on your own computer. Your files are never uploaded anywhere.

<p align="center">
  <img src="screenshots/editor.png" width="760" alt="DukeBox's editor: a karaoke preview above a timeline with a track of lyrics and a countdown, a track with the song's video, and the audio">
</p>
<p align="center">
  <img src="screenshots/karaoke.png" width="520" alt="A frame of an exported karaoke video, with the sung part of the line in colour">
</p>

## Download

Get the latest version from the [Releases page](https://github.com/jezmaghuyop/dukebox/releases/latest):

- **Mac:** `DukeBox-…-mac-arm64.dmg` (Apple Silicon: M1 or newer)
- **Windows:** `DukeBox-Setup-…-win-x64.exe` (64-bit Windows 10 or 11)

## Install on Mac

1. Open the `.dmg` file and drag **DukeBox** into **Applications**.
2. Open DukeBox from Applications. macOS will say it can't verify the app and refuse to open it. Click **Done**.
3. Open **System Settings → Privacy & Security**, scroll down to the message about DukeBox, and click **Open Anyway**. Confirm with your password or Touch ID.
4. The app opens. From now on it opens normally.

macOS shows this warning because the app isn't registered with Apple, which costs a yearly fee. If macOS instead says the app "is damaged and can't be opened", open Terminal, run the command below, and open the app again:

```bash
xattr -cr "/Applications/DukeBox.app"
```

## Install on Windows

1. Run `DukeBox-Setup-….exe`.
2. If Windows shows "Windows protected your PC", click **More info**, then **Run anyway**. This appears because the app isn't signed with a paid certificate.
3. Follow the installer. You can choose where to install it.
4. Open DukeBox from the Start menu.

## How to use it

1. **Song.** Drop an MP4, M4V, MOV or MP3 onto the window, or paste a YouTube link. Click **Remove the vocals**. To use the song as it is, click **Keep the vocals** instead.
2. **Lyrics.** Paste the lyrics, one sung line per line. They must be the words of this recording.
3. **Sync.** DukeBox times every word to the singing. Play the song and watch the words to see how it did. To place the words yourself, click **Skip syncing** on the Lyrics step. Your lines then wait beside the timeline, and **Place at playhead** puts each one where the song is.
4. **Edit.** The timeline works like a video editor's. Fix what is off: drag a text, drag its edge, or drag a single word. Choose the font and colours in the **Style** tab.
   - **Tracks.** Every track can hold texts, countdowns, pictures and videos. The song's own video sits on a track too, and its sound has the **Audio** track. A track higher up is in front. Right-click a track to move it up or down, or to add to it.
   - **Text.** **Add a Text** puts any words on the selected track: a lyric line you left out, a second singer's line, a title, a note. Each text has its own colour, and can light up word by word or show plainly.
   - **A whole track at once.** Right-click a track and choose **Select all on this track**, or press Command+A (Control+A on Windows). Then change the colour of everything on it in one go.
   - **Reading ahead.** A sung lyric comes on screen two seconds before its first word, so the singer can read ahead. A text you add shows exactly where its block is. Each text has a switch for this.
   - **Two singers at once.** Texts on different tracks show at the same time, so each singer sees their own words.
   - **Countdowns.** DukeBox places a countdown before the song starts and after long breaks. Each is an item you can move, stretch or remove, and you can add more from a track's right-click menu.
   - **Pictures and videos.** **Add picture or video…** puts one on a track, behind the texts. Select it to choose how it meets the screen: **Fit** shows all of it, **Fill** covers the screen and cuts off the edges, **Stretch** covers the screen out of shape. The background picture in the **Style** tab has the same choice.
   - **Link.** Select several items (Shift-click), right-click and choose **Link**. Linked items move together. The song's video and audio start linked.
   - **Length of the video.** Drag the song's audio or video to start it later, and drag an edge to cut its start or end. The video ends where the last clip ends.
   - **Title screen.** The song's name and artist show at the start. Change them in the **Style** tab.
5. **Export.** Save an MP4 with the lyrics burned in.

Your edits are saved as you go. Open the same song again and they come back. **Save project…** in the editor writes them to a file you can move to another computer or send to someone. The file holds the lyrics, timing and look, not the song, so they need the song file too.

## Good to know

- **First use needs the internet.** DukeBox downloads its two models the first time: about 700 MB to remove vocals and about 1.3 GB to time lyrics. After that it works offline, except for YouTube links.
- **Memory.** Removing the vocals from a song uses about 7 GB of memory. 16 GB of RAM is recommended.
- **Speed.** On an Apple M3 Pro, removing the vocals takes about 2½ minutes per song, timing the lyrics about 10 seconds, and exporting about 15 seconds. Windows PCs work on the processor, which is slower.
- **Lyrics must match the recording.** A live version or a cover with different words will not line up, and DukeBox will tell you so.
- **Languages.** Timing works for lyrics written in Latin letters. It was tested on English and Tagalog. Lines in other scripts are kept, and you place them by hand.
- **Clips.** A video you add plays without its own sound. The project file carries the pictures you added, but not the videos: add those again on another computer.
- **Vocals.** The guide vocal slider brings the singer back quietly. Lead and backing vocals are one track, so they go up and down together. If you keep the vocals, there is no slider, and DukeBox cannot time the lyrics for you: place them by hand.
- **YouTube links.** The first time, DukeBox fetches a small downloader. Videos longer than 20 minutes are not downloaded. Use songs you have the right to use.

## Support

DukeBox is free, and it will stay free. I built it so my brother and I could make karaoke of the songs we like. If it helps you and you'd like to say thanks, you can [buy me a coffee on Ko-fi](https://ko-fi.com/jezmaghuyop). It's completely optional.

## Credits and license

DukeBox is built on [audio-separator](https://github.com/nomadkaraoke/python-audio-separator), the BS-Roformer-SW model by jarredou, the MMS alignment model, [FFmpeg](https://ffmpeg.org), [libass](https://github.com/libass/libass) through [jassub](https://github.com/ThaUnknown/jassub), [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [Electron](https://www.electronjs.org).

Both models are licensed for non-commercial use. The full list of components and their licenses is in `THIRD-PARTY-NOTICES.md`, which also ships inside the app.

The app's own code is released under the MIT License.
