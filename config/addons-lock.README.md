# Addon lock / unlock — remote, no new build

Lock or unlock any provider, one by one or whole bundle/repo, by
editing the config file and **bumping its `version` by 1**, then
commit + push. Installed apps pick it up on next app open /
foreground refresh. No APK build needed.

Two independent switches per provider:

- `enabled` — remote config turns it on itself (auto-install /
  auto-enable on sync).
- `locked` — `true` = user cannot change it. `false` = **unlocked**:
  the user may turn it on/off themselves.

So **unlock without enabling** is always:

```json
{ "value": "providerValue", "enabled": false, "locked": false }
```

The most specific statement wins. Hidden (`visible: false`) and a
master-disabled bundle always win over every unlock.

---

## Vega bundles — `config/bundles.json`

### Unlock ONE provider, keep the rest locked

```json
"providers": [
  { "value": "providerValue", "enabled": false, "locked": false }
]
```

Unlisted providers stay locked off. Remove the entry (or set
`"locked": true`) and bump `version` to lock it again.

### Lock ONE provider, unlock the whole bundle

```json
"unlockAllProviders": true,
"providers": [
  { "value": "providerValue", "enabled": false, "locked": true }
]
```

Every visible provider is unlocked for users (none auto-enables
unless its own `enabled` is `true`), except the one locked above.

### Lock the whole bundle, unlock ONE provider

```json
"locked": true,
"providers": [
  { "value": "providerValue", "enabled": false, "locked": false }
]
```

### Locked-on / locked-off

- Locked-on (user cannot turn off or remove):
  `{ "value": "providerValue", "enabled": true, "locked": true }`
- Locked-off (turned off, nobody can enable):
  `{ "value": "providerValue", "enabled": false, "locked": true }`
- No `locked` field = old default: enabled providers are unlocked,
  disabled/unlisted providers are locked off.

Single-addon bundles: `"unlockAllProviders": true` with
`"providerEnabled": false` unlocks it without enabling it;
`"providerEnabled": true, "locked": true` is locked-on.

---

## CloudStream — `config/flags.json`, `cloudstream` block

Hashes identify repos/providers. The one exception is `autoInstall` (below), which carries the exact repo/plugin URLs so the app can offer that one provider; the plugin file hash is verified before install, and install happens only after the user taps Enable.

### Whole lane

- `"locked": false` — everything unlocked.
- `"locked": true` — the rules below govern.

### One provider / whole repo, unlock-only (never auto-on)

```json
"cloudstream": {
  "locked": true,
  "unlockExtensionHashes": ["<sha256 hex>"],
  "unlockRepoHashes": ["<sha256 hex>"]
}
```

`allowedExtensionHashes` / `allowedRepoHashes` are the auto-on
versions of the same two lists.

### Explicit repo, per provider

```json
"cloudstream": {
  "locked": true,
  "repos": [
    {
      "repoHash": "<sha256 hex>",
      "enabled": true,
      "unlockAllProviders": true,
      "providers": [
        { "extensionHash": "<sha256 hex>", "enabled": false, "locked": true }
      ]
    }
  ]
}
```

- `unlockAllProviders: true` unlocks every listed provider; the
  `locked: true` provider above stays locked.
- Repo `"enabled": false` is a master kill: every listed provider off +
  locked, beating any provider `locked: false`. Whole-repo unlock
  without auto-enabling = `enabled: true` + `unlockAllProviders: true`
  (or `unlockRepoHashes`).
- Repo `"locked": true` locks the whole repo; one provider with
  `"locked": false` stays unlocked.
- One provider alone: `"enabled": false, "locked": false` unlocks
  it without enabling; `"enabled": true, "locked": true` is
  locked-on.
- An explicit repo is exhaustive: hash lists never widen it, and
  unlisted providers in it stay locked off + hidden.

---

## Rules that keep a typo safe

- Always bump `version` by 1 — an older/equal version is ignored.
- Keep valid JSON and exact field names. A malformed bundles file
  is refused whole (apps keep the previous config); a malformed
  `cloudstream` block locks CloudStream harder, never unlocks.
- Unlocking never auto-enables by itself. Only `enabled: true`
  (or an `allowed…Hashes` list) turns a provider on from remote.
- Kids/guest can never change addons, locked or unlocked.


### autoInstall — one approved provider, one Enable tap

A provider entry may carry `autoInstall: { repoUrl, pluginUrl, internalName, name }`.
The app shows a consent popup naming the provider; only the user's Enable
tap downloads it, after verifying repo hash, internal name, plugin URL and
file hash match exactly. Kids/guest never see the popup. Removing the
offer or setting the provider `enabled: false` (with a version bump)
withdraws it.

### Bundle display name vs identity

A bundle's identity is its `id` (plus `manifestUrl` and each provider's
`value`); `name` and `description` are display text only. On 2027-01-01 the
one bundle's display name was changed from `unimo` to `Providers`
(`bundles.json` v20 → v21) with `id`, `manifestUrl`, and every provider's
`enabled`/`locked`/`visible` state left exactly as they were — Castle TV
stays enabled, locked, and visible. Renaming display text must never be
used to change provider states; change states explicitly and bump
`version` as above.
