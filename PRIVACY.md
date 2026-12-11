# Dynamic Deck privacy

Dynamic Deck runs on your Mac. It has **no analytics, no tracking, no advertising and no crash reporting**, and the developer receives no data about how you use it. Your notes, to-dos, teleprompter scripts, clipboard history, files on the Drop Shelf and settings stay on your Mac.

A few features need a network service. This page lists every one, what it receives, and when.

## Weather

Weather is used only by the Weather panel and widget.

- **Open-Meteo** (api.open-meteo.com) receives the coordinates of the place being shown: your current location, or the city you chose.
- **Apple WeatherKit** receives the same coordinates, only in builds signed with Apple's WeatherKit entitlement; those ask it first.
- **ipwho.is** receives your IP address and returns an approximate city, only when Location Services is off or has no fix and you haven't chosen a city. A build can turn this off (`IP_GEOLOCATION=off`).
- **Apple Maps (MapKit)** receives what you type into the city search in Settings › Weather.
- **Location:** with your permission, macOS Location Services provides your location. It is used only to fetch the forecast.

## Lyrics

Lyrics are used only by Synced Lyrics, while a song is playing.

- **LRCLIB** (lrclib.net) receives the song's title, artist, album and length.
- **Better Lyrics** (api.betterlyrics.org) receives the song's title, artist, album and length, only when LRCLIB has no timed lyrics for the song.
- **lyrics.ovh, AZLyrics and Genius** receive the artist and title, only when neither has lyrics for the song. A build can limit lyrics to LRCLIB (`LYRICS_SOURCES=lrclib`), which skips all of these.
- **Lyrics timing** you adjust is saved on your Mac only.

## Updates

When update checks are on (the default; switch them off in Settings › About), the app, about once a day, asks the release feed (GitHub or the configured release host) for the latest version. Nothing about you is sent beyond the request itself.

## Everything else stays on your Mac

- **Never sent anywhere:** Calendar, Reminders, Camera Mirror, microphone state, battery, system stats, clipboard history, notes, to-dos and teleprompter scripts. Each is read or kept only on your Mac.
- **Now Playing:** read from macOS. When the system source isn't available, the app asks Music or Spotify directly, using Automation permission.
- **Coding-assistant approvals:** handled over a local socket on your Mac.
- **Files on the Drop Shelf:** sent only where you send them. AirDrop sends them to the device you choose; the Convert Box converts them on your Mac.

## Contact

Questions about privacy: Naveen, the developer of Dynamic Deck.
