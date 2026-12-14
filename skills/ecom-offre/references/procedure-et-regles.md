# Procedure, fixed rules, edge cases and checks: full text

Read from SKILL.md §0, §2, §2 bis, §4, §5, §7, §8 and §10, at the step concerned (SKILL.md keeps the conclusion).

## 1. Full procedure (SKILL.md §2) and detail of the answer header (§0)
3. Verdict in one sentence (the offer holds or not, and what makes it hold), then the truth line as a range: "CPA plausible de A € (meilleur cas) à B € HT (central, lecture prudente) : profit par vente du palier présélectionné de X à Y € ; ROAS d'équilibre du mix de paliers Z (encaissé / pub HT, pas le MER de la boutique)". The central is a generic benchmark, never a forecast or a finding; "pub froide perdante" holds on the best case alone, and is written with its two readings when ±0.5 conversion point flips it (`references/couts-par-palier.md` §5 bis).
4. Priority: common rule 3 (§9). "Established legal" = VÉRIFIÉ rule; a point in legal HYPOTHÈSE (simultaneous two-price test, fairness detail of a wheel) is not established: the owner's written decision applies, dated and flagged to be validated.
0. **Market and niche**: Market, currency, language, tax and legal status, supplier origin: read in the project; if not written: ask or present the options with their consequences, never "France" or "micro-entreprise" by default (this rule overrides the defaults of `expert-ecom/references/parametres-projet.md` for this skill). Write in the JSON block `marche`, `devise`, `tva_pire_cas_pct`, `statut_tva`, `origine`, `seuil_forfait_douane` (`references/marches.md` §1); price and tax, customs, payments, returns and market calendar: `references/marches.md`; structure, margin trap and regime of the niche: `references/niches.md` (all niches). Market or niche not covered: "à instruire" at the top, research on official sources, dated line added.
1. **Read today**, dated, the list of `references/lire-la-boutique.md` §1 (the last written decision is authoritative; owner's words from retours.md; store through the Shopify connector in read mode).
2. **Grid of 11 gaps** (same file §4): each line "aligné" or "écart" in section 0, retained version stated.
3. **Offer shape** (`references/construire-offre.md` §2); anchor and repurchases: §4 and §4 ter.
4. **Costs per tier** (`references/couts-par-palier.md`): quote of the shared parcel, shipping, discounts, wheel, bonus, creator code (discount + commission per source), payment read on the store, contributions as a dated sum, disputes, best-case conversion per price band (§5 bis). JSON input in OFFRE.md §3, dated block (only written file).
5. **Compute**: `python scripts/offre.py <boutique>/strategie/OFFRE.md --trafic=<source>` per source, `--pire-colis-separes` without quote, `--pire-cas-tva` as long as the VAT box is empty; never from memory. Read CM2, CPA max excl. tax, range, sensitivities (payment, quote, conversion), alerts, break-even ROAS of the tier mix.
6. **Preselection** per source (§4), `ordinaire` flags by the grid of `construire-offre.md` §4 bis; ROAS cap compared on the same base (ads excl. tax, unless base written in DECISIONS).
7. **Bonus**: one per counted objection, named, existing before display (`construire-offre.md` §5).
8. **Guarantee and delivery**: tenable promise, computed threshold, settings to do (`references/garantie-livraison.md`).
9. **Now and calendar**: market's commercial calendar (`references/marches.md` §6; `calendrier-offres.md` for France) and cut-off dates by script, Chinese New Year for a product from China, dated pre-order in case of stock-out (`references/calendrier-offres.md` §5 to §5 ter).
10. **Post-payment**: one offer, floor price, no struck price (`references/apres-paiement.md`).
11. **Tests and judge**: two versions at the same time, measure per version (UTM and cart attribute), 30 orders per offer, 20% gap, detectable gap (`offre.py --rpv`), offer written in the ad judged on profit after ads per 1,000 impressions, entry price in successive periods, "non jugeable avant N commandes" (`references/juge-rpv.md` §1 bis, §4 bis, §4 ter).
12. **Write OFFRE.md** following the outline of `references/modele-offre.md`, then the §10 check.

## 2. Short mode: a precise question on an existing OFFRE.md (SKILL.md §2 bis)
Short step 1: existing OFFRE.md and everything dated after it (STATE, DECISIONS, retours.md, store on the touched settings); grid reduced to touched lines. OFFRE.md absent, older than 30 days, or later decision that changes price, tiers or shipping: full procedure.

| Question | Mandatory steps | Rewritten sections |
|---|---|---|
| "free delivery from how much", shipping | 1, 4, 5, 8 | §6, summary |
| "what price do I set", pack price | 1, 4, 5, 6 | §2, §3, summary |
| "redo my packs", add or remove a tier | 1 to 6 | §0 (lines 1, 2, 11), §2, §3, summary |
| Black Friday, Christmas, sales, any date | 1, 9 (+ 4 and 5 if a discount or gift changes) | §7, summary |
| upsell, average basket | 1, 4, 5, 10 | §8, summary |
| guarantee, returns | 1, 8 (+ 5 if a reversal costs) | §5, summary |
| "my offer does not sell" | 1, 11 (`juge-rpv.md` §6 bis) | §9, summary |
| creator code, influencer, affiliation | 1, 4, 5, 6 (`--trafic=code_<nom>`) | §3, §9, summary |
| stock-out, supplier closure, pre-order | 1, 9 (`calendrier-offres.md` §5 ter) | §6, §7, summary |
Every touched section carries its date; a script alert outside the question still goes in the summary.

## 3. Fixed rules (copied from the common rulings, same words) (SKILL.md §4)
- **Preselection**: preselection = the card with the highest margin in euros per order among the packs an ordinary buyer may want (often the middle one; never chosen on the lowest break-even ROAS), written with the calculation, then A/B test n°3 settles it; a written owner decision wins (applied, margin gap noted). "Ordinary" is set by the fixed grid of `references/construire-offre.md` §4 bis, never by guesswork.
- **Cold traffic** (skill rule, cited by `expert-ecom/references/economie-unitaire.md` §3): a tier whose maximum CPA excl. tax is below the plausible best case is never preselected on cold paid traffic (the script discards it). If no ordinary tier passes: "pub froide perdante sur ce trafic" at the top, and three choices (redo the offer, reserve ads for traffic leading to the biggest pack, organic only). The checked card of unpaid traffic follows the ordinary preselection. The best case follows the basket's price band and the verdict is given with its sensitivity to ±0.5 conversion point (`couts-par-palier.md` §5 bis).
- **Struck price** (French rule; other market: `references/marches.md` §2 and §8): single rule of ecom-page-produit (`ecom-page-produit/references/legal-fr.md`): new store, no struck price before 30 days of actually practised price; on a pack, "X € de moins qu'à l'unité". PACK struck price (N x the unit price displayed the same day, said on the page, no percentage): allowed, a pack sale not being a price reduction within the meaning of L.112-1-1; rule, sources and meaning of "no struck price" in a check: `references/construire-offre.md` §6 bis.
- **Discounts**: never escalated; no wheel win or code makes a tier cheaper than displayed; a discount is written with its cost per tier; wheel in two columns (expected share as dated HYPOTHÈSE, and 100%), decision on the second; a wheel is an advertising lottery (L.121-20): displayed odds = set odds, rules accessible, win never tied to emails; a creator code counts its discount AND its commission (`construire-offre.md` §6).
- **Bonus**: announced only if it exists; never "cadeau mystère" or invented value; no object from another customs category in the parcel.
- **Thresholds and options**: a single free-delivery threshold; fees visible from the listing; no paid option pre-ticked, without real service, nor before 30 orders; one post-payment offer at launch (`construire-offre.md` §7 bis, `apres-paiement.md` §2).
- **Event**: no new offer tested the week of an event; no stronger discount later on the same product; expired offer removed the day it ends (`calendrier-offres.md` §3 bis).

## 4. References to load at the right time, full text (SKILL.md §5)
Each §2 step names its reference. Market and niche: `marches.md`, `niches.md`. Outside the procedure: "which offer works", "does not sell", CM3: `juge-rpv.md`; upsell: `apres-paiement.md`; any date within 6 weeks, Chinese New Year: `calendrier-offres.md`; write or resume OFFRE.md: `modele-offre.md`. Example played on the template: `exemples/OFFRE-fictif-consommable-2026-11-28.md` and its input `exemples/paliers-fictif-consommable-2026-11-28.json` (repurchasable product); COUNTER-EXAMPLE (offer that does not convert): a real case not published here. Product types: `references/exemples-par-type.md` (form model, never a source of facts: a store's facts live only there). Base: `expert-ecom/references/economie-unitaire.md`, `glossaire.md`, `pratiques-refusees.md`, `regles-datees.md`, `copy/preuves-et-objections.md`.

## 5. Edge cases, full text (SKILL.md §8)
- Product with no variant or multiple use (harness, lamp, appliance): no quantity pack; "composition" tier product + complement (`achat_supplementaire`, `couts-par-palier.md` §6) or post-payment offer. Consumable: duration of a container measured before the price (`construire-offre.md` §2). EU supplier: `"origine": "UE"` (neither duties nor VAT worst case). Caps, market, status not written: defaults of `expert-ecom/references/parametres-projet.md`, stated as such. EU: more than €150 in customs per parcel, customs-cleared quote; other market: country threshold and duties (`references/marches.md` §3). ROAS cap out of reach: said at the top, prices not dressed up.
- Store that has never sold: no "Le plus choisi", no price-drop struck price, no test settled, maximum CPA on the first order only.
- Supplier stock-out or Chinese New Year closure: honest pre-order (written shipping date, charge, cancellation, `calendrier-offres.md` §5 ter), never fake scarcity. Cosmetic in a tier or bonus: EU responsible person and CPNP notification first (`construire-offre.md` §2), otherwise outside the offer.
- Offer written in the creative ("1 acheté 1 offert" in the hook): the judge moves to profit after ads (`juge-rpv.md` §1 bis). Creator code: a separate traffic source (`--trafic=code_<nom>`).
- Import-flow VAT not settled (non-EU supplier only): VAT worst-case column; a tier that only passes at €0 VAT is said to "depend on VAT".
- Course benchmark contrary to a cap or rule: written as a sourced benchmark, never applied; gap in section 0. Any market: `references/marches.md` (price and tax, customs, payments, returns, calendar, status) and `expert-ecom/references/marche-pays.md` then `marches-monde.md`; several markets: one §2 and one JSON block per market; duties or rules not read: INCONNU stated, no invented figure.

## 6. Check before delivering, full text (SKILL.md §10)
- "Boutique non lue" on the first line if so; summary of 25 lines at most; sections 0 to 9 (or those of §2 bis); old OFFRE.md archived with a trace.
- Each cost labelled; dated JSON block; no alert ignored or figure from memory; contributions as a dated sum; payment read (or HYPOTHÈSE stated); sensitivities and disputes written; VAT box settled or VAT worst-case column.
- Grid of 11 gaps line by line; owner's words reused; two mechanics at most, or the gap quantified.
- Preselection per source with its calculation and the rule for each flag; range under the verdict and its conversion sensitivity; break-even ROAS of the dated tier mix, base stated; wheel in two columns; owner decision applied, gap noted; maximum CPA on the first order unless repurchase measured on 30 customers.
- §5: partial return, shipping refunded on withdrawal, variant stock-out, no "non portée" clause that cancels withdrawal.
- No non-existent bonus, struck price written by the skill, urgency without date, escalated discount, quantity dearer than a larger tier, unsellable anchor; tests "non jugeable avant N commandes"; dated rules.
- Tests: measure per version written (UTM, cart attribute, test orders); entry price by the method of `juge-rpv.md` §4 ter; no "real CPA" before 30 purchases.
- Re-read as a beginner (who does each action) and as a veteran (separate parcels, second category, returns, disputes, wheel, creator code and its commission, quote in dollars, Chinese New Year, pre-order, Apple Pay with no post-payment, offer written in the ad).

## 7. Boundaries, full text (SKILL.md §7)
- Display on the listing, cart, sticky bar: ecom-page-produit (reads OFFRE.md and cites its sections). Rejection or keeping of a tier: decided in OFFRE.md only (`ecom-page-produit/references/offres-lots.md` §1 refers here).
- Creatives and event campaign: ecom-ads. Emails, SMS, customer service replies: ecom-retention. Feed `sale_price`: ecom-google.
- "Do we launch this product at this price?", break-even, STOP or CONTINUER: decision-business (optional skill, if installed: decision-business (not published)) (`decision-business/scripts/chiffrer.py`, with `articles_par_commande` and `port_facture` of the preselected tier).
- Creates no discount, setting or app in Shopify and asks for no quote: it writes, the store agent or the owner acts.

## 8. Shortened passages of SKILL.md §0, §1, §3 and §10, original text
1. `Terminé = OFFRE.md sections 0 à 9 remplies, chaque chiffre étiqueté, présélection calculée par script, écarts et décisions attendues du propriétaire listés`. Short mode (§2 bis): `Terminé = sections du tableau réécrites et datées, résumé de tête à jour, script relancé`.
2. Store not read today: FIRST line "boutique non lue le <date> (cause) : réglages pris de <fichier, date>" (`references/lire-la-boutique.md` §5). Then each missing file and its skill (study: ecom-etude-cible; product sheet: ecom-recherche-produit; brand: ecom-marque).
5. Summary of 25 lines at most (verdict, truth line, 6-column tier table, 3 decisions ranked by euros), detail in the sections, script outputs in the appendix (`references/modele-offre.md`).
1. **Offer before ads**: if the CM2 of the pushed tier does not pay the plausible CPA, redo the offer (price, content, parcel) or the product, not the creatives.
2. **Profit per visitor**, never the displayed ROAS or conversion alone (`references/juge-rpv.md`).
3. **Cost of a pack = shared-parcel quote**, never N times the unit; without quote, central and worst case side by side.
4. **Give more before charging less**: a €0 digital bonus before a discount.
5. **One offer per audience**, one ad per offer, one link that preselects the right card.
6. **No customer below break-even**: discounts, wheel, delivery threshold and add-ons are computed together; none makes a tier cheaper than displayed.
7. **Real, dated, kept urgency, or nothing**; new store: a dated mechanic, not a percentage (30 days).
8. **Beginner: one variable at a time, two mechanics at most**; a budget of a few hundred euros judges no offer (`juge-rpv.md`: calculation redone on THE store's cap).
- Copy the old one into a dated archive folder (studio root) with a trace line, then write "remplace la version du <date>". Keep what is true and decided, under numbers 0 to 9; correct a false fact citing its source.
The skill that makes the margin: the angle brings the visitor, the offer decides how much they bring in. It writes `strategie/OFFRE.md` before the page and ads.  Base: expert-ecom.
