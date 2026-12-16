<p align="center">
  <img src="docs/icon.png" alt="AniTrack logo" width="128" height="128">
</p>

<h1 align="center">AniTrack</h1>

<p align="center">Your anime and manga hub, and every opening and ending you've watched as a playlist of the official songs, in episode order. Turn on TV to follow shows and movies with Trakt too. For Windows.</p>

<p align="center"><a href="https://github.com/ISdook/anitrack/releases/latest"><b>Download the latest release</b></a></p>

## Contents

- [Features](#features)
- [Download and run](#download-and-run)
- [Anime Hub](#anime-hub)
- [MAL Studio](#mal-studio)
- [TV (Trakt)](#tv-trakt)
- [How to use it (OP + ED)](#how-to-use-it-op--ed)
- [Connecting your anime accounts](#connecting-your-anime-accounts)
- [Connecting your music services](#connecting-your-music-services)
- [Settings](#settings)
- [Updates, logs and your data](#updates-logs-and-your-data)
- [License](#license)

## Features

AniTrack 2.0 has two modes, switched at the top of the sidebar: **Anime Hub** and **OP + ED**. A third, **TV**, shows up there once you turn it on in Settings.

- **Anime Hub:** discover, rank, schedule and track anime and manga, with your AniList, MyAnimeList, MangaBaka and AnimeSchedule lists in one place and kept in step.
- **Weekly schedule:** what airs each day in your time zone, with live countdowns, Sub, Dub and Raw times, delay badges and streaming links.
- **MAL Studio:** design a MyAnimeList list style and profile with no code, with a live preview, image hosting on Catbox and video-to-animation conversion on your PC.
- **TV (optional):** your shows and movies from Trakt: what's trending, Up Next, a calendar of new episodes, your watchlist, history, ratings and lists, and check-ins. Off until you turn it on.
- **Quick search:** press **Ctrl+K** anywhere to find anime, manga, today's schedule, characters, staff, settings and openings or endings.

OP + ED, the playlist side, works as before:

- **Your list, from anywhere:** once you sign in to AniList or MyAnimeList, the Library fills itself from that account. You can still load any public list by username, import a MyAnimeList export file, or paste anime links and IDs.
- **Every opening and ending:** gathered from AnimeThemes and MyAnimeList (its own pages and its public data through Tenrai), then sorted in strict episode order, openings before endings.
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

## Anime Hub

Pick **Anime Hub** at the top of the sidebar. Browsing needs no account; signing in lets you edit your lists (see [Connecting your anime accounts](#connecting-your-anime-accounts)).

- **Discover:** This Season and Next Season laid out like MyAnimeList's seasonal page, in TV, ONA, OVA, Movie and Special sections, plus Trending, Top Rated, Upcoming and Search, for anime or manga. Narrow it with genre, format, season and year, status, studio and sort order, and click any genre chip elsewhere to open Discover filtered by it. Seasonal cards show the studio as a small line with its logo, like Source and Themes. Manga searches use MangaBaka.
- **Preferred site, scores and 18+:** pick MyAnimeList or AniList as your preferred site in Settings → Hub preferences, and it comes first in every switch and link. Pick which score covers and pages show first: MyAnimeList or AniList for anime, and MyAnimeList, AniList or MangaBaka for manga. 18+ titles (rated Rx or R+, as on MyAnimeList) are hidden until you turn that off.
- **The same filters on every list:** My List, other people's lists, Seasonal, Discover, Rankings and the Schedule share one filter row: sort, type, Kids, R18+, and a genre and theme picker that takes several at once, with a **Clear** button. Every list's tabs look the same.
- **Rankings:** Top Airing, Top Upcoming, Top Movies, Most Popular, Top Rated and Top Manga, from MyAnimeList or AniList.
- **Schedule:** a week grid like AnimeSchedule.net's, with today highlighted, in your local time and your choice of 12-hour or 24-hour clock. Switch weeks, pick All, Sub, Dub or Raw, and open **Filters** to include or exclude genres, streaming services, media types and sources, hide Chinese and donghua, kids' or 18+ shows, or show only what you're watching or plan to watch. Badges mark Delayed, Premiere, Finale and Airing episodes, and **+1 Ep** updates every list you're signed in to. Without AnimeSchedule, times come from AniList's airing schedule.
- **My List:** your anime and manga from AniList, MyAnimeList, MangaBaka and AnimeSchedule as one list, in a cover grid or a compact table with the cover size you pick. Each card has the same split button in the same place, **+1** on green and **-1** on red, and its details show as easy-to-read pills. Set the score and status, count rewatches and keep notes, and every change goes to each signed-in service. The score slider follows the site it saves to: whole scores 1 to 10 for MyAnimeList, and your AniList score scale for AniList. For manga, Settings → Hub preferences → **Save manga progress to** lets you tick MyAnimeList, AniList, MangaBaka or several; if one fails, the others still save. With two or more lists signed in, **Sync** sends the newest changes both ways, and **Keep in sync** does it after each load and every 15 minutes while AniTrack is open.
- **Imports:** **Import MAL → AniList** and **Import AniList → MAL** copy your list across, with a progress bar and a count of imported, updated and skipped or unmatched entries. **Auto-Import from MAL** and **Auto-Import from AniList** send your list to AnimeSchedule. These buttons are in the Schedule header, the My List sync bar and Settings → Hub accounts.
- **Activity:** your MyAnimeList or AniList updates, with a switch at the top. Every Activity tab shows covers as a poster grid (the default) or as rows with the poster on the left; the switch remembers your choice. AniList adds notifications, reviews and forum threads. MyAnimeList's anime and manga reviews switch between **Global** (the newest reviews) and **Friends** (reviews by your 10 most recently online MyAnimeList friends, kept for six hours).
- **Profile and Friends:** your MyAnimeList, AniList or MangaBaka profile in AniTrack's style, with animated avatars, About, stats and favorites, and your friends. Choose which of the three the Profile switch offers in Settings → Hub preferences; with one on, the switch is hidden. MyAnimeList profiles, yours and your friends', are read from MyAnimeList's own public pages:
  - **Last updates** with covers, and each status (Watching, Completed, On-Hold, Dropped, Plan to Watch) opens that part of the list with covers.
  - **Favorites:** anime, manga, characters, people and companies, each opening its own page.
  - **About Me** for friends as well as yourself, and friends as large square tiles.
- **Other people's lists:** on anyone's AniList or MyAnimeList profile, the status bars, counts and **Anime list** and **Manga list** buttons open that person's list on that status, read only (with a note when it's private). Each card shows the show's MyAnimeList rating beside their score, and their score in the scale you picked.
- **MAL style:** a MyAnimeList list can also be shown as the person's own MyAnimeList list page, with their Modern or Classic design, filling the window, with a button back to their profile. It's read only and needs no sign-in. Settings → Hub preferences → **Your list for others** picks whether people see your AniTrack list (the default) or your MyAnimeList list first; they can still switch.
- **Linked accounts:** with Settings → Hub preferences → **Show my linked accounts** on, people who open your profile in AniTrack see your MyAnimeList, AniList and MangaBaka accounts together and can switch between them. It's off until you turn it on, and it uses the same place as your shared Favorite OPs & EDs. Other people's MangaBaka libraries can't be opened in AniTrack, so MangaBaka shows as a name and a link.
- **Favorite OPs & EDs:** a section on your profile with each song as a poster and a play button for a 30-second preview. Add anime on the OP + ED Library, wait for their songs on Themes, then press **Pick songs** here and tick the ones you like; drag the cards to reorder them. It shows on your own profile only, unless you share it.
- **Sharing Favorite OPs & EDs:** pick one place: **Only me** (the default), a hidden note in your **AniList About**, or a **GitHub Gist** (needs a GitHub token with the gist scope). With a Gist and AniList connected, AniTrack also puts a hidden link to the Gist in your AniList About; on MyAnimeList, paste the link in your About Me yourself. Anyone using AniTrack then sees your list on your AniList or MyAnimeList profile, whichever place you picked, with no GitHub sign-in.
- **Covers without extra waiting:** when a MyAnimeList feed leaves a cover out, AniTrack uses one it already has, then asks AniList for many at once, and only then MyAnimeList's public data, and only while those services have room to spare.
- **Details:** open any anime or manga for its banner, synopsis, MyAnimeList and AniList scores and ranks (plus MangaBaka's for manga), next-episode countdown, characters with their voice actors, staff, studios, related works grouped by relation, recommendations, reviews and trailer, all from AniList. Edit your list entry right there, jump to **View OPs & EDs**, or open it on MyAnimeList, AniList or MangaBaka. Manga pages add MangaBaka's **Readers also like**. Characters, voice actors, staff and studios open in their own panels; a studio's page lists all its works, newest first, with each one marked as animation studio or producer. When AniList has nothing for a page, AniTrack shows MyAnimeList's instead and says so. Spoilers in synopses, character and staff pages, reviews, About sections and activity stay hidden behind **Show spoiler**, and studios and companies show their logo (or a letter tile) everywhere they appear.
- **Friends' scores:** the **Friends** tab on an anime or manga shows how the people you follow on AniList and your MyAnimeList friends rated it, with each site's icon, AniList scores in each friend's own format, **Not scored** where they haven't rated it, and their average. MyAnimeList friends with private lists are skipped.
- **Back and forward:** the mouse's back and forward buttons, and Alt+Left and Alt+Right, move between pages like a browser, close an open panel first, and bring back where you were scrolled.
- **Open in Blend:** when the Blend player (by iiipingo) is installed on your PC, anime cards, the Schedule and anime pages get an **Open in Blend** button. It sends Blend the title, the AniList and MyAnimeList ids and your next episode, and Blend offers its own sources or a torrent search. Turn it off in Settings → Hub preferences → **Show Open in Blend**.

## MAL Studio

Open **Studio** in Anime Hub. It has three tabs, each with your controls on one side and a live preview on the other.

- **List design:** start from a template (Dark Glass Banner, Minimalist OLED Glass, Card Grid, Compact Clean or Sakura Soft Glass), **Browse templates**, or bring in someone's design by link (GitHub, Gist, Pastebin or a MyAnimeList club page) or by pasting its CSS. AniTrack turns the design's images into drop zones, its colors into color pickers with opacity sliders, and its fonts into a font list. The preview is modeled on MyAnimeList's Modern list layout.
- **Images and video:** drop an image to upload it to [Catbox](https://catbox.moe) (add your Catbox userhash under **Studio settings** at the top of the Studio to keep the uploads in your account). Drop an MP4, WebM or MOV video to trim it, choose the frames per second and size, and turn it into a looping animated WebP or GIF on your PC. If ffmpeg is installed AniTrack can use it, but it isn't needed.
- **Export:** **Copy CSS & open MAL** copies the design and opens MyAnimeList's list style page. **Open MAL & Auto-Fill CSS** opens that page in an AniTrack window and puts the CSS into the style box for you; you check it and press Save yourself. Only the values you changed are rewritten, and the original author's credits stay in.
- **About Me:** build a MyAnimeList About Me from blocks (headings, text, images, links, dividers, spoilers and quotes), see it as MyAnimeList will show it, and copy the BBCode.
- **AniList bio:** write your AniList bio in its markdown with a preview that shows links, centred blocks, pictures and animated GIFs the way AniList does, pick your profile color, and save it straight to AniList when you're signed in. An uploaded picture goes into the bio at the cursor by itself, and **Link** asks for the text and the address.

## TV (Trakt)

TV is off by default. Turn it on in **Settings → TV and Trakt**, and **TV** appears next to Anime Hub and OP + ED at the top of the sidebar. While it's off, AniTrack sends nothing to Trakt.

- **Browse:** Trending, Popular, Most anticipated, Most recommended and (signed in) For you, for shows or movies, plus search.
- **Up Next:** the next episode of each show you're watching, with how far you are, **Mark watched** and **Check in**.
- **Calendar:** new episodes of your shows, or all premieres, and movie releases, for the next 7, 14 or 31 days, in your time zone.
- **Watchlist, History, Collection, Ratings and Lists:** your own Trakt lists. History lets you remove a single play.
- **People and My Trakt:** your friends, the people you follow and your followers, with what each is watching now and watched last, and your profile. Trakt keeps detailed stats for VIP members only, so those show only on VIP accounts.
- **Each show or movie:** banner, overview, seasons and episodes, cast and crew, related titles and the trailer. Add it to your watchlist, collection or a list, mark it (or an episode or season) watched, rate it 1 to 10, or check in.

To connect:

1. Open [your Trakt apps](https://app.trakt.tv/settings/apps) and add a new app with any name, with the redirect URI `urn:ietf:wg:oauth:2.0:oob` (AniTrack's setup panel has a copy button).
2. Copy the app's Client ID into **Settings → TV and Trakt → Set up**. AniTrack doesn't use the Client Secret: Trakt asks desktop apps never to send it.
3. Press **Connect**, open Trakt's activation page, and type the code AniTrack shows. AniTrack finishes by itself once you approve.

Browsing needs only the Client ID; your own lists, ratings and check-ins need the sign-in, which lasts a week and renews itself. AniTrack doesn't scrobble (that's for media players); **Check in** tells Trakt you're watching something now, and it counts as watched once it ends. AniTrack keeps under Trakt's limits and waits when Trakt asks it to.

## How to use it (OP + ED)

### 1. Add your anime (Library)

<p align="center"><img src="docs/screenshots/library.png" alt="The Library screen" width="900"></p>

- Signed in to AniList or MyAnimeList? Your list loads by itself, and the **Use your AniList list** or **Use your MyAnimeList list** button loads it again. Otherwise pick **AniList** or **MyAnimeList** and type any public username.
- Filter by status (Watching, Completed, On Hold, Plan to Watch, Dropped) and by type (TV, TV Short, ONA, OVA, Special, Movie), and sort by list order, A to Z, popularity or episodes.
- Use the **season filter** to see one season's anime, either only the ones in your list or all of them, with your status marked.
- Search for any anime to add it, or paste MyAnimeList or AniList links or ID numbers, several at once. This is the most reliable way to add anime from MyAnimeList.
- No connection to MyAnimeList? Import its export file instead.

### 2. Pick your songs (Themes)

<p align="center"><img src="docs/screenshots/themes.png" alt="The Themes screen: openings and endings in episode order with their official releases" width="900"></p>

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

## Connecting your anime accounts

Everything in Anime Hub can be browsed without an account. Signing in lets AniTrack read and change your own lists. Sign in under **Settings → Hub accounts**. Each service needs a free app of your own, registered once; **Set up** on its card walks through that service's form field by field, with what to type in each, copy buttons, and links straight to each page it names, then the boxes for its keys, with **Save** and **Connect** right there. Each card shows the service's own logo. Tokens and keys stay on your PC.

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

Finding songs needs no account: AniTrack uses Apple's free public catalog. You only connect a service to make playlists in it. The **Connections** screen has a button for each one, shows what it needs, and says whether it's connected.

<p align="center"><img src="docs/screenshots/connections.png" alt="The Connections screen" width="900"></p>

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

MyAnimeList lists load from MAL's own list page, then MAL's official API. Adding a free MAL client ID on the Connections screen makes this more reliable and fills gaps when an opening or ending is missing elsewhere.

</details>

## Settings

<p align="center"><img src="docs/screenshots/settings.png" alt="The Appearance & Style section of Settings" width="900"></p>

Settings is grouped into General, OP + ED, Anime Hub and TV:

- **Music accounts:** see and manage Spotify, Apple Music and YouTube.
- **Hub accounts:** sign in to AniList, MyAnimeList, MangaBaka and AnimeSchedule, each with its own **Set up** panel for its keys, and run the list imports.
- **Hub preferences:** preferred site, the anime score and the manga score, the AniList score scale, where manga progress saves, which sites the Profile switch offers, hiding 18+ titles, cover size, the MAL Studio layout, Favorite OPs & EDs sharing, **Show my linked accounts**, **Your list for others** and **Show Open in Blend**.
- **Hub limits & health:** where MyAnimeList's public data comes from (Tenrai, or Jikan if it returns), and each anime service's limits and whether it answers.
- **Appearance & Style:** Dark or OLED, smooth animations, reduced blur for older graphics chips, the cover-art glow, and the order of each sidebar (drag the pages, or use the arrows).
- **Theme Matching & Sorting:** full-length or TV-size songs, the official soundtrack fallback, a Standard or Strict cover filter, and which list statuses the Library starts on.
- **Search Speed & API Limits:** Smart Lazy (look up only the songs on screen) or Preload, the Apple storefront, and a speed setting with a Safe Mode.
- **Playlist & Export Defaults:** create new or add to existing, skip duplicates, and a playlist name template.
- **Cache & Diagnostics:** how much is saved, export or import the cache, clear out-of-date items, logs, and a **Test connections** button.
- **TV and Trakt:** the switch that shows the TV side, and your Trakt connection.

Press **Ctrl+Shift+D** anywhere to open the **Performance & API** drawer. It shows request times, cache hit rates and each service's rate limits live, for the music services and for AniList, MyAnimeList, MangaBaka, AnimeSchedule and Catbox, including the rate-limit headers each service last sent.

<p align="center"><img src="docs/screenshots/debug-drawer.png" alt="The Performance & API drawer" width="900"></p>

## Updates, logs and your data

- **Updates:** Settings → **Check for updates** looks for a newer release. Updating replaces `AniTrack.exe` in place and restarts it.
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

AniTrack uses data from AniList, MyAnimeList, Tenrai, MangaBaka, AnimeThemes, AnimeSchedule and Trakt, and isn't affiliated with any of them. Their data stays under their own terms.

Credits:
- MyAnimeList's public data without keys comes through Tenrai (api.tenrai.org), which answers like Jikan. Jikan's public service closed on 1 October 2026; it can still be picked in Settings → Hub limits & health if it comes back. Profiles, friends and list updates are read from MyAnimeList's own pages.
- Manga data comes from [MangaBaka](https://mangabaka.org) and its sources.
- MAL Studio's theme gallery loads themes from [Theme Customiser](https://valeriolyndon.github.io/Theme-Customiser/) by Valerio Lyndon and their authors' own files when you open it; each theme keeps its author's credit.
- TV and movie data comes from [Trakt](https://trakt.tv).
- Service and streaming icons are from [Simple Icons](https://simpleicons.org) (CC0). The marks and names belong to their owners and only show where something comes from or opens.
