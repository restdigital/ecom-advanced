# Product page scoring grid (100 points)

Version 0.16.0, 2026-11-28. Total: 100 points. Thresholds and weights: HYPOTHÈSE of method, not calibrated on sales (review after the first campaign). Version history: `CHANGELOG.md`.
Score on 390 px captures, then 1440 px, of the **preview of a copy of the theme**. An HTML mock-up receives no score: return the list of points already lost and of `[À COMPLÉTER]`. If the request demands a figure, it is written « note INDICATIVE, maquette, sans valeur de publication ».

## Calculation rules
- **All or nothing per criterion**: a criterion is earned in full only if EVERYTHING it asks for is proven (capture, measurement in px, study line, test result). Except the criteria split below into written sub-points. No pro-rata points.
- **Not applicable (N/A)**: CLOSED list of 4 cases, no other. (1) Reviews: no real review exists, the block is absent. (2) Sizes: the product has no concept of size; never N/A if size is a BLOQUANT flaw. (3) Mechanism: the study counts 0 pre-purchase pain (cite the 0/N; the checker verifies it), the block is replaced by the demonstration; the N/A holds on the 0/N alone, a missing demonstration is lost on its own criterion. (4) Human 3-second test: on a draft only, noted « à faire par le propriétaire »; lifted before the optimised level, which requires it. The simulated 3-second test is no longer scored: as long as its calibration is missing (`diagnostic.md` §4, point 7), it remains an unscored diagnostic, like the 15-visitor test. Speed is never N/A: a theme copy always has a measurable preview.
- **Owner decision** (rank 2) that removes a required element (price per item, FAQ on the product page, price jump...): the criterion is LOST, never N/A, and the line says « écart du propriétaire, décision du JJ/MM ». Only the preselection has its own case (criterion "Preselection").
- **Removal order** of the first screen (`premier-ecran.md`) applied, with px measurement in support: the cut element (3rd benefit, price line) does not lose its criterion.
- Score = points earned / applicable points, as a percentage. Threshold: 85% (HYPOTHÈSE of method, not calibrated on sales; to review at the review after the first campaign). This threshold applies to the "optimised" level; the "test launch" level requires 0 of the 13 blockers below, 0 forbidden item and the "launch level" sub-point of the first screen measured (SKILL.md §0). The list of N/A is written under the score, with what will lift them; the checker verifies each N/A.

## Blocker: NON PUBLIABLE whatever the score
1. A forbidden item of section 5 of SKILL.md.
2. An untreated BLOQUANT flaw of the study (e.g. size not measured), except the written way out of `arbitrage-et-preparation.md`.
3. Central promise displayed without its real photo (e.g. « visible sous le casque »).
4. Seller not identified: business not declared, SIRET missing, address or contact missing.
5. Legal notices (with « EI » for a sole proprietorship), terms of sale, return policy or online withdrawal function missing (`structure-boutique.md` §4, `legal-fr.md`).
6. Mandatory product information missing: product safety (responsible operator in the EU, manufacturer, warnings), composition for a textile; or regulated category (cosmetic, supplement, toy, protection) whose obligations are not settled in writing (`legal-fr.md`).
7. Rights not verified: printed pattern or face, third-party brand, photos and videos.
8. Offer not built: OFFRE.md missing, or without margin and preselection computed per tier (§3, ecom-offre); or the page displays a tier, price, bonus or guarantee absent from OFFRE.md or rejected by OFFRE.md (rejection at target ROAS is decided in OFFRE.md, not here).
9. Payments not active: the store cannot collect money.
10. A visible internal marker (`[À COMPLÉTER]`, `[VISUEL À PRODUIRE]`, `[ÉCHANTILLON]`, `[MESURE]`).
11. Delivery to a country outside France without a dated country sheet (`legal-fr.md`, end).
12. Shipment from outside the EU without a written supplier answer on fees on receipt (taxes paid at purchase, or the amount), or this answer missing from the trust line.
13. Product whose appeal is visual or others' reaction (funny, costume, novelty gift) without a real photo or video of the product worn as image 1; or a generated scene of people wearing the product as image 1 or in the buybox.

## First screen (35)
| Point | Criterion | Points |
|---|---|---|
| 3-second test, human | 3 people outside the project, on a real phone, first screen shown 3 s; earned if at least 2 out of 3 answer the 5 questions correctly (what is it, how much for ONE, can you send it back, what do you think you will receive exactly, when and where will it be delivered?); one of the 3 has the profile of the giver when section 2 ter applies; answers noted word for word with the date (N/A on draft, case 4) | 6 |
| First screen measured, launch level (sub-point) | at 390 x 664 and at the height of the in-app browser if known (the smaller of the two), preselected bundle AND biggest bundle: image 1, proof (if it exists), title and price complete within the visible height; sticky bar present as soon as the button leaves; buybox button, bottom of reassurance line 1 and objection no. 1 complete before 1.5 visible heights (996 px at 664); positions in px, device and date written. Measurement at 844 px only = 0; measurement not done (`premier-ecran.md`, « Comment capturer ») = 0, never estimated | 3 |
| First screen measured, optimised level (sub-point) | button, reassurance line 1 and objection no. 1 complete within the visible height, same conditions; or, from about 100 recorded mobile sessions, at least 80% who reach the buybox button or touch the sticky bar (share and period written) | 3 |
| Promise | one line, desire no. 1 of the study in the customer's words, concrete result | 3 |
| Image 1 | the scene of the ad's hook (or of the avatar), sharp, at most 6 words on it, other images flagged | 4 |
| Readable price | entry price (« dès ») or quantity written first (or line removed by the removal order, each card carrying its price); at most 4 distinct prices to pay on the first screen, counted per `premier-ecran.md` (« Mots et tailles »: card totals, price line, button, struck-through price; price per item, saving and jump written as a sentence in the card are outside the count); no amount almost equal to another next to it; price jump in the card, not in the price line | 2 |
| Benefits | 2 or 3 lines of one line (the 3rd goes out first by the removal order, measurement in support), benefit before feature, customer's words, no price; the category's criterion no. 1 is there, or in the objection line | 3 |
| Button | a single solid button, price inside, 48 px high, express payment less visible | 3 |
| Reassurance under the button | secure payment + real logos of activated methods displayed by the theme setting, real delivery dates (or delivery time approved by the owner), returns in one line with who pays; in a gift period, order cut-off date in place of the date; delivered countries stated | 5 |
| Objection no. 1 | figured answer to objection no. 1 of the study, above the button if it is size or delivery time, just under the button otherwise (single rule of `premier-ecran.md`, line 13), at least 14 px, as contrasted as the price | 3 |

## Offer and price (15)
| Point | Criterion | Points |
|---|---|---|
| Bundles | 2 or 3 cards at the study's sizes, total price and price per item, saving as a sentence, jump to the cent, named audience (price per item, saving and jump as a sentence under the total: outside the count of the 4 prices of the "Readable price" criterion) | 4 |
| Variant choice | visual variants as photo thumbnails with a descriptive name, the choice changes the image, one thumbnail per item of the bundle, preview of chosen items; list of names only = 0 | 2 |
| Preselection | card with the highest margin in euros per order among the bundles an ordinary buyer may want, calculation written (never chosen at the lowest break-even ROAS), or written owner decision cited with the margin gap; badge only if proven | 1 |
| Final price visible | shipping fees on the product page and in the cart, total before payment, discount applied automatically, import duties and taxes stated if the shipment comes from outside the EU | 4 |
| Guarantee | real commercial commitment beyond the legal right (duration beyond the 14 days of withdrawal, or broader conditions), written in the terms of sale, figured, near the price; legal rights mentioned without being presented as an advantage of the offer (L.121-4 10°, `legal-fr.md`). Trade benchmark for the word "guarantee" to reassure: 30 days or more (HYPOTHÈSE); returns of 15 to 29 days without another advantage = « retours sous N jours », 0 on this criterion, without blocking | 3 |
| Urgency | true and dated, the same everywhere, or absent | 1 |

## Proof (18)
| Point | Criterion | Points |
|---|---|---|
| Reviews | real, dated, distribution visible, each one lifts a different objection (N/A case 1) | 5 |
| Demonstration | video or image shot by us that shows the product doing what the page promises, in real use | 5 |
| Sizes and measurements | measured on the sample, in cm, with a visual reference (N/A case 2) | 5 |
| Mechanism | 3 steps in images, "already tried" drawn from the study (n/N), named, proven (N/A case 3) | 3 |

## Objections and trust (17)
| Point | Criterion | Points |
|---|---|---|
| FAQ | 6 to 8 objections word for word from the study, short and honest answers, none duplicated with the mini FAQ, none that creates a doubt absent from the study | 3 |
| Comparison | against the solutions the study counts (already owned or tried, n/N, no invented category), 5 criteria including the category's no. 1, no unproven box nor « selon vendeur »; criterion no. 1 unproven, or fewer than 4 proven criteria: block absent, 0 points | 3 |
| « Pas pour toi si » (not for you if) | present, honest, without frightening sentences; no exclusion that sets aside a buyer or recipient of the study, limits written in figures | 1 |
| Final block | promise, the selected bundle, button | 2 |
| Real brand | in zero-proof mode, trust line under the payment logos (seller, town, country of shipping, fees on receipt), real contact tested, « Suivre ma commande », a single language, price in the « 19,90 € » format, express sheet | 4 |
| Consistency | a single value for each figure and each claim across the product page, drawer, checkout, policy pages, e-mails, images and ad; same price as OFFRE.md and the calculator; number of customers, number of reviews and rating consistent with each other and sourced (Shopify, review app); contradiction test passed (location, delivery time, cost, return, unit read side by side: no true fact contradicted further down) | 4 |

## Form and speed (15)
| Point | Criterion | Points |
|---|---|---|
| Little text | about 80 words at most on the first screen excluding menu and announcement bar, 2-line paragraphs, body text 16 px, price and conditions 14 px, labels 13 px, AA contrast | 3 |
| Length | under about 50 €, 7 blocks at most after the buybox; no block or line without its image or information; each question only once; logistics information per the map of `peu-de-texte.md` §3 (no more); variants shown in the buybox and one gallery image only | 2 |
| Visual consistency | 1 heading font, 1 body font, 1 action colour, same rounding and spacing | 1 |
| Images | same light, same background; no recognisable stock image; rights verified; compared with the sample | 2 |
| Speed | lab before launch: mobile Lighthouse on the preview of the copy AND on a base copy of the theme (same theme without our additions) the same day, 3 measurements each, median; earned if LCP, TBT and CLS do not regress by more than 10% against the base; field after traffic: web.dev thresholds (LCP 2.5 s, CLS 0.1, INP 200 ms), noted separately without changing the launch score | 4 |
| Nothing broken | each bundle, variant and the cart tested on phone; for each bundle, cart total = total displayed on the card, checked and dated at each change of price, discount or OFFRE.md (`mise-en-oeuvre-shopify.md` §4); no dead link, no default theme text (shipping fee sentence included), no other store's name, no spelling mistake | 3 |

## Score output
`Note : 68/86 applicables = 79 %, NON PUBLIABLE (blocage 2 : taille non mesurée). N/A : avis 5 (aucun client, bloc absent), test des 3 s humain 6 (brouillon, à faire par le propriétaire avant le niveau optimisé), mécanisme 3 (étude : 0/52 douleur avant achat). Perdus : démonstration 5 (pas de vidéo), tailles 5 (non mesurée).` Chaque point perdu, chaque N/A et chaque blocage donne une action et son responsable.

## Output in PREPARATION (without capture, no score)
Without a captured preview, the score does not exist: most criteria depend on a capture or a test. Return a single line, the **reachable ceiling** (plafond atteignable), to say whether 85% remains possible before publication.
- **Certain loss** (perdu certain): criterion whose lack is proven by a dated file, whatever the future capture (no sample so no measurement in cm; logos of an inactive payment; returns of fewer than 30 days on "Guarantee"; written consistency gap).
- **Not measured** (non mesuré): criterion that depends on a capture, a px measurement or a test not done. It counts neither as earned nor as certain loss in the ceiling.
- **Ceiling** (plafond) = (applicable points - certain losses) / applicable points, in %, rounded down to the integer.
- Output: `Plafond : 62 % (88 applicables, 33 perdus certains ; les 3 plus lourds : tailles 5, démonstration 5, réassurance 5). 85 % : impossible avant échantillon et paiements. Blocages : 2, 9, 13.` The criterion-by-criterion detail goes in an appendix, never at the top. No "earned" is counted without a capture, preselection included.

## Check of the store pages (pass or fail, outside the 100 points of the product page)
To run on the preview of the theme copy before any ad, at the same time as the product page score. A failed point = the store remains NON PUBLIABLE if it is marked (B), otherwise it is fixed before the first ad.
1. (B) Complete legal notices with « EI », host, contact; same name and address as the terms of sale and Shopify settings (`structure-boutique.md` §4).
2. (B) Terms of sale, returns, delivery, privacy present, without generic text that contradicts the product page (return period, delivery time, delivery threshold); terms of sale with the mandatory box of the legal guarantee of conformity and hidden defects (text set by the annex of article D211-2 of the Consumer Code, ESTIMÉ, `legal-fr.md`) and the mediator; IDU of the textile EPR (textile product) and of the packaging EPR when they exist, otherwise the box "who places it on the market" settled in writing in the base (`expert-ecom/references/legal-vente-fr.md` §4); same name and SIRET as `administratif/MON-ENTREPRISE.md`; each page reread with text in hand (`structure-boutique.md` §4, « Relecture »), a page not reread = not verified, never passed.
3. (B) Two-step online withdrawal function, accessible from the footer, the tracking page and the account, acknowledgement of receipt tested (`legal-fr.md`).
4. (B) Manufacturer and EU responsible person displayed on the product page (GPSR).
5. Home page that sends to the product page in one button; no expired promo, no automatic carousel.
6. Thank-you page with dates, tracking, contact and at most one offer; « Suivre ma commande » in the footer.
7. Contact tested (a message sent by the owner, reply received).
8. 404 and empty search that send to the star product page.
9. Consistency table `élément | page | valeur` filled in, a single value per element (`structure-boutique.md` §6).
10. "Real brand" list passed (`structure-boutique.md` §7).
11. (B) Settings ticked on the preview (`structure-boutique.md` §2, step 1): delivery = OFFRE.md, tax text correct (franchise: « TVA non applicable, art. 293 B du CGI », never « taxes incluses »), Markets limited to countries that have their sheet, checkout without account, notifications and sender in French.
12. Advertising events verified in the platform's test tool before the first ad that points to the page: product view, add to cart, checkout started, purchase, with the value in EUR (ecom-ads). Failed = no ad, not a publication blocker.
Output: `Pages : 10/12 ; échoués : 3 (B, rétractation sans accusé), 7 (contact non testé) ; NON PUBLIABLE`.
