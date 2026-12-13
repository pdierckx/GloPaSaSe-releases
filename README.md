# GloPaSaSe IPTV-Player

A Windows desktop player for IPTV subscriptions that use an Xtream Codes login: live TV,
radio, movies and series in one window, with a programme guide, recording, downloads and a
remote control for your phone or tablet. It is written in Python (customtkinter) and plays
through VLC.

The player brings no channels of its own: it shows what your IPTV provider's subscription
offers.

## Download

Windows setups are published as releases of
this repository: see [the latest release](https://github.com/pdierckx/GloPaSaSe-releases/releases/latest).
The setup installs for your user only (no administrator rights) and asks where to keep your
data. Installed copies check for new versions themselves (Settings → Updates).

**Needed:** Windows 10 or 11 and the 64-bit [VLC media player](https://www.videolan.org/vlc/)
in its standard folder. The setup warns when VLC is missing.

On the first start a welcome page asks for your provider's login and the countries you want,
then builds your playlists (about 5 minutes).

## Features

**Watching**
- Live TV, Radio, Movies and Series, each with categories and a searchable list; movies and
  series as poster grids with details, cast, plot and a trailer link.
- One search box on the start screen for channels, stations, movies and series together.
- Zapping with Page Up/Down or Ctrl+↑/↓, Backspace for the previous channel, and typing a
  favourite's number, like a TV remote.
- Continue watching: movies and episodes resume where you stopped, the next episode is offered
  when one ends, and watched items are marked ✓.
- Favourites for live channels and stations, in your own order; My list for movies and series.
- Preferred audio and subtitle language, subtitle size, and playback controls over the video, with audio and subtitle track menus.
- Automatic reconnect when a live stream drops.
- Even volume across channels: loud channels are turned down and quiet ones up, per channel.
- A sleep timer that stops playback after a set time or at the end of the programme or movie.

**Programme guide**
- Now/Next in the bottom bar, a guide page and a timeline.
- Combines the provider's own guide with online guides (iptv-epg.org and open-epg.com) to
  cover as many channels as possible.
- Catch-up TV: watch programmes that already aired on channels with an archive.
- Search the guide by title across all channels, and get a reminder (with a button to switch
  to the channel) 5 minutes before a programme starts.

**Recording and downloads**
- Record the playing channel in the background, schedule recordings, record a programme from
  the guide, or record every episode of a series.
- Recordings continue after a dropped stream and run while the window is closed to the tray.
- Download movies and episodes to watch offline, with pause/resume, night-only downloading
  and the next episode fetched automatically.
- A library of recordings and downloads to play, rename or delete.

**Sharing and remote control**
- Share what plays to an iPad or another device on your network (VLC for iOS), switching
  channels without reconnecting.
- A remote-control web page for your phone: play/pause, seek, volume, channels, favourites,
  search and continue watching.

**Comfort and care**
- Hide channels and categories you never watch.
- Parental lock: a PIN for chosen categories.
- Backup and restore of favourites, lists, watch history, schedules and settings in one file.
- Interface in English, German, Spanish and Dutch; four colour themes; a built-in manual
  (F1 opens the section for what is on screen).
- Runs in the tray, and can start with Windows, so scheduled recordings happen without the
  window open.
- A radio station keeps playing when the window is closed to the tray, with play/stop and
  your favourite stations in the tray menu.

## Your data and privacy

- The provider login is kept in Windows Credential Manager, not in a file.
- Personal data (favourites, history, schedules, settings, recordings, downloads) stays in the
  data folder you chose. Nothing is sent anywhere except requests to your provider, the guide
  sites and GitHub's release check.
- The error log (`Logs\errors.log`) masks the login, so it can be shared when reporting a
  problem.
- The playlists your provider sends contain your login in every stream address (that is how
  Xtream Codes works); the player never shows or logs them.

## Disclaimer

GloPaSaSe is a media player only. It does not provide, host or sell any channels, films,
series or other content, and it is not affiliated with any IPTV provider. You need your own
subscription from a provider, and you are responsible for making sure that subscription and
your use of it are legal where you live. Use it only with content you have the right to watch.

The software is released under the MIT License and provided "as is", without warranty of
any kind; the author is not liable for any damage or loss from its use. VLC is a trademark
of VideoLAN; this project is not affiliated with VideoLAN.
