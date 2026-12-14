# Monthly P&L and weekly dashboard

Load for "do the P&L", "how much did I really earn", "give me the weekly review". Written 2026-11-28, revised 2026-11-28. Read figures on Shopify, on payouts and on invoices, never on an ad platform dashboard alone.

## 1. The `PNL-AAAA-MM.md` file (one per month, in `strategie/`)
At the top: "réel" (actual) or "prévisionnel" (forecast) in the title, a routing block in bullets of 25 words at most (SKILL.md §0.1: step, read today, missing, blocks opening, ready to install, to be decided), a one-sentence verdict of 40 words at most with TWO words from the script: the data status (IRRÉALISTE, FRAGILE or LISIBLE) AND the result (GAGNE, À L'ÉQUILIBRE or PERD, net profit of the plan column, break-even = within 2 % of net turnover), followed by the amount: "LISIBLE, PERD 512 €". Never write a losing month as just "LISIBLE". Form model: `exemples/PNL-exemple-fictif-lampe-2027-01.md` (never reuse its figures).
Lines, in this order (each amount with its label and source; the names in brackets are the `pnl.py` keys):
1. Gross sales (`ventes_brutes`), minus discounts (`remises`: codes, wheel, automatic bundle discount), plus shipping charged to the customer (`port_facture`) = turnover collected.
2. Minus refunds (`remboursements`) = net turnover. **Single definition of the pack, that of `pnl.py`**: net turnover = gross sales - discounts + shipping charged - refunds; a lost dispute is not removed from turnover, it is a cost (`litiges`, item 3). **Social contribution base = net turnover**, the same in `pnl.py` and `decision-business/scripts/chiffrer.py` (ESTIMÉ: URSSAF takes collected receipts, rebates and refunds deducted; confirm on autoentrepreneur.urssaf.fr before the first declaration).
3. Minus variable costs: product cost, VAT billed by the supplier, shipping, duties and import fees, payment, currency, packaging, returns provision, disputes.
4. Minus social contributions (rate x net turnover) = margin before marketing (CM2, `economie-unitaire.md` §2).
5. Minus ads excl. VAT x (1 + ad VAT) (`tva_pub_pct`, 20 by default, `economie-unitaire.md` §1 item 12) and content (samples, UGC, shipments to creators) = CM3.
6. Minus fixed costs, at the invoice amount incl. VAT: Shopify subscription, apps, tools, CFE (local business tax) = real net profit.
7. Indicators: MER, break-even MER, maximum CPA incl. and excl. VAT, real CPA excl. VAT, average cart, share of new customers, refund rate. As soon as a customer comes back, three more (glossary): **nCAC** = month's ads incl. VAT / month's new customers (compare with maximum CPA: it tells whether acquisition pays); **new-customer MER** = net turnover from new customers / ads incl. VAT; **first-order profit** = CM2 of the first order - nCAC, next to the average CM2 of repeat purchases over 90 days. Rule: pay an nCAC above the maximum CPA only if MEASURED repeat purchases (Shopify cohorts, at least 90 days) cover the gap; a hoped-for repeat purchase does not count.
8. Mandatory columns of a forecast (produced by the script): plan; at maximum CPA (`--pub-cpa-max`, the break-even month); worst case 20 % VAT on the sale while `statut-fiscal-fr.md` §4 is open (`--pire-cas-tva`); "if ACRE granted" when it is requested (`cotisations_acre_pct` line, never counted as granted). The number of orders comes from the plausible CPA (`economie-unitaire.md` §5), not from a wish: `--commandes=N` to play the central and best cases.
9. Cash: available, held by the payment provider, commitments of the next 14 days (`tresorerie.md`).
10. "à trancher" (to be decided) items (import-flow VAT, VAT on EU services, GPSR, who pays the duties, ceiling excl. or incl. VAT): name them, never replace them with an invented figure. Open import-flow VAT is also a table LINE, just under turnover: "TVA du flux d'import : à trancher (SIE), non chiffrée" (import-flow VAT: to be decided with the tax office, not costed) in the plan and maximum CPA columns, the amount in the worst-case column.
11. Order deadline for the next holiday (`date_limite` block, §5).
12. One decision for the following month (only one), with the figured threshold that would change it, and a sensitivity line: effect in euros of the two most uncertain items (who pays the duties, rate of non-EEA cards, provision), recalculated by the script.

## 2. Where to read each real figure (read-only, the agent changes nothing)
| Figure | Where | How |
|---|---|---|
| gross sales, discounts, returns, net sales, shipping charged, orders | Shopify admin, Analytics, month's sales report | Shopify connector (read analytics tool, `run-analytics-query`): `FROM sales SHOW gross_sales, discounts, returns, net_sales, shipping_charges, orders DURING last_month`; query run as is on 28/11/2026, accepted, the 6 columns returned (VÉRIFIÉ); a specific month: `SINCE 2026-12-01 UNTIL 2026-12-31` instead of `DURING last_month`; new customers: same query `GROUP BY new_or_returning_customer` (both variants accepted the same day); 0 rows or zeros = no sale in the period, not an error. Fallback if the connector is missing or refuses: the owner exports Analytics > Reports > "Ventes au fil du temps" (sales over time) as CSV for the month; columns read: ventes brutes, réductions, retours, ventes nettes, frais d'expédition, commandes (names shown in the admin, reread them on the export) |
| share of each payment method | same connector | `FROM payments SHOW gross_payments, refunded_payments GROUP BY payment_gateway DURING last_month` (run on 28/11/2026, accepted, VÉRIFIÉ); used to weight fees (`economie-unitaire.md` §1 item 7) |
| payment fees, disputes, reserves, payout dates | Shopify Payments, payouts | payouts export (one line per transaction, fees included) |
| ads excl. VAT and VAT billed | Meta, TikTok, Google invoices (billing centre) | amount excl. VAT, VAT billed or not (used to settle `tva_pub_pct`) |
| product cost, shipping, supplier VAT | orders placed with the supplier or in DSers | one line per customer order; price gap = alert |
| duties and import fees | carrier or supplier invoice | INCONNU until a parcel has gone through: worst case |
| subscriptions | Shopify and apps invoice | amount paid incl. VAT |
Rules: actuals replace the HYPOTHÈSE line by line, with the replacement date; a month's returns provision goes to 0 as soon as its real refunds are entered (never both); investigate a gap of more than 5 % between Shopify turnover and the sum of payouts before concluding (reserve, dispute, refund in progress).

## 2 bis. Daily check, from the first ad online (3 lines, every morning, in the weekly table)
1. Yesterday's ads incl. VAT (all platforms) against yesterday's CM2 (yesterday's Shopify orders x CM2 per order of the tier sold).
2. Cumulative gap since the start of the week: sum of CM2 - sum of ads incl. VAT.
3. Today's decision, written: if yesterday's ads incl. VAT exceed 2 times yesterday's CM2 AND the cumulative gap has been negative for 3 days, propose to the owner to cut or lower (prudence HYPOTHÈSE threshold, recalibrate after 2 weeks; ecom-ads applies its cut rules). Under 3 days of data, do not act on a single day.
Reading: `FROM sales SHOW net_sales, orders SINCE -1d UNTIL today` through the connector (accepted on 28/11/2026, VÉRIFIÉ; the window includes the current day, so read before the first morning sales or pass the exact dates `SINCE AAAA-MM-JJ UNTIL AAAA-MM-JJ`), spend read in the ads manager (excl. VAT, x 1.2). The agent cuts nothing itself.

## 3. The `TABLEAU-DE-BORD-AAAA-Sxx.md` file (every week)
| Indicator | Where to read | Alert threshold | If the threshold is crossed |
|---|---|---|---|
| Sessions | Shopify sessions report | monitor | paid traffic falls: creative fatigue (ecom-ads) |
| Add-to-cart rate | Shopify, conversion funnel | under about 5 % (HYPOTHÈSE, recalibrate on 2 real weeks) | page or price link: ecom-page-produit, ecom-offre |
| Checkout-started rate | same report | less than half of carts (HYPOTHÈSE) | fees or delay discovered late: shipping, delay, fees at the door (`legal-vente-fr.md` §4) |
| Share of clicks that become a session | ads manager: landing page views / link clicks | under 70 % (HYPOTHÈSE) | slow page or placement that clicks by accident: page speed (ecom-page-produit), placements (ecom-ads); the real value replaces `clic_session_pct` |
| Conversion (orders / sessions) | same report | compare with the central case of `economie-unitaire.md` §5 | below the central case over more than 1,000 sessions: the page, not the ads |
| Cost per add-to-cart | ads manager (excl. VAT) | above 20 % of average cart (trainer benchmark, ESTIMÉ) | the offer or page does not hold: ecom-ads decides, the base flags it |
| Reach and CPM of each test | ads manager | write next to spend | a high-CPM test reached few people: it proves less for the same money |
| Weekly MER | Shopify net turnover / ads incl. VAT of all platforms | under break-even MER (calculated) | no budget increase; find the link (ecom-ads diagnosis) |
| CM3 per order | weekly P&L | negative | cut what makes it negative (tier, ad, shipping) |
| Refund rate | Shopify, refunds / turnover | above 8 % (ESTIMÉ, training benchmark) | stop budget increase, fix quality, promise or delay |
| Dispute rate | payment provider | approaching 1 % (ESTIMÉ); aim under 0.5 % (prudent HYPOTHÈSE) | stop scaling, proactive support, parcel tracking (ecom-retention) |
| Support tickets per order | store inbox | above 5 %, alarm at 10 % (ESTIMÉ) | read the tickets, fix the cause on the page |
| Real average delay | order and delivery dates | above the displayed delay | proactive e-mail to waiting customers, displayed delay corrected the same day |
| Review rating | review app | under 3.5 to 3.7 stars (ESTIMÉ) | stop raising the budget |
| Share of new customers | Shopify | monitor | a MER that holds thanks to returning customers does not prove acquisition |
| Delay between paid ads and available money | ad debit and payout dates | more than 7 days (ESTIMÉ, training benchmark) | recalculate cash coverage before any increase (`tresorerie.md` §2) |
| Recently cut ad sets | ads manager, attribution window | late-attributed sales put them back above break-even | ecom-ads decides whether to restart them; final judgment stays Shopify sales |
Fixed thresholds from training courses ("MER under 2 = not profitable", "contribution margin under 15 % = danger", ESTIMÉ, announced): show them as benchmarks, never instead of the break-even MER and CM3 calculated for THIS product and THIS status; a training dashboard without URSSAF contributions or real VAT overestimates profit.
The funnel says WHERE it breaks: many sessions and few carts = page or price; carts but few started checkouts = surprise at the cart (shipping, delay); started checkouts but few orders = payment or trust. Under 30 orders, a single order moves a rate by several points: read cases one by one, not percentages.

## 4. Input of `scripts/pnl.py`
```
{"mois": "AAAA-MM", "commandes": n, "tva_pub_pct": 20,
 "a_trancher": ["written question"],
 "lignes": {"ventes_brutes", "remises", "port_facture", "remboursements",
            "cotisations_pct", "cotisations_acre_pct (optional)", "impot_profit_pct (optional: company, LLC, Ltd; tax on positive profit, column « Bénéfice après impôt »)",
            "cout_produit", "tva_fournisseur", "transport", "droits_import", "frais_paiement",
            "frais_devise", "emballage", "provision_retours", "litiges",
            "pub", "contenu", "abonnements", "autres_impots"},
 "plausible": {"cpm": [min, max], "ctr_lien_pct": [min, max], "cvr_pct": [min, max],
               "clic_session_pct (optional, default [60, 85])": [min, max], "coef_saison (optional)",
               "central": {"cpm", "ctr_lien_pct", "cvr_pct", "clic_session_pct (default 75)"}},
 "date_limite": {"jour_j": "AAAA-MM-JJ", "traitement_max_ouvres", "transport_max_ouvres", "marge_ouvres"},
 "tresorerie": {"disponible", "pub_par_jour", "fournisseur_par_jour"}}
```
- Each line: `{"valeur", "etiquette", "source", "par_commande": true}` (multiplied by `commandes`) or `0`. A non-zero bare number passes but makes the verdict FRAGILE ("non étiqueté", unlabelled).
- Hard refusal (the script stops and lists the valid keys): unknown or mistyped key, `ventes_brutes` missing, `cotisations_pct` missing, label missing or off the scale.
- Expected item missing (discounts, shipping, refunds, each variable cost, ads): counted 0, flagged "absent", verdict FRAGILE. Write 0 explicitly when the item is truly nil.
- Verdicts, two axes calculated by the script: data = LISIBLE (everything labelled VÉRIFIÉ or ESTIMÉ, no open item), FRAGILE (a HYPOTHÈSE, an INCONNU, a missing item, a bare number or an item to be decided) or IRRÉALISTE (plan CPA below the plausible best case); result = GAGNE, À L'ÉQUILIBRE (net profit within 2 % of net turnover) or PERD, with the sentence "le mois gagne / perd X €" (the month wins / loses X €) (`resultat`, `phrase_resultat`). An extra alert when CM3 per order is negative.
- `python scripts/pnl.py --test` must print OK before use. FORM example: `exemples/entree-pnl-fictif-lampe-2027-01.json`; write each real input fresh from today's files (SKILL.md §5 step 4), never by copying an input from `exemples/`.

## 5. Order deadline for a holiday
- Formula: D-day (last useful delivery day, 24/12 for Christmas) minus (maximum supplier processing + maximum shipping + 2 days of margin), in business days Monday to Friday, excluding metropolitan French public holidays (fixed ones, plus Easter Monday, Ascension and Whit Monday, calculated from the date of Easter). Calculated by the `date_limite` block of `pnl.py`. Chinese holidays (New Year, October National Day) are not counted: they stop factories and warehouses for one to two weeks, so a holiday whose window crosses them (Valentine's Day, back to school) takes the processing time written by the supplier for that period (operator HYPOTHÈSE, request it in writing).
- The shipping used is the worst MEASURED delay (sample, first orders). Without measurement, the maximum delay announced by the supplier, marked ESTIMÉ, and the delay shown on the site if longer.
- Rules: the date shown on the store is that of the calculation, never later; if the store cannot open at least 7 days before the deadline, the holiday is lost for cold ads: do not build a "holiday special" plan, keep the date for organic and the gift card.

## 6. Operator rules
- A campaign ROAS is not a business ROAS: judge the month on MER and net profit.
- Turnover that rises with ads that rise faster means paying to work.
- A forecast never starts from a wanted number of sales: it starts from the budget and the plausible CPA; the wanted number becomes an "upper ceiling" line with the CPA it assumes.
- Recurring charges (subscription, if one day) leave ad tracking, otherwise CPA is wrong.
- Real figures replace HYPOTHÈSES as soon as they exist; write the replacement date.
