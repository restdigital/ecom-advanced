# Offers by product type, including tier structure, evidence and common failures

Load this file to build or diagnose an offer for an unfamiliar product type. Version 0.5.1, written 2026-11-28. Each row describes either a structure OBSERVED on real pages (2024-2025 screenshots reviewed by the K research team on 28/11/2026, ESTIMÉ because no conversion data was provided) or a practitioner's rule. Examples illustrate a general approach. Never copy them. Always recalculate prices, discounts and durations for the actual product using `scripts/offre.py`.

## 1. Eight product types
| Type | Observed offer structure | What works | Most common failure |
|---|---|---|---|
| Beauty and skincare | Listicle followed by a package offer. Blissy (silk pillowcase), Luminance (powder) | One reason per benefit, prominent guarantee | Crossed-out price never actually charged, quantified weight-loss or health claim (REFUSER) |
| Home | Product page with x1, preselected x2 and x3 bundles. The Pillow Home (pillow) | Lower unit price in a bundle, guarantee, care instructions | Shipping cost of a heavy parcel omitted from the shipping threshold calculation |
| Pets | Purchases driven by affection, consumables. No page reviewed | Refill bundles, next size up | Unsubstantiated animal health claims, EU regulations |
| Fashion and functional accessories | Everstride (socks), Armadilo (clogs) offer bundles with separate size and color choices for each item | Mix and match so each item in the bundle has its own variant | One bundle variant goes out of stock (`garantie-livraison.md` § 2 bis), size-related returns |
| Tech gadgets | PlantWave answers « qu'est-ce que c'est » before showing the price | One clear price, guarantee | Copies appear within 6 weeks, after-sales support over the product lifetime |
| Expensive products (over 100 €) | Practitioner's rule (ESTIMÉ) | Installments, long warranty, specific delivery date | Entry price too high for cold traffic, only a single-unit tier of 1 |
| Repurchased consumables | ARMRA and Happy Mammoth default to a subscription with an introductory discount. Packages of 1, 2 and 4 with the middle option highlighted | Middle package, cancellable subscription | Forced subscription or difficult cancellation, introductory discount eroding CM2 (worked example in `exemples/OFFRE-fictif-consommable-2026-11-28.md`) |
| Seasonal gifts | Impulse purchase, « un pour chacun » bundle | Visible cutoff date, gift wrapping | Expired deadline, false urgency |
Counterexample — A low-order-value novelty gift offer with no repeat purchases lost money on cold ads at every tier. This real case is unpublished here.

**Additional formats by type** — For a product customers never own twice (harness, lamp, device), use a « composition » tier pairing the product with an accessory (`achat_supplementaire` in `offre.py`) or a post-purchase offer. Never force a bundle of 2. For consumables, measure how long one container lasts before pricing it. Size the bundle in months of use and never exceed the shelf life after opening. For a product over 100 €, make installment terms and the warranty clear before considering discounts. Discounts undermine perceived value (practitioner's HYPOTHÈSE). For seasonal gifts, calculate the cutoff and offer gift wrapping as a bonus in place of a discount. See `expert-ecom/references/reglementation-par-type.md` for category-specific rules.

## 2. Findings from K research (ESTIMÉ, reported by course authors)
1. **Bundle order and preselection** — Three arrangements were observed. Quantities rise from x1 to x2 to x3, appear in reverse order (largest first), or jump from x1 to x2 to x4 for a « pack famille ». Margin in euros per order remains the decision criterion. Test reverse order as a VARIANTE and judge it by profit per visitor (`juge-rpv.md`).
2. **Mix and match** — When products come in different sizes or colors, let buyers select a variant for each item in the bundle.
3. **Two post-purchase upsell strategies** — (a) Offer the same product at a steep discount when little is known about the persona or the product is repurchased. (b) Offer a complementary product that solves a drawback of the first. This is more effective but requires a thorough understanding of the customer. A problem created by one product suggests the next product (the author's example is an application mitt for a self-tanner that leaves streaks). Base the displayed price on the actual price charged (L.112-1-1, VÉRIFIÉ, Légifrance, version dated 01/06/2022, reviewed 28/11/2026).
4. **Cart progress bar** — Offer free shipping, then a gift, then a discount, in that order. Choose a gift in the same customs category.
5. **Default subscriptions** observed for supplements — Use only after observing actual repeat purchases. Make cancellation easy. Review the exact statutory wording on cancellation before use (HYPOTHÈSE).
Reject stock counters, perpetual « offre valable jusqu'à minuit » offers, crossed-out prices roughly double the selling price without a pricing history, and customer counts displayed beside 80 reviews. See `expert-ecom/references/pratiques-refusees.md`.
