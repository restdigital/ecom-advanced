# Six written verdicts, on six markets and six niches

Version 0.6.0, written on 2026-11-29. Load to learn the FORMAT of a verdict (sentence of 25 words at most, quantified reason, what would change the verdict, reading trap) or to calibrate an edge case. FICTITIOUS cases: all figure inputs are HYPOTHÈSE; outputs are those of `scripts/porte2.py` replayed on 2026-11-29. An example shows a KIND of decision, never a model to copy nor figures to reuse: the day's product is computed with its own quotes.

## 1. United States, pet accessory at 29 then 49 USD (LLC-type company, paid ads)
- **Verdict**: À TESTER, learning test at the 2-bowl tier; the 1-bowl tier is refused at the owner's cap.
- **Quantified reason**: break-even ROAS 1.91 (2 bowls) and 2.10 (1 bowl) against cap 2.00; CM2 25.66 and 13.78 USD; gate 1 not measured.
- **What would change the verdict**: a written DDP quote with the real duties (duties entered at 30% of value, HYPOTHÈSE), 3 active advertisers on two captures 14 days apart (`veille-gratuite-pas-a-pas.md` §3).
- **Reading trap**: alert "central CPA above price": cold ads do not sell the bowl alone; the pack is the vehicle. Do not write VALIDÉ on margin alone.

## 2. Germany, wool socks, supplier in Portugal (VAT-registered company, paid ads)
- **Verdict**: REFUSÉ in paid ads at the tested prices; À TESTER under condition in organic, at the pack of 3 pairs at 59 EUR.
- **Quantified reason**: break-even ROAS 3.87 (59 EUR), 2.64 (79 EUR) and 3.34 (99 EUR) against cap 2.20 and default 2.50; in organic, CM2 15.23 EUR and 6.3 sales per week to pay 8 hours.
- **What would change the verdict**: a market price at 79 EUR or more confirmed at 3 advertisers selling the SAME product, or a purchase cost of 4 EUR per pair on the 79 EUR pack (break-even ROAS 1.95, recomputed; written quote).
- **Reading trap**: a comfortable gross margin (7.5 EUR purchase against 24.90 EUR price) hides the 19% sales VAT, shipping, payment and 8% returns: read the decision column, not the quote margin.

## 3. Australia, cork yoga mat at 62 AUD (VAT-registered company, paid ads)
- **Verdict**: REFUSÉ on the cap alone; gates 3 to 5 are scored, the decision to raise the cap belongs to the owner.
- **Quantified reason**: break-even ROAS 2.10 against cap 2.00 (VERTE at most 1.80); under the default cap of 2.50; CM2 29.52 AUD.
- **What would change the verdict**: written cap raised to 2.2 or more, or a quote that brings break-even ROAS below 1.80; inverted season to read before (`saisonnalite.md` §4).
- **Reading trap**: "borderline" is not "good": a shipping variation of 1 AUD flips the decision (`SKILL.md` §3, zone between 0.9 and 1 times the cap).

## 4. Canada, pack of 3 cable organisers at 39 CAD (organic only, tax extra)
- **Verdict**: À TESTER in organic, 8 hours per week for 4 weeks, ONE question: "does a selling video make 6 sales per week?".
- **Quantified reason**: CM2 21.71 CAD i.e. 56% of price; 5.5 sales per week pay the hours; break-even ROAS 1.80 if paid ads came later.
- **What would change the verdict**: 30 sales per week or more (organic gate 2 becomes ROUGE: move to paid); BLOQUANT defect on the sample; delivery complaint from 3 buyers.
- **Reading trap**: organic mode judges gates 2, 3 and 5 in organic; moving to paid = NEW sheet, perceived value re-judged (`SKILL.md` §4).

## 5. United Kingdom, skin lightening cream (paid ads)
- **Verdict**: REFUSÉ, non-neutralisable eliminatory red flag: cosmetic with banned or restricted active, no responsible person designated.
- **Quantified reason**: no calculation: `scripts/porte2.py` is not run (SKILL step 1, stop at the red flag).
- **What would change the verdict**: a formula without restricted active, a product responsible person established in the country, a safety report and product notification before sale (`expert-ecom/references/reglementation-par-type.md`).
- **Reading trap**: active ads from dozens of advertisers prove nothing here: demand is real, law is the problem.

## 6. United Kingdom, Christmas gift candle, assessed on 29 November (worst measured time 15 business days, delivery before 22 December, HYPOTHÈSE)
- **Verdict**: À TESTER in organic, Christmas window lost for paid ads; the real test targets the next holiday.
- **Quantified reason**: customer order cut-off 1 December 2026 (backward calculation), 2 days after the sheet date; no sample received.
- **What would change the verdict**: a warehouse in the country with stock deliverable in 5 business days (written quote), or another product whose cut-off is tenable.
- **Reading trap**: a season already started is not caught up by ad spend; the sheet writes the lost window at the top and the off-season plan (`saisonnalite.md` §4).

## 7. What the six cases show
1. The verdict follows the strongest of three brakes (calculation, legal, calendar), never the average of the three.
2. A refusal resting only on the owner's cap is said as such: the decision to raise it belongs to the owner.
3. A gross margin never decides: the gate 2 decision column does.
4. The country does not change the decision rules, it changes the sources, taxes and season.
5. Three cases out of six (2, 3 and 5) stop before any sample purchase: that is the point of the financial filter first.
