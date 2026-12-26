# Music remote config — block bad songs without a new build

Edit `music.json` in this folder, **bump `version` by 1 every time**,
commit and push. Installed apps pick it up on next app open /
foreground refresh. No APK build needed.

## Block a song

Add it under `blockedSongs` using whichever list fits:

```json
{
  "version": 2,
  "enabled": true,
  "blockedSongs": {
    "ids": ["dQw4w9WgXcQ"],
    "titles": ["Exact Song Title (Official Video)"],
    "titleContains": ["item number"],
    "artists": ["Artist Name"],
    "keywords": ["explicit phrase"]
  }
}
```

- `ids` — track id, or just the provider's raw item/video id.
- `titles` — exact song title (case/punctuation don't matter).
- `titleContains` — phrase anywhere in the title (min 3 characters).
- `artists` — exact artist name; blocks every song by that artist.
- `keywords` — phrase in title, artist or album (min 3 characters).

Blocked songs disappear from Music Home, search, album/playlist/
artist pages, Liked, Recent, playlists and downloads, and cannot
play or download. Unblock = remove the entry and bump `version`.

Rules that keep a typo safe: one malformed entry (or a misspelled
list name) refuses the whole file and apps keep the previous list,
so always keep valid JSON and the exact list names above.
Max 1,000 entries per list, 2,000 total.

`enabled: false` pauses the whole Music source remotely.
