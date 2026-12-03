# debt-game.github.io

Pages printed as QR codes. The QR code holds the address of a page here,
never the destination itself, so the links can change without reprinting
(the flyer's code is printed: never change it, change the page).

| Address | Printed on | Page |
| --- | --- | --- |
| https://debt-game.fr/flyer | A6 flyer and T-shirts (`brand/sources/generator/flyers.py`, `tshirts.py`) | `flyer/index.html`: the logo and two buttons, Steam and Discord |
| https://debt-game.fr/ | nothing yet | `index.html`: redirects to the Discord (edit the `href` of `<a id="go">`) |
| https://debt-game.fr/bug/ | the game's "Signaler un bug" button (pause menu, `PauseMenu.BUG_REPORT_URL`) | `bug/index.html`: what a bug report holds and the Discord, or straight to the form once `FORM` is set |
| https://debt-game.fr/mentions-legales/ | nothing: linked at the foot of `/flyer` and `/bug` | `mentions-legales/index.html`: the legal notice (French law, LCEN) |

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

## The flyer's page

`flyer/index.html` shows the game's logo and two buttons, one under the
other:

- **Steam** (`<a id="steam">`): no link yet, drawn greyed out, "SOON ON
  STEAM". When the store page is live: give it `href="<store page>?utm_source=flyer"`,
  delete `aria-disabled="true"` and make the words "WISHLIST ON STEAM".
- **Discord** (`<a id="discord">`): the invite, "JOIN THE DISCORD".

Everything is inside the page so it shows at once: the logo (base64 of
`logo.png`, drawn × 2 or × 3, pixelated), the brand's pixel font Debt
Monolithe (base64 of `brand/typography/DebtMonolithe-Regular.ttf`, at 30 px:
each of its pixels 2 × 2), and the Steam and Discord marks (simple-icons
15.16.1 paths). The words are in English, as on the flyer. The page was
built by a script (logo, font and marks put in); small edits are made by
hand.

`logo.png` is a copy of the game's `assets/ui/logo/debt_logo_complet_vertical.png`
at its native size, `favicon.png` the 32-pixel symbol. Copy them again (and
the base64 in the pages) when the logo changes.

To change a link: edit the page (on github.com: open the file, pencil,
change the link, Commit). GitHub Pages serves the new version within a
minute or two.

## The bug report page

`bug/index.html` is where the game's "Signaler un bug" button leads (the pause
menu, since 2026-12-01): exported betas hold that address, so it never changes;
the form behind it can. In French, like the game.

- **The forms** (`var FORMS = {fr: '...', en: '...'}` at the top of the page):
  the page sends the player straight to the form of the first language of
  their browser that has one, else the English one, else the French
  (`location.replace`, so Back returns to the game rather than here). French
  and English since 2026-12-01.
- **No form at all** (both empty): the page shows the six things a good report
  holds, the Discord button and where the game keeps its files
  (`%APPDATA%\Godot\app_userdata\Debt`, `logs\godot.log`).
- The Google Forms are made by the Apps Scripts of the game's repository,
  `brand/web/google-forms/bug_report_form.gs` (French) and `bug_report_form_en.gs`
  (English, its answers in a tab of the French form's sheet). Their texts are
  edited in Google Forms, live at once; a question changed in one is changed
  in the other too.

The logo, font and Discord mark are the flyer's, inlined the same way. The
visit counts on GoatCounter as `/bug`, the Discord button as the event
`bug-discord`.

## Counting scans

GitHub Pages keeps no statistics, so `flyer/index.html` counts itself on
GoatCounter: https://debt.goatcounter.com (account `debt`). Each scan is the
page `/flyer` (scans per day); each button pressed is an event,
`flyer-steam` or `flyer-discord`. The page sends beacons (as GoatCounter's
own count.js does: no cookie, nothing personal); a count that fails (ad
blocker) never stops anything, it is only lost. Flyers and T-shirts carry
the same code, so they are counted together. A new medium copies the script
with its own path (`p`).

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

## The legal notice

Since 2026-12-03 the site belongs to a business (Quentin Jessin EI, trade
name Deepshift Studio, SIREN 133 645 556), so French law asks for a legal
notice on it: publisher (name followed by « EI », address, phone, e-mail,
SIREN), publication director and host. `mentions-legales/index.html` holds
it, in French as the law asks, with the bug page's logo and font inlined;
every page people see links to it at its foot (the small "Mentions légales"
link). Change it when the address, phone or e-mail change, or when the
business becomes a company.
