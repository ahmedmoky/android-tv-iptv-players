<div align="center">

<img src="docs/screenshots/livewave-icon.png" width="96" alt="LiveWave icon">

# IPTV players for Android TV

**Moky IPTV Player** for films and series · **LiveWave** for live channels

Two fast, remote-friendly IPTV players built from scratch for Android TV.
Arabic and English interface.

[![Download](https://img.shields.io/badge/Download-APK-e50914?style=for-the-badge&logo=android&logoColor=white)](https://github.com/ahmedmoky/android-tv-iptv-players/releases/latest)
&nbsp;
[![Website](https://img.shields.io/badge/Website-livewave--iptv.web.app-1f6feb?style=for-the-badge)](https://livewave-iptv.web.app/)

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Android TV](https://img.shields.io/badge/Android%20TV-3DDC84?logo=android&logoColor=white)
![Media3 ExoPlayer](https://img.shields.io/badge/Media3-ExoPlayer-4285F4)
![Min SDK](https://img.shields.io/badge/minSdk-23-informational)

</div>

> **Bring your own subscription.** These apps are players only. They ship with no channels, films
> or playlists. You sign in with your own Xtream Codes account or load your own M3U list.

<div dir="rtl">

**بالعربي:** برنامجين IPTV لتلفزيونات أندرويد، معمولين من الصفر. **Moky** للأفلام والمسلسلات بشكل شبه Netflix، و**LiveWave** للقنوات المباشرة، خفيف وسريع في التقليب بين القنوات. الواجهة عربي وإنجليزي، والبرامج مش فيها أي محتوى: بتشغّل اشتراكك أنت بس.

</div>

---

## Moky IPTV Player

A Netflix-style home for your Xtream Codes subscription: films, series, live TV and a TV guide,
with posters, cast and trailers from TMDB.

<p align="center">
  <img src="docs/screenshots/moky-home.jpg" width="49%" alt="Moky home screen">
  <img src="docs/screenshots/moky-movies.jpg" width="49%" alt="Movies catalog">
  <img src="docs/screenshots/moky-details.jpg" width="49%" alt="Film details with cast and age rating">
  <img src="docs/screenshots/moky-4k.jpg" width="49%" alt="4K category">
</p>

**Browsing**
- Home with a rotating hero, *Recently added*, *Continue watching* and *My List*
- Catalog with sort, rating and year filters, and a 4K section
- Details page with rating, genres, cast photos, director and an auto-playing trailer
- Posters, backdrops and episode frames from TMDB, with Wikipedia/Wikidata as fallback for people
- Android TV *Watch Next* row on the launcher

**Playing**
- Media3 ExoPlayer with Dolby Atmos / Dolby Digital track preference, HDR10 and 4K HEVC
- **Disk playback:** films stream to the TV's storage ahead of the player, so a slow or
  single-connection line can still play a film smoothly. The store is capped (8 GB or a third of
  free space), old films are evicted first, and a film is deleted when you finish it.
- Resume where you stopped, even on MP4 files that hide their keyframe index
- Skip intro, autoplay next episode, subtitle size, aspect ratio, external player option
- A clear on-screen note with progress and time left when the line is slower than the film

**Live TV and guide**
- Channel list with preview and next programmes
- EPG grid from the provider's `xmltv.php`, cached and loaded in the background

**Family**
- Middle East age badges and a parents guide (violence, language, frightening scenes)
- Optional PIN with an age limit

<p align="center">
  <img src="docs/screenshots/moky-details-2.jpg" width="49%" alt="Another details page">
  <img src="docs/screenshots/moky-settings.jpg" width="49%" alt="Settings">
</p>

---

## LiveWave

<p align="center">
  <img src="docs/screenshots/livewave-banner.jpg" width="60%" alt="LiveWave banner">
</p>

A very light live-TV player (about 1 MB) made for quick zapping with the remote.

<p align="center">
  <img src="docs/screenshots/livewave-channels.jpg" width="49%" alt="Channel list with logos">
  <img src="docs/screenshots/livewave-news.jpg" width="49%" alt="News group">
  <img src="docs/screenshots/livewave-epg.jpg" width="49%" alt="Programme guide for a channel">
  <img src="docs/screenshots/livewave-bar.jpg" width="49%" alt="Channel bar while watching">
</p>

- **Remote first:** Up/Down for channels, Left/Right for groups; while watching, Left/Right zaps
- **Load your list from a phone or computer:** the TV shows a QR code and a small upload page on
  your home network, so there is nothing to type with the remote
- **Logos for every channel:** from the list, the guide, or the open
  [iptv-org](https://github.com/iptv-org) database matched by name
- **Programme guide:** from your provider, or an outside guide (epgshare01) matched by channel
  name for lists that have none
- Favourites, sorting, hidden groups, buffer size, aspect ratio, Dolby/Atmos preference
- Dead streams reopen by themselves; the logo and guide databases are cached, so start-up is quick

<p align="center">
  <img src="docs/screenshots/livewave-settings.jpg" width="60%" alt="LiveWave settings menu">
</p>

---

## Install on the TV

1. Download [MokyIPTV-Player.apk](https://github.com/ahmedmoky/android-tv-iptv-players/releases/latest/download/MokyIPTV-Player.apk) or [LiveWave.apk](https://github.com/ahmedmoky/android-tv-iptv-players/releases/latest/download/LiveWave.apk) from [Releases](https://github.com/ahmedmoky/android-tv-iptv-players/releases/latest)
   or the [website](https://livewave-iptv.web.app/). The *Downloader* app on the TV works well.
2. Allow installing from unknown sources for that app, then open the APK.
3. Open **Moky** and sign in with your Xtream Codes server, user name and password,
   or open **LiveWave** and upload your M3U list.

Tested on a TCL Android TV (about 2 GB of RAM).

## Build from source

Requirements: JDK 17 and the Android SDK (compileSdk 34).

```bash
cd moky-iptv-player      # or: cd livewave
./gradlew assembleRelease
```

Moky reads optional API keys from `local.properties` in its folder (this file is git-ignored):

```properties
tmdb.key=YOUR_TMDB_API_KEY     # posters, cast, trailers
cohere.key=YOUR_COHERE_KEY     # optional, parents guide text
```

Without a TMDB key the app still plays everything; it just shows the provider's own artwork.

## Project layout

| Folder | App | Stack |
| --- | --- | --- |
| [`moky-iptv-player/`](moky-iptv-player) | Moky IPTV Player | Kotlin, Compose for TV, Media3 ExoPlayer, OkHttp, Coil |
| [`livewave/`](livewave) | LiveWave | Kotlin, Android Views, Media3 ExoPlayer, OkHttp |

Each app has its own `CHANGELOG.md`.

## Disclaimer

Moky IPTV Player and LiveWave do not provide, host or sell any channels, films or streams.
Use them only with content and subscriptions you have the right to watch.
Film data and images come from [TMDB](https://www.themoviedb.org/); this project uses the TMDB API
but is not endorsed or certified by TMDB.
