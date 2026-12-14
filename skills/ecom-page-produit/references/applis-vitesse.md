# Shopify apps and speed: native first, one app = one measured gain

Load for "which Shopify apps", "do I need a bundle app?", "my store is slow", before any installation and before any speed capture. Version 0.16.0, 2026-11-28 (history: `CHANGELOG.md`). Price: VÉRIFIÉ only on the stated date; every price is re-read on the publisher's page the day of purchase. Any purchase or subscription, even at €1 or in a trial that asks for a card = owner consent for THIS purchase (forbidden to the agent); the agent installs nothing, it proposes the app, its cost and the expected gain.

## 1. Decision rules
1. **Native, then light code, then app.** Each skill block has its native path in `mise-en-oeuvre-shopify.md` §2; an app is proposed only if native does not do the block, written with the block it replaces.
2. **One app = one objective = one measured gain** before and after (speed AND add to cart or conversion). Without possible measurement (traffic too low), the app waits; exception: verified reviews, needed from the first deliveries.
3. **A single app per need**; the post-payment offer tolerates only one app at a time anyway (`ecom-offre/references/apres-paiement.md` §3).
4. **Weight comes mostly from apps and images**, rarely from the theme (ESTIMÉ, announced by a course; consistent with practice): measure before blaming the theme.
5. **"All-inclusive" paid theme vs free theme + apps**: compare the real cost over 12 months and the speed measured on the preview; purchase = owner consent. Theme from its official source only (Theme Store or author's site), never a copy, even cleaned; any stricter theme rule of the owner (`<store folder>/DECISIONS.md`, rank 2) is added; the theme in place is read in the store's STATE.
6. **Before any installation**: read the permissions requested by the app (customer data, orders), the date of the last update, and known incident history. An unauthorised access incident at a post-payment offers publisher was reported in October 2026, app put back online afterwards (ESTIMÉ, secondary source: course recap citing the publisher).
7. **Uninstall cleanly**: on uninstall, check that no code snippet or script remains in the theme (theme copy, search for the app name in files).

## 2. Base costs and cited apps (as of 2026-11-28)
- **Shopify Basic plan**: €36/month, €27/month paid annually; online card 1.5% + €0.25 (Amex and international cards 2.7% + €0.25); external payment gateway: +2%; 3-day trial then €1/month for 3 months (VÉRIFIÉ, shopify.com/fr/tarifs, read on 28/11/2026; re-check before any purchase).
- **Bundles (tiers, variant mix)**: free native recipe first (`mise-en-oeuvre-shopify.md` §4). App if native is not enough: Kaching Bundles, Starter $14.99/month up to $1,000 of added revenue, Scale $29.99, Pro $59.99, 7-day trial (VÉRIFIÉ (apps.shopify.com, Kaching Bundles listing, opened by research C on 28/11/2026)). Alternatives announced as free: price and limits INCONNU.
- **Cart drawer**: the theme's (Horizon, Dawn) first; drawer app whose price depends on monthly orders, about $29.99 to $54.99/month (ESTIMÉ, third-party aggregators).
- **Post-payment offer and thank-you page**: native thank-you page block to test first (HYPOTHÈSE); specialised app from $34.99/month, 30-day trial (VÉRIFIÉ (apps.shopify.com, AfterSell listing, opened by research C on 28/11/2026)). Choice of offer and its floor price: ecom-offre.
- **Verified reviews**: Shopify's in-house review app (Product Reviews) was retired, reviews ceasing to display on 06/05/2024 (VÉRIFIÉ (secondary source: Shopify forum, staff answers, and Trusted Shops), read on 28/11/2026). A third-party app is therefore needed; free plan with unlimited reviews, photos and videos at Judge.me (VÉRIFIÉ (apps.shopify.com, Judge.me listing, opened by research C on 28/11/2026)). Setting: publish all reviews without filtering, date, "achat vérifié", 1 to 5 distribution (`legal-fr.md`). Review request emails: ecom-retention.
- **Click maps, session recordings**: tool free according to the publisher (HYPOTHÈSE, re-read at date), account created by the owner, cookie consent mandatory.
- **Sticky buy bar**: theme setting or small code, €0.
- **A/B test**: native Rollouts first, but its Experiment type requires the Grow plan, €105/month or €79/month annually (VÉRIFIÉ, Shopify help and shopify.com/fr/tarifs, read on 28/11/2026; `mise-en-oeuvre-shopify.md` §7); no paid testing app or plan change below the volume of `diagnostic.md` §5.
- **Image optimisation**: Shopify already serves each image in the lightest format the browser accepts (AVIF, WebP or JPEG) and converts GIFs to animated WebP (ESTIMÉ: Shopify developer changelog of 2022 seen in search results on 28/11/2026, page not opened; forums report exceptions). So no compression app proposed before a measurement showing a served file that is too heavy; a course advises converting to WebP before upload and adding a compression app (ESTIMÉ): useless if the measurement is good, send the clean file of `shot-list.md` §3.
- **Size guide**: table in cm in the express listing or a help page (native, €0); a size recommendation app only if the study shows size is objection no. 1 AND the table is not enough in tests.
- **Landing page builder** (listicle, advertorial): paid tool, only when a dedicated page is decided (`pages-dediees.md` §1); purchase = the owner.
- **Tracking numbers sent to PayPal**: if PayPal is enabled, tracking numbers must reach PayPal to limit disputes and fund holds (ESTIMÉ, announced by a course); Shopify would not do it alone, a sync app handles it (ESTIMÉ, PayPal forum and app listings seen in search results on 28/11/2026; no Shopify help page found: check in admin before buying). Choice and setting: ecom-retention (`references/sav-retours-litiges.md`), purchase = the owner.
- **Store chat**: Shopify Inbox, free, published by Shopify (VÉRIFIÉ, App Store listing read on 28/11/2026); usage rules: `confiance-et-paiement.md` §2, Contact line; speed impact not published by the publisher: measure before and after (§4).
- **Live personalisation preview** (personalised product only): price INCONNU, re-read on the app listing the day of the choice; purchase = the owner; speed measured.
- **Store-branded parcel tracking**: accepted, with a table of transit times to monitor the agent; the mode that hides the stages or origin of the parcel is refused (`legal-fr.md`, "Suivi du colis" line).
- **Email, SMS, loyalty**: ecom-retention (`references/outils-retention.md`), never chosen here.

## 3. Never to install
Countdown timer (fake urgency), unreal "X personnes regardent" or "Y vient d'acheter" notifications, fake stock counter, fake review apps or apps importing reviews from other stores or marketplaces presented as ours, import of a file of reviews written by us (advised in an apps video seen on 28/11/2026), 10 to 15 minute cart timer, tracking that hides parcel stages, wheel or popup that covers the listing on arrival, automatic translator (a word-for-word translation reads as "foreign seller"). Reasons: `expert-ecom/references/pratiques-refusees.md`.

## 4. Speed: thresholds and measurement
- **"Good" thresholds**: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less, at the 75th percentile of loads, mobile separate from desktop (VÉRIFIÉ, web.dev "Web Vitals", updated on 31/10/2024, read on 28/11/2026; re-check on 2027-05-28).
- **Before launch (lab), judged relatively**: mobile Lighthouse on the preview of OUR copy and on a base copy of the same theme (without our sections or apps), the same day, 3 measurements each, median; LCP, CLS, and TBT instead of INP (the lab measures no real interaction); label "labo". Rule: no more than 10% regression against the base (method HYPOTHÈSE: margin chosen to exceed the usual gap between two lab measurements; to recalibrate on the real gap of the base's 3 measurements). Reason: a lab LCP under 2.5 s is rarely reached on a Shopify listing with gallery and apps on throttled mobile (ESTIMÉ, practice); an absolute threshold would always be missed and teach nothing, whereas regression against the base shows what WE added. A password-protected store may block PageSpeed Insights (HYPOTHÈSE): Lighthouse in the browser.
- **After traffic (field)**: Shopify web performance report (LCP, CLS, INP of real visitors); label "terrain". Only the field judges against web.dev thresholds; the lab serves to compare two versions.
- **Mobile share**: read in Shopify's sessions by device; figures announced by courses (80 to 99%) contradict each other (ESTIMÉ, contradiction noted).
- Announced benchmark "mobile PageSpeed above 70" (ESTIMÉ, course): web.dev thresholds take precedence.

## 5. The actions that weigh most (practice HYPOTHÈSE, measure one by one)
1. Image 1 light and loaded right away; following images lazy-loaded.
2. No heavy video as image 1 without a cover image.
3. Animated GIFs replaced by a short video or compressed (often the hidden weight, even when converted to animated WebP by Shopify).
4. Every unused app removed, its code included.
5. A single app per need.
6. No automatic carousel as hero.
7. One or two fonts, few weights.
8. No popup on arrival.
9. Ad tracking through official integrations (official Meta app for pixel and Conversions API; detail: ecom-ads).
10. Final test on an entry-level phone on 4G: the desktop lies about perceived speed.

## 6. Slowness diagnosis (if X then Y)
- Lab LCP more than 10% above the base (or field LCP above 2.5 s): look first at image 1 (served weight, wrongly lazy-loaded), then app scripts loaded before it.
- CLS above 0.1 (field) or rising against the base (lab): an app block inserting after the fact (reviews, packs, banner), an image without dimensions, a font that changes text size.
- Field INP above 200 ms: heavy scripts on click (variant selector, pack cards from an app); test the native recipe.
- Mobile far below desktop in conversion: speed and mobile ergonomics before text (`diagnostic.md` §1).
