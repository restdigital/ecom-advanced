Version 0.7.0, 2026-11-29. The READY-TO-PRODUCE profile pack: a purchase order for the person or tool that makes the files (`brand`, `design`, a graphic designer, a free tool), with sizes per platform, safety margins, formats, file names and acceptance check. The list of pack items and the identity rules (handle reservations, senders, descriptor) stay in `pack-lancement.md`; here, production. Sizes: see the label on each row; platforms change, everything must be reread in the platform's help on 2027-05-29 or before the first publication (dated rule, `expert-ecom/references/regles-datees.md`). Creating accounts and publishing the files: steps for the owner (forbidden to the agent). The skill decides, it does not manufacture.

## 1. Master files (ask for these first, everything else derives from them)
| Master file | Format | Content | Rule |
|---|---|---|---|
| Horizontal wordmark | SVG + transparent PNG 1200 x 400 | the written name, colour version AND negative (white) | readable at 120 px wide |
| Symbol or initial | SVG + PNG 1024 x 1024 | a single mark, centred, 12 % margin | readable at 32 px, in black and white (`--logo`) |
| Round profile | PNG 800 x 800, subject inside the central disc | symbol on a flat area of the brand colour | no fine text |
| Palette | list of HEX | 2 brand + 2 neutrals + 1 action | each pair measured by `--contraste` |
The whole pack is derived from these 4 files; a platform file without these masters is redone by hand at each change. The graphic designer assigns their rights in writing before any use (`logo-couleurs.md` §4).

## 2. Sizes per platform (one row = one file to deliver)
| Platform | File | Size | Format | Safety margin | Label |
|---|---|---|---|---|---|
| Shopify | favicon | 32 x 32 displayed (supply 512 x 512 square) | PNG | symbol alone | VÉRIFIÉ (help.shopify.com: 16 or 32 px ideal, scaled down to 32 px, 28/11/2026) |
| Shopify | brand logo (Settings > Brand) | at least 512 x 512 | PNG or SVG | 10 % | ESTIMÉ (help excerpt, 29/11/2026) |
| Shopify | header logo and checkout logo | horizontal, transparent background, displayed height set in the theme and the checkout editor | PNG or SVG | 5 % | HYPOTHÈSE on size; setting to be observed |
| Shopify | link sharing image | 1 200 x 630 (or 1 200 x 628) | JPG or PNG | text within the central 80 % | ESTIMÉ (Open Graph convention; help page with no size, 29/11/2026) |
| Instagram | profile photo | at least 320 x 320; supply 800 x 800 | JPG or PNG | subject inside the central disc | ESTIMÉ (third-party guides, 28/11/2026) |
| TikTok | profile photo | at least 200 x 200; supply 800 x 800 | JPG or PNG | same | ESTIMÉ (third-party guides); no profile banner |
| Facebook | profile photo | 170 x 170 displayed on desktop; supply 800 x 800 | JPG or PNG | central disc | ESTIMÉ |
| Facebook | cover | about 851 x 315 at least; supply 1 640 x 624 | JPG | bottom-left corner hidden by the profile: no text or product | ESTIMÉ |
| YouTube | channel photo | displayed at 98 x 98; supply 800 x 800, under 15 MB | JPG or PNG | central disc | ESTIMÉ (YouTube help excerpt, 29/11/2026) |
| YouTube | banner | 2 560 x 1 440 (minimum 2 048 x 1 152, 6 MB at most) | JPG or PNG | content within the central band ~1 546 x 423 (1 235 x 338 minimum) | ESTIMÉ (third-party guides citing the help, 29/11/2026) |
| Pinterest | profile | 165 x 165 displayed; supply 800 x 800 | JPG or PNG | central disc | ESTIMÉ (operator knowledge, not reopened) |
| E-mail | header | 600 px wide displayed; supply 1 200 x 400 (retina) | PNG | 5 % | ESTIMÉ |
| E-mail | signature | 150 to 200 px wide; supply 400 x 133 | PNG | real text beside it, never an image alone | ESTIMÉ |
| Parcel | round sticker | diameter 4 to 5 cm; vector | SVG then printer export | 3 mm bleed, ask the printer | ESTIMÉ |
Platforms not listed (X, LinkedIn, Snapchat, WhatsApp Business, Google Business Profile, marketplace shops): INCONNU here; read the platform's help the day the account is opened, and add the row to the table with its date. A format that does not exist on the network (TikTok banner, Instagram cover) is never requested.

## 3. File names (a single scheme for the whole pack)
`<marque>_<usage>_<largeur>x<hauteur>.<ext>`, all lowercase, no accents or spaces: `plixo_profil-rond_800x800.png`. `python scripts/controle_marque.py --pack <marque>` prints the standard purchase-order list (10 files, manufacturing sizes); display sizes and margins come from the table above. The brand is written in MARQUE.md §11 line by line: file, size, label, status, by whom.

## 4. Brief to send to the file producer (copy-paste)
> Brand: <nom>. Product: <the customer's word>. Target and tone: <line from the study and from MARQUE.md §7>. Deliver: the 4 master files of §1, then the files in the §2 table at the sizes of the "supply" value (or of the "Size" column if it is alone). Palette: <HEX>, text on background at least 4.5:1. Fonts: <two names, licence attached>. Formats: SVG for logos, PNG for anything transparent, JPG for photos and covers. sRGB colour space. Weight: under 1 MB per file except the banner. Names: scheme `<marque>_<usage>_<largeur>x<hauteur>.<ext>`. Rights: written assignment of copyright on all files. Also deliver the negative version of the wordmark and a 32 px crop of the symbol.

## 5. Acceptance check (by the agent, 10 minutes)
- [ ] Each file has the right size (in pixels, verified) and the right format; weight under the platform limit.
- [ ] `python scripts/controle_marque.py --logo <symbole.png>`: readable at 32 px and 16 px, on light and dark backgrounds.
- [ ] Each colour pair: `--contraste <texte> <fond>` at 4.5:1 or more; buy button on white at 3:1 or more.
- [ ] Profiles cropped to a circle keep the whole subject; the Facebook cover hides nothing under the masked corner; the YouTube banner keeps the text in the central band.
- [ ] Same name, same spelling, same dominant colour on every file (6-screen test, `pack-lancement.md` §3).
- [ ] Rights: written assignment received; fonts licensed for commercial use; no platform template or AI logo filed as a figurative mark (`logo-couleurs.md` §4).
- [ ] Status written in MARQUE.md §11: done, to redo, or « accord demandé le <date> ».
