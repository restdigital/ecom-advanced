Version 0.7.0, 2026-11-29. Single table "which figure, which threshold, which market, what to do" for Monday's measurement (SKILL action 8). Third-party thresholds (Google, Visa, Mastercard) are taken from `delivrabilite.md` and `sav-retours-litiges.md` §5 (read on 28/11/2026); house thresholds are operator HYPOTHÈSES, each with its replacement (`mesure-suivi.md` §5). No threshold is judged below its volume floor (`mesure-suivi.md` §2): "VOLUME INSUFFISANT".

## 1. Email (valid for any list, whatever the customer's country)
| Measure | Green | Alert | Stop | Label | What to do |
|---|---|---|---|---|---|
| Complaints (spam), Gmail Postmaster | under 0.1% | 0.1 to 0.3% | 0.3% and more | VÉRIFIÉ (Google help 81126, 28/11/2026) | alert: reduce sends to non-clickers, review collection; stop: halt campaigns, keep transactional |
| Unsubscribes per send | under 0.3% | 0.3 to 0.5% | above 0.5% two sends in a row | ESTIMÉ (operator benchmark) | review frequency and segment |
| Hard bounces | under 2% (HYPOTHÈSE) | 10 per 1,000 sends | 20 per 1,000 | HYPOTHÈSE | clean the list, check collection |
| Abandoned checkout: 0 orders | | after 100 recipients | | HYPOTHÈSE | probable breakdown: link, trigger, spam (`mesure-suivi.md` §1) |
These thresholds hold for all markets; mail providers apply them on reception, not on the store's country.

## 2. Card disputes (the network follows the payment provider, not the store)
| Measure | Threshold | Zone | Label | What to do |
|---|---|---|---|---|
| Visa, "excessive" merchant (ratio frauds + disputes / transactions) | 1.5% and at least 1,500 events in the month, since 01/04/2026 | Europe: VÉRIFIÉ (Visa 2025 sheet, footnote, 28/11/2026); United States, Canada, Asia-Pacific: ESTIMÉ (search excerpts of 29/11/2026 citing the same sheet, page not opened); other zones: INCONNU | | a new store does not reach 1,500: the provider cracks down first; follow our thresholds below |
| Mastercard, ECM / HECM merchant | 100 to 299 disputes AND 1.5 to 2.99%; 300 and more AND 3% | per `sav-retours-litiges.md` §5 | VÉRIFIÉ (help.shopify.com, 28/11/2026) | same |
| Our thresholds (above 3 disputes AND 100 transactions) | alert 0.5%; cold ads frozen at 1% | all markets | cautious HYPOTHÈSE | review of lead time, tracking, descriptor (`ecom-marque/references/pack-lancement.md` §2), support |
| Time to dispute | up to about 120 days after purchase | all (varies by reason) | ESTIMÉ | seasonal product: judge on the cohort |
| Fee per dispute | €15 (Shopify Payments, EU); other currency and provider: read its page | | VÉRIFIÉ for the case cited | add it to the cost of the dispute |

## 3. Support and returns (measured from 30 orders delivered in the month)
| Measure | Green | Alert | What to do | Label |
|---|---|---|---|---|
| Support messages / orders | under 5% | 10% and more | cause: lead time, page, product; `ecom-offre` and `ecom-page-produit` | ESTIMÉ (stated by a guide) |
| Reply to first message | within 24 working hours | beyond 48 h | 48 h without reply: the customer writes to their bank (HYPOTHÈSE) | HYPOTHÈSE |
| Returns / delivered orders | under the P&L provision | above | cause sought: ad promise, size, quality, lead time | `expert-ecom` for the provision |
| "Where is my parcel" / orders | under 10% (HYPOTHÈSE) | above | worst measured lead time, tracking, email A2 | HYPOTHÈSE |
Niches with naturally high returns (fashion and shoes, shade cosmetics, sized products): read `niches.md`; never compare a fashion store to a consumable.

## 4. Revenue benchmarks (never targets; only to spot a breakdown)
See the table of `mesure-suivi.md` §1: they are stated by American tools (Klaviyo) or all-country studies (Baymard); outside the United States, no per-country benchmark is VÉRIFIÉ as of 29/11/2026 (INCONNU). Rule: the store compares itself to itself month after month, after 30 days of opening. A cited external figure says its source, date and country (common rule 6).

## 5. Thresholds that change by market (read in the market file before judging)
| Question | Where to read |
|---|---|
| Legal time to reply to the customer and to refund | `marches.md` §9 (EU: 14 days after cancellation; United States: written policy and card disputes; Australia: non-excludable guarantees) |
| Maximum unsubscribe delay | `marches.md` §2 |
| Permitted sending hours for an SMS | `marches.md` §4 and `sms.md` §1 |
| Eligibility for the pre-dispute alert | `sav-retours-litiges.md` §5 (INCONNU as of 28/11/2026) |
| The 120 days and the payout reserve | `sav-retours-litiges.md` §4 and §5 |

## 6. Monday sheet (paste into section 7 of RETENTION)
| Date | Sends | Complaints | Unsubs. | Hard bounces | Email orders (attributed, window: N d) | Disputes (month / cohort) | Support messages / orders | Decision |
One line per week, one colour per cell (green, alert, stop, insufficient volume), the decision written with its reason. Each time a threshold is HYPOTHÈSE, the line says so; at the first review, the replacement of `mesure-suivi.md` §5 takes its place.
