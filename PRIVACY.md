# Adiophile Privacy Policy

_Last updated: 25 December 2026_

Adiophile is a music player for audio files you already own. It has no accounts, no ads and no analytics, and the developer does not collect or receive any information about you.

## What stays on your computer

Your library, playlists, favorites, ratings, play history, settings, cover art and any API keys are stored only on your computer. Keys are encrypted with the system keychain when it is available. Your audio files are read, never changed or uploaded.

The same folder also holds:

- a copy of your library for each of the last 7 days you used the app, plus the previous one, so a bad save can be undone;
- answers from Deezer, Genius and Wikipedia, kept for up to 30 days so they are not asked for again (these contain song, artist and album names);
- only while you have performance recording on: a log of processor use, memory, delays, actions and errors, with no song names, artists or file paths. It is never sent anywhere; saving the report or cancelling deletes the log, and you share the report yourself if you want to.

## What is sent to other services

To show popularity numbers, album details, biographies and (outside the Mac App Store version) lyrics, Adiophile sends the song title, artist name, album name and sometimes the track length to the services below. This happens automatically while **Settings → Library → Online lookups** is on, which it is until you turn it off, including for the first import.

| Service | Used for | Their terms |
| --- | --- | --- |
| Deezer | popularity rank | [Deezer for Developers](https://developers.deezer.com/termsofuse) |
| MusicBrainz, ListenBrainz | identifying songs, listen counts, album details | [MetaBrainz](https://metabrainz.org) |
| Wikipedia | biographies (text under CC BY-SA) | [Wikimedia](https://foundation.wikimedia.org/wiki/Policy:Terms_of_Use) |
| Last.fm (only if you add a key) | listen counts and tags | [Last.fm API](https://www.last.fm/api/tos) |
| Genius (only if you add a token) | biographies | [Genius](https://genius.com/static/terms) |
| LRCLIB (not in the Mac App Store version) | lyrics | [LRCLIB](https://lrclib.net) |

These requests contain the app's name and version, and no name, email or account identifier of yours. As with any web request, the service sees your IP address and handles it under its own privacy policy. Requests made with a Last.fm key or Genius token you add are linked to your own account with that service.

Information shown from these services belongs to them and their contributors, and lyrics belong to their writers and publishers. It is for your private, non-commercial use.

Outside the Mac App Store version, Adiophile also asks GitHub whether a newer version exists and downloads it. No song information is sent. You can turn automatic updates off in Settings.

## Turning lookups off, keeping and deleting data

Turning **Online lookups** off stops every request in the table above. Details already saved on your computer are still shown. It does not affect update checks or links you choose to open.

Data on your computer stays until you delete it. Removing a folder in Settings removes its songs from the library, though the dated copies still list them until they are replaced. Delete the app and its data folder to remove everything. Remove a Last.fm key or Genius token in Settings to stop using that service.

## Contact

Questions or requests: https://github.com/liburnpelaj/adiophile-releases/issues
