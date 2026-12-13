<p align="center">
  <img src="docs/icon.png" alt="AniTrack logo" width="128" height="128">
</p>

<h1 align="center">AniTrack</h1>

<p align="center">Every anime opening and ending you've watched, in episode order, as a playlist of the official songs. For Windows.</p>

<p align="center"><a href="https://github.com/ISdook/anitrack/releases/latest"><b>Download the latest release</b></a></p>

<p align="center"><img src="docs/screenshots/themes.png" alt="The Themes screen: openings and endings in episode order with their official releases" width="900"></p>

## Contents

- [Features](#features)
- [Download and run](#download-and-run)
- [How to use it](#how-to-use-it)
- [Connecting your music services](#connecting-your-music-services)
- [Settings](#settings)
- [Updates, logs and your data](#updates-logs-and-your-data)
- [License](#license)

## Features

- **Your list, from anywhere:** load AniList or MyAnimeList by username, import a MyAnimeList export file, or paste anime links and IDs.
- **Every opening and ending:** gathered from AnimeThemes, Jikan and MyAnimeList, then sorted in strict episode order, openings before endings.
- **Official songs only:** the singer's own release first, then the official soundtrack. Covers, karaoke, instrumentals and remixes are never matched.
- **Needs Review:** anything AniTrack isn't sure about is set aside, so you can listen to a preview and confirm it or pick another.
- **Export anywhere:** Spotify, YouTube or Apple Music playlists, a copyable song list, or a CSV that opens correctly in Excel.
- **Cinematic Glass design:** frosted glass in Dark or true-black OLED, with the cover art's colors glowing behind it and smooth, light animations.
- **Fast:** your list and found songs show at once from what is saved, and long lists only draw what is on screen.
- **Portable:** one `AniTrack.exe`, no installer, and it updates itself.

## Download and run

1. Download `AniTrack.exe` from the [latest release](https://github.com/ISdook/anitrack/releases/latest).
2. Put it in any folder and double-click it. There is nothing to install.

Good to know:

- AniTrack needs Microsoft Edge WebView2, which is already part of Windows 11 and up-to-date Windows 10.
- The exe isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.
- Pin it to the taskbar or make a desktop shortcut as usual. The icon is built into the exe.

## How to use it

### 1. Add your anime (Library)

<p align="center"><img src="docs/screenshots/library.png" alt="The Library screen" width="900"></p>

- Pick **AniList** or **MyAnimeList** and type your public username to load your list.
- Filter by status (Watching, Completed, On Hold, Plan to Watch, Dropped) and by type (TV, TV Short, ONA, OVA, Special, Movie), and sort by list order, A to Z, popularity or episodes.
- Use the **season filter** to see one season's anime, either only the ones in your list or all of them, with your status marked.
- Search for any anime to add it, or paste MyAnimeList or AniList links or ID numbers, several at once. This is the most reliable way to add anime from MyAnimeList.
- No connection to MyAnimeList? Import its export file instead.

### 2. Pick your songs (Themes)

- Each anime's openings and endings are listed in episode order, with the matched release, its artwork and a ▶ preview.
- Pills show how sure the match is: **Official Artist**, **Official OST**, **Needs Review** or **Not found**.
- Open **Change** on a song to switch to another candidate, paste a track link, or search again.
- Select the songs you want. A bar at the bottom shows how many, with an **Export** button.
- An anime with more than five themes gets a **Playlist of just this anime** button.

### 3. Make the playlist (Export)

<p align="center"><img src="docs/screenshots/export.png" alt="The Export screen" width="900"></p>

- Choose **Spotify**, **YouTube** or **Apple Music**, and make a new playlist or add to one you have.
- With no account at all, copy an "Artist - Title" song list, save a CSV, or open a temporary YouTube queue (up to 50 videos per link).
- If some songs are still Needs Review, AniTrack asks whether to check them first or add them anyway.

## Connecting your music services

Finding songs needs no account: AniTrack uses Apple's free public catalog. You only connect a service to make playlists in it. The **Connections** screen has a button for each one, shows what it needs, and says whether it's connected.

<p align="center"><img src="docs/screenshots/connections.png" alt="The Connections screen" width="900"></p>

<details>
<summary><b>Spotify</b></summary>

Spotify only lets each developer app have 5 listed users, and the account that owns the app needs Premium (Premium Student counts). So you make your own free Spotify developer app, once. The Spotify card on the Connections screen walks you through it:

1. Create an app at https://developer.spotify.com/dashboard, with the redirect URI AniTrack shows (`http://127.0.0.1:14530/callback`) and the Web API ticked.
2. Copy the app's Client ID into AniTrack.
3. In the dashboard, open your app's **User Management** tab and add the name and email of the Spotify account you'll connect. Without this, Spotify answers "HTTP 403".
4. Press **Connect Spotify** and agree in the page that opens.

With Spotify connected, it is only asked for songs Apple's catalog doesn't have, and to turn matches into Spotify tracks at export time. If Spotify says to wait, AniTrack pauses Spotify, keeps everything found so far, and tries again by itself when the wait is over.

</details>

<details>
<summary><b>YouTube</b></summary>

Make a free Google OAuth client in Google Cloud, with the YouTube Data API v3 enabled. The YouTube card on the Connections screen walks you through it. Paste its Client ID and secret, press **Connect Google**, and type the code AniTrack shows at google.com/device. Then pick one of your playlists or make a new one, and the official videos are added in order.

YouTube allows about 200 videos to be added per day. The rest wait until midnight Pacific time. If Google says "Access blocked: has not completed the Google verification process", add your Google account under **OAuth consent screen → Test users** in your Google Cloud project.

</details>

<details>
<summary><b>Apple Music</b></summary>

This needs an Apple Developer account and an Apple Music subscription.

1. At developer.apple.com, under Certificates, Identifiers & Profiles → Keys, create a key with MusicKit enabled and download its `.p8` file.
2. On the Connections screen, press **Apple Music** and paste your Team ID, Key ID and the `.p8` text.
3. Press **Connect** and approve with your Apple ID in the page that opens.

Only songs found in Apple's catalog can be added. A song that isn't in your country's store is skipped and counted, and the rest still go in.

</details>

<details>
<summary><b>MyAnimeList</b></summary>

MyAnimeList lists load from MAL's own list page, then MAL's official API, then Jikan. Adding a free MAL client ID on the Connections screen makes this more reliable and fills gaps when an opening or ending is missing elsewhere.

</details>

## Settings

<p align="center"><img src="docs/screenshots/settings.png" alt="The Appearance & Style section of Settings" width="900"></p>

Settings has six sections:


- **Accounts & Connections:** see and manage every connected service.
- **Appearance & Style:** Dark or OLED, smooth animations, reduced blur for older graphics chips, and the cover-art glow.
- **Theme Matching & Sorting:** full-length or TV-size songs, the official soundtrack fallback, a Standard or Strict cover filter, and which list statuses the Library starts on.
- **Search Speed & API Limits:** Smart Lazy (look up only the songs on screen) or Preload, the Apple storefront, and a speed setting with a Safe Mode.
- **Playlist & Export Defaults:** create new or add to existing, skip duplicates, and a playlist name template.
- **Cache & Diagnostics:** how much is saved, export or import the cache, clear out-of-date items, logs, and a **Test connections** button.

Press **Ctrl+Shift+D** anywhere to open the **Performance & API** drawer, which shows request times, cache hits and each service's rate limits, live.

<p align="center"><img src="docs/screenshots/debug-drawer.png" alt="The Performance & API drawer" width="900"></p>

## Updates, logs and your data

- **Updates:** Settings → **Check for updates** looks for a newer release. Updating replaces `AniTrack.exe` in place and restarts it.
- **Your data:** settings, the cache and logs live in `%LOCALAPPDATA%\AniTrack`. Delete that folder to remove everything. Tokens and keys stay on your PC.
- **Logs:** errors and failed connections are written to `%LOCALAPPDATA%\AniTrack\logs\anitrack.log`, never passwords or tokens. A crash of the app itself goes to `crash.log` next to it.

## License

AniTrack is released under the [MIT License](LICENSE).
