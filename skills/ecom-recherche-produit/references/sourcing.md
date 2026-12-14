# Sourcing: supplier, agent, quote, sample, quality control, lead times

Load for « trouve un fournisseur », « agent », « devis », « j'ai reçu l'échantillon », and at gate 4. Written on 2026-11-28, revised on 2026-11-28 (review by a veteran), completed in 0.1.3 (parcels above 150 €, EPR schemes, AQL, landed cost, reference sample, variant stock), then in 0.1.4 (lead time thresholds, tracking number, bundle with per-unit variants). Reminder: the agent prepares the questions and the order; writing to a supplier or an agent, ordering and paying are the owner's actions.

## 1. When to change supply mode (switching rules, volume benchmarks ESTIMÉ, claimed by a training course, `SOURCES.md`)
Start from the least committing mode and only move up on the written signal; each switch changes the full cost, so rerun `scripts/porte2.py` with the new quote (landed cost, §3) before switching.
- **As long as the product has not passed gate 5**: direct shipping platform (AliExpress, CJdropshipping) or an agent that accepts small volumes, nothing paid in advance, once the sample is judged and the lead time timed on the standard line. What you accept: price and lead time less well held. What you refuse: stock "to get a better price".
- **If orders come in every day (benchmark: about ten)**: dedicated agent, for price, batch control and the insert in the parcel. A serious agent often refuses three parcels a day: do not approach them before.
- **If volume holds for several weeks (benchmark: 50 a day and more)**: a few hundred units paid in advance at the agent, to shorten lead time and avoid stockouts, only if cash allows it (`expert-ecom/references/tresorerie.md`).
- **If volume durably exceeds about a hundred a day**: stock at a logistics provider in the EU (delivery in a few days), after a written storage calculation.
Training courses say to go through an agent from day one and rule out consumer platforms (author opinion, ESTIMÉ); for a 150 € test, a platform is enough if the real lead time is measured, and the agent comes when orders are daily. Before raising the budget on a working product: the agent must be able to hold 2 to 3 times the day's volume, in writing (benchmark from a training course, ESTIMÉ).

## 2. Reading and ranking a supplier listing
1. Rating and NUMBER of reviews: under 20 reviews, the rating ranks nothing (a listing at 5.0 on 3 reviews has no statistical value).
2. The shop's positive review rate, age, number sold, number of stable variants.
3. Reviews with photos: customer photo against listing photo; list repeated defects (material, size, print, smell).
4. Description: material, dimensions, care, shipping country, announced lead time, shipping per parcel.
5. Risky variants: recognisable character or brand, face of a real person (red flags of `grille-produit.md` §3): removed or questioned.
6. Rank by: conformity proven by customer photos, then number of reviews above the threshold, then lead time, then price. The cheapest is never the first criterion.
7. Keep one supplier AND a backup (same product, another shop): a listing that disappears stops the store the same day.

## 3. What a quote request must get written (list of information, in simple English, written by the agent in our words)
- Exact link of the product and variants; targeted quantity per day (honest: "test").
- Unit price; MOQ (minimum order quantity) of the supplier and the agent; shipping PER PARCEL for each tier (do 1, 2, 4 units ship together?); preparation days, transit days.
- Name of the shipping line (the standard line of real customers, not express), last-mile carrier in France (La Poste or Colissimo expected) and tracking relayed up to delivery, with the real route and country of departure visible (hiding the origin is refused: `expert-ecom/references/pratiques-refusees.md` §5; tracking in the store's colours is accepted).
- Delay in providing the tracking number after the order: it must reach Shopify, then PayPal if PayPal is activated; without tracking sent, one author cites holds of about 20% of funds for several days (ESTIMÉ, claimed, July 2025 video; cash rule: `expert-ecom/references/tresorerie.md`).
- Bundle of a product with sizes or colours: can each unit of the bundle have its own variant in the same parcel, at the same shipping cost? (the buy box of a bundle requires it, ecom-offre and ecom-page-produit)
- PACKED weight and dimensions, per tier (they set the shipping cost, not the weight of the bare product).
- A video filmed in their warehouse, on a unit taken from stock, not the listing visuals.
- Quality levels: price and photos of each level offered by the factory (often 2 or 3: low, medium, high), and which one will be sent, in writing. Without this, an agent may quote the high one and ship the low one (ESTIMÉ, claimed by a trainer). The medium level is often enough: the choice is judged on the sample, not on price.
- Price and lead time of a sample.
- Who pays the 3 € duty and the 2 € EU handling fee (parcel of 150 € or less); shipment delivered duty paid (DDP), written in black and white, or under IOSS; will the customer pay anything on delivery (expected answer: no, in writing).
- Value declared at customs per parcel and per tier. Parcel above 150 €: neither 3 € flat duty nor IOSS; written DDP quote that costs the TARIC code and its duty rate, the import VAT and the carrier's customs clearance fees (`validation-5-portes.md` §2 point 1 bis).
- GPSR, for EVERY product (not only regulated categories): name and address of the economic operator established in the EU, and this address on the label or packaging. Without a written answer, the seller probably becomes responsible (HYPOTHÈSE, `expert-ecom/references/legal-vente-fr.md` §3).
- EPR scheme (filière REP) of the product and packaging (textile, toy, sport and leisure, furniture, electrical: `grille-produit.md` §4 bis): who places it on the market in France, their unique identifier (IDU) if they have one, Triman logo and sorting information planned or not (`expert-ecom/references/legal-vente-fr.md` §4).
- Material and fibre composition, dimensions (head circumference, length, weight), conformity documents if the category requires them.
- Origin of printed images (if the product carries any): generated, free or under rights.
- Return of a defective item: who pays, how. Level of control of each batch written in the quote: an AQL level of the sampling standard (ISO 2859-1), for example 0 critical defect, 2.5 major and 4.0 minor at general inspection level II, common values of inspection companies for consumer goods (ESTIMÉ, operator knowledge); the list of critical, major and minor defects of the product is written by us, the BLOQUANT one as critical.
- Available stock of each variant at the supplier and restocking lead time: a missing lead variant stops sales.
- Brand options (insert, packaging): for information only, nothing is ordered before gate 5.
Each answer is written « ESTIMÉ (annoncé par le fournisseur, date) » in section 6 of the record; it serves as a fallback, it is never worth a measurement.
**Landed cost per parcel** (coût rendu): purchase + shipping + duties or DDP quote + handling fee + payment, per tier, written in section 6. It is this, never the unit price of the supplier listing, that compares two suppliers and goes into `porte2.py`.

## 4. The sample (gate 4)
**Order (prepared by the agent, placed by the owner)**: 1 to 3 units, from 2 suppliers if possible; the best-selling variants and the riskiest one (light colour, fine print, largest size). The sample is **ordered like a customer**: same supplier, same carrier, same delivery option as real orders, delivered to the owner's address in France. A sample sent express (DHL, the agent's priority shipping) only measures quality: the lead time remains ESTIMÉ until an order on the standard line. Note the date and time of the order: it is the zero point of the lead time.
**On receipt, day 0:**
1. Real lead time = receipt minus order, in working days; note the line actually used (read on the label and tracking), the last-mile carrier, the state of the parcel and what the customer would have paid at the door (must be 0 €). Label: GPSR operator address present or not, fibre composition present or not.
2. Check photos next to the listing photos (conformity only). The shots for the page and ads follow `ecom-page-produit/references/shot-list.md`, not this file.
3. Tape-measure measurements, in cm, written (e.g. min and max head circumference, eye opening); material and composition label; smell, seams, print finish.
**Days 1 to 5: real use**: worn or used as the customer would (under a helmet, in the cold, washed if the label allows); what deteriorates is written down.
**BLOQUANT flaw**: both ratios are read in the latest ETUDE-CIBLE (without a study: « BLOQUANT présumé (ESTIMÉ) », SKILL.md §7). If one exceeds 25%, the measurement that settles it is made on the sample and written. Measurement confirming the flaw: gate 4 ROUGE. Lifting: single rule of `ecom-page-produit/references/arbitrage-et-preparation.md` §1, not rewritten here.
**Sample verdict**: compliant, compliant with a gap (to show on the page), or non-compliant (new supplier). Each measurement made by the owner on the object is VÉRIFIÉ (owner's measurement, date).
**Reference sample** (golden sample): the compliant unit kept is held by the owner, labelled (date, supplier, variant), never worn or sold; its measurements and check photos go in section 6. Each batch and each restock is judged against it, and a second identical unit can be left with the agent so they can compare on site.

## 5. Quality control in production (from the agent or stock stage)
Our steps, in the order in which money is at stake:
1. **Before paying a batch**: the defect list and AQL level written in the quote (§3) are authoritative; the BLOQUANT defect is classed critical (0 accepted). The "2% defects per batch" benchmark of a training course (ESTIMÉ) does not replace this level: it is compared, after the first batch, with our own measured rate.
1 bis. **Pre-shipment inspection**: from the first batch paid in advance, check by the agent or an inspection company, at the written AQL level, against the reference sample; its cost goes into the landed cost (amount INCONNU as long as no quote is requested).
2. **On departure day**: the agent sends a video of the opened carton and of 3 units taken at random, measured on the written defect and placed next to the reference sample; without the video, the batch does not leave (the owner approves).
3. **At each restock**: the check of point 2 is redone. A factory or agent can lower quality just when volume rises, and bad reviews then arrive in batches (ESTIMÉ, a trainer's observation); the agent commits in writing to warn of any change of material or factory.
4. **After delivery**: refund rate, rating, customer service messages and post-purchase form answers (ecom-retention) are read every week; if it rises or the rating drops below 3.5, the budget no longer rises and you go back to the batch in question (`sop-decisions.md`).
5. **Custom packaging**: only after gate 5; before, you pay for boxes that serve no purpose.

## 6. Lead times
- **Decision thresholds** (worst measured time, order to delivery, working days, standard line; operator HYPOTHÈSE, recalibrated after 3 products): 12 days at most, gate 4 can be VERTE; 13 to 20, ORANGE; more than 20, ROUGE for paid ads and ORANGE for organic (`validation-5-portes.md` §4, with the reason: distribution throttled by Meta when buyers complain about lead times, VÉRIFIÉ). An announced lead time of more than 20 working days already triggers the "long lead time" red flag at action 1 (`grille-produit.md` §3).
- China to France benchmarks: 15 to 45 days by standard shipping, 5 to 10 working days from a platform's EU warehouse: ESTIMÉ (commercial blog comparison, 05/2026, contradicting others). The only figure that counts is the measured lead time.
- Lead time displayed to the customer = worst measured time on the standard line (sample ordered like a customer, then first orders) + supplier processing. The seller answers for the announced lead time, even when the supplier ships (`expert-ecom/references/legal-vente-fr.md` §1).
- A lead time exceeding the announcement: proactive message to waiting customers (prepared by ecom-retention, sent by the owner) and no new sale at that lead time.

## 7. Sourcing traps
- Listing photos that are not those of the product sent; variants that change without warning; the same factory behind 5 shops at the same price.
- Bundle computed as N times the shipping of one unit without a quote for the common parcel.
- Adding a small gift from another category in the parcel: 5 € more in duties.
- Believing a "7-day delivery" of a listing without having measured it.
- Paying for packaging, a logo or stock before gate 5.
