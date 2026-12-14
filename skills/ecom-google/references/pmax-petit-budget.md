# Performance Max on a small budget: step by step

Version 0.8.0, written on 2026-11-29. Load as soon as "PMax" is said AND the written budget is small (a few hundred currency units). Complements `performance-max.md` (switching thresholds, structure, reading). What Google says, VÉRIFIÉ on 2026-11-29 on support.google.com/google-ads/answer/11546049: no rule links budget size to the target CPA or ROAS; group into few campaigns; separate only for another country, another language or another budget or ROAS; a target ROAS is chosen according to the real margin. Everything below on budget size is therefore an operator method: method HYPOTHÈSE. Screens change: screen path ESTIMÉ, read in that day's interface. Re-check on 2027-05-29.

## 1. The calculation that decides BEFORE creating the campaign (5 minutes)
Inputs (all read from the store's files, never an example): maximum CPA excl. tax of the offer the ad shows; expected click conversion; remaining cap after the other channels; max CPC (`google-ads-petit-compte.md` §3).
1. Clicks per day = daily budget / max CPC.
2. Conversions per day = clicks per day x expected conversion.
3. Conversions over 14 days = conversions per day x 14. **Fewer than 10: PMax not launched** (method HYPOTHÈSE: below that, Google's 15 conversions over 30 days are not reached and the algorithm learns nothing).
4. Possible duration = remaining cap / daily budget. **Fewer than 42 days: PMax not launched** (six weeks of delivery before any judgement, VÉRIFIÉ, `performance-max.md` §5).
FICTITIOUS example (HYPOTHÈSE): maximum CPA 25.66, conversion 1.2%, max CPC 0.31, budget of 11 per day: 35 clicks, 0.43 conversions per day, 6 conversions in 14 days (fewer than 10). For 10 conversions in 14 days you need about 18.4 per day, i.e. 258 over 14 days and 773 over 42 days; with a cap of 150, the possible duration at 18.4 per day is 8 days: PMax not launched. Written verdict: "standard Shopping step or free listings; PMax when the cap covers 42 days at 18.4 per day".
If the result is "not launched": the sheet says so in one line with both numbers, proposes the lower step (`google-ads-petit-compte.md` §2) and sets the review date; it does not propose a "small PMax to see".

## 2. If both thresholds pass: setup (owner's actions, with what they see)
1. **Prerequisites**: Merchant Center linked, feed without BLOQUANT, measurement checked by a test order, brand Search already in place or decided (`google-ads-petit-compte.md` §1).
2. **Creation** (path ESTIMÉ): Campaigns > New campaign > Sales objective > Performance Max type > country's Merchant Center feed source; see: the campaign lists the feed's products.
3. **Starting bid**: maximise conversion value WITHOUT target ROAS; add the target ROAS only after 15 conversions over 30 days (Google's threshold, VÉRIFIÉ 6268637, `performance-max.md` §1), at the value of the reference offer's break-even ROAS (`mesure-google.md` §4).
4. **Budget**: the daily budget of the §1 calculation, never more; end date entered (day 42); no change of more than 20% at once during learning (operator blog benchmark: a significant change restarts learning, ESTIMÉ: read in third-party guides on 2026-11-29, not confirmed by Google).
5. **Country and language**: a single one (`flux-multi-pays.md`); "presence" location (people in the country) rather than "interest" so as not to deliver outside delivered countries.
6. **Assets**: a real vertical video and a horizontal one (ecom-ads), 3 headlines, 2 descriptions with no unproven promise, images of the real sample; no "feed only" on a small account (`performance-max.md` §3).
7. **Brand exclusion and final URL**: brand list excluded from PMax, brand Search separately; pages that do not sell (blog, contact, CGV) excluded from final URL expansion (`performance-max.md` §4).
8. **Launch check**: a screenshot of the campaign (budget, end date, country, bid), the exact asset text and the time.

## 3. The reading calendar (no decision before day 42, except alert)
| Day | Action | What you read | Allowed decision |
|---|---|---|---|
| 0 | launch, screenshot | budget, country, end date | none |
| 1 to 3 | change nothing | refused products, day's spend (never more than 2 times the daily budget) | fix a feed refusal, never the bid |
| 7 | search terms report | share of conversions on brand queries, absurd queries | add a negative; cut if absurd queries or broken measurement |
| 14 | read conversions | number of conversions, cost per conversion | none (learning); note the gap with maximum CPA |
| 28 | read ROAS and brand | non-brand ROAS, number of new customers | add target ROAS if 15 conversions; otherwise nothing |
| 42 | judgement | ROAS, month's MER, new customers, total spend vs cap | CONTINUER, PIVOTER (feed, titles) or ARRÊTER, written in the deliverable |
Alert (immediate cut, even before day 42): spend on unrelated queries, false conversion value (broken measurement), product refused while under review, or suspension: the first three are fixed before restarting, the last falls under `refus-suspensions.md`.

## 4. Reading without lying to yourself (cases that wrongly suggest it works)
- ROAS of 6 read over 14 days with 3 conversions: 3 conversions prove nothing; write "n = 3, INCONNU".
- Good ROAS and 70% brand share: PMax harvests the brand, not new customers; the honest reading separates brand and non-brand.
- "Add to cart" conversion counted as a sale: the conversion value must be the purchase with the value paid (`mesure-google.md`).
- ROAS correct but refunds the following month: re-read the MER at D+45 with returns.

## 5. When to stop, when to move to the next step
- STOP: day 42 reached with fewer than 15 conversions or a break-even ROAS never approached: the lower step resumes; the sheet writes the total cost (spend, conversions) and why (feed, price, page, delivery time).
- NEXT STEP: at least 50 purchases and 7 profitable days in a row (prudent agency threshold, `performance-max.md` §1): budget raised by 20% at most per week; second country only after (`flux-multi-pays.md` §1).
- Before any increase: the owner's cap is re-read; beyond it, "exceeds the cap, owner approval required".
