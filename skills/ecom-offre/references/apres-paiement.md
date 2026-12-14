# Average basket: from cart to thank-you page

Load for section 8 of OFFRE.md, for "upsell", "raise my average basket", "cross-sell", "thank-you page", and before proposing an offers app. Written on 2026-11-28 for ecom-offre 0.1.0, reviewed on 2026-11-28 (operator review), completed on 2026-11-28 for 0.2.0 (cascade settled, cart timer), reviewed for 0.4.0 (facts from a real store moved to `exemples/`, L.121-17 read on Légifrance) and for 0.5.0 (two post-payment recipes and their order, progress bar, subscription and L.215-1-1). Shopify rules read on 2026-11-28, to re-check on **2027-05-28** (register `expert-ecom/references/regles-datees.md`). Display on the listing and cart is ecom-page-produit's work; post-purchase emails are ecom-retention's.

## 1. Consistency rules across purchase moments
- A price seen at one moment is never contradicted at another: listing, cart drawer, post-payment, thank-you page and email give the same price for the same quantity.
- If a post-payment add-on is cheaper than the gap displayed between two tiers, then the customer learns to take the small tier then top up (operator HYPOTHÈSE): the add-on sits just above that gap, or it offers the next tier at the exact price of the difference.
- The payment itself carries no offer: total visible, no new fee, no imposed account.
- In the cart: one suggestion at most, "Non merci" as visible as the add, nothing pre-ticked (pre-ticked paid option refused: L.121-17, VÉRIFIÉ, Légifrance, read on 28/11/2026; option rules: `construire-offre.md` §7 bis); a progress bar only toward a real threshold (free delivery or existing tier gift; the delivery, then gift, then discount gradation counts one mechanic per step, `construire-offre.md` §7). Cart timer of a few minutes: refused, nothing really expires (`expert-ecom/references/pratiques-refusees.md` §2, counter with no real end).
- The thank-you page and tracking page are seen by all buyers, wallets included: they carry the same offer as post-payment, or the digital bonus.
- The post-purchase email repeats the refused offer at the same price, in the owner's words collected in section 0, written by ecom-retention.

## 2. The post-payment offer: only one, honest, above the floor
- **A single offer, the closest to what was just bought** (generally one more unit of the same product, for a relative; or a complement that avoids the known defect of the first purchase, counted in the study's reviews). If refused: nothing else at launch, until you measure the share of buyers who saw it.
- **Two recipes, in this order** (idea from a course, ESTIMÉ; its announced revenue for a single app is not repeated): 1) at launch, when the customer is still poorly known, **one more unit of the same product** at a lower price than on the listing, written in euros ("une de plus pour 14,99 €"), never as a percentage or struck price on a new store (the course shows "-50 %": refused as long as the reference price is not 30 days old); 2) once the study or the first 30 orders have shown the defect the first product creates, **the complement that fixes this defect** (`construire-offre.md` §2): often stronger, but only if it is in the same customs category or if the parcel has not left (duties).
- **Cascade (conflict settled)**: courses chain a 2nd stronger offer after a refusal and another after a yes (ESTIMÉ, announced; Shopify accepts 3 offers at most, §3). Retained: at launch, one offer; after 30 orders that saw the page, a 2nd offer only AFTER a yes (a different complement, above its floor); the "2nd stronger offer after a refusal" is refused as long as it is written as a percentage or struck price (new store) and always if it presents itself as a last chance: it teaches the customer to say no first. A complement from another customs category costs €5 more in duties if the parcel has not left (`couts-par-palier.md` §3).
- **Floor price** (column "plancher d'un ajout" of `offre.py`) = (purchase of one unit + transport difference between the N and N+1 parcel + duty difference + fixed payment fee if separate charge + targeted margin) / k. Stricter than course rules (cost difference + €2 to €3, ESTIMÉ), because social contributions and fees also apply to the added price. Two floors to write: same parcel and add-on shipped alone (case played in `exemples/`).
- **Same parcel = order to the supplier sent after the post-payment window**: if the store agent forwards the order before, the add-on ships alone and the floor moves to the worst case. Rule to write in OFFRE.md §8 and in the order forwarding settings (store agent), with the window delay read in the app.
- **Honest display**: the offer is written "une gourde de plus pour un ami : X €" or "X € de moins qu'à l'unité" (fictitious form), never as a struck price or percentage until the reference price has been practised 30 days (single rule of `ecom-page-produit/references/legal-fr.md`). An app publisher advises showing at least a 20% discount (ESTIMÉ, announced by the publisher via a course recap, `SOURCES.md`) and templates often show a struck price (HYPOTHÈSE): the store agent turns off any struck price and percentage in the settings before activation.
- **Explicit payment button**: "Ajouter pour 14,99 €", never "Oui !" or "Je le veux"; the customer must know that the click makes them pay, on a card already charged (price information obligation before commitment, ESTIMÉ, `expert-ecom/references/legal-vente-fr.md`).
- A large gap between the add-on price and the listing price does not scare away after payment, the main sale is made (ESTIMÉ, announced by a course); it never exceeds the §1 consistency rule.

## 3. What Shopify allows or not after payment
Read on 2026-11-28 on shopify.dev, "post-purchase product offers" (undated page): VÉRIFIÉ.
- No post-payment page for those paying by wallet or instalment (Apple Pay, Google Pay, Amazon Pay, Klarna, Affirm, Afterpay), by gift card or by any means other than card; nor on orders with duties and multiple currencies, on local delivery, below $0.50, outside the online store channel, or during load peaks.
- Three accepted offers at most per order; a single page (paginable); **a single app** holds this page.
- Post-purchase extensions are in beta: free on a development store, **access to request** for a live store.
- Thank-you and tracking pages: customisable with eligible apps from the Basic plan (VÉRIFIÉ, Shopify help, checkout upgrade guide, read on 2026-11-28); the checkout page itself is customisable only on Shopify Plus (ESTIMÉ, secondary sources).
- Native bundles: the Shopify Bundles app (free) does fixed bundles and multipacks, no bundle composed from chosen variants (ESTIMÉ: Shopify help in excerpt and a publisher comparison, 28/11/2026). A mix and match bundle is done with an automatic quantity discount on the collection (technical HYPOTHÈSE, to be verified by the store agent on the day's store).
Consequences:
- The share of buyers who will never see the post-payment offer is INCONNU for a given store; measure it (orders that saw the offer / orders) before expecting anything.
- Adding instalment payment = fewer buyers see the post-payment page: decide it knowing this cost.
- Any paid offers app = expense: owner consent before installation (forbidden to the agent). One at a time.

## 4. Premium product or back-end complement
- When tiers no longer raise the basket: a more expensive version or a full set offered after purchase, with its own page and proofs; only a small share takes it (ESTIMÉ, announced by a course).
- Any strong result promise (health, "définitif", protection) requires its proof; without it, refused. A worn textile: no protection promise (cold, UV) until tested; a protection promise may bring it under the protective equipment regulation (HYPOTHÈSE, "catégorie réglementée" gate of expert-ecom).

## 5. Subscription: not at launch
The subscription is only offered after real repurchases measured on 30 customers (`construire-offre.md` §4 ter). Before: commitment to manage, dispute risk (operator HYPOTHÈSE). A seasonal product has no use for it.
- Observed supplement brands put the subscription ticked by default with an entry discount (observed on 2024-2025 pages, ESTIMÉ): refused here, the one-time purchase stays ticked (`construire-offre.md` §7).
- **Cancellation**: a contract concluded online is cancelled online, through a free feature, with an acknowledgement and end date sent on a durable medium (L.215-1-1, VÉRIFIÉ, Légifrance, in force since 01/06/2023, read on 28/11/2026, re-check on 2027-06-01; terms by decree, ESTIMÉ, not opened). The cancel button is checked by the store agent before the first subscription sale (`expert-ecom/references/pratiques-refusees.md` §5).
- Subscription entry discount: computed by the script as an average discount (`remise_moyenne_pct`) on the first order, above the plausible CPA; later discounts said in euros, and the renewal price written before subscription.

## 6. Checks of a post-payment proposal (the owner decides)
1. Add-on price above the two script floors; total price of N + 1 units at most equal to the N + 1 tier if it exists (§1 consistency); targeted margin held in worst case only if the supplier writes that they group the add-on and if the order is sent to them after the window.
2. Without an app: the same offer on the thank-you page through a block or discount link (technical HYPOTHÈSE, to try on a theme copy by the store agent).
3. A printable gift voucher may carry the thank-you page as a holiday approaches, if it exists before being announced.
4. No post-payment offer of an object from another customs category.
Played case: not published here.
