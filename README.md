# debt-game.github.io

Redirect pages printed as QR codes. The QR code holds the address of a page
here, never the destination itself, so the destination can change without
reprinting.

| Address | Printed on | Leads to (edit the `href` of `<a id="go">`) |
| --- | --- | --- |
| https://debt-game.fr/flyer | A6 flyer and T-shirts (`brand/sources/generator/flyers.py`, `tshirts.py`) | `flyer/index.html` |
| https://debt-game.fr/ | nothing yet | `index.html` |

The old addresses (`https://debt-game.github.io/...`) still work: GitHub
redirects them to the same path on debt-game.fr.

## The domain

`debt-game.fr` is bought at OVHcloud (registered 2026-11-30 for 3 years,
renewal must stay automatic: a lapsed domain could be bought by anyone, and
every printed code with it). The site stays on GitHub Pages; OVH's free
hosting that came with the domain is not used. The `CNAME` file here holds
the domain (GitHub writes it when the domain is set in the repository's
Settings > Pages).

OVH zone (Web Cloud > Domain names > debt-game.fr > DNS zone), `@` = the root:

| Sub-domain | Type | Target |
| --- | --- | --- |
| `@` | A | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (one entry each) |
| `@` | AAAA | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| `www` | CNAME | `debt-game.github.io.` (nothing else may sit on `www`: OVH's `"3|welcome"` TXT had to go) |
| `@` | MX, SPF | OVH's mail entries, kept |

OVH's own A/AAAA entries (its hosting, `51.91.236.255` / `2001:41d0:301::29`)
were removed. Never set the domain in GitHub before the zone points to
GitHub: github.io starts redirecting to it at once.

While the destination loads, the page shows only the game's logo, no text,
embedded in the page itself (base64, so it shows at once): `logo.png`
is a copy of the game's `assets/ui/logo/debt_logo_complet_vertical.png` at
its native size (drawn × 2 or × 3, pixelated), `favicon.png` the 32-pixel
symbol. Copy them again when the logo changes.

To change where a code leads: edit the one `href` in the page (on github.com:
open the file, pencil, change the link, Commit). GitHub Pages serves the new
version within a minute or two.

## Counting scans

GitHub Pages keeps no statistics, so `flyer/index.html` counts each scan
itself on GoatCounter: https://debt.goatcounter.com (account `debt`), page
`/flyer`, scans per day. The page sends a beacon (as GoatCounter's own
count.js does: no cookie, nothing personal) and redirects at once; the
redirect never waits for the count, and still happens if an ad blocker stops
it (those scans are then not counted). Flyers and T-shirts carry the same
code, so they are counted together. A new medium copies the script with its
own path (`p`).

Counting at the destination as well:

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
