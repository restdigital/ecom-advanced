# Measurement, volume floors, subject tests and tracking

Load for step 8 of SKILL (weekly measurement), for "are my follow-ups working?", before launching a subject test, and whenever a rate looks alarming on a small store. Written on 2026-11-28 (0.1.0), completed the same day (0.1.1, researches H and I).

## 1. Benchmarks to judge whether a flow works (never targets)
| Benchmark | Value | Label |
|---|---|---|
| Abandoned carts, all sites | about 70% (average of 50 studies, 2006 to 2025) | ESTIMÉ (announced by Baymard, page seen in a search result on 28/11/2026, all countries) |
| Abandoned checkouts that ticked the marketing box | to read in Shopify after 30 days of opening | INCONNU |
| Recipients of an abandonment flow who order | about 3% | ESTIMÉ (announced by Klaviyo, 2024 report, US market) |
| Revenue per recipient (RPR) of the abandoned cart | about $3 | ESTIMÉ (announced by Klaviyo, 2025 report, US market) |
| Revenue brought by e-mails, share of total | 15 to 30%; 26% over 6 months on a store of 2.1 M€ | ESTIMÉ (announced by a course, then by the operator guide read on 28/11/2026, without proof); winter product rarely repurchased: bottom of the range (HYPOTHÈSE) |
| After-sales messages received, share of orders | under 5%; alarm signal above 10% | ESTIMÉ (announced by the PDF guide, validation grid, seen as an image on 28/11/2026); judged from 30 orders delivered in the month |
Rule: a new store measures its first 30 days, then compares itself month after month. A benchmark serves to spot a breakdown, not to set a goal.

**Breakdown to look for** (HYPOTHÈSE, calculation: at 3% conversion, zero orders out of 100 recipients happens less than 5 times in 100):
- Abandonment flow with 0 orders after 100 recipients, or 0 clicks after 50: probable breakdown before any judgment of the text. Search order: (1) does the link reopen the right cart on phone? (2) does the trigger fire (test send, automation log)? (3) does the e-mail reach the inbox (`delivrabilite.md` §6)? (4) only then, the subject and the objection handled.

## 1 bis. Attribution: attributed revenue is not earned revenue
- The RPR and "e-mail revenue" shown by the tool are **attributed** revenue: any order placed within a window after a click (or an open) counts for the e-mail. Window and model of Shopify Messaging and Klaviyo: INCONNU as of 28/11/2026, to read in the tool's settings the day of the first tracking and write at the top of section 7 ("window: N days after click / open"). A window counting opens inflates the figure (skewed opens, `legal-email-sms.md` §3): set to click when the tool allows.
- The same order is often also counted by Meta (and Google): **never add e-mail revenue and ad revenue**. The true total is Shopify's (sales report); channel shares are said "attributed by tool X, window Y".
- **Incremental**: before writing "the flow brings X €", in phase C and above the floors of §2, keep a control group (10% of flow entrants drawn at random, no send, operator HYPOTHÈSE), over at least 4 weeks; incremental revenue = revenue per entrant of the group that receives minus revenue per entrant of the control. Control group function in the tool: INCONNU; failing that, a window of flow shutdown compared to the same period, called "indicative". The control never applies to transactional messages (A1, A1b, A1c, A2).
- Before this test, the output writes "attributed revenue" and never "generated revenue".

## 2. Volume floors (no decision on noise)
A single dispute out of 20 transactions makes 5%, a single complaint out of 200 sends makes 0.5%: these rates mean nothing. Floors (operator HYPOTHÈSE, reviewed at the skill's first review), applied by `scripts/retention.py taux`, which returns "VOLUME INSUFFISANT" instead of ROUGE or ALERTE:
| Indicator | Under the floor, judge... | Floor to judge as a rate |
|---|---|---|
| Bank disputes | one by one: cause, after-sales exchanges, tracking, descriptor | 3 disputes AND 100 card transactions in the period; under either, one by one, whatever the rate |
| Complaints (spam) | in number per send: 1 = read the cause, 2 = ALERTE, 3 = stop campaigns | 1,000 sends |
| Unsubscribes | in number per send: 3 = ALERTE, 6 = stop | 1,000 sends |
| Hard bounces | in number per send: 10 = ALERTE, 20 = stop | 1,000 sends |
| Returns | order by order (cause noted) | 30 orders delivered in the month |
| Subject test | no test (§3) | 1,000 recipients per variant |
Under the floor, each event is still written in the tracking with its cause: that is what will reveal a series before the rate.

## 3. Subject test: protocol
1. **Only on a campaign** of at least 1,000 recipients per variant (HYPOTHÈSE). A single variable (the subject), same preview, same send time, random split done by the tool.
2. **Reading**: on clicks first, then on orders. At 6% clicks, 1,000 per variant only separate a gap of about 3 points; for 2 points about 2,500 per variant are needed (ESTIMÉ, sample size calculation, 95% threshold, 80% power). Gap smaller than what can be read: keep the clearest subject and note "not separated". On orders it is worse: at 3% of recipients ordering, 1,000 per variant only see a gap of about 2.2 points (70% relative) and 10,000 per variant about 0.7 point (23%). Calculation done on 28/11/2026, formula n ≈ 16 p(1-p) / d², same threshold and same power. Rule: before any test, write the gap the expected volume allows you to see; if it exceeds the hoped gap, the test is declared "indicative" and decides nothing.
3. **In a flow, or under this volume**: no test. Keep the clearest subject; change it only if, after 4 weeks, the flow's clicks are clearly under those of the store's other flows. Whether Shopify Messaging can test a subject in a flow: INCONNU as of 28/11/2026.
4. Both subjects are still delivered for each e-mail, the second marked "to test when volume allows".
Beginner's mistake: declaring a "winner" on 100 sends. Chance alone creates gaps of several points at this volume.

## 4. Weekly tracking (section 7 of the last RETENTION-*.md)
Tracking lives in section "7. Suivi" of the most recent `strategie/RETENTION-AAAA-MM-JJ.md`; `strategie/SUIVI-PUBS.md` belongs to ecom-ads and is not rewritten (read contract). One line per flow per week, every Monday:
`flow | semaine (AAAA-Sxx) | destinataires | clics | commandes | CA attribué € | RPR attribué € | désinscriptions | plaintes | rebonds durs | état (script) | geste décidé`
Then one line per week for real delays (`execution-shopify.md` §2 bis): `semaine | commandes livrées | paiement vers premier scan (médiane, pire) | premier scan vers livraison (médiane, pire) | écart au délai affiché`. A worst measured delay above the displayed delay two weeks in a row = delay on the page and in OFFRE.md to correct (ecom-offre, ecom-page-produit) before any new ad budget increase (operator HYPOTHÈSE).
At the top of the section: tool, attribution window read (§1 bis), reading date.
Then one line per month for after-sales: messages received and their share of orders (§1), disputes of the month and of the cohort (§5 of `sav-retours-litiges.md`), PayPal disputes, returns, 1 to 3 star reviews and their cause, noted causes.
**Ad moving up a step = after-sales going up**: ecom-ads raises the budget by steps (author benchmark read on 28/11/2026: 50, 100, 150, 200 €/day then more, ESTIMÉ; owner's ceiling first). Before each step, the agent rereads the last after-sales and delays line: after-sales messages above 10% of orders, worst delay above the displayed delay, or disputes above the alert (above the floors) = "palier déconseillé" (step not advised) written in the RETENTION, with the cause; the decision remains the owner's and ecom-ads' (operator HYPOTHÈSE).

## 5. Calibration: each HYPOTHÈSE threshold has its replacement
No threshold of this skill is yet measured on a sale (0.x, common rule 8). At the mandatory review after the first season, each line below is replaced by the value read, or kept with the reason written:
| Threshold (HYPOTHÈSE) | Where | Replaced by |
|---|---|---|
| Phase B at 10 orders | SKILL §3.2 | number of orders from which abandonment flows had at least 100 recipients |
| Campaigns from 200 contacts, B5 from 500 subscribers | SKILL §4, `campagnes-segments.md` §1 | clicks and orders of the first campaigns related to time spent |
| Floors: 3 disputes and 100 transactions, 1,000 sends, 30 delivered orders | §2 | unchanged as long as volume does not exceed them; reviewed with a payment professional at the first exceedance |
| Dispute alert 0.5%, freeze at 1% | `sav-retours-litiges.md` §5 | season's cohort rate and any provider message |
| 30 VIP, 300 customers for loyalty, 100 customers and 6 months to raise CPA on LTV | `flows-email.md` C3, `ltv-fidelite.md` §1 and §4 | real cohort at 6 and 12 months |
| SMS from 100 orders, 1% of orders recovered | `sms.md` §3 | measured abandoned payment rate and SMS price of the day |
| Follow-up delays (1 h, 25 h, 60 h; review at D+5) | `flows-email.md` §3 | clicks and orders per e-mail of the flow, above the floors |
| After-sales answer within 24 h, customer writing to their bank after 48 h | SKILL §1.8 | real delay between the first message and the disputes received | A new dated RETENTION takes up the old one's tracking at the top of its section 7, without copying it entirely: it cites the date of the previous file.
