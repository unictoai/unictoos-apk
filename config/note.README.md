# Remote note (`note.json`)

Owner announcement shown once on Home (Main profile, never Kids).
To publish a new note: increase `id` (and `version`), edit
`title`/`message`, commit and push. Phones fetch it on next
open/refresh; a malformed file keeps the last good copy.

## Clickable links in the message

Links inside `message` are tappable in the app:

- Bare URL: `Join us: https://t.me/unictoos`
- Labelled link: `Get it from [our website](https://unictoos.netlify.app)`

Rules: https only (http, userinfo, localhost and private-IP
targets stay plain text), max 5 clickable links per message,
never tappable in Kids. Older app versions show the link text
as plain text, so a bare URL still reads correctly everywhere.
