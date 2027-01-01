# unictoos Lite remote config (`lite.json`)

Lite reads ONLY this file — never the main app's `bundles.json`/`flags.json`.
**Bump `version` on every edit**, or phones keep the cached copy.

## Why no addon appears remotely (yet)

`providerMatch: "castle"` + `providerEnabled: true` only says *which
already-installed provider may serve*. It carries no source, and Lite ships
empty, so a fresh install has no addon. To make the one addon appear
remotely, publish an `addonOffer` (owner's entry — bro does not add it):

```json
"addonOffer": {
  "name": "Castle TV",
  "manifestUrl": "https://YOUR-MANIFEST-URL/manifest.json",
  "providerValue": "EXACT-provider-value-inside-that-manifest"
}
```

Steps:

1. Open `config/lite.json`, bump `"version"` by 1.
2. Add the `addonOffer` block above with the manifest URL you already use
   for Castle TV in the main app, and the provider's exact `value` string
   from inside that manifest (it must contain `castle`, matching
   `providerMatch`, or Lite refuses the offer).
3. Commit. On next launch Lite shows an "Install Castle TV?" consent
   prompt; the Addons screen also shows an Install card. Only the user's
   Install tap downloads that one provider, enabled; everything else stays
   locked off.

Notes:

- This needs a Lite build containing the offer mechanism (added after
  Lite v1.2 vc391). The v1.2 test build already on phones cannot read
  `addonOffer` — entry alone will not make an addon appear there.
- Withdraw anytime: set `"addonOffer": null` (or delete it) + version bump.
  Already-installed copies reconcile by `providerMatch` as before.
- `manifestUrl` must be public HTTPS (no localhost/private IP/credentials),
  or the offer is refused silently.
- Declining the prompt is remembered for that exact offer; changing the
  URL or provider value prompts again. The Addons card remains either way.

## Separate Lite configs (2026-12-31)

Lite reads its own files, never main app configs. Bump each file's
`version` on every edit:

- `lite.json` — core: one provider (`providerMatch`) + `addonOffer`
- `lite-note.json` — owner note (`id` must increase to show again)
- `lite-blocklist.json` — adult blocker titles; `allowedTitles` win
- `lite-forceupdate.json` — kill switch (`minVersionCode`, `updateUrl`)
- `lite-adconfig.json` — ad timing/banners (remote-controlled);
  `bannerScreens` = Search/Library/Addons/Downloads/Details only, **never Home**
- `lite-analytics.json` — analytics on/off + endpoint (aggregates only)
- `lite-home.json` — Home `maxRows` (1–10, besides Continue Watching)

## Duplicated settings in `lite.json` — keep them in sync

`lite.json` still carries older copies of settings that also live in the
separate Lite files: `minVersionCode`/`updateUrl` (also
`lite-forceupdate.json`), `note` (also `lite-note.json`), and `ad` (also
`lite-adconfig.json`). Older Lite builds may read only `lite.json`, so the
copies are kept deliberately — do not delete them until a shipped Lite build
is proven on a phone to read only the separate files.

Until then, **every edit to one copy must be made in the other copy too, and
both files' `version` values bumped**, or Lite builds of different ages will
behave differently. As of 2027-01-01 the copies are identical in value.

Adult-blocker parity (2027-01-01): `lite.json` `allowedTitles` is
`["the boys"]`, matching `lite-blocklist.json` (allowed titles win over
blocked titles, so The Boys is not blocked in Lite, same as the main app).
`lite-blocklist.json` v2 also carries the same `blockedQueries` list and an
empty `posterTokens` list as the main `blocklist.json`, so Lite and main
block the same titles and queries. When the main blocklist changes, apply
the same change to the Lite blocklist and bump its version.
