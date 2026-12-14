# Examples by product type, diagnosis and contributions of research K

Load to: score a product of a type you know poorly, or diagnose a product that does not convert. Version 0.2.0, written on 2026-11-28. An example shows a KIND, never a model to copy (anti-copy: rules reworded, no text or image copied). The pages cited are captures from 2024-2025 read on 28/11/2026: their current state is INCONNU, the effectiveness of each block is ESTIMÉ (no conversion figure provided by the source). The printed-face product of an example store is NOT an example: it is a counter-example (§3).

## 1. Eight types, what to look at first
| Type | Real example read (2024-2025 capture) | What works there (observed) | Gate that breaks most often | Rule variant |
|---|---|---|---|---|
| Beauty and care | Blissy (silk pillowcase), Luminance (makeup powder), Zephta (hair care) | one reason per benefit, proof by customer photo, simple gesture in one minute | 3 (everyone promises the same thing) then legal (claim, cosmetic: EU responsible person, CPNP) | claim red flag eliminatory; repurchase counted only with a written usage cycle |
| Home | The Pillow Home (pillow) | position diagram, upkeep (washable cover), guarantee in large | 4 (sample: measurable quality) and delay (bulky, shipping) | heavy parcel: landed cost in worst case before anything |
| Pets | no page read; niche cited by an operator as a good entry (ESTIMÉ, author's opinion) | purchase out of love, consumables | legal: a pet supplement or food is regulated in the EU (ESTIMÉ, secondary source) | treat as a consumable; unproven animal health = red flag |
| Fashion and useful accessories | Everstride (compression socks), Armadilo (clogs), Saguaro (barefoot shoes), Viasox | utility visible in 3 seconds, size guide near the selector, photos worn on several people | size and returns: the return eats the margin | a fashion product is only retained if it has a utility demonstrable in 3 seconds; textile EPR |
| Tech gadget, new object | PlantWave (new object) | "what is it" first, then uses, price after the demonstration | 3 (copy in 6 weeks) and 4 (battery, CE standard, electrical: EPR stream) | standard and warranty before ads; product lifetime = after-sales |
| Expensive product (over 100 €) | none read in full: operator rule only (ESTIMÉ) | trust before price: guarantee, proof, dated delivery | 2 (the plausible CPA rises with price, the band counts) and 3 | test by tiers, never a 30 € product budget; split payment to quantify; parcel over 150 €: customs regime |
| Repurchased consumable | ARMRA and Happy Mammoth (supplements, subscription by default with entry discount), Waterdrop (flavors) | packs of 1, 2 and 4 with the middle one put forward, subscription | 1 (market already held by giants) and legal (health claims) | repurchase is counted with a usage cycle; subscription cancellable as simply as taken |
| Seasonal gift | Pammys (flip-flops, single-product home page): season; others: none read | impulse basket, "one each" bundle | season and delay: a passed deadline kills the gate | `saisonnalite.md`: deadline computed, off-season plan mandatory |

For each row, conversion figures are INCONNU: these pages do not give them. A page copied without a comparable product does not convert for all that.

**Types with their own regime**: cosmetic (responsible person, INCI, claims on appearance), electrical and lamp (EU declaration of conformity of the model, WEEE, energy label), worn pet accessory (breaking load, sizes in cm), candle (safety data sheet, CLP label): red flags of `grille-produit.md` §3 and documents of `expert-ecom/references/reglementation-par-type.md` §1, requested at step 7 before the paid sample. EU supplier (laboratory, workshop): key `"origine": "UE"` of `porte2.py`.

## 2. Practices seen on these pages to REJECT (not models)
Fake doctor signed on two advertorials of different brands, fake media, permanent fake urgency, customer counters without source, quantified health or slimming claims: single list `expert-ecom/references/pratiques-refusees.md`. 7 pages out of 17 contain at least one (VÉRIFIÉ on the captures, K of 28/11/2026). An advertiser scaling with these practices is not proof of healthy demand: their ad can disappear with their account.

## 3. Diagnosis: why this product does not convert (order of suspects)
A veteran does not validate what exists. They go through in this order, stop at the first proven suspect, and write it:
1. **Perceived value**: the same object at 50% of the price or less on a marketplace (gate 3). Proof: Lens and dated landed price.
2. **Basket too low**: CM2 in euros per order that does not pay a plausible CPA of the price band (gate 2). Proof: output of `scripts/porte2.py`.
3. **Gift without repurchase**: one-time buyer, no bundle, no follow-up (`recurrence-mrr.md`).
4. **Season over**: window passed or deadline exceeded (`saisonnalite.md`).
5. **Promise not proven in 3 seconds**: the benefit is not seen without reading.
6. **Delay and reviews**: slow parcels or non-compliant product, hence stinging reviews and a restricted ad account (rule 5 of SKILL).
7. **Market already held**: too many advertisers, a giant leader, no mechanism.
Played counter-example: a real case not published here: suspects 1, 2, 3 and 4 together (low basket, gift without repurchase, short season, score 11/32). Read it to see how an honest verdict is written, not to copy the product.

## 4. Contributions of research K (guide YouTube videos, 5 of 5 read, June to December 2025)
Everything is ESTIMÉ (course authors' opinions) unless stated. A benchmark situates, it never decides.
1. **Three niche criteria**: permanent demand, large audience, many winning products already proven in the niche (safeguard against changing niche after 2 or 3 failures).
2. **Seven niches cited**: auto-moto-bike, sport, pets, home (the widest), beauty-cosmetics, health (not advised for beginners: blocked accounts), fashion with utility.
3. **One product, several niches**: the same object sells in health, beauty or fashion depending on the angle; the monitoring spreadsheet has an "angle" column distinct from "niche".
4. **Search filters for rising stores** (paid tool: owner's approval required, forbidden to the agent): 40,000 to 300,000 visits per month, at least +200% over a month, 30 active ads or more, 150 products or fewer. The method is kept, the tool is not a prerequisite.
5. **A competitor's revenue**: displayed traffic times 3, then about 1 € per visitor (0.70 to 2 € depending on the store): order of magnitude, never proof, outside calculation.
6. **Read failed attempts**: the date products were added and multiple pages for the same product show since when they have been fighting and which offer wins; also note the old offers.
7. **Advertiser who cuts nothing**: already rule 13 of SKILL; **format**: more than 95% video at the competitor = test in video; **landing page**: look at where their ads go.
8. **Outside the EU**: reach data is missing in the Meta library; for France the public library is enough.
9. **Hemispheres**: a winter product runs in Australia during the European summer: noted, out of focus (`saisonnalite.md`).
