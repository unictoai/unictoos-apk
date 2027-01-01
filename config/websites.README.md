# Websites remote config (`websites.json`)

One entry per Home website section (`Anime`, `Movies`, `Manga`, `Other`).
**Bump `version` on every edit**, or phones keep the cached copy. Entries
are the owner's lane: only lawful HTTPS sites the owner chooses belong
here.

## `Other` is intentionally empty

As of 2027-01-01 there is **no `Other` entry** — that section has no site
configured, on purpose. Do not add a placeholder entry with an empty or
made-up URL to "fill" it: an invalid entry risks the whole file being
refused, and a guessed site is not the owner's choice. To fill `Other`,
add one real entry in the same shape as the others:

```json
{
  "id": "other",
  "name": "Site name",
  "url": "https://example.com/",
  "description": "What the site is",
  "category": "Other",
  "enabled": true,
  "order": 1
}
```

then bump `version` by 1 and commit. Removing the entry (plus a version
bump) returns `Other` to empty.
