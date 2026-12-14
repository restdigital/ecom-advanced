# Diagnosing a video ad from its numbers (0.16.0, 2026-11-28)

> Contents — Read through this list, then read the relevant range (offset/limit). Lines · heading.
> - 22-38 · Definitions (always state which one is used)
> - 40-44 · Starting benchmarks (ESTIMÉS, unofficial sources)
> - 46-53 · Account judges, above the ad
> - 55-56 · Role rule (before cutting)
> - 58-64 · Reading traps
> - 66-68 · Sales basis
> - 70-78 · Decision tree
> - 80-81 · Organic diagnosis (before paying), read by the…
> - 83-87 · Qualitative signals (free, to note with the…
> - 89-93 · Weekly tracking (columns of…
> - 95-96 · Output

The benchmarks below are common orders of magnitude, ESTIMÉS, not rules. They vary with product, price, country and period. The true reference is the median of YOUR own ads: from 10 tracked ads onward, compare to that median.

Principle: "the hook is 3/4 of the ad" is true for VIEWS, false for SALES. Read the 4 numbers in order (hook, retention, click, conversion) and change only the first weak link.

## Definitions (always state which one is used)
| Metric | Calculation | What it judges |
|---|---|---|
| Hook rate | 3-second video plays / impressions (Meta); 2-second views / impressions (TikTok) | the first 2 to 3 seconds |
| Hold rate | ThruPlay / 3-second video plays (ThruPlay = video watched to the end or at least 15 s) | the rest of the video, among those the hook retained |
| Retention curve | share of viewers still there at each second | the exact second of the drop |
| Link CTR | link clicks / impressions | the desire to know more, the angle and the offer |
| CPM | spend / impressions x 1,000 | the cost of the audience, the perceived quality of the ad |
| Link CPC | spend / link clicks | CPM and CTR combined |
| Click-to-view rate | landing page views / link clicks | page speed on mobile (below 60%: page at fault) |
| Cost per page view | spend / landing page views | the true cost of a visitor, to compare with the maximum cost per view (`seuils-economie.md` §4) |
| Add-to-cart rate | add-to-carts / page visits | the product page and the offer |
| Conversion rate | purchases / page visits | the page, the offer, the checkout |
| CPA | spend / purchases | to compare with the maximum CPA |
| ROAS | revenue / spend | to compare with the break-even ROAS |

Hook rate and hold rate are not native Meta metrics: they are custom calculations to create in the manager from "3-second video plays", "ThruPlay" and "impressions" (definitions read on 2026-11-27 in Meta Business help, "About Video Ad Metrics", as an excerpt). Some accounts and some prompts calculate hold rate as ThruPlay / impressions: values are then much lower. Write the formula used at the top of every diagnosis and never compare two ads calculated differently. TikTok hook rate (2 s) is inflated by construction: never compare it with Meta's (VÉRIFIÉ (secondary source: project research, 28/11/2026)).

## Starting benchmarks (ESTIMÉS, unofficial sources)
Hook rate under 25% = weak, above 30% = solid (an average of 25.44% over 88,329 Meta sales video ads is cited by a vendor, 2026: ESTIMÉ, source not opened). Hold rate (on 3 s plays): 10 to 15% = fair, below = weak; sources publish 12 to 50% and contradict each other: compare with your own median. Link CTR under 1% = weak.
Benchmarks from the PDF  (product at 40 to 60 € in Europe, ESTIMÉ, read in its tables on 28/11/2026): they agree with the above (CTR under 1% weak; CPM above about 25 € expensive) and add a link CPC, good below about 0.80 €, bad above about 2 €; a video author judges the first day of a CBO at a CPC below about 1.30 to 1.40 € (ESTIMÉ, `recettes-operateurs.md` §1). Their CPA and ROAS bounds are not reused: with no link to margin, they are wrong for another price; the judge remains the calculated maximum CPA. These benchmarks classify a symptom, they cut nothing on their own (1,000 impressions at 1% = 10 clicks: noise).
One benchmark per metric. The "on impressions" hold rate equals hook rate x hold rate (30% x 15% = 4.5%): a "5% on impressions" read elsewhere therefore describes a good ad, not a minimum; do not mix the two bases. Conversion rate of a single-product store: very variable; benchmark for an ESTABLISHED store often between 1 and 4%; NEW store without reviews: 0.5 to 2.5%, central 1.2% (ESTIMÉ, `expert-ecom/references/economie-unitaire.md` §5). Never use an established store's benchmark for a new store.
No conclusion under about 1,000 impressions per ad for hook rate, nor under a hundred or so visits for conversion rate, nor on CPA below the minimum number of purchases written before the test (benchmark ESTIMÉ: 5 per ad; seuils-economie.md §5). Below these volumes: "not enough data", the spend still missing to conclude, and the decision taken on leading indicators (cost per add-to-cart and per initiated checkout, seuils-economie.md §4).

## Account judges, above the ad
| Metric | Calculation | What it judges | Alert |
|---|---|---|---|
| MER | Shopify net revenue / marketing spend incl. tax across all platforms | the health of the whole account: sole final judge along with the bank balance | below the calculated break-even MER (`expert-ecom/references/economie-unitaire.md` §2), never below a training course's "2" |
| Cost per new customer, new-customer MER | ad spend / new customers; revenue from first orders / ad spend | whether ads still recruit or the account lives off its old customers | cost per new customer above the maximum CPA of the 1st order (`seuils-economie.md` §2 bis) |
| Contribution margin after ads | (revenue - delivered product cost - other variable costs - ads) / revenue | the real profit per sale | danger below about 15% (ESTIMÉ, operator guide) |
| RPV and profit per visitor | revenue / sessions; total CM2 / sessions | the offer and the whole funnel, post-purchase add-ons included | compares two offers (`ecom-offre/references/juge-rpv.md`), never conversion alone |
Creative ROAS, campaign ROAS, account ROAS and MER do not say the same thing: decide top-down (account, campaign, creative), never the reverse.

## Role rule (before cutting)
A creative is judged on ITS role: a TOFU on hook rate, hold rate and CTR; a BOFU on profit; a static offer ad to cold traffic (account without retargeting, `media-buying.md` §5) on link CTR and CPC or cost per page view, never on a hook rate. A TOFU with good engagement numbers that feeds a BOFU's sales is not cut because its ROAS is average (`media-buying.md` §6). If all the spend goes to an unprofitable BOFU static, then the TOFUs are the ones not retaining: rework the videos.

## Reading traps
1. Good hook rate, zero sales: bait hook, unconnected to what follows (`hooks.md` §0).
2. Low CPA on a frequently returned product: toxic product; read refunds and disputes before congratulating.
3. "Meta spends everything on the TOFUs then switches to the BOFUs" means nothing on its own: this pattern only appears after several thousand euros (ESTIMÉ, one practitioner).
4. Hook rate compared with a public benchmark: a hook rate is compared with ITS OWN account and the same formula; published averages (25.44% over 88,329 sales video ads, median of 30.5% over 60 brands) are ESTIMÉ (announced by Billo and MHI Growth Engine, pages not opened).
5. Delivery time of 20 days or more: it slows conversion before anything else (ESTIMÉ, one practitioner); no ad fixes a delivery time.
6. Ad that takes all the spend for 3 to 4 days without profitability: mechanism misunderstood or weak call, iterate it before cutting it.

## Sales basis
The two bases err in opposite directions (`structure-campagne.md` §3): Meta (1-day view, modelled conversions) often counts more than Shopify; last-click UTMs count less, especially for TOFUs. So: the account is judged on MER; each ad is read on both bases side by side, plus the answers to "how did you hear about us?"; a TOFU is never cut on the UTM basis alone. Write the bases used and the attribution window at the top of the diagnosis.
Customer value: cost per new customer and new-customer MER every week (`seuils-economie.md` §2 bis); repeat purchase INCONNU as long as Shopify does not have 90 days of customers; no CPA judged "profitable over the long run" before then.

## Decision tree
1. **Weak hook rate**: the problem is in the first 3 seconds. Check in order (grid of analyse-10s.md): movement from image 0, only one thing to look at, text legible in 1 second and outside the interface, the target recognises themselves in the scene, emotion, curiosity, solution shown too early, customer's words, clear link with the product, format already seen everywhere in the niche (fatigue). Action: 3 new OPENINGS (hooks.md) from different families on the same remainder (if the owner writes their hooks: 3 briefs naming the missed point and the type to try).
2. **Fair hook rate, weak hold rate**: the hook promises something the rest does not deliver, or the rest is slow. Read the curve: the second of the drop. Action: tighten 3 to 10 s, show the mechanism instead of saying it, cut any shot of more than 2 seconds with no information, place a re-hook (reveal, "VS", musical drop) before the drop. Do not redo the hook.
3. **Fair hook and hold, weak link CTR**: people watch but do not want the product, or the product moment is too weak (the product is not the cause of the reaction). Action: test another angle from the study, make the product responsible for the payoff, show the offer and guarantee earlier.
4. **Fair CTR, few add-to-carts**: the page does not keep the ad's promise (different message, surprise price, slow page, vague size or delivery). Action: align the top of the page with the winning hook (same word, same scene, same price), run the grid of ecom-page-produit.
5. **Fair add-to-carts, few purchases**: fees or delivery time discovered late, express checkout missing, lack of trust. Action: fees and delivery time visible from the page, payment methods, guarantee near the button. If the page is clean, it is the offer: change the offer or the price (ecom-offre; an operator judges the change 2 to 3 days later, ESTIMÉ), never during a test.
6. **Everything is fair but CPA above the maximum CPA**: the ad works, it is the economics that do not hold. Action: average order value (bundles, preselection: rule of ecom-page-produit, the card with the highest margin in euros per order among the bundles an ordinary buyer might want), price, product cost. Refer to decision-business (optional skill, if installed: decision-business (not published)); remaking ads will not change anything.
7. **Very high CPM with good rates**: audience too narrow, expensive period (November and December: season coefficient, `seuils-economie.md` §7) or poorly rated ad. Action: broaden, compare with the other ads of the same week and with the CPM of the previous 30 days before concluding.
8. **Falling results on a winning ad or scale**: first read frequency, reach and CPM, then ROAS. Frequency of the last 7 days compared with that of 30 days, never with a fixed threshold: rising frequency, stagnant reach and falling CTR = saturated pocket; rising CPM with stable frequency = more expensive auction (season, competition), not the creative. Then the signs of usure-innovation.md (fatigue label, CTR falling several days, hook rate falling) over 7 days against 30 days. Action: go up one level on the innovation scale, or open a new pocket (`scaling.md` §4), instead of redoing the same ad or lowering the budget on a single bad day.

## Organic diagnosis (before paying), read by the owner at D+2
TikTok and Instagram stats of OUR videos: average watch time and share watched in full; retention curve (it gives the true second of the drop); traffic sources, profile visits, clicks on the bio link; shares and comments per view. Compare with the account's median. Threshold to PROPOSE pushing a video as an ad (ESTIMÉ, to be tuned over 10 videos): views at D+2 at least 2 times the account median and share watched in full above the median, with a commercial or licensed sound (execution-video.md §3). New account: under 3 published videos, no median, no proposal to push (publish first); from 3 to 9 videos, provisional median of published videos, labelled HYPOTHÈSE; at 10, account median. No threshold in absolute views: it would be invented. The act of paying remains the owner's.

## Qualitative signals (free, to note with the numbers)
- Comments asking for more: appetite for a series (serial format).
- "Already seen", "this ad again" comments: fatigue.
- Repeated questions (size, delivery time, price): objection to address in the ad AND next to the page's button.
- Many views, few clicks, comments about the joke and not about the product: the product moment is too weak.

## Weekly tracking (columns of `strategie/SUIVI-PUBS.md`, filled every Monday)
- One line per ad and per week: name (`AAAAMMJJ_produit_angle_hookNN_format_vN`), landing page, dates, displayed spend, impressions, reach, 7-day frequency, CPM, hook rate and hold rate (formulas written), link CTR, page views, add-to-carts, initiated checkouts, Meta purchases (7-day click, 1-day view) and Shopify orders by UTM side by side, new customers and cost per new customer, CPA and ROAS on each basis, customer feedback score.
- One account line: MER, new-customer MER, answers to "how did you hear about us?", incremental attribution columns if displayed (directional reading).
- One tab for organic videos (views at D+2, share watched in full, account median).
- Comparisons: 7 days against the previous 30 days; never a fixed frequency or CPM threshold.

## Output
Formula used · sales basis (Shopify by UTM or Meta) and attribution window · numbers received (N/A for missing ones) · sufficient volume or not · second of the drop if the curve is provided · most probable cause in 1 sentence · evidence · 3 ranked actions · what cannot be concluded.
