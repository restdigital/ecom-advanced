# Seasonality: curve, windows, deadline, off-season plan

Load for a seasonal product, a launch date, "what do I do in summer". Written on 2026-11-28. The calendar of holidays and ad occasions is in ecom-ads; a holiday's order deadline is calculated with `expert-ecom/references/pnl-tableau-de-bord.md` §5 (script `pnl.py`, block `date_limite`).

## 1. Classify the product (Google Trends, target country, 5 years)
1. Read the curve of the customer's 2 or 3 words over 5 years.
2. Spot the highest month (peak) and lowest (trough) of each year.
3. Classify (threshold HYPOTHÈSE, to recalibrate):
   - **all year**: the trough stays above half the peak;
   - **long season**: 4 months or more above half the peak, or two peaks in the year;
   - **short season**: fewer than 4 months above half the peak.
4. Trend: compare the peaks year to year (rising, stable, falling). A peak falling 3 years in a row = passing fad.
Trends gives a relative index, not volumes: it classifies, it does not quantify demand.

Same period, past years (`veille-produit.md` §2 bis): the Trends curve says WHEN, the start and end dates of last year's ads say WHO paid at that time; the Meta library only keeps an EU ad for one year after its last delivery (DSA art. 39, VÉRIFIÉ on 28/11/2026).

## 2. Windows by season type (valid for any product)
| Type | Typical windows | Order deadline | Trap specific to the type |
|---|---|---|---|
| Winter, snow sport | peak in December, trough in June: ESTIMÉ (third-party tools summarising Google Trends, excerpt of 28/11/2026); winter holidays by zone | start of window minus worst delivery time | check directly on Google Trends, France, customer's 3 words |
| Holiday gift (Christmas, Valentine's, Mother's and Father's Day, Halloween) | 2 to 4 weeks before the date | holiday date minus worst measured delivery time, processing and margin | the gift buyer buys late: the displayed delivery time makes the sale; offers: `ecom-offre/references/calendrier-offres.md` |
| Back to school, summer, pool, garden | peak 4 to 8 weeks before use | same | a season starting late shifts everything |
| All year with peaks (beauty, pets, home) | two peaks, trough above half the peak | no hard date, but a repurchase peak | season serves to place offers, not to refuse |
| Repurchased consumable | usage cycle (30, 60, 90 days) | stock: cycle minus lead time | the true calendar is repurchase (`recurrence-mrr.md`) |
- Year-end gift: deadline = 24/12 minus the worst measured delivery time, processing and a margin, calculated for EACH product with `expert-ecom/references/pnl-tableau-de-bord.md` §5; a date already past is stated at the top.
- Holiday departures by zone (winter 2027): zone C from 06/02 to 22/02, zone A from 13/02 to 01/03, zone B from 20/02 to 08/03/2027. ESTIMÉ (calendar sites, including vacances-scolaires.com, opened or read in excerpt on 28/11/2026; education.gouv.fr and onisep.fr refuse automatic reading; franceinfo gives zone A from 07/02 to 23/02: contradictory sources, hence ESTIMÉ until data.education.gouv.fr is opened). Before a deadline committing money: open the official calendar, owner's act if the page refuses the agent. One line per zone in `pnl.py` (block `date_limite`).
- Check for any seasonal product (30 min, free, agent's act): Meta library, target country, customer's 3 words, ads delivered during last season (visible up to one year after last delivery): advertisers, start month, end month; then Trends 5 years. Result in the sheet: is the chosen window the one where last year's competitors were spending?
- Q4 is the biggest in volume but ads cost more; Q1 is cheaper, especially noticeable for big advertisers. ESTIMÉ (announced by training courses). An agency guide (2024, mostly American data) warms the audience from September to 20 November, when CPMs are still low, and advises against testing a novelty during Black Friday week (ESTIMÉ, announced): a new product launched end of November pays the highest CPMs of the year (consistent HYPOTHÈSE).
- Southern hemisphere: a winter product can run in Australia during the European summer (ESTIMÉ, author's opinion, video of June 2025); another market, another gate 1, out of scope as long as store 1 does not run on its own.

## 3. Useful launch date (backwards)
Latest go-live date = start of window - worst delivery time - sample lead time (order + receipt + 5 days of checking) - go-live time (page, publication-check (optional skill, if installed: https://github.com/horizonchapter/publication-check), test order). If this date has passed: the window is lost for paid ads; say so at the top, keep organic and prepare the next window. No "holiday special" paid plan within 7 days of the deadline (`expert-ecom/SKILL.md` §6).

## 4. Off-season plan (mandatory for a short season)
One of three routes, written in the sheet with its decision date:
1. **A range that lasts the year**: the same customers, another occasion (e.g. a ski accessory: hiking in summer; a party gadget: weddings, stag and hen parties, birthdays), to check with a gate 1 specific to this use.
2. **Accepted test season**: the season serves to learn (hooks, page, support); the next niche is prepared during the trough (monitoring, gates 1 to 3), without opening a project before the owner decides it (a single project).
3. **Seasonal repurchase**: new references for the same customers next season (`recurrence-mrr.md`), with the e-mail list kept (ecom-retention).
Noted idea, out of scope as long as store 1 does not run on its own: a winter product that works in France can sell in the southern hemisphere during the European summer (ESTIMÉ, author's opinion, video of June 2025); it is a new market, with its own gate 1, never an off-season route by default.
The plan is written in full even if the owner has not yet chosen: "no plan is written" does not fill the sheet. Content: the proposed route and why in one line; 3 to 5 dated actions (e.g. CONTINUER or STOP decision date before the season's last deadline, test review at end of season with `expert-ecom/references/erreurs-debutant.md`, 30 min weekly monitoring during the trough on gates 1 to 3, e-mail list kept for next season); cost in euros and hours; the fallback route; the line "owner's decision, to write in DECISIONS.md before launching the test".
Without a written plan, or as long as the owner has not retained it, the season red flag ("sells a few months a year and nothing is planned for the others") stays active (`grille-produit.md` §3).

## 5. Frequent errors
- Launching a winter product in December and concluding "it doesn't work" in February.
- Buying stock at the end of a short season: it sleeps 9 months.
- Reading Trends on a single word, or in the wrong country.
- Forgetting that the China delivery time eats the end of the window: a 4-week window with 2 weeks of delivery leaves only 2 to sell.
