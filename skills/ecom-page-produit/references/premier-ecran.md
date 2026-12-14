# The first screen on a phone (390 px wide, VISIBLE height)

Version 0.16.0, 2026-11-28. Labels: positions of Loop, Maison Corval and Sohuma VÉRIFIÉ (measured on 28/11/2026 at 390 px, `exemples-pages.md`); Baymard "Product Page UX 2026" of 18/03/2026 VÉRIFIÉ; space budget ESTIMÉ by calculation, never measured on a theme; thresholds of the two levels method HYPOTHÈSE. History: `CHANGELOG.md`.

## Principle: which height is measured
- **844 px = the whole screen** of an iPhone 390 px wide. Nobody sees it on arrival: status bar, address bar and toolbar take part of it. Never measure at 844.
- **Default visible height: 390 x 664** (Safari on iPhone, bars shown on arrival: HYPOTHÈSE, to confirm on a real phone, value recorded and dated).
- **In-app browser height** (Instagram, Facebook, TikTok): this is where all paid traffic arrives, and its bars reduce the area further (about 660 to 750 px depending on device and app, ESTIMÉ; INCONNU until the owner has recorded it). As soon as recorded, measure at the smaller of the two.

## Two levels, not a dogma
The measurements available contradict "everything within 664 px": button at 778 px at Loop, 828 px at Maison Corval, 888 px at Sohuma (VÉRIFIÉ 28/11/2026), 1,190 px on the only theme copy measured (test theme copy, 28/11/2026, counter-example: `exemples/`). An operator launches with a big image 1, visible price and proof and a sticky buy bar; they do not break the image to raise the button by 100 px without proof that it sells more. Hence two levels:
- **Test launch level** (condition of launch Done): image 1, proof if it exists, title and price finished within the visible height; sticky buy bar visible as soon as the buybox button is no longer on screen; buybox button, bottom of reassurance line 1 and objection no. 1 finished before **1.5 visible heights (996 px at 664)**, with the preselected bundle AND the biggest bundle. Method HYPOTHÈSE threshold, set on the only available measurements: Loop, Maison Corval and Sohuma pass, the test copy fails.
- **Optimized level**: button, reassurance line 1 and objection no. 1 within the visible height; OR, from about 100 recorded mobile sessions (session tool, `diagnostic.md` §1), at least 80% of sessions reach the buybox button or touch the sticky bar (HYPOTHÈSE threshold, to reset at the review after the first campaign). Recordings decide: if 80% reach a button placed at 900 px, do not cut image 1 to gain.
- Realism of the optimized level (ESTIMÉ, calculation of the budget below): it only fits within 664 px with 2 cards, little or no variant choice and an image 1 of 200 to 260 px; with 3 cards and 8 thumbnails, rely on recordings, not on pixels.

## Space budget (ESTIMÉ by calculation, each height "to measure")
Calculation made with the skill's sizes (16 px text, price and conditions 14 px, labels 13 px, line height 1.3 to 1.5, margins 8 to 16 px) and the real content of each block. Only one theme copy has been measured: its values are written "mesure test"; no measurement on Dawn or on a fresh Horizon copy. Each new measured copy replaces or completes the figures, dated, here and in the store's STATE.
| Order | Element | Estimated height | Rule |
|---|---|---|---|
| 1 | Announcement bar | 28 px (mesure test: 32) | ONE true sentence, even if it carries two facts ("Livraison offerte · reçue avant le JJ/MM"). Fixed. Never "Bienvenue". Scrolling fact strip (4 to 6 short, verifiable facts, seen on a known brand's collection): possible variant, never in addition to the announcement bar (HYPOTHÈSE: movement takes the eye, measure). |
| 2 | Header | 48 px (mesure test: 60) | Logo, cart, menu. No window on arrival (quiz, wheel, e-mail): a quiz covering the button was seen at Leonie & Co (VÉRIFIÉ 27/11/2026). Compact cookie banner, "Refuser" as visible as "Accepter"; measured open, then closed. |
| 3 | Image 1 | 390 px (square); 200 to 300 px if cropped (mesure test: 312) | The scene of the ad's hook, as a real photo or video. **Product with visual effect** (funny, costume, gift with effect: grid, blocker 13): full-width square, never under 320 px; the buybox moves down and the sticky bar becomes mandatory. Other product: cropped to 200-300 px on first display if the theme allows (square file kept in gallery: setting to check, HYPOTHÈSE). Never a generated scene of people wearing the product (14 of 15 simulated visitors cited the "Illustration" label as a brake, simulated visitor test, ESTIMÉ); at most 6 words on it; dots or thumbnails visible (Baymard: on mobile, whole images are missed, VÉRIFIÉ). |
| 4 | Proof | 24 px | Stars + number only if real; otherwise the strongest true positive fact that contradicts nothing lower down (filmed demonstration, measurement). A location never alone if the parcel ships from elsewhere (contradiction read as a lie by 12 of 15 simulated visitors, simulated visitor test, ESTIMÉ). No strong fact: line absent. Never empty stars, "0 avis" or "boutique toute neuve". |
| 5 | Title | 2 lines, 52 px | 8 words at most, the word the customer types, and nothing that lets something else be read. A number counts what you receive, or reads "N modèles au choix" with the variant word; never a word that can pass for the unit sold ("8 têtes au choix" read as "pack of 8" by 3 of 15 simulated visitors, simulated visitor test, ESTIMÉ). |
| 6 | Promise | 1 line, 24 px | Desire no. 1 of the study, customer's words. |
| 7 | Price | 1 line, 28 px | Entry price ("dès 19,90 €") or quantity first ("2 pour 34,80 €") if a bundle is preselected. Never the price jump here. Baymard: 81% of sites do not show the unit price of quantities (VÉRIFIÉ). |
| 8 | Benefits | 2 lines, 48 px (mesure test: about 23 px per line) | One line each (35 to 40 characters, ESTIMÉ), benefit first, no price. A possible 3rd goes under the reassurance. |
| 9 | Offer cards | 120 to 200 px compact, to measure (mesure test, non-compact stacked cards: 84 to 128 px per card, about 340 px for 3) | **Stacked as compact rows** (name and audience left, total right, price per item and saving in one sentence below): about 56 to 64 px per card. **Side by side**: about 115 px wide per card at 390 px, so name, total, price per item and saving on 4 to 6 lines, i.e. 100 to 130 px high, and the price per item often wraps to 2 lines. Keep the form giving the smallest height on the copy with the real text; no "60 px row" is retained until a copy holds it. |
| 10 | Variant choice | 80 to 90 px in one row (mesure test, choice of faces on several rows: 144 px) | Thumbnails of about 48 px in ONE scrolling row, active thumbnail name written above (13 px); 8 to 12 variants fit this way, full names go into a gallery image. Bundle: one row for the active unit and one chip per unit (1, 2, 3) above to switch unit (about +30 px), never N dropdowns. |
| 11 | Button | 56 px (mesure test: 58) | A single solid button, full width, price inside, in the page's only action color. Express payment below and less prominent; removed from the page only if a measurement shows it bypasses the bundle choice (`mise-en-oeuvre-shopify.md`). |
| 12 | Reassurance line 1 | 24 to 40 px | 3 pictograms: secure payment, delivery dates (or occasion deadline, which replaces them), returns with who pays (a line promising more than the box lower down breaks trust). Just below, even lower: logos of the methods really activated, then the trust line of zero-proof mode. |
| 13 | Objection no. 1 | 24 px | **A single placement rule**: above the button if objection no. 1 is size or delay (a question that breaks momentum at click time), just below the button otherwise. A quantified line or a link, 14 px at least, as contrasted as the price (Sohuma: "Trouver ma taille" and free exchange within 60 days just before the button, VÉRIFIÉ 28/11/2026). |
| 14 | Sticky bar | 64 px, at bottom | Appears when the button leaves: short name, chosen bundle, price, button. Mandatory as soon as the buybox button exceeds the visible height. At the bottom = under the thumb (HYPOTHÈSE; seen at the top at Maison Corval). It does not replace the buybox button, which stays subject to the 996 px threshold. |

Reference calculation (ESTIMÉ, to measure), product with visual effect, square image: bar and header 76 px, image down to 466, proof, title, promise, price and 2 benefits to about 642: launch level holds within 664 px. Then 3 stacked cards (to about 830), thumbnails (920), button (976), reassurance (1,000), objection (1,024): the 996 px threshold is only held after actions 1 to 3 of the removal order (about 50 px gained). Product without visual effect, image cropped to 260 px: button around 760 to 850 px. Check against the test measurement: with 3 non-compact cards (340 px) and 144 px of variants, the button lands at 1,190 px; with compact cards and one row of thumbnails, the same calculation brings it to about 950 to 1,000 px (ESTIMÉ, to measure).

## Arbitration image 1 versus buybox
- Product with visual effect or whose scene sells: image 1 wins (320 px at least); shorten the buybox by the removal order, then rely on the sticky bar.
- Functional product (everyday problem, gesture object): the buybox wins; image 1 cropped to 200-260 px, the gallery shows the rest.
- Doubt: launch with the big image and the sticky bar, and session recordings decide (optimized level); the A/B of image 1 comes at the volume of `diagnostic.md` §5.

## Removal order when it overflows (measure, then cut in this order)
1. The 3rd benefit.
2. The promise, merged as a subtitle of the title (about 24 px).
3. The price line, if each card carries its price and the button the chosen price (about 28 px).
4. Side-by-side cards replaced by compact rows, or the reverse, according to the measurement.
5. Image 1, reduced down to 200 px (never under 320 px for a product with visual effect: stop before).
6. The 2nd benefit.
7. Still too tall: the buybox is too loaded; one card less (2 instead of 3, proposal to ecom-offre) or a scrolling row of thumbnails; never take out the reassurance.
Never cut: the button, reassurance line 1, the true proof, objection no. 1, the variant choice. What is cut by this order does not lose its criterion on the grid (with a measurement to back it).

## Words and sizes
- About 80 words at most (ESTIMÉ, counted in the test of 28/11/2026: about 90 including the announcement bar); to replace with the count made on the store's theme copy (not yet done). Count: title, promise, price, benefits, cards, button, reassurance, objection. Do not count: menu, announcement bar, cookie banner. At 664 px, an honest first screen rather falls around 60 words (HYPOTHÈSE).
- Body text 16 px; price, price per item, conditions and reassurance 14 px; card labels 13 px at least.
- At most 4 distinct prices to pay visible in the first screen (ESTIMÉ; the test counted 9 and visitors had to calculate). Count: the total of each card, the price line, the button price, any struck-through price; a same amount repeated (button = total of the chosen card, "dès" = total of the smallest card) counts once. Do not count: price per item, saving and price jump, written as a sentence in the card under the total, in 13 or 14 px, never bigger than it ("soit 17,40 € la pièce", "tu économises 10 €", "+14,90 € pour la 2e"); they remain subject to the rule "no amount almost equal to another next to it".

## The 3-second reading order (working HYPOTHÈSE, no eye-tracking study opened)
- 0 to 1 s: the image. You understand what it is and the scene (the ad's).
- 1 to 2 s: the proof and the title.
- 2 to 3 s: the price, the preselected offer and the button.
- When the thumb goes to the button: the reassurance lifts the last doubt.

## What has no place in the first screen
Brand text, description paragraph, delivery date written more than twice (two places only: announcement bar and reassurance line 1, like the logistics info card of `peu-de-texte.md` §3; an occasion deadline replaces that of the reassurance, does not add to it), timer, counter, quantity selector (the bundle does the job), two buttons of equal weight, signup window, video starting with sound, ticked paid option, "new store" admission, scary legal sentence.

## Impulse buy (funny product, gift, low price)
If a question remains open at click time (size, delay), momentum breaks: its answer is above the button, per the single rule of budget line 13 (return and other objections: just below) (ESTIMÉ, announced by a practitioner; application to the first screen: HYPOTHÈSE). For a funny product, what is bought is others' laughter: the reaction video as image 1 or 2 (HYPOTHÈSE to test). One-tap payment if active, checking it exists in the in-app browser. The right of withdrawal is stated without fear.

## How to capture (password-protected store: the agent NEVER types this password)
1. **Theme capture tool of the Shopify connector** (if connected and authorized by the owner) on the theme copy, at 390 px wide. This tool can also return a preview address of the copy that opens in an automated browser without a password (VÉRIFIÉ on a real store on 27/11/2026): measure there.
2. Otherwise, **preview link shared** by the owner from the admin, or **captures sent by them** at the requested height (iPhone: screenshot of the page, page area height in capture pixels divided by 3 on a 3x screen 1170 px wide; both bars excluded).
3. Otherwise: "mesure non faite" written in the output, criterion lost on the grid, never an estimated height instead.

## How to measure (redo on each page)
1. Open the PREVIEW of the copy at **390 x 664** (Playwright or dev tools), then at the height recorded in the in-app browser if known; close windows without accepting anything. Page loaded, without scrolling.
2. Record the vertical position (px) of the bottom of the image, proof, title and price, then of the button, the BOTTOM of reassurance line 1 and the bottom of objection no. 1, with the preselected bundle, then with the biggest bundle; note whether the sticky bar appears when the button leaves, and the height of each block of the budget. 844 px is noted separately, as "full screen", for reference only.
3. Count visible words and distinct prices to pay, per "Words and sizes".
4. **Test on a real phone, from the ad preview** (action of the owner: preview sent to their phone from the ad manager, page opened in the app's browser): record the visible height and the date, say whether button and reassurance are seen without scrolling, whether Apple Pay and Shop Pay appear (they may be missing in some in-app browsers: HYPOTHÈSE to check; if missing, nothing promises one-tap payment above the button), and push a bundle to the payment screen without paying.
5. Write the measurements with date and device in the output; they give the points of the two levels of the grid's "First screen measured" criterion; each measured height replaces the "to measure" line of the budget. The recorded height is also written in the project's STATE, for the following pages.
