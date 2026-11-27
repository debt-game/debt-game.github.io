# debt-game.github.io

Redirect pages printed as QR codes. The QR code holds the address of a page
here, never the destination itself, so the destination can change without
reprinting.

| Address | Printed on | Leads to (edit the `href` of `<a id="go">`) |
| --- | --- | --- |
| https://debt-game.github.io/flyer | A6 flyer (`brand/sources/generator/flyers.py`) | `flyer/index.html` |
| https://debt-game.github.io/ | nothing yet | `index.html` |

While the destination loads, the page shows only the game's logo, no text,
embedded in the page itself (base64, so it shows at once): `logo.png`
is a copy of the game's `assets/ui/logo/debt_logo_complet_vertical.png` at
its native size (drawn × 2 or × 3, pixelated), `favicon.png` the 32-pixel
symbol. Copy them again when the logo changes.

To change where a code leads: edit the one `href` in the page (on github.com:
open the file, pencil, change the link, Commit). GitHub Pages serves the new
version within a minute or two.

Counting: GitHub Pages keeps no statistics. Count at the destination:

- Discord: give the flyer its own invite (Server Settings > Invites, never
  expires, no use limit); its "Uses" column counts the people who joined
  from it.
- Steam: lead to the store page with `?utm_source=flyer`; Steamworks counts
  the visits of each source (UTM analytics).

A new medium (poster, business card...) gets its own folder and address, so
each one is counted apart.

The source of these pages lives in the game's repository under
`brand/web/debt-game.github.io/`; the live copy is the `debt-game.github.io`
repository of the `debt-game` organisation.
