# Display bundles: cards, preselection, variants, labels

Version 0.16.0, 2026-11-28 (history: `CHANGELOG.md`). BUILDING the offer (tiers, shared-parcel costs, margin per tier, maximum CPA, break-even ROAS, rejection of a tier, bonus, guarantee, delivery threshold, post-purchase) moved to **ecom-offre**, which writes it in `strategie/OFFRE.md`. This file only says how the page DISPLAYS it. Real prices come from OFFRE.md, never from this file or the page. Examples collected on 27-28/11/2026 (Black Friday period: discounts more frequent than in a normal week).

## 1. What the page reads in OFFRE.md (and what it does if missing)
- §1 entry price · §2 tiers and contents · §3 margin per tier and preselection by traffic source (with the calculation) · §4 existing bonuses · §5 guarantee and returns · §6 delivery and threshold · §7 reason to buy now and dates · §8 post-purchase offer. The page quotes the section numbers and the date of OFFRE.md in its output.
- **OFFRE.md missing, or without a calculated §3**: the page sets no price or bundle itself; it is written in PREPARATION mode, cards as `[À COMPLÉTER : OFFRE.md §2-3, ecom-offre]`, and the output says at the top "offre à construire avec ecom-offre". Grid: blocker 8.
- **A rejected or kept tier** is decided in OFFRE.md only (ruling of 2026-11-28: the rejection rule at target ROAS no longer lives here; OFFRE.md is authoritative). The page never displays a tier OFFRE.md marks rejected, and flags to the owner a tier displayed in Shopify that is not in OFFRE.md.
- **Gap between OFFRE.md and the store** (variant price, automatic discount, delivery threshold): OFFRE.md wins, the gap goes at the top of the output, the correction in Shopify is an action of the owner or the store agent.

## 2. Expert display rules
1. 2 or 3 cards. Each card: name, total price, price per item, real saving written as a sentence ("tu économises 10 €"), who it serves ("pour toi", "pour toi + 1", "toute la bande"): cards are differentiated by value and audience, not only by price. Layout in the first screen: total large; price per item, saving and price jump as a smaller sentence below, outside the count of the 4 prices to pay (`premier-ecran.md`, "Mots et tailles").
2. Each offer has its audience: the group or gift bundle is a separate angle, with its own ad; that ad's link preselects this bundle (`mise-en-oeuvre-shopify.md` §4). Preselection by traffic source comes from OFFRE.md §3.
3. **Preselection** (common rule, same words in ecom-offre and ecom-page-produit): preselection = the card with the highest margin in euros per order among the bundles an ordinary buyer may want (often the middle one; never chosen at the lowest break-even ROAS), written with the calculation, then A/B test no. 3 decides; a written owner decision prevails (applied, margin gap noted). Here: the page copies the calculation line of OFFRE.md §3 into its output, without redoing the calculation; "ordinary" = purchase size counted in the study (section 13) or scene of the ad that brings the visitor; without either, the middle bundle as HYPOTHÈSE, and A/B test no. 3 becomes a priority. Why never at the lowest break-even ROAS: that ROAS is generally the smallest bundle's, the rule would preselect the single unit, against the goal (basket and margin per order).
4. Labels. Seller's choice (allowed): "Recommandé", "Idéal à deux", "Idéal pour offrir". Factual: "Meilleur prix par unité". Proof: "Le plus choisi", only when sales prove it. Never "Le plus vendu", "N°1" or "Populaire" on a store that has not sold.
5. The price jump is written to the cent on the card ("+9,90 € pour la 2e"), never in the main price line: the small jump against the gain tips it (ESTIMÉ, announced by an e-commerce coach, video of 24/10/2026).
6. The price line under the title shows the entry price ("dès 19,90 €") or writes the quantity first ("2 pour 34,80 €"): the visitor who wants one must not believe the bundle total is the price of one piece (13 simulated visitors out of 15, test of 28/11/2026, ESTIMÉ).
7. No two almost equal amounts side by side (in the test of 28/11/2026, a saving displayed one cent from the neighbouring bundle's price was read as a price); prefer "15 € l'unité" or "tu économises 40 €" to "-39,97 € vs unité".
8. The unit price of the largest bundle must really drop on screen; otherwise, flag it to ecom-offre (defect seen at Doofus, almost nothing gained between 2 and 4, VÉRIFIÉ 28/11/2026).
9. Two mechanics at most displayed at once (bundles + delivery tier), otherwise the customer calculates (HYPOTHÈSE, to test); OFFRE.md counts the mechanics.
10. **Struck-through price**: single rule of `legal-fr.md` (new store: no struck-through price before 30 days of price charged; on a bundle, "X € de moins qu'à l'unité"). Finding of the simulated-visitor test of 28/11/2026: 6 simulated visitors out of 15 read the multiplied and struck-through unit price as an inflated promo (ESTIMÉ); a saving as a sentence avoids the calculation.
11. Discount applied automatically in the cart, and say so ("remise appliquée automatiquement").
12. Choice of variant AND size for EACH unit of the bundle, as thumbnails (§3; seen on high-traffic sock and clog product pages, captures read on 28/11/2026); pre-filling allowed only with all-different variants, visible and editable before the button (never hidden, never the same twice by default); a line says whether the customer can take the same one twice.
13. One offer pushed, the same everywhere: the sticky bar and the final block's button take the selected bundle, or clearly say they change it.
14. One commercial unit named everywhere ("la bouteille", not sometimes "la gourde"); the variant has its own distinct word, the same everywhere ("visage").
15. Card audience: when SKILL.md §2 ter applies (gift, payer who is not the user), card names also speak to the giver ("1 pièce", "à deux", "la bande"); "pour toi" alone excludes the parent.
16. A bonus is displayed only if it exists in OFFRE.md §4 (defined object, in stock); never an invented "valeur de X €", never a "cadeau mystère".

## 2 bis. Card order: a test variant, not a rule
Three orders are seen on pages read on 28/11/2026: ascending bundles (1, 2, 3), largest bundle first, or a jump 1, 2, 4 named "famille" (ESTIMÉ, announced in an apps video). Preselection stays that of OFFRE.md §3 (highest margin per order); the reversed order and the tier of 4 are variants to propose to ecom-offre and test at the volume of `diagnostic.md` §5, never a preselection change decided by the page. The video's author preselects the best-selling bundle: our rule remains margin, the other is noted as a variant.

## 3. Visual variants
When variants differ to the eye (pattern, face, colour): clickable photo thumbnail per variant, name describing what you see ("Le Moustachu"), no internal code; on phone, the active thumbnail's name written above the row (13 px at least) is enough, full names go in the variants gallery image; the choice changes the main image; in a bundle, one thumbnail per item and the preview of the chosen items together before the button; a gallery image shows all variants side by side. Drop-down list of names only: forbidden (15 simulated visitors out of 15 cited it as blocking, test of 28/11/2026, ESTIMÉ). More than one row of thumbnails: test a collection page (`pages-dediees.md` §2). Thumbnails follow the visuals rule (`shot-list.md` §2).

## 4. Library of observed mechanics, and their honest display (VÉRIFIÉ 27-28/11/2026 on the stores cited)
The choice of a mechanic is made in OFFRE.md (ecom-offre); here, only how to display it without deceiving.
- Stacked 1 / 2 / 4 cards with price per item and saving (Leonie & Co, Snov, Blockhead, Doofus): compare with the real unit price x n, never with a price never charged.
- Price jump written plainly: exact to the cent.
- Bundle presented as a gift ("un pour toi, deux à offrir": Brick, Maison Corval): real date displayed, very strong in November-December.
- The Nth free (3 + 1: Snov, Arcticore, Sohuma): true end date, no inflated struck-through value.
- Progressive discount per item (LastObject): schedule displayed, simple.
- One add-on on the product page (Ridge, Typology, Maison Corval): only one, never pre-ticked if paid.
- Gifts offered as thumbnails (Maison Corval, Blume): "offert", without invented value.
- Cart tiers (free delivery, then gift added automatically at €0: Ridge, Typology, Kiikio): real thresholds, a single threshold.
- Summary of the composed pack (Snov): exact total.
- Offer after adding with "Non merci" just as visible (Leonie & Co): real price.
- Optional paid personalisation (Loop): unticked.
- Cart options at nearly 100 % margin (parcel protection, priority processing, gift wrapping), which a training course lets pre-tick according to strategy (ESTIMÉ): never ticked, price visible, a real service behind (`legal-fr.md`, "Option payante cochée d'avance" line); only one at a time in the drawer, measured like any upsell. Their price: ecom-offre.

## 5. Gift and group (triggers to check in the study, HYPOTHÈSE as long as not counted)
- Gift: show unboxing AND use (`types-produits.md` §2, gift situation); order deadline calculated on the maximum delay (calculation: ecom-offre, `references/calendrier-offres.md` §2); size translated for the giver; exchange after the occasion and gift receipt without price only if OFFRE.md §5 provides it.
- Group: one person orders for everyone. Cards follow OFFRE.md's bundle sizes (aligned with the study's group sizes); display the total and price per person for the most frequent size; each chooses their variant; who receives the parcel; single parcel or risk of separate parcels said in the cart. Never a bundle that leaves a group member out: without a card of the right size, a line under the cards says how to order beyond the largest bundle ("vous êtes 8 ? 2 lots de 4 : X €", amount taken from OFFRE.md) with the price per person.
- Quantified counter-example of an example store that does not convert: a real case not published here.

## 6. Dated event (Black Friday, Christmas, sales): the page follows OFFRE.md's calendar
The offer, its discount and dates are decided in OFFRE.md §7 (ecom-offre, `references/calendrier-offres.md`); the page only displays them, adding nothing.
- **A single end date, the true one, everywhere** (announcement bar, card, cart, e-mail, ad); on the day, the page returns to the normal price: dated check in the output, with who does it (owner or store agent). An extended offer is said "prolongée jusqu'au JJ/MM", never through a restarting timer.
- **Reference price**: "-X %", "jusqu'à -X %", "prix en hausse demain", "valeur X €" only with the reference price or the proven fact (`legal-fr.md`, struck-through price); store with fewer than 30 days of price charged: the saving is written on the bundle or gift, never as a struck-through price.
- **Expensive product**: the discount can be written in euros rather than percentage when the amount speaks more (ESTIMÉ, announced by a 2024 Q4 agency guide, mostly North American data); only one of the two formats on a card.
- **Christmas shipping deadline**: calculated on the MAXIMUM delay (`confiance-et-paiement.md` §8); once past, the page says so and offers the gift card if OFFRE.md provides it.
- **No new page nor page test during the event**: the same guide advises not testing a new offer during Black Friday (ESTIMÉ); extend it to the page (method HYPOTHÈSE): the product page that passed the grid before the event is used, a redo waits for the end.
- Never: "édition limitée", "dernière chance", "stock limité" or a "vérifier s'il en reste" button without a real limit (`expert-ecom/references/pratiques-refusees.md` §2).
