# Implementation in Shopify: native, code or app

> Contents: read up to here, then the useful range (offset/limit). Lines · heading.
> - 17-20 · 1. Basic rules
> - 22-39 · 2. Each block of the skill, and how to do it
> - 41-42 · 3. Catalogue: to decide before the page
> - 44-50 · 4. Native free bundles (recipe, to test on… [if: bundles]
> - 52-60 · 5. Default theme traps, to check before any…
> - 62-63 · 6. Product name and URL
> - 65-69 · 7. A/B tests in Shopify [if: A/B tests]
> - 71-81 · 8. Free or very low-cost resources (one line…

Version 0.16.0, 2026-11-28 (history: `CHANGELOG.md`), based on an internal proofreading. Labels (common scale of the 3 skills): "VÉRIFIÉ (code Dawn, 28/11/2026)" = read in Dawn's code on GitHub (product section; address in `SOURCES.md`); "HYPOTHÈSE (source secondaire)" = seen by them in search results, page not opened, to check in the editor; HYPOTHÈSE = to check in the editor. The integrator re-verified nothing themselves: re-verify before citing.

## 1. Basic rules
- Work in a COPY of the theme (Themes > Duplicate), never on the live theme. Measurements, screenshots and score are taken on the preview of this copy. An HTML mock-up serves for text only.
- Official free theme chosen for what it has natively (the theme in place is read in the store's STATE). A theme comes in only from its official source (Theme Store or author's site), never a copy, even cleaned; any stricter theme rule written by the owner (`<store folder>/DECISIONS.md`, rank 2: scan, checkers) applies in addition; a paid theme = owner's purchase. The recipes in this file are written on Dawn: each is re-verified in the editor of the theme actually used before being cited. Note in the store folder every modified code file, to carry over after a theme update.
- Each app is justified by the block it replaces; speed measured before and after (mobile Lighthouse on the preview); integration disabled if useless; on uninstall, check that no code snippet or script remains. Never an app of fake counters, fake purchase notifications or a wheel covering the listing.

## 2. Each block of the skill, and how to do it
| Block | How | Cost |
|---|---|---|
| Announcement bar | Native section | Free |
| Quantity selector | Block to remove | Free |
| 3 reassurance pictograms | Native icon-with-text block (`icon-with-text` in Dawn, VÉRIFIÉ (code Dawn, 28/11/2026)) | Free |
| Mini FAQ, express sheet | Native `collapsible_tab` block | Free |
| Sticky buy bar | Setting of the product info block in Horizon (HYPOTHÈSE, secondary source); absent from Dawn code (VÉRIFIÉ (code Dawn, 28/11/2026)): code to add | Free or code |
| Price in the button | Code, with JS update on variant change | Code |
| Bundle cards | Nothing native; price of each card calculated, never written as free text (§4) | Code or app |
| Image swatches for variants | Theme option style setting (HYPOTHÈSE, to check in editor) | Free |
| Comparison | Image, or coded section (the text editor has no table) | Free or code |
| Delivery tier, upsell in drawer | Code or app | Weight to measure |
| Reviews | App: "achat vérifié", date, distribution, publication without filtering (decree 2017-1436). Shopify's in-house review app was withdrawn since 06/05/2024 (VÉRIFIÉ (secondary source), `applis-vitesse.md` §2) | Often paid: owner's act |
| Track my order | Order status page, or app | Free or app |
| Payment logos | Native theme setting that reads enabled methods (`shop.enabled_payment_types`, used in Dawn's footer: HYPOTHÈSE to re-verify); never a pasted logo image. Otherwise: ask the owner for the list of active methods | Free |
| Delivery date | Small script in the browser (not in Liquid, which a cache would freeze: strong technical HYPOTHÈSE), internal calculation from the supplier's lead time converted into calendar days (public holidays of France and the shipping country, supplier closures, worst case: `structure-boutique.md` §4 bis), display as dates only, range "entre le X et le Y"; no unit of days shown to the customer; same calculation in the announcement bar, the line under the button and the cart (no timeline on the listing, `peu-de-texte.md` §3) | Light code |
| Express checkout | Dynamic payment buttons of the buy buttons block: the only native setting is on or off. Reduce them in CSS below the main button (the visitor who pays in one tap must see it is possible); remove them from the listing only if a measurement shows they make people skip the choice of bundle or variant (express stays in the drawer and at checkout); check on the screenshot that the main button stays the only filled button | Free |

## 3. Catalogue: to decide before the page
ESTIMÉ recommendation for a single-product store with visual variants: 1 product with N variants (option displayed as image swatches) rather than N separate products. Gains: reviews accumulate on one page, the choice is made by thumbnail, bundles are native, a single title and URL for SEO; variants stay visible in collection. Keep N products only if each variant has its own ad and landing page.

## 4. Native free bundles (recipe, to test on the preview)
- Variants = items. Fixed-amount automatic discounts, non-combinable: "minimum quantity 2: discount = 2 x unit price − price of bundle of 2"; "minimum quantity 4: discount = 4 x unit price − price of bundle of 4". Shopify would apply the better of the two (HYPOTHÈSE, secondary source, to check in admin). Write honestly the case of 3 items (only the 2-discount applies).
- The cards add N lines to the cart, one per chosen variant, through the cart API (`/cart/add.js`, several items at once): each line keeps its supplier SKU, fulfilment is one for one.
- To avoid: a "bundle of 2" or "bundle of 4" variant, which breaks per-item choice and the link with the supplier's item.
- **Price displayed on a card = calculated price, never typed.** The card total is calculated from the variant price and the real discount (Liquid reading `variant.price` and the discount amount, or a script reading the cart `/cart.js` after adding and displaying the real total). A price written in a theme text setting goes out of line at the first change of price, automatic discount or OFFRE.md: the card announces one amount, the cart bills another, which gives a dispute and a misleading price practice. Real trap: bundle prices in a text setting (because Shopify refuses a 2-decimal number setting) while the cart calculates its own total: two sources for one price (dated case of an example store). As long as the calculation is not coded: mandatory check "cart total = card total" for each bundle, on phone, at every change of price, discount or OFFRE.md, written with the date in the store folder (grid, « Rien de cassé »). Workaround for the number setting: price in whole cents (3999) divided at display (technical HYPOTHÈSE to test).
- Bundle app only if the native recipe is not enough. The official Shopify Bundles app is said not to handle mix-and-match or tiered pricing (third-party source, HYPOTHÈSE).
- Ad link that preselects a bundle or variant: URL parameter (`?variant=`) for the variant (HYPOTHÈSE for the bundle: code to plan).

## 5. Default theme traps, to check before any screenshot (list of settings to tick: `structure-boutique.md` §2, step 1)
1. Dawn's price block displays the translation `products.product.shipping_policy_html` ("Frais d'expédition calculés lors du paiement") as soon as the shipping policy is filled in (VÉRIFIÉ (code Dawn, 28/11/2026)): it contradicts "livraison offerte". Rewrite it in Themes > Edit default theme content. Same check in Horizon, including the tax mention under the price ("Taxes incluses" is false under VAT exemption: "TVA non applicable, art. 293 B du CGI"; HYPOTHÈSE on Horizon's exact text, to read in the editor).
2. Dynamic payment buttons (section 2).
3. Currency format `{{amount_with_comma_separator}} €` (Settings > General).
4. Checkout and notification e-mails in French (Settings > Languages, Notifications).
5. Native cookie banner (Customer privacy) with "Refuser" as visible as "Accepter".
6. Gallery media ratio forced square (empty bands around a vertical image, seen in the test of 24/11/2026).
7. Copyright and "Optimisé par Shopify" proofread.
8. Policy pages generated from generic templates (Settings > Policies): they often keep another return period; to align.

## 6. Product name and URL
Title, page URL (`/products/<mot-du-client>-...`), title and description for Google, alt text: all with the word the customer uses (the study says it). Change the URL with the "create a redirect" box ticked.

## 7. A/B tests in Shopify
- Rollouts (admin: Markets > Rollouts): schedules changes to the main theme, checkout and account pages, discounts or catalogues; the "Experiment" type compares a treated version with a control on real traffic before launching (VÉRIFIÉ, help.shopify.com "Rollouts", undated page, read on 28/11/2026; re-verify on 2027-05-28). **Plans: Rollouts from Basic, but the Experiment type (the only real A/B) only from the Grow plan** (VÉRIFIÉ, help.shopify.com "Requirements and considerations for rollouts in Markets", undated page, read on 28/11/2026; re-verify on 2027-05-28). Grow costs 105 €/month, 79 €/month annually, against 36 € or 27 € for Basic (VÉRIFIÉ, shopify.com/fr/tarifs, read on 28/11/2026). Consequence for a store on Basic: **no native A/B**; upgrading to Grow to test = owner's expense (agent prohibition), proposed only above the minimum volume of `diagnostic.md` §5, never for a first launch. Limits read on the same page: no "vintage" theme, no Liquid template change within a rollout, online store only (no headless storefront); a catalogue change also changes prices seen at checkout and in product feeds (Google): check with ecom-google first. Limits announced by third parties (no price test, theme settings or app extensions): HYPOTHÈSE, partly contradicted by the official list of change types (theme, checkout and accounts, discounts, catalogues).
- Minimum volume and method: `diagnostic.md` §5.
- Otherwise (Basic plan, or a test Rollouts does not cover): an alternate listing template served by `?view=b`, and two identical ads each sending to one version, launched the same day (otherwise it is not a test: `diagnostic.md` §5). A training course advises against cheap testing apps because of their unreliable traffic split (ESTIMÉ, author's opinion).
- Below the minimum volume (`diagnostic.md` §5): week A then week B, written as indication, never as decision.

## 8. Free or very low-cost resources (one line each; "purchase = owner")
| Use | Resource | Limit, price |
|---|---|---|
| Where the thumb stops | Free click-map and session-recording tool (e.g. Microsoft Clarity) | Free according to the publisher (HYPOTHÈSE, reread on date); cookie consent mandatory (publication-check (optional skill, if installed: https://github.com/horizonchapter/publication-check)); account created by the owner |
| Funnel | Shopify analytics reports (sessions, add-to-cart, checkout started, conversion) | Included; report names to check in the account |
| Lab speed | Lighthouse in the browser, PageSpeed Insights | Free; a password-protected store may block PageSpeed (HYPOTHÈSE): Lighthouse on the preview |
| Field speed | Shopify web performance report | Included, only with traffic |
| Pixel and events | Event testing tool of the ad platform (see ecom-ads) | Free |
| Abandoned carts | Reminders: ecom-retention (`ecom-retention/references/execution-shopify.md`) | Included or according to the tool chosen by ecom-retention |
| Verified reviews | Review app (section 2) | Often paid |
| Active payment methods | Shopify admin > Payments | Read by the owner |
