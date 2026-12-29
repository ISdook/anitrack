<p align="center">
  <img src="docs/icon-v3.png" alt="AniTrack logo" width="128" height="128">
</p>

<h1 align="center">AniTrack</h1>

<p align="center"><b>AniTrack, for tracks and tracking</b></p>

<p align="center">Your anime, manga, TV and movie lists in one Windows app, and every opening and ending you've watched as a playlist of the official songs, in episode order.</p>

<p align="center"><a href="https://github.com/ISdook/anitrack/releases/latest"><b>Download AniTrack 3.3.1</b></a></p>

<p align="center"><img src="docs/tour-33.gif" alt="A short tour of AniTrack: Discover, My List, a title page, the Schedule and the Dark, OLED and Glass styles" width="800"></p>

<p align="center"><sub>The pictures on this page are rendered with made-up artwork and demo lists.</sub></p>

## Contents

- [What's new in 3.0.0](#whats-new-in-300)
- [Anime Hub](#anime-hub)
- [Open in Blend](#open-in-blend)
- [TV and movies](#tv-and-movies)
- [OP + ED: playlists of your openings and endings](#op--ed-playlists-of-your-openings-and-endings)
- [Download and run](#download-and-run)
- [Connecting your accounts](#connecting-your-accounts)
- [Updates, logs and your data](#updates-logs-and-your-data)
- [License and credits](#license-and-credits)

## What's new in 3.0.0

- **A new look.** Dark, OLED and Liquid Glass styles rebuilt on every page, with softer hover light, springy motion and a text size setting. The top bar is part of the page.
- **Open in Blend, rebuilt.** Every episode with its picture and name, **Filler** and **Mixed** labels, and the other seasons and movies beside it.
- **Your score, your way.** Six styles for your score on covers and TV posters.
- **A rebuilt TV side**, its own tray panel, and search that knows which section you're in.
- **A setup file**, `AniTrack-Setup.exe`, beside the portable `AniTrack.exe`.
- Many fixes to syncing and lists, so changes are no longer lost or overwritten.

<p align="center"><img src="docs/screenshots/appearance.jpg" alt="Appearance and Style settings: Dark, OLED or Glass, text size, motion and glass clarity" width="900"></p>

## Anime Hub

### Discover, Rankings and Schedule

<p align="center"><img src="docs/screenshots/discover.jpg" alt="Discover with Continue Watching and this season's anime" width="900"></p>

- **Discover:** Continue Watching on top, then Trending, This Season, Next Season, Top Rated, Upcoming and Search, for anime or manga.
- **Rankings:** top airing, upcoming, movies, most popular, top rated and top manga, from MyAnimeList or AniList.
- **Schedule:** a week grid with countdowns and streaming links, in your own time zone.

<p align="center"><img src="docs/screenshots/schedule-dark.jpg" alt="The weekly Schedule in the Dark style" width="900"></p>

<p align="center"><img src="docs/screenshots/rankings-oled.jpg" alt="Rankings in the OLED style" width="900"></p>

### My List, kept in sync

<p align="center"><img src="docs/screenshots/my-list.jpg" alt="My List as a poster grid with scores, episodes behind and +1 and -1 buttons" width="900"></p>

- Your AniList, MyAnimeList, MangaBaka and AnimeSchedule lists as one list, in a grid or a table.
- **+1**, score, status, rewatches, notes and dates save to every account you're signed in to. **Keep in sync** sends the newest changes across.
- Imports from MyAnimeList to AniList and back, and into AnimeSchedule.

### Title pages

<p align="center"><img src="docs/screenshots/title-page.jpg" alt="A title page beside My List with scores, the next episode and your list entry" width="900"></p>

Every anime and manga page has its scores and ranks, characters, staff, related works, reviews, the trailer, your friends' scores and your own list entry.

Profiles, Activity, Friends, Characters, People and Companies are there too, and **Studio** (beta) designs your MyAnimeList list page with no code.

## Open in Blend

<p align="center"><img src="docs/screenshots/blend-picker.jpg" alt="Open in Blend: the episode picker with Mixed and Filler labels" width="900"></p>

With the Blend player installed, **Open in Blend** shows every episode and sends the one you pick to Blend. Filler and mixed episodes are labelled, and **Show fillers** hides the filler ones.

## TV and movies

<p align="center"><img src="docs/screenshots/tv.jpg" alt="The TV Home page with Continue Watching and recommended shows" width="900"></p>

TV is off until you turn it on in **Settings → TV and Trakt**. Then you get Home, Discover, Library, Lists, Calendar, Ratings, History and People, from [Trakt](https://trakt.tv). While it's off, AniTrack sends nothing to Trakt.

## OP + ED: playlists of your openings and endings

<p align="center"><img src="docs/screenshots/op-ed.jpg" alt="The OP + ED Library: load your list and filter it" width="900"></p>

1. **Library:** your list loads by itself when you're signed in. You can also load a public list by username, import a MyAnimeList export file, or paste anime links.
2. **Themes:** every opening and ending in episode order, matched to the singer's own release or the official soundtrack, with a preview.
3. **Export:** make a Spotify, YouTube or Apple Music playlist, or copy the song list or save a CSV with no account.

## Download and run

From the [latest release](https://github.com/ISdook/anitrack/releases/latest), pick one. They are the same app and share the same data.

- **`AniTrack-Setup.exe`** installs AniTrack and adds shortcuts.
- **`AniTrack.exe`** runs from any folder, with nothing to install.

Already on an older version? Update from **Settings → Updates & Changelog**. AniTrack and its shortcuts take the new icon.

Good to know:

- AniTrack needs Microsoft Edge WebView2, which is part of Windows 11 and up-to-date Windows 10.
- The files aren't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

<p align="center"><img src="docs/screenshots/tray.jpg" alt="The tray panel with search, Anime Hub, OP + ED and Quit" width="300"></p>

With the tray icon on, a right-click opens AniTrack's own panel.

## Connecting your accounts

Anime Hub can be browsed without an account. Signing in lets AniTrack read and change your lists. Press **Connect** on a service, sign in and approve: AniTrack comes with its own apps. The steps below are only for using a free app of your own instead; **Set up** on each card walks you through it. Sign-ins and keys are kept on your PC.

<details>
<summary><b>AniList</b></summary>

1. At https://anilist.co/settings/developer, create a client with the redirect URL `http://localhost:14535/callback`.
2. Paste its Client ID and Client Secret into AniTrack and press **Connect**.

If the sign-in page can't reach AniTrack, use **Or sign in with a PIN** in AniList's setup.

</details>

<details>
<summary><b>MyAnimeList</b></summary>

1. At https://myanimelist.net/apiconfig, create an app of type "other" with the redirect URL `http://localhost:14536/callback`.
2. Paste its Client ID (and the Client Secret if you were given one) into AniTrack and press **Connect**.

</details>

<details>
<summary><b>AnimeSchedule</b></summary>

In your AnimeSchedule account settings, open the **API** tab and create an application with the redirect URL `http://localhost:14537/callback` and the `animelist` scope. Paste its Client ID and Client Secret into AniTrack and press **Connect**. An API key alone gives you the schedule without list changes.

</details>

<details>
<summary><b>MangaBaka</b></summary>

At https://mangabaka.org/my/apps/new, create a **Native App** with the redirect URL `http://127.0.0.1:14538/callback`, paste its Client ID into AniTrack and press **Connect**. A personal access token works too.

</details>

<details>
<summary><b>Trakt</b></summary>

Nothing to register: turn TV on in **Settings → TV and Trakt**, press **Connect** and type the code AniTrack shows at Trakt.

To use your own app instead, add a free one at [your Trakt apps](https://app.trakt.tv/settings/apps) with the redirect URI `urn:ietf:wg:oauth:2.0:oob`, paste its Client ID into **Settings → TV and Trakt**, press **Connect** and type the code AniTrack shows.

</details>

<details>
<summary><b>Spotify, YouTube and Apple Music</b></summary>

These are only needed to make playlists, under **Settings → Music accounts**, where each has its own steps.

- **Spotify:** create an app at https://developer.spotify.com/dashboard with the redirect URI AniTrack shows and the Web API ticked, then paste its Client ID. The app's owner needs Premium.
- **YouTube:** make a free Google OAuth client with the YouTube Data API v3 enabled, paste its ID and secret, and type the code AniTrack shows. YouTube allows about 200 videos a day.
- **Apple Music:** needs an Apple Developer account and an Apple Music subscription.

</details>

## Updates, logs and your data

- **Updates:** Settings → Updates & Changelog looks for a newer release, checks the download and restarts.
- **Your data:** settings, the cache and logs live in `%LOCALAPPDATA%\AniTrack`. Delete that folder to remove everything.
- **Logs:** errors are written to `%LOCALAPPDATA%\AniTrack\logs\anitrack.log`, never passwords or tokens.

## License and credits

AniTrack is released under the MIT License. See [LICENSE](LICENSE).

AniTrack uses data from AniList, MyAnimeList, Tenrai, MangaBaka, AnimeThemes, AnimeSchedule, Trakt, TVmaze and ani.zip. It isn't affiliated with or endorsed by any of them, and their names and data stay under their own terms.

- MyAnimeList's public data without keys comes through Tenrai (api.tenrai.org).
- Filler labels come from [AnimeFillerList](https://www.animefillerlist.com).
- Some episode pictures and names are from [TVmaze](https://www.tvmaze.com).
- Manga data comes from [MangaBaka](https://mangabaka.org) and the sites it gathers from, used under [MangaBaka's non-commercial data license](https://mangabaka.org/about/data-license-noncommercial). AniTrack is free and non-commercial.
- MAL Studio's theme gallery loads themes from [Theme Customiser](https://valeriolyndon.github.io/Theme-Customiser/) by Valerio Lyndon and their authors; each keeps its author's credit.
- TV and movie data comes from [Trakt](https://trakt.tv). AniTrack uses Trakt but is not endorsed or certified by Trakt.
- Service and streaming icons are from [Simple Icons](https://simpleicons.org) (CC0). The marks belong to their owners.
