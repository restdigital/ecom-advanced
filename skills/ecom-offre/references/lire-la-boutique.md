# Read before writing: project files, the owner's words, the online store

Load at action 1 of the procedure (SKILL §2), before any new or reworked offer. Written on 2026-11-28 for ecom-offre 0.1.0, completed on 2026-11-28 for 0.3.0 (fixed discrepancy grid, plan and payments, store not read) and for 0.4.0 (MON-ENTREPRISE.md, dispute fees, words from a real store moved out to `exemples/`). Goal: spot discrepancies without asking the owner anything; every file read is cited with its date in OFFRE.md section 0.

## 1. Files to read, in this order, and what to look for
1. The project's `STATE.md` and `DECISIONS.md`: prices, tiers, shipping, guarantee, wheel, gift, ceilings, market. The latest written decision is authoritative.
2. The project's `DECISIONS.md`: budget and ROAS ceiling, targeted market, with their date.
3. **`retours.md` of the ecommerce project and of the store folder**: the owner's exact words on prices, packs, guarantee, shipping, the wheel. They weigh as much as written decisions (common rule 3). Search at least for: « pack », « bande », « offert », « remise », « rembours », « jours », « roue », « barré ». Each word taken up goes on a line of section 0: date, short quote, what it decides.
4. The existing OFFRE.md (version date), the study (sections 0, 5, 12, 13 and 15 only), the FICHE-PRODUIT, MARQUE.md, FOURNISSEUR.md or the quote.
5. The online store (§2), when a read-capable Shopify connector exists.
6. `administratif/MON-ENTREPRISE.md` (or its equivalent): legal status, social contributions, versement libératoire, ACRE, for the sum `cotisations_pct` (`couts-par-palier.md` §1).
Words noted from a real store are never written here: they age. They go in OFFRE.md section 0 with their date.

## 2. Online store: read only, queries to run
The Shopify connector is for READING; no mutation, no discount created, no setting changed (ecom-offre writes, the store agent or the owner activates). Before each query, check the field names with the connector's schema tool (Admin GraphQL API 2026-10 read on 2026-11-28; re-verify on 2027-05-28).
- **Discounts in place**: query `discountNodes` (automatic and codes, title, status, dates, combinations). `automaticDiscountNodes` is deprecated (VÉRIFIÉ, shopify.dev, read on 28/11/2026). This gives: actual bundle discount per quantity, codes in circulation (`remise_moyenne`), stackable discounts that make a tier cheaper than displayed.
- **Shipping**: query `deliveryProfiles` (zones, methods, rates, amount or weight conditions). With market-driven shipping, checkout ignores the merchant's profiles (VÉRIFIÉ, shopify.dev, DeliveryProfile, read on 28/11/2026): also read the market settings. This gives: actual shipping cost per tier, actual free shipping threshold, the "free" line without condition.
- **Variant prices**: `products` with `variants` (`price`, `compareAtPrice`) (ESTIMÉ, names to be confirmed by the schema). A filled `compareAtPrice` on a new store = struck-through price displayed, to be flagged (single rule of `ecom-page-produit/references/legal-fr.md`).
- **Policies**: `shop` then its refund and shipping policies (ESTIMÉ, field to be confirmed by the schema). This gives: return period, who pays the return, conditions (« non portée »).
- **Plan and payments**: the store's plan (`shop` then its plan, ESTIMÉ, field to be confirmed by the schema) and active payment methods (Shopify Payments or third-party gateway, PayPal). If the connector gives no answer: the admin's Payments settings, read by the store agent or the owner. This gives `paiement_pct` and `paiement_fixe` (`couts-par-palier.md` §4 bis).
- **Sales** (as soon as there are any): orders of the period with quantities and discounts, for the actual share of each tier (`part`) and the actual average discount.

## 3. Count the mechanics in place
After reading, count what talks about price on the store: tiers, free shipping threshold, tier gift, wheel, codes, struck-through price, post-purchase offer, countdown timer. More than two = discrepancy in section 0, with what you propose to suspend and the cost of each one taken from the script (`construire-offre.md` §4).

## 4. Fixed discrepancy grid, then what to do with it
Compare each line across the existing OFFRE.md, DECISIONS.md, STATE.md, retours.md, the study, the FICHE-PRODUIT, FOURNISSEUR and the store. Each line gets « aligné » or « écart » in OFFRE.md section 0: a line missing from the table is a forgotten line, not an aligned one.
1. Price of each tier and quantities sold (including the cart's implicit tier: 3 units when the cards say 1, 2 and 4).
2. **Number of models, variants or faces sold** (announced catalogue, clickable on the page, in stock at the supplier). A discrepancy here changes the mix and match, the stockout of a variant and the visuals.
3. Shipping cost per tier, free shipping threshold (site text, Shopify settings, OFFRE.md).
4. Displayed delivery time and measured delivery time (sample, test order).
5. Guarantee: duration, conditions, who pays the return.
6. Promised bonuses and gifts (site text against the existing object).
7. Wheel, codes and automatic discounts in place.
8. Targeted market and language.
9. Payment fees: Shopify plan, gateway, share of non-European cards, dispute fees (`couts-par-palier.md` §4 bis and §4 ter).
10. Dates: opening, event, end of offer.
11. Number of mechanics in place (§3).
For each discrepancy: each source's version with its date, the version kept (the owner's most recent written decision, unless forbidden), what remains to be aligned and who does it. An owner decision is never changed silently: discrepancy, computed cost, proposal, in « Décisions attendues du propriétaire ».

## 5. Store not read
Connector absent or in error: write anyway, but the first line of OFFRE.md says « boutique non lue le <date> (cause) : réglages pris de <fichier, date> ». Each value taken from a file carries « VÉRIFIÉ (<fichier> du <date>), non relu dans Shopify ». These values form the « à relire dans Shopify » list of the Décisions attendues; the first connector read replaces the list and reruns the script the same day.
