# Google diagnosis: symptom, probable cause, action

Loaded for "why Google isn't selling", "zero impressions", "my Shopping campaign spends without selling", and at each weekly review of an account that is delivering. Written on 2026-11-28, completed that night in round 3 (copied content, value after post-purchase offer, reviews, MPN). Causes are ranked hypotheses (operator HYPOTHÈSE unless stated): test the first, then the next. Change only one link at a time.

## 1. Before diagnosing
- Measurement checked this month (`mesure-google.md` §3)? Otherwise the diagnosis is about measurement, not the campaign.
- Enough data? Under 100 clicks on a product, read impressions and click-through rate, not conversion.
- Is the problem Google? If the page does not convert with Meta or organic either: ecom-page-produit first.

## 2. If X then Y
| Symptom | Cause to test first, then next ones | Action |
|---|---|---|
| Products approved, zero impressions in free listings | title made of in-house names; wrong product type or category; price far above visible offers; season | gate of step 0 (`google-ads-petit-compte.md` §2): fewer than 100 impressions in 4 weeks = title rewritten with the counted words from the study (`flux-produit.md` §3); read competing offers on Google Shopping |
| Zero impressions in paid Shopping | CPC cap too low for the auction; budget used up early; products excluded from the group | raise the CPC of 3 test products without exceeding the cap of §3 of `google-ads-petit-compte.md`; if the cap is not enough: paid Shopping unprofitable, back to step 0 |
| Impressions, click-through rate under 0.5% over 4 weeks (threshold HYPOTHÈSE) | main image unreadable as thumbnail; price above market; first 70 characters vague | redo the image first, then compare prices with the first 5 offers (competitiveness report if GTIN), reread the title on its own |
| Clicks, no add-to-cart | page, price, delivery time, trust; or ad and page that do not show the same variant or price | first point 11 of the grid (`merchant-center.md` §2: 3 feed links opened on phone in private browsing); then ecom-page-produit (diagnosis) |
| Add-to-carts, no purchase | fees or delivery time discovered at checkout; payment method; paid option pre-ticked | same delivery figure everywhere (`merchant-center.md` §2), test order, `expert-ecom/references/pratiques-refusees.md` §2 |
| Sales in Shopify, zero conversion in Google Ads | tag, consent, event mapping | `mesure-google.md` §3 |
| Measurement broken for a few days (tag removed by an app or theme change, site down) under automatic bidding | the algorithm learns on zero-sale days | repair, redo the check of `mesure-google.md` §3, then data exclusion over the period, set right away and never removed (VÉRIFIÉ 10370710, `google-ads-petit-compte.md` §8); never an exclusion for a promotion (seasonality adjustment, same §8) |
| High lost impression share (rank) in Shopping | CPC below the market auction; weak title, image or price | do not exceed the CPC cap; feed first (`google-ads-petit-compte.md` §2 bis) |
| "Mismatched price" on bundle products | the page opens the preselected bundle instead of the link's variant; price changing by country (Markets) | point 11 of the grid, defect reported to ecom-page-produit |
| Spend from day one above daily budget | normal behaviour (up to 2 times the budget on a given day) | test: nothing to touch as long as cumulative spend stays under the test budget, pause above; permanent campaign: nothing to touch if the month stays under 30.4 budgets (`google-ads-petit-compte.md` §4) |
| Doubled conversions | two tag paths | keep only one |
| Good campaign ROAS, flat month MER, few new customers | the campaign lives off the brand | brand exclusion, brand Search separate (`performance-max.md` §4) |
| Spend on unrelated queries | feed-only PMax or URL expansion; negatives missing | starting negatives and sorting rule (`google-ads-petit-compte.md` §5: more than 2 times the CPC cap without add-to-cart = excluded as exact match), supplied elements, or return to standard Shopping |
| CPC rising each week | seasonal competition; automatic bidding without cap | CPC cap, or pause until next season if the affordable CPA is exceeded |
| Several rejections the day after a sale or bundle change | promo word in the title or on the image; sale price without dates; struck price without history; bundle struck price sent by the app | `flux-produit.md` §5, then `refus-suspensions.md` §2 |
| Warning or suspension | identity, policies, delivery times, price | `refus-suspensions.md` §3, no new account |
| "Misrepresentation" while points 1 to 11 of the grid are green (especially a dropshipping store) | description and photos copied from the supplier or another store; empty or generic "About" page; inconsistent customer or review numbers (ESTIMÉ, testimonies) | point 12 of the grid (`merchant-center.md` §2): sentence searched in quotes, main image reverse searched, texts rewritten, "About" with the real identity, sourced figures; then ONE review request |
| Google conversion value different from Shopify total on orders with post-purchase offer | the offer added after payment does or does not enter the value sent (INCONNU depending on app) | test order with the offer accepted (`mesure-google.md` §4); ROAS read again with the ratio written in the deliverable |
| Product reviews rejected or review feed blocked | reviews not transmitted (negatives removed), reviews taken from another site, reviews written by the store or generated, incentivised reviews unmarked | `merchant-center.md` §6 (rules 6098512): full feed, negatives included; doubtful reviews removed at the source, never recreated |
| Good CPA one month, bad the next | season, fatigue, supplier stock, longer delivery time | reread season and real delivery time before touching bids |
| Ads from another site on the store's name, customers complaining about an order never placed with us | copycat site | brand Search, dated screenshots, report file via ecom-marque (`google-ads-petit-compte.md` §5) |
| "Duplicate offer" or several listings for the same item | copy created to test a title, or double sync (two apps, two sources) | a single offer per item and a single source; the copy leaves the feed (`flux-produit.md` §3) |

## 2 bis. Stagnating Shopping account: the repair order
The four causes that kill a Shopping account, according to an agency (ESTIMÉ, method read on 2026-11-28): titles never touched, brand and non-brand mixed, the whole catalogue in one campaign, budget raised on a broken feed. Repair order, without skipping a step: 1) feed (zero rejection, site price = feed = checkout, stock synced daily); 2) titles (`flux-produit.md` §3); 3) segmentation (`flux-produit.md` §7); 4) budget, last, and only within the cap.

## 2 ter. Weekly audit (15 minutes, as soon as anything paid is running)
From the feed export and the products report of the last 30 days, four lists sorted by spend: 1) products or variants spending without conversion (exclusion candidates, threshold: more than 1 affordable CPA without add-to-cart, method HYPOTHÈSE); 2) the 10 products that make the value, with any open warning; 3) titles starting with the brand; 4) missing attributes (GTIN, or real MPN with the manufacturer's brand, or `identifier_exists`, then brand, colour, size, age, gender); an MPN that looks like a store SKU is checked with the supplier. An AI can produce these lists from the two files; the agent proofreads, the owner decides exclusions. The result goes into section 2 or 6 of the deliverable, dated.

## 3. What we do not do during a diagnosis
Change budget, bid, title and image on the same day; judge an automatic-bidding campaign before 6 weeks; increase the budget to "unblock the algorithm" without measured conversion; buy an app or a CSS to fix a page problem.
