# Outline of OFFRE.md (numbered sections cited by the other skills)

Load before writing or reworking `<dossier de la boutique>/strategie/OFFRE.md`. Written on 2026-11-28 for ecom-offre 0.1.0, revised on 2026-11-28 (operator review), completed for 0.3.0 (25-line summary, appendix, range, discrepancy grid, bundle struck-through price, wheel and payment) and for 0.4.0 (disputes, quote sensitivity, social contributions, repurchases, Chinese New Year). Example filled in line by line: a real case not published here. Numbers 0 to 9 never change: the page, ads, Google and e-mails cite them (reading contract). Each figure carries its label; each section says « fini quand » (done when). Section titles below are written in French in OFFRE.md.

## File header
Title, owner (agent or skill that wrote it), version date, line « remplace la version du <date> » if it is a rework. Then, mandatory:
- **Verdict in one sentence**: the offer holds, or not, and why. If no ordinary tier passes the best plausible CPA: « pub froide perdante sur ce trafic » at the top, then the three choices (redo the offer: price, content, cost; reserve ads for the traffic that leads to the biggest bundle; organic only).
- **Truth line, as a range**: « CPA plausible de A € (meilleur cas) à B € HT (central, lecture prudente) : profit par vente du palier présélectionné de X à Y € ; CM2 pondérée Z € ; ROAS d'équilibre du mix de paliers R (encaissé / pub HT) », output of the script; if the script says the verdict is sensitive to ±0.5 conversion point, both readings are written; in the VAT worst case too as long as the box is not settled. Never « perd Y € par vente » written as an observation: it is an ESTIMÉ on a generic benchmark.
- **Summary for the owner, 25 lines at most**: verdict, truth line, table of tiers with 6 columns (tier, price, collected, CM2, max CPA excl. tax, kept or not), then the 3 decisions that weigh the most in euros, each with its cost and the proposal. The rest of the decisions goes at the end of the file. If the store was not read: the « boutique non lue » line comes before the verdict (`lire-la-boutique.md` §5).
- **Target length**: sections 0 to 9 in about 12 KB, excluding the JSON block; the script's raw outputs (full tables, alerts, fragile inputs) go in the appendix at the end, cited by the sections. Short mode: only the sections of the SKILL §2 bis table are rewritten and dated, with the header summary.

## 0. En tête
- Date, overall label (« non validé sur ventes réelles » as long as 0 orders), ceilings read (budget and ROAS, the store's DECISIONS.md, with their date; not written: default of `expert-ecom/references/parametres-projet.md`, said as such), supplier origin and tax status (same rules), box « TVA du flux d'import : tranchée le <date> par <qui> » (or « à trancher »), files read with their date (`lire-la-boutique.md` §1), missing files and the skill that produces them.
- **The owner's words**: one line per word of the owner taken from retours.md (date, short quote, what it decides).
- Discrepancy table with the 11 fixed lines of `lire-la-boutique.md` §4 (number of models or variants included), each line « aligné » or « écart », each discrepancy with the version kept and what remains to be aligned; number of mechanics in place and which to suspend if more than two.
- Done when: no file read without a date, the 11 lines present, no discrepancy without a kept version.

## 1. Véhicule et prix d'entrée
- Point A and point B in the counted words of the customer (study section 5 and verbatims), audience targeted by each offer, entry price and what it brings in, compared market price (dated source).
- Done when: you know whom each tier addresses and why that price.

## 2. Paliers et coûts réels
- Per tier: units, price, price per unit, content (variants of choice), extra benefit, shipping of the common parcel (dated quote or HYPOTHÈSE), customs categories, customs value, parcel, bonus and its cost, shipping charged, average discount.
- Struck-through price: no price-drop strikethrough; a BUNDLE strikethrough is checked on the three points of `construire-offre.md` §6 bis (N x unit price displayed the same day, said on the page, without percentage or words of reduction): compliant, it is cited (decision, date, « conforme à §6 bis »); non-compliant, the gap and its fix go in the Décisions attendues. The text written by the skill remains « X € de moins qu'à l'unité ».
- Done when: each cost has a source or a HYPOTHÈSE label with the worst case computed.

## 3. Marge par palier, CPA maximal, ROAS d'équilibre et présélection
- **Dated ```` ```json ```` block**: the script's full input (`couts-par-palier.md` §6). The script reads this block: `python scripts/offre.py OFFRE.md --trafic=<source>`.
- Script output per traffic source, central, worst case separate parcels (without quote) and **VAT worst case (columns « CM2 pire cas TVA » and « CPA max HT pire cas TVA » mandatory as long as the VAT box is empty)**.
- Line « mix des paliers : attendu (HYPOTHÈSE) ou réel lu le <date> » and, below, the three ROAS of the tier mix (break-even, target, loss of 20%), plus the ceiling of the cost of an add-to-cart (script output, `juge-rpv.md` §2; it is not the store's MER), with the date of the next recalculation (2 weeks or next offer change).
- Offer in place and proposed offer side by side (content, price, shipping, guarantee, bonus, computed CM2, break-even ROAS) when redoing the offer: never a ROAS "announced" by a source.
- Under the table: wheel in two columns (expected share and 100%), sensitivities (one point of payment fees; +10% on purchase and shipping; ±0.5 conversion point of the best case, with the price bracket used, `couts-par-palier.md` §5 bis), creator code per source (discount + commission) if there is one, payment rate and its source (plan read, or HYPOTHÈSE), disputes (rate, fees, cost per tier), social contributions (sum and its dated terms), max CPA with repurchases only if `reachat_60j` is measured on 30 customers.
- The line `palier | CM2 € par commande | ordinaire (règle de la grille) | retenu ou non, pourquoi`, the preselection per traffic source (cold traffic rule included), the tolerated conversion drop that justifies it, the weighted CM2, the gap with the owner's decision if there is one, the position relative to the ROAS ceiling and the plausible CPA.
- Done when: the preselection is computed and stated (or « aucune : pub froide perdante »), the JSON block is present and dated.

## 4. Paquet de valeur et bonus
- Each bonus: what it is (named exactly), the counted objection it answers, its cost, its category, its state (exists, to be created, by whom), « ne pas annoncer avant qu'il existe », and the "with or without it" test planned in section 9.
- Cart options (`construire-offre.md` §7 bis): each one, its real service, its price, « non cochée », or « aucune ».
- Done when: no displayed bonus is still to be created.

## 5. Garantie et retours
- Exact promise, duration, conditions, who pays the return, return address, legal baseline cited separately, partial return of a bundle (price per unit paid), standard shipping refunded on withdrawal, stockout of a variant, cost of strong risk reversals (script output), decisions expected from the owner.

## 6. Livraison et seuil de gratuité
- Shipping cost per tier, threshold and the script output (cart that just reaches it, CM2), displayed delivery time and its source, express option, Shopify settings the store agent must make.

## 7. Raison d'acheter maintenant et calendrier
- Urgency line in place (exact), and the calendar by period (dates, mechanic, end, preparations), cut-off dates computed by script; product from China: Chinese New Year closure and order deadline to the supplier (`calendrier-offres.md` §5 bis); pre-order: shipping date written, charge, cancellation (§5 ter); a season specific to the product on the model of `exemples/calendrier-saison-ski-2027.md`.

## 8. Après paiement
- Moments used (cart, post-payment, thank-you, e-mail), offer for each with its exact wording (no strikethrough or percentage on a new store) and the button text (« Ajouter pour X € »), floor price and kept price, 2nd offer (only after a yes and after 30 orders, `apres-paiement.md` §2) or « aucune », transmission of the order to the supplier after the window, consistency with the tiers, app needed and its cost (owner approval).

## 9. Tests prévus et juge
- Ranked tests (one change per test), hypothesis, variants, measure (profit per visitor; profit after ads per 1,000 impressions if the offer is written in the creative), measurement method per version (UTM, cart attribute, `juge-rpv.md` §4 bis), entry price method (§4 ter), threshold (30 orders per offer AND 20% gap) or stop date, planned decision; for each: « non jugeable avant N commandes cumulées », N and the estimated duration; what the written ad budget (the store's ceiling) can and cannot judge; detectable gap with the expected traffic; budget benchmarks from training courses written next to the ceiling, never in its place; « valeur client non mesurée » as long as the 60-day repurchase is not measured on 30 customers (`juge-rpv.md` §2 bis).

## Fin du fichier (end of file)
« Décisions attendues du propriétaire » (numbered, ranked by euros at stake, each with its cost or risk; the first 3 repeated in the header summary), « À relire dans Shopify » (if the store was not read), « Ce qui ferait changer l'offre » (quote, first sales, SIE's answer on VAT...), then « Annexe : sorties du script » (command run, date, raw tables and alerts).
