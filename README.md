# Roost (beta)

**Website: [roost.roosedigital.com](https://roost.roosedigital.com)**

A music player window by Roose Digital for Mac and Windows. Play a song in your music app, and Roost adds the music video (or the album's moving cover), lyrics that land word by word, albums, search across services, an "Up next" queue and an edge light that follows the beat. It updates itself.

## Download

- **[Download for Windows](../../releases/latest/download/Roost-Windows.zip)**: Windows 11, 64-bit. Windows 10 may work but hasn't been tested.
- **[Download for Mac](../../releases/latest/download/Roost-Mac.dmg)**: macOS 15 or later, on a Mac with an Apple chip.

Roost is free during the beta.

## Install on Windows

1. Right-click the zip and choose **Extract All**.
2. Open the `Roost-win32-x64` folder and double-click **Roost**.
3. If Windows shows a blue "Windows protected your PC" message, choose **More info**, then **Run anyway**. It appears because this beta isn't signed yet.

## Install on Mac

1. Open the download and drag Roost to Applications.
2. Open Roost. The first time, macOS will block it because this beta isn't signed yet.
3. Go to **System Settings > Privacy & Security**, scroll down and choose **Open Anyway**.
4. Allow Roost to hear your Mac's sound and control your music app when asked.

## What it works with

- **Mac:** Spotify and Apple Music, plus YouTube Music, SoundCloud, Amazon Music and the Spotify and Apple Music web players in Chrome, Edge, Brave or Arc once you add Roost's browser extension (Roost shows you how).
- **Windows:** Spotify, plus other players that appear in Windows' media controls, such as YouTube in a browser. Songs you pick in Roost play in Spotify, so install its desktop app and sign in.

## Known issues

- Some songs won't start because Spotify doesn't offer them, or Roost can't find an exact match.
- On Mac, Apple Music songs that aren't in your library open in the Music app, and you press play there.
- On Windows, Spotify's window appears briefly when you pick a song.
- On Windows, browser songs may show no length until you pause them once.
- Lyrics and videos aren't available for every song.

## Privacy

Roost listens to your computer's sound to draw the waveform and light. The sound is never recorded and never leaves your computer.

To find lyrics, videos and albums, Roost sends the names of songs, artists and albums, and anything you search for, to Apple, LRCLIB, Spotify and ListenBrainz. It also asks GitHub whether a newer version is out. The browser extension only runs on music sites and only talks to Roost on your computer. [Full privacy details](https://roost.roosedigital.com/privacy). It also asks GitHub whether a newer version is out.

## Problems or ideas

Open an [issue](../../issues) and say whether you're on Mac or Windows. The log file helps, and it doesn't list what you play:

- **Windows:** paste `%APPDATA%\Roost\log.txt` into the Start menu.
- **Mac:** in Finder, choose **Go > Go to Folder** and paste `~/Library/Application Support/Roost/log.txt`.

Roost isn't affiliated with or endorsed by Spotify, Apple, YouTube or any other service it works with.
