# Quick decisions: if X then Y

Load for a numbered situation to settle fast. Written on 2026-11-28. Figure thresholds: ESTIMÉ (benchmarks stated by courses, `SOURCES.md`) unless mentioned; they situate, the owner's written decision and the real calculation decide. Ad cut thresholds are those of ecom-ads, not these.

## 1. Before the sample
| If | Then |
|---|---|
| Fewer than 3 lasting advertisers in the target country (HYPOTHÈSE threshold) | gate 1 ORANGE at best: find the reason, or organic test only, or another product |
| Many ads in another country, almost nothing in the target country | do not conclude "place up for grabs": find out why (VAT, season, habits) and write it before any test |
| The ROAS needed to lose nothing exceeds the cap of DECISIONS.md | no paid ads as is: cost lever, bundle, price, or another product; never "we'll see by testing" |
| Cap below 1.15 times the floor of the decision column (micro with ad VAT, base weighted fees: under 2.09 as long as flow VAT is not settled, under 1.71 if settled as not due; re-read in the script output) | de facto structural ROUGE, said once at the top: two written choices to the owner (`expert-ecom/references/economie-unitaire.md` §4); in mode (a), still rank the candidates (`validation-5-portes.md` §2) |
| The same product shows on Google Lens at a landed price at most equal to 50% of ours (same quantity; Solo at €89: €44.50 or less) | gate 3: mechanism or bundle that counters it; otherwise ROUGE in paid, ORANGE in declared organic (`validation-5-portes.md` §3) |
| A single old ad at the advertiser, no new creative for weeks | it does not count for the 30 days: possible "zombie" ad |
| The advertiser leaves almost all their launched ads active | they cut nothing: duration proves nothing, count their relaunched and duplicated creatives (`veille-produit.md` §2 point 4 bis) |
| Worst announced or measured lead time over 20 working days | "long lead time" red flag in paid: faster line or EU warehouse quoted, otherwise organic only (`validation-5-portes.md` §4) |
| Product on the payment provider's prohibited list | REFUSÉ; restricted: prior written agreement of the provider, owner's action (`grille-produit.md` §3) |
| No bundle takes the basket above €30 | reserved for organic, or sold as an entry product beside another |
| Window already open for a short-season product | learn without buying stock, and the test title says so |
| Health red flag or brand copy | REFUSÉ, without score |
| Supplier not answering on duty, DDP or IOSS, or the GPSR operator | the calculation keeps the worst case; gate 5 waits for the written answer (no charges at the door, named EU responsible) |
| Supplier listing under 20 reviews | no ranking by rating; two samples |
| The only serious seller is a giant brand | look for a recent, mid-sized competitor that also sells; otherwise mechanism or sub-audience, otherwise pass (`grille-produit.md` §3) |
| The product only takes off in the United States | "too early" risk: gate 1 ORANGE, nothing paid before proof in the target country |
| Neither of the two time windows (recent, same period) | gate 1 ORANGE at best; keep the line and review in the month that comes back (`veille-produit.md` §2 bis) |
| "TVA du flux tranchée" box empty | decision on the worst-case column of `scripts/porte2.py` (floor 1.82 at weighted fees); the question to the SIE or an accountant is an owner action, lever 4 of `validation-5-portes.md` §7 |
| A tier exceeds €150 per parcel | written DDP quote before any sale; without it, script worst case; propose a tier under €150 to ecom-offre if the calculation shows it |
| Break-even ROAS between 0.9 and 1 times the cap | ORANGE "au bord" (on the edge), never VERTE: a gap in shipping or CPM flips the decision |
| "Organic only" decision | gates 2 and 5 as organic (`validation-5-portes.md` §2 bis and §5 bis); hours per week asked of the owner |

## 2. After the sample
| If | Then |
|---|---|
| Sample not matching the photos | REFUSÉ for this supplier, sample from the backup supplier |
| BLOQUANT defect confirmed by measurement | gate 4 ROUGE; other supplier or other product |
| Real lead time longer than the supplier's announcement | the displayed lead time becomes the measured one; the window deadline is recomputed |
| Sample arrived by express | quality judged; lead time still ESTIMÉ until a shipment on the standard line |
| One size that does not fit everyone | measured size displayed in cm and restricted audience written, or REFUSÉ if the measurement contradicts the promise |

## 3. During the test without stock (reading Shopify figures, ad thresholds are in ecom-ads)
| If | Then |
|---|---|
| Clicks but no add to cart | page or trust: ecom-page-produit |
| Carts created, no payment | the block is at payment (total price, fees discovered late, offer): ecom-offre and ecom-page-produit |
| Sales, but slightly under break-even | first adjust the offer or price; the product is stopped only afterwards |
| More than 8% refunds, or average rating under 3.5 | budget frozen at its level; look for the cause in the bundle, promise or lead time |
| Disputes approaching 1% | stop scaling, proactive support, parcel tracking |
| Parcels slower than the displayed lead time | waiting customers are warned before they write (the owner sends); stop selling with that displayed lead time |
| Cash run dry | all ads cut, emails and support kept (`expert-ecom/references/tresorerie.md`) |
| A competitor takes up the product | answer with what they cannot take up quickly (new creatives, real proof, better thought-out bundle), never with a price cut alone |
| Every week of the test | perceived value check, market price and lead variant stock redone (`veille-produit.md` §6 point 6); the verdict is re-read in the next sheet if one moves |
| A seller of the same product appears at most at 50% of our price (same quantity, shipping included) | gate 3 goes back to ORANGE; cold ads no longer scale until the mechanism or bundle countering it is written |
| The lead variant is out of stock at the supplier | ads for that variant cut (the owner), backup supplier contacted; never sold without confirmed stock |

## 4. Course budgets against the owner's cap
- Courses announce €5,000 to start, €100 per test day, €50 per day in a shared-budget campaign: ESTIMÉ (stated by courses and lives). The operator guide read on 28/11/2026 adds a minimum €2,000 cash ("lottery" below) and says nothing is launched on Meta with €300; the same author gives €50 per day in their text and €100 per day in their video; their per-creative procedure cuts a creative at €50 spent without sale and at €100 under a ROAS of 1.2 (ESTIMÉ, stated). The cap is read in each store's DECISIONS.md, never copied from another (example: €150 in total); without a written cap, default of `expert-ecom/references/parametres-projet.md`.
- Update read on 28/11/2026 (video by the same author, December 2025, more recent than the €100 per day video): they say they prefer €50 per day after many launches, and their procedure only gives its first scaling verdict on day 4, at €200 cumulative (ESTIMÉ, stated; day-by-day thresholds and new indicators: ecom-ads, `references/recettes-operateurs.md`). CALCUL (calculation): €150 stops this test on day 3, before that verdict.
- What €150 buys in these recipes (CALCUL of 28/11/2026): 3 creatives taken to the first cut threshold of the per-creative procedure, or a day and a half of the €100 per day test. None of these recipes is applicable: the sheet writes it at the top, the gap is presented to the owner, never imposed one way or the other (common rule 5: the cap of DECISIONS.md is authoritative). The detail of test recipes remains with ecom-ads.
- Rule: with €150, you learn a hook and a click; you neither validate nor condemn a product. The sheet says so before any plan, and gate 5 cannot be VERTE on this budget alone.
- A plan asking for more than the cap: brought under it, or marked "dépasse le plafond, accord du propriétaire requis".

## 5. Stopping a product
The stop figure is set in writing before the first expense, and respected the day it is hit; getting attached to the product and continuing to pay without signal is the most expensive mistake after cash flow (`expert-ecom/references/erreurs-debutant.md`). A stop is an owner decision, prepared by a dated sheet: what was learned, what it cost, what the next sheet changes. A day without sales does not make a stop: the stop figure covers a duration or amount written in advance (ecom-ads).
