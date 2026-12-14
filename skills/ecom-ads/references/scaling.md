# Scaling: when to increase, how, and when to stop (0.16.0, 2026-11-28)

Load when asked "my ad works, do I scale?", "do I raise the budget?", or as soon as a winner exists in the sense of `media-buying.md` §7. Raising a budget is an action of the owner; the skill writes the rule, the step and the date. Figured benchmarks: ESTIMÉ (operators), unless stated otherwise. Recheck on 2027-05-28.

## 1. Prerequisites (all of them, otherwise do not scale)
1. Break-even ROAS of the pushed tier under the owner's ceiling, and a basket that pays the real CPA (`seuils-economie.md`). A break-even ROAS above about 2 sells on a small budget but does not scale on Meta alone (ESTIMÉ, convergence of two courses).
2. At least 2 winners, not just one. A scale campaign on a single creative collapses with it.
3. Delivery that holds: stable real delay, refunds under 8%, disputes not approaching 1%, review rating above 3.5 to 3.7 (ESTIMÉ, alert thresholds: `expert-ecom/references/pnl-tableau-de-bord.md`). Stable Meta customer feedback score (`seuils-economie.md` §8).
4. Cash: 1 to 2 weeks of ad spend in advance, counting the Shopify payout at D+3 business days and more for an account deemed risky (`expert-ecom/references/tresorerie.md`). Cash dry = all ads cut.
5. Creative production able to keep up: the engine of scaling is the flow of winners, not the structure.
A condition is missing: write which one, and what would lift it.

## 2. Vertical: more budget on what works
- Only raise the SCALE campaign, never a test campaign.
- Never on a single good day: 2 to 3 days of profit first. **Reading the decision**, every morning at the same time: the last 3 complete days AND the last day, compared to the ROAS scale (`seuils-economie.md` §3 bis). The 3 days above the target ROAS and the last at least at break-even: next step; last day below break-even: touch nothing; 3 days in the band between break-even and target: touch nothing; 3 days below break-even: previous step. A single bad day after an increase never triggers a decrease (anti-emotion rule). ESTIMÉ (an author's logic, `recettes-operateurs.md` §3; target ROAS = owner's decision, otherwise N/A and break-even serves as the threshold).
- Size, operator benchmark: +20 to 30% every 2 to 3 days of profit; wider margin (ROAS well above break-even), no faster than +40 to 50% every 2 days. Meta publishes no percentage threshold (VÉRIFIÉ (secondary source: Meta help quoted by a recap, 28/11/2026)): this is caution, not a platform rule.
- Up to about 1,000 €/day, you can climb by fixed steps (e.g. 50, 75, 100, 150, 200, 300 €); beyond that, by percentage. ESTIMÉ. Three other operator methods (operator-document steps with a one-step jump above a ROAS of about 3.5, the guide's steps, wider past about 1,500 per day, CBO raised 100 by 100): `recettes-operateurs.md` §3, side by side, with no invented average.
- The scale budget rises AT THE SAME TIME as new winners enter it; a recovery is often explained by a new creative that takes the spend (ESTIMÉ, an author's case). With no new winner, no lasting increase: a stagnating scale campaign needs more creatives, not more money.
- Make the change a little before midnight, account time (the platform spreads the day from midnight). ESTIMÉ, weak effect. An operator document rather sets it between 14:00 and 16:00: no Meta source for either; choose a time, write it down, keep it (`recettes-operateurs.md` §4).

## 3. Promoting a winner to the scale campaign
- Duplicate by **post ID** ("use existing post"): likes, comments and shares follow. ESTIMÉ (operator method, described by secondary sources).
- Only profit puts a creative into scale (CPA or ROAS by UTM); a highly engaging but unprofitable TOFU stays in test.
- The winner also stays in its test campaign as long as that one is profitable; the test campaign keeps its budget (never raised); if there is no scale campaign yet, create a NEW one for the winner, never turn the test campaign into a scale campaign (`media-buying.md` §3 and §6).
- An operator's promotion threshold, next to ours: about 1,000 € of spend over the creative's life with at least 20% margin, and a scale campaign opened when 3 creatives have passed it (ESTIMÉ, operator guide, `recettes-operateurs.md` §5). Benchmark for an account that already spends; it does not replace the winner definition (`media-buying.md` §7) or the conditions of §1.
- Iterations of a winner are tested in a separate test campaign (one variable, `usure-innovation.md` §7); the scale campaign only receives already profitable creatives and stays intact (ESTIMÉ, same author, and the "Trouver ou Apprendre" (Find or Learn) rule of `media-buying.md` §4).
- An author's "master CBO" variant (test and scale in the same CBO, `recettes-operateurs.md` §3): simpler, but the equal-budget reading is lost and a failed test weighs on the scale; the skill keeps the separation as long as the account has fewer than 2 winners (precautionary HYPOTHÈSE), and presents it to the owner beyond that.
- Never republish a REJECTED post ID as is (`comptes-blocages.md`).
- Budget share: at first 40 to 50% in scale; aim for 70 to 80% in scale and 20 to 30% in test; a test campaign bigger than the scale campaign is a structure error. ESTIMÉ (practitioners, October 2026 lives).

## 4. Horizontal: new audience pockets
Pushing the budget of a single campaign fills a single pocket and raises cost. Open, in this order (the first that plateaus moves you to the next; same logic as the innovation ladder of `usure-innovation.md` §4):
1. Iterations of the winners, continuously (hook, then face, then call to action; body intact).
2. New angle from the study, with **one page per winning angle** when the angle changes the promise (ecom-page-produit, dedicated pages).
3. New mechanism when the angle tires: same benefit, another form or another use.
4. New avatar or another main emotion (from shame toward laughter, from use toward gift).
5. New landing page: a changed page can unblock a stuck ad.
6. New market only if the product holds on the first one (and after rereading the country's legal rules: `expert-ecom/references/marche-pays.md`).

## 5. Future tiers: not before 1,000 €/day of spend
The skill mentions them so they can be recognized; it never proposes them before this volume.
- **Cost cap (cost per result goal)**: Meta aims for a weekly average cost; too low, the campaign no longer spends. Adjustments of 5 to 10% and 7 days of waiting after a change. VÉRIFIÉ (secondary source: recap quoting Meta help, 28/11/2026).
- **Bid cap**: ceiling on each auction, stricter; does not spend if the price is not met.
- **Second chance campaign** in cost cap (little-served creatives that sold, former winners): ESTIMÉ (a practitioner). Not a catch-all.
- **Surf scaling** (increase during the day reverted in the evening): only with real volume and a wide margin, 1 to 2 times a week at most; it is not a lasting increase. ESTIMÉ (a practitioner).
- **The tCPA of any capped bid starts from the FULL maximum CPA** (`expert-ecom/references/economie-unitaire.md` §2: maximum CPA excl. VAT minus the desired profit). A formula "price - 10% - product cost" forgets VAT, payment, returns and social contributions: rejected. Neutral example (calculation, invented figures): product at 49.90 € incl. VAT, delivered cost 12 €; the trainer's formula gives 49.90 - 4.99 - 12 = 32.91 €; the full maximum CPA (VAT, payment, returns, contributions removed, `expert-ecom/scripts/pnl.py --unite`) is much lower: the difference is lost on each sale.

## 6. Signs to stop scaling (step down, stop pushing)
Lengthening delays, after-sales tickets piling up, refunds or disputes rising, rating falling, Meta customer feedback score falling, weekly MER below the break-even MER (`expert-ecom/references/pnl-tableau-de-bord.md`). A single sign = budget frozen; two = back to the previous step and fix the cause before any increase.

## 7. Beginner mistakes
Doubling the budget at once; raising every day with no new winner; raising a test's budget; scaling on one creative; scaling with a payment provider opened only a few weeks ago; scaling without looking at the bank balance.
