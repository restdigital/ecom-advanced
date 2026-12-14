Version 0.6.0, 2026-11-28. Load this for « pourquoi ça ne convertit pas » ("why doesn't it convert"), « mon produit est-il viable » ("is my product viable"), « ça marchera sur ce type de produit ? » ("will it work on this product type?"), a test review, or when a rule of the pack may not apply to today's product. No figure here comes from a real sale: thresholds are ESTIMÉ or HYPOTHÈSE, recalibrate them on Shopify.

# Veteran's view and variants by product type

## 1. Make the diagnosis before proposing anything
A veteran does not approve what exists: they look for the first step where money leaks. Fixed order, one cause at a time, one figure that proves it.
1. **Demand**: do people want it, in this country, and already pay others for it? Proof: ads active for more than 90 days (HYPOTHÈSE), searches, competitor reviews. No proof = do not fix the page, rethink the product.
2. **Economics**: full maximum CPA excl. VAT below the best plausible CPA (`economie-unitaire.md` §4 and §5) = the ad loses even if everything else is perfect. Answer: price, bundle, cost, product. Never a new video.
3. **Ad to page**: clicks without add to cart = a promise the page does not repeat, or the wrong audience. Read link clicks, share of sessions, add to cart.
4. **Page**: add to cart is fine but nobody starts checkout = fees, lead time or guarantee discovered too late. Checkout started but not finished = trust, payment methods, surprise total.
5. **Product**: good sales, but returns, disputes, one-star reviews that repeat the same thing = product defect or promise too big. No ad fixes it.
Reading rules: never use a single figure (a good CTR with zero sales means "bad promise", not "good ad"); a test changes ONE variable; below about 50 clicks per variant, draw no conclusion (detectable gap: `economie-unitaire.md` §7).

| Symptom | Most likely cause | Where to read it | Action |
|---|---|---|---|
| Many clicks, 0 add to cart | ad promise missing from the page, or curious audience with no need | ad and first screen side by side | make the word, scene and offer of the ad identical on the page |
| Add to cart, no checkout started | fees or lead time revealed late, final price unknown | Shopify funnel report | show final price, dated delivery and returns near the button |
| Checkout started, not finished | doubt about the store, missing payment method, paid option imposed | funnel, test orders | familiar payment methods, visible legal notices, nothing pre-ticked |
| Sales but the month loses | real CPA above maximum CPA, discounts, returns, VAT on ads | `pnl.py` on the month | act on price or bundle before the ad |
| Ad that worked then collapses | creative fatigue or angle saturation | frequency, cost per result over time (`ecom-ads`) | new angle, not a new edit of the same one |
| Good reviews at purchase, high returns | product differs from the image, size, color | return reasons | fix image 1 and the product page before restarting the ad |
Market averages (CTR, conversion, CPM) serve to spot the absurd, not to judge: a page at 0.5 % conversion is only "bad" if visitors are qualified and the test exceeds the detectable gap.

## 2. Counter-example: what a single badly chosen product costs
The real case frozen in the pack's history (not published here) is a counter-example, not a model. It combines: demand not proven in the target country, maximum CPA below the best plausible case, lead time longer than the targeted holiday, page that promises before having a sample. No text, price or calculation from it is reused for another product.

## 3. Variants by product type: what changes, what does not
Never changes: economics before creative, true before beautiful, refused practices, proof before promise. Changes: the weight of each risk. Photos, block order and stores to study by type: `ecom-page-produit/references/types-produits.md`.

| Type | What makes the economics viable | What kills conversion | Legal specifics | Expected proof | Veteran's test |
|---|---|---|---|---|---|
| Beauty and care | repurchase: customer value is computed over several orders (HYPOTHÈSE to measure); wide gross margin | result claim, sensitive skin not reassured, quantity bundle that makes no sense | cosmetics in the EU: responsible person, safety report, notification (`legal-vente-fr.md`); regulated claims | real texture and result, same photo conditions, readable ingredient list | can the product be notified before the first sale? |
| Home | margin often lower (x3 to x4 announced, ESTIMÉ, guide cited in research C §8.4); basket through assorted bundles | real color or size poorly rendered, long lead time for a bulky object | product in contact with food or children: standards (`legal-vente-fr.md` §3) | real item, object of known size next to it | is the cost of returning a bulky object counted? |
| Pets | recurring purchase possible for consumables; strong emotion | animal health promise, size or age badly stated | animal health claims, pet food: own rules (open them first) | the animal using the product, readable composition | who is the customer: the owner or the animal "that loves it"? the proof must speak to the owner |
| Fashion and worn accessories | volume of variants, a brand that settles in | size (massive returns, ESTIMÉ), material not described | textile: composition, REP (extended producer responsibility), labeling (`legal-vente-fr.md`) | worn on several body types, size guide in cm | return rate per size before adding a color |
| Tech gadget | accessible impulse price, demonstration that sells by itself | "does it really work?" without video, breakage in transit, warranty impossible to honor | electrical product: safety and CE marking, battery | filmed demonstration of the mechanism, measurements | does the demonstration hold without editing? |
| Expensive product (over 100 €) | margin in euros that absorbs a high CPA: the maximum CPA is wider, the plausible CPA too | a single visitor on the product page is rarely convinced, needs to get information and come back | write the legal guarantee in plain words, costly returns to handle, installment payment (`legal-fr.md` of ecom-page-produit) | long reviews, honest comparison, visible warranty and support, a person to talk to | does a visitor come back? email and retargeting count more than a perfect first ad |
| Consumable that is rebought | repurchase pays for the first-purchase ad (compute the payback time) | wrong bundle price (one jar lasts long), no follow-up | subscription: clear information and simple cancellation (`legal-vente-fr.md`) | real usage time, result over time | what share repurchases, and at what interval? until measured, do not plan on it |
| Seasonal gift | short window, demand peak | lead time longer than the deadline, returns after the holiday, unsellable stock | announced lead time achievable, no false urgency | deadline computed on the worst lead time, gift card if the date has passed | is the order deadline reachable even before opening? (`pnl-tableau-de-bord.md` §5) |
| Jewelry | wide gross margin, gift, seasonal repurchase | vague material (plated, silver without fineness), photo that does not show real size, skin reaction | nickel, lead, hallmark, country (`reglementation-par-type.md` §11) | worn photo with scale, material and fineness written, finish warranty | "are the photo and the material honest?" |
| Health, wellness (excluding medical products) | repurchase, wide margin | therapeutic promise, lack of proof, restrictive ad platforms | claims, supplements, medical devices: refused without expert opinion | study or expert opinion cited, never a promise of cure | "can I prove everything in writing?" |
| Kitchen | useful daily, easy filmed demonstration | food contact not documented, size or capacity badly stated | food contact, electrical | filmed demonstration, capacity in local units | "is it safe for the food and the local voltage?" |
| Baby and child | strong emotion, repeated purchase at each age | safety not proven, age badly stated | toys, childcare articles, tests by country | test report of the model, precise age | "is the safety file complete?" |
| Sport and outdoors | passion, accessory bundles, season | missing standard for protective equipment, size, bulky return | PPE (personal protective equipment), standards, reversed seasons | filmed use, standard cited | "is the country's season right?" |
| Car and motorcycle | passion or necessity purchase, high basket | compatibility model by model, costly return | type approval by country | compatibility table, OEM reference | "does the customer know it fits their vehicle?" |
| Garden | season, volume | heavy and bulky parcel, missed season, live or perishable goods refused | chemical products refused, electrical | photo in context, real dimensions | "does shipping eat the margin?" |
| Home and decor (large objects) | high basket, emotion | real color and dimension, long manufacturing time | child contact, electrical | photo in an interior, customer-side dimensions | "can the customer picture it at home?" |
| Tech and accessories for a third-party brand | impulse price, compatibility | counterfeit, vague compatibility, warranty | marking, another party's trademark refused | compatibility list, demonstration | "is the product really mine to sell?" |
| Digital product as add-on | very high margin, instant delivery | withdrawal right with express consent, VAT of the customer's country, refunds | digital services and VAT | instant excerpt and access | "is the VAT of the customer's country handled?" |
| Subscription (consumable) | recurring revenue, customer value | hard cancellation, missing reminder, churn rate | subscription rules by country (`marches-monde.md` §13) | visible cancellation path, reminder before renewal | "can the customer leave in two clicks?" |

**Product under its own rules** (cosmetics, electrical and lamp, worn pet accessory, candle, toy, jewelry, food contact): before any variant of this §3, classify the product in the table of `reglementation-par-type.md` §1; a missing document closes the page and the ad, whatever the diagnosis. Project parameters (cap, market, supplier, status): `parametres-projet.md`, never those of another project.

## 4. Pack rules that do not apply to every product
- **Bundles**: apply to what is shared, given, consumed or worn in a group; not to a durable object (a large pot, a piece of furniture): single product plus complement (`ecom-offre`).
- **Preselecting the highest-margin bundle**: valid if margin per order is the criterion; for a little-known impulse product, also test the best-selling bundle (variant).
- **Filmed proof**: mandatory for a usage promise (gadget, sport, care); for a gift of pure visual effect, the real photo is enough if nothing is promised.
- **Delivery time**: decisive for a seasonal gift, secondary for a routine consumable.
- **Reviews**: a new store with no reviews invents nothing; the expensive product needs them before paid traffic.
- **Subscription**: only after measuring repurchase, never at launch.
- **150 € test**: a small-budget demand test judges a hook, never an expensive product with a long buying cycle.

## 5. The five mistakes of a lazy diagnosis
1. Fixing the page while the economics lose.
2. Reading a platform ROAS without the month's MER.
3. Changing three things at once then concluding.
4. Quoting a market average as the verdict on a page.
5. Approving "because it looks like a competitor": what the competitor sells may not sell either (never imitate without proof that its page has been active for a long time).
