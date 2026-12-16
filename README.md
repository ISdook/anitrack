<p align="center">
  <img src="docs/icon.png" alt="AniTrack logo" width="128" height="128">
</p>

<h1 align="center">AniTrack</h1>

<p align="center"><b>AniTrack, for tracks and tracking</b></p>

<p align="center">Your anime and manga hub, and every opening and ending you've watched as a playlist of the official songs, in episode order. Turn on TV to follow shows and movies with Trakt too. For Windows.</p>

<p align="center"><a href="https://github.com/ISdook/anitrack/releases/latest"><b>Download the latest release</b></a></p>

## Contents

- [What's new in 2.0.0](#whats-new-in-200)
- [OP + ED: playlists of your openings and endings](#op--ed-playlists-of-your-openings-and-endings)
- [Download and run](#download-and-run)
- [Connecting your anime accounts](#connecting-your-anime-accounts)
- [Connecting your music services](#connecting-your-music-services)
- [Settings](#settings)
- [Updates, logs and your data](#updates-logs-and-your-data)
- [License](#license)

## What's new in 2.0.0

AniTrack 2.0 is two apps in one. A switch at the top of the sidebar moves between the **Anime Hub**, for your lists and the season, and **OP + ED**, the playlist tools from 1.0. A third side, **TV**, shows up there once you turn it on in Settings. Press **Ctrl+K** anywhere to search anime, manga, this week's airing shows, characters, staff, settings and your openings and endings.

### Discover, Rankings and Schedule

<p align="center"><img src="docs/screenshots/discover.jpg" alt="Discover showing this season's new TV anime as cards with their studio, source, score and list status" width="900"></p>

- **Discover:** This Season and Next Season laid out like MyAnimeList's seasonal page, plus Trending, Top Rated, Upcoming and Search, for anime or manga.
- **Rankings:** top airing, upcoming, movies, most popular, top rated and top manga, from MyAnimeList or AniList, with no keys needed.
- **Schedule:** a week grid like AnimeSchedule.net, with countdowns, Sub, Dub and Raw times, delay notes and streaming links, in your own time zone.
- **One filter row on every list:** sort, type, Kids, R18+ and a genre and theme picker. 18+ titles are hidden until you turn that off.
- **Fresh MyAnimeList data:** seasons and rankings refresh by themselves every 30 minutes while AniTrack is open. Settings → Hub limits & health changes how often.

### My List, kept in sync

<p align="center"><img src="docs/screenshots/my-list.jpg" alt="My List as a poster grid with the Sync bar and +1 and -1 buttons" width="900"></p>

- Your AniList, MyAnimeList, MangaBaka and AnimeSchedule lists as one list, in a grid or a table.
- **+1**, score, status, rewatches, notes and dates save to every account you're signed in to. **Keep in sync** sends the newest changes across every 15 minutes.
- Imports from MyAnimeList to AniList and back, with a progress bar, and a one-click import into AnimeSchedule.
- Reach the last episode of a finished show and it moves to Completed by itself, with Undo.

### Profiles, Activity and Friends

<p align="center"><img src="docs/screenshots/profile.jpg" alt="A profile with favourite characters, people and companies, and Favourite OPs and EDs" width="900"></p>

- Your MyAnimeList, AniList or MangaBaka profile in AniTrack's style: animated avatars, About, stats, Last updates and favourites in one grid.
- Activity shows your updates and reviews with large posters, as a grid or as rows. Reviews switch between Global and your MyAnimeList friends.
- Open anyone's list from their profile, read only, or see it as their own MyAnimeList list page with their design.
- Every anime and manga page has scores and ranks, characters and voice actors, staff, related works, reviews, the trailer, and a **Friends** tab with your friends' scores.

### Favourite OPs & EDs

<p align="center"><img src="docs/screenshots/favourite-ops-eds.jpg" alt="Favourite OPs and EDs: posters with play buttons and a volume slider" width="900"></p>

- Pick your favourite openings and endings for your profile, each as a poster with a 30-second preview. Click a poster to open its anime.
- Share them with other AniTrack users through a hidden note in your AniList About or a GitHub Gist. Sharing is off until you turn it on.

### Characters, People and Companies

<p align="center"><img src="docs/screenshots/companies.jpg" alt="The Companies page listing the most favourited studios with their logos" width="900"></p>

- The most loved characters, anime people and companies, in MyAnimeList's order, with a search box.
- Their pages sort and filter their works like MyAnimeList: by popularity, date, score or your score, by your list status, and by role.
- Studios and companies show their logo everywhere they appear.

### Notifications and favourite hearts

- A bell beside the AniTrack title collects new episodes, new seasons and sequels, new chapters, schedule changes, new trailers, new OPs and EDs and what your AniList friends did. Settings → Notifications picks what counts, Windows notifications, quiet hours and how long they're kept, up to Forever.
- A heart on anime, manga, character, person and company pages keeps your favourites in step with AniList and MyAnimeList.

### Manga from MangaBaka

- Manga search uses MangaBaka, with far more manga, manhwa and manhua, and shows MangaBaka, MyAnimeList and AniList scores side by side.
- Manga progress saves to every site you tick.

### MAL Studio

<p align="center"><img src="docs/screenshots/mal-studio.jpg" alt="MAL Studio editing a MyAnimeList list design with a live preview" width="900"></p>

- Design your MyAnimeList list with no code and a live preview, from built-in templates, the Theme Customiser gallery, or any design you bring by link or paste.
- Pictures, colours and fonts become simple controls. Drop a picture to upload it to Catbox, or a video to turn into a looping WebP or GIF.
- **Copy CSS & open MAL**, or let AniTrack fill in MyAnimeList's style box for you. You press Save there yourself, and the author's credit stays in.
- Builders for your MyAnimeList About Me and your AniList bio.

### TV, from Trakt

<p align="center"><img src="docs/screenshots/settings.png" alt="Settings, on the TV and Trakt page with the Set up Trakt steps" width="900"></p>

TV is off until you turn it on in **Settings → TV and Trakt**. Then you get Trending, Popular and Recommended shows and movies, Up Next, a calendar of new episodes, your watchlist, history, collection, ratings and lists, check-ins, and a page for each show and movie. While it's off, AniTrack sends nothing to Trakt.

To connect, add a free app at [your Trakt apps](https://app.trakt.tv/settings/apps) with the redirect URI `urn:ietf:wg:oauth:2.0:oob`, paste its Client ID into **Settings → TV and Trakt**, press **Connect** and type the code AniTrack shows at Trakt. No client secret is used.

### Look and feel

- The cover-art glow sits behind every page, and posters load at the size they're drawn, so they stay sharp at any zoom.
- App zoom from 50% to 200% (Ctrl + mouse wheel), a highlight colour, title language and sidebar order in Settings → Appearance & Style.
- The mouse's back and forward buttons move between pages like a browser.
- Updates check the download's SHA-256 before installing.

## OP + ED: playlists of your openings and endings

<p align="center"><img src="docs/screenshots/library.png" alt="The Library: load a list by username, filter it and add anime" width="700"></p>

1. **Library:** signed in to AniList or MyAnimeList, your list loads by itself. You can also load any public list by username, import a MyAnimeList export file, or paste anime links and IDs. Filter by status, type and season.
2. **Themes:** every opening and ending in episode order, matched to the singer's own release or the official soundtrack, with a preview. Covers, karaoke and remixes are never matched, and anything AniTrack isn't sure about waits under **Needs Review**.
3. **Export:** make a Spotify, YouTube or Apple Music playlist, or copy a song list or save a CSV with no account at all.

## Download and run

1. Download `AniTrack.exe` from the [latest release](https://github.com/ISdook/anitrack/releases/latest).
2. Put it in any folder and double-click it. There is nothing to install, and it updates itself.

Good to know:

- AniTrack needs Microsoft Edge WebView2, which is already part of Windows 11 and up-to-date Windows 10.
- The exe isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

## Connecting your anime accounts

Everything in Anime Hub can be browsed without an account. Signing in lets AniTrack read and change your own lists. Sign in under **Settings → Hub accounts**. Each service needs a free app of your own, registered once; **Set up** on its card walks you through it field by field, with copy buttons and links to each page. Tokens and keys stay on your PC.

<details>
<summary><b>AniList</b></summary>

1. At https://anilist.co/settings/developer, create a client with the redirect URL `http://localhost:14535/callback`.
2. Paste its Client ID and Client Secret into AniTrack and press **Connect** on the AniList card.

If the sign-in page can't reach AniTrack, use **Or sign in with a PIN** in AniList's setup: register `https://anilist.co/api/v2/oauth/pin` as the redirect URL instead, sign in, and paste the token AniList shows. An AniList sign-in lasts a year. AniTrack follows AniList's rate limits and waits when asked.

</details>

<details>
<summary><b>MyAnimeList</b></summary>

1. At https://myanimelist.net/apiconfig, create an app of type "other" with the redirect URL `http://localhost:14536/callback`.
2. Paste its Client ID (and the Client Secret if MyAnimeList gave you one) into AniTrack and press **Connect** on the MyAnimeList card.

AniTrack renews the sign-in by itself. Rankings, seasons, suggestions, search and your stats come from MyAnimeList's official API, and MyAnimeList entries are filled in with AniList details where it helps.

MyAnimeList's sign-in page opens in an AniTrack window. Signing in there also signs you in to the MyAnimeList website inside AniTrack, so the favourite hearts open MyAnimeList ready for you to press **Add to Favorites**. AniTrack keeps only the website's sign-in, never your password. If you connected before, **Sign in to the website** under the MyAnimeList card does the same.

</details>

<details>
<summary><b>AnimeSchedule</b></summary>

AnimeSchedule gives Sub, Dub and Raw times, delays and streaming links for the Schedule.

- **Sign in:** in your AnimeSchedule account settings, open the **API** tab and create an application with the redirect URL `http://localhost:14537/callback` and the `animelist` scope. Paste its Client ID and Client Secret into AniTrack and press **Connect**. A sign-in lasts an hour and is renewed in the background; if it can't be, AniTrack asks you to sign in again.
- **Or only read:** paste an AnimeSchedule API key instead, for the schedule without list changes.
- **Or nothing:** without either, the Schedule uses AniList's airing times.

API details are in the [AnimeSchedule API documentation](https://animeschedule.net/api/v3/documentation).

</details>

<details>
<summary><b>MangaBaka</b></summary>

MangaBaka is where manga search and manga scores come from, and signing in adds your MangaBaka library to My List.

- **Sign in:** at https://mangabaka.org/my/apps/new, create a **Native App** with the redirect URL `http://127.0.0.1:14538/callback`. Paste its Client ID into AniTrack and press **Connect** on the MangaBaka card. A sign-in lasts a week and is renewed in the background.
- **Or a personal access token:** create one in your MangaBaka settings and paste it under **Or use a personal access token** in MangaBaka's setup.

Searching and reading manga needs no account.

</details>

## Connecting your music services

Finding songs needs no account: AniTrack uses Apple's free public catalog. You only connect a service to make playlists in it, on the **Connections** screen in OP + ED.

<details>
<summary><b>Spotify</b></summary>

Spotify only lets each developer app have 5 listed users, and the account that owns the app needs Premium (Premium Student counts). So you make your own free Spotify developer app, once. The Spotify card on the Connections screen walks you through it:

1. Create an app at https://developer.spotify.com/dashboard, with the redirect URI AniTrack shows (`http://127.0.0.1:14530/callback`) and the Web API ticked.
2. Copy the app's Client ID into AniTrack.
3. Only if you'll connect a Spotify account other than the one that owns the app: open your app's **User Management** tab in the dashboard and add that account's name and email. Without it, Spotify answers "HTTP 403" for that account. The account that owns the app needs no entry here.
4. Press **Connect Spotify** and agree in the page that opens.

With Spotify connected, it is only asked for songs Apple's catalog doesn't have, and to turn matches into Spotify tracks at export time. If Spotify says to wait, AniTrack pauses Spotify, keeps everything found so far, and tries again by itself when the wait is over.

</details>

<details>
<summary><b>YouTube</b></summary>

Make a free Google OAuth client in Google Cloud, with the YouTube Data API v3 enabled. The YouTube card on the Connections screen walks you through it. Paste its Client ID and secret, press **Connect Google**, and type the code AniTrack shows at google.com/device. Then pick one of your playlists or make a new one, and the official videos are added in order.

YouTube allows about 200 videos to be added per day. The rest wait until midnight Pacific time. Searching YouTube for a video (its `search.list` call) has its own, separate limit of 100 searches a day, so AniTrack uses the videos it already knows first and searches only when it must. If Google says "Access blocked: has not completed the Google verification process", add your Google account under **OAuth consent screen → Test users** in your Google Cloud project.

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

MyAnimeList lists load through MAL's official API when a MAL client ID is saved, and from MAL's own list page only without one (or when MAL's API can't read that list). Adding a free MAL client ID on the Connections screen makes this more reliable and fills gaps when an opening or ending is missing elsewhere.

</details>

## Settings

Settings is grouped into General, OP + ED, Anime Hub and TV:

- **Updates & Changelog:** what changed, and checking for a new version on request or by itself.
- **Appearance & Style:** Dark or OLED, animations, the cover-art glow, zoom, highlight colour, title language and the order of each sidebar.
- **Startup & tray:** start AniTrack with Windows, a tray icon by the clock, starting minimised to the tray, and whether closing the window quits AniTrack or keeps it in the tray.
- **Cache & Diagnostics:** how much is saved, logs, an Open data folder button and a **Test connections** button.
- **Music accounts, Theme Matching & Sorting, Search Speed & API Limits, Playlist & Export Defaults:** the OP + ED side.
- **Hub accounts:** sign in to AniList, MyAnimeList, MangaBaka and AnimeSchedule, and run the list imports.
- **Hub preferences:** preferred site, which scores lead, the AniList score scale, where manga progress saves, which sites the Profile switch offers, 18+ titles and more.
- **Notifications:** which kinds, which parts of your list, Windows notifications, sounds, quiet hours and how long they're kept.
- **Sharing:** where your Favourite OPs & EDs are shared, and linked accounts.
- **Hub limits & health:** how often MyAnimeList data refreshes, where its public data comes from, and each service's limits.
- **TV and Trakt:** the switch for the TV side, and your Trakt connection.

Press **Ctrl+Shift+D** anywhere to open the **Performance & API** drawer, with request times, cache hits and each service's live rate limits.

## Updates, logs and your data

- **Updates:** Settings → Updates & Changelog looks for a newer release. Updating checks the download, replaces `AniTrack.exe` in place and restarts it.
- **Your data:** settings, the cache and logs live in `%LOCALAPPDATA%\AniTrack`. Delete that folder to remove everything. Tokens and keys stay on your PC.
- **Logs:** errors and failed connections are written to `%LOCALAPPDATA%\AniTrack\logs\anitrack.log`, never passwords or tokens. A crash of the app itself goes to `crash.log` next to it.

## License

AniTrack is released under the MIT License. The full text, also in [LICENSE](LICENSE):

```
MIT License

Copyright (c) 2026 ISdook

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

AniTrack uses data from AniList, MyAnimeList, Tenrai, MangaBaka, AnimeThemes, AnimeSchedule and Trakt. AniTrack isn't affiliated with or endorsed by MyAnimeList, AniList or any of the others, and their names and data stay under their own terms.

Credits:
- MyAnimeList's public data without keys comes through Tenrai (api.tenrai.org), which answers like Jikan. Jikan's public service closed on 1 October 2026; it can still be picked in Settings → Hub limits & health if it comes back. Other people's lists come from MyAnimeList's official API when you've saved a MyAnimeList Client ID or connected MyAnimeList. Profiles, friends and list updates are read from MyAnimeList's own pages only when you open them, one page at a time, a couple of seconds apart, and other people's MyAnimeList data is kept for one day.
- Manga data comes from [MangaBaka](https://mangabaka.org) and the sites it gathers its data from, used under [MangaBaka's non-commercial data license](https://mangabaka.org/about/data-license-noncommercial). AniTrack is free and non-commercial.
- MAL Studio's theme gallery loads themes from [Theme Customiser](https://valeriolyndon.github.io/Theme-Customiser/) by Valerio Lyndon and their authors' own files when you open it; each theme keeps its author's credit.
- TV and movie data comes from [Trakt](https://trakt.tv).
- Service and streaming icons are from [Simple Icons](https://simpleicons.org) (CC0). The marks and names belong to their owners and only show where something comes from or opens.
