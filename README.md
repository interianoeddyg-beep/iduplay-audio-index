# iDuPlay Audio Index

Audio tracks that live **outside** the provider catalogue — Latino dubs above all —
mapped to the movies they belong to. iDuPlay checks this file when a movie plays and
offers any match in the player's **External audio** section.

## Add an entry

Append an object to `audios`:

```json
{ "tmdbId": 550, "title": "Fight Club", "year": 1999, "lang": "es-419", "label": "Audio Latino", "url": "https://example.com/fight-club-latino.mka" }
```

- `tmdbId` — the movie's TMDB id. Strongest match; when present, title/year are only a fallback.
- `title` / `year` — matched against the catalogue title (provider prefixes and quality tags are stripped first).
- `lang` — BCP-47 code of the audio (`es-419` = Latin American Spanish).
- `label` — what the player shows.
- `url` — a **direct** link to the audio file (.mka, .mp3, .aac, .ac3, .opus…). File-host landing pages won't play; the link must serve the file itself.

Sync note: if the audio comes from a different release, a constant offset can be fixed in the
player (Audio → A/V sync, remembered per movie). Audio from a PAL (25 fps) release will *drift*
against a 23.976 fps video — re-time that file before adding it.
