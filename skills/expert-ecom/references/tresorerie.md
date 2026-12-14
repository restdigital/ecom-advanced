# Cash flow, the no. 1 beginner trap

Read for « j'ai plus de cash pour la pub », « combien de semaines de pub mon compte couvre », « mon argent est bloqué », ad plans (cash coverage only, ecom-ads sets the budget AMOUNT), budget increases, frozen funds and account failures. Written 2026-11-28, expanded 2026-11-28 (research H, I, J).

## 1. Why cash flows lag
- Ad charges accrue as campaigns spend. Sales proceeds reach the bank days later. The supplier receives payment for each order before the seller receives the proceeds. A selling store always advances cash.
- Shopify payouts in France take about 3 business days for a normal account and 5 to 20 days for one deemed risky. ESTIMÉ (Shopify Help cited in a course recap read by research F on 28/11/2026, tertiary source, Shopify page still to open). Recheck on 2027-05-28.
- Reserves can tie up part of receipts for weeks or months after a sales spike or on a new account. ESTIMÉ (course claim, duration varies by provider).
- Meta reportedly made monthly invoicing mandatory for some advertisers from 01/04/2026, apparently excluding small advertisers. ESTIMÉ (Payments Dive, 10/03/2026, cited in a recap, tertiary source). A 30-day invoice is debt and offers no discount.
- New ad account spending limits rise with account history (ESTIMÉ). A launch plan cannot assume a large first-day budget.
- One operator reports about 7 days between paying for ads and having funds available (ESTIMÉ, video course claim, 28/11/2026), longer than the Shopify payout delay alone. Record any measured gap over 7 days as a risk in the weekly dashboard (ESTIMÉ, training benchmark).
- For a payment account (Shopify Payments, PayPal) younger than 3 to 6 months, a sales spike is more likely to trigger a reserve or freeze (ESTIMÉ, course claim). Treat a spike on a new account as a warning. Raise budgets gradually and send tracking information to the provider.
- **When PayPal is active, synchronize tracking numbers** BEFORE the first ad using an app or setting that forwards each number from Shopify to PayPal. Missing tracking increases PayPal checks, disputes and partial holds (about 20 % of funds for several days according to a trainer, ESTIMÉ). A hold during scaling drains cash precisely when needed. The owner configures this. For a paid app follow `outils-couts.md`.

## 2. Decision rules
1. **Maximum commitment** = planned ad spend for the period + supplier orders paid before receipt of proceeds + refund provision. Never exceed the documented cap (DECISIONS.md) or actual available cash.
2. **Advertising buffer.** Keep 1 to 2 weeks of ad spend in the account, more when scaling (ESTIMÉ, training benchmark). If cash covers less than 1 week of commitments, reduce ads before the next charge.
3. **Cash exhausted** (zero or negative available balance, or declined ad charge). Stop ALL advertising that day. Continue email, support and organic activity that require no cash. Resume only after funds actually arrive.
4. **Provider freezes funds.** Make no new expenditures during the freeze. The owner must answer provider requests quickly and fully. Never open another payment account or company to circumvent restrictions (`pratiques-refusees.md`).
5. **Reinvestment.** Until a product performs consistently, reinvest profits in tests. Then pay the owner a fixed share (30 to 50 % cited, ESTIMÉ). The owner makes that choice.
6. **Cotisations (social contributions).** Reserve the URSSAF share of collected revenue (CA) each month. Exclude it from the ad budget.
7. **Advertising on credit** (deferred debit card, monthly billing) creates no profit. Count it as already spent.
8. **Each budget increase consumes cash before replenishing it.** Before scaling, hold at least 7 days of the new ad budget plus 7 days of supplier purchases (ESTIMÉ, training benchmark, consistent with rule 2 which remains the minimum).
9. **Training benchmarks for cash reserves.** Courses cite 2 000 € for a “serious” Meta launch, 5 000 € elsewhere and 15 000 € to pursue major markets. One source calls « 500 € = erreur n°1 » while prescribing 500 € for a 7-day launch (ESTIMÉ, contradictory claims). Resolution dated 28/11/2026 — SHOW these amounts alongside the owner's written cap. Never impose them or use them to press for spending. DECISIONS.md controls (shared rule 5). The useful point is that tests below those amounts teach about hooks and clicks without validating a product (SKILL §1, rule 8). Apply the same rule to a trainer's test budget (50 € per day for 4 days, totaling 200 €, preferred over 100 € per day, December 2025 video, ESTIMÉ, `economie-unitaire.md` §9). Calculate it alongside the cap without imposing it.
10. **Test loss ≠ spend.** Cash loss equals tax-inclusive ad spend (TTC) minus CM2 collected on test sales. Deduct that amount from reserves instead of gross spend (`economie-unitaire.md` §9).

## 3. What the core skill records in the P&L
- Available cash, funds held by the provider, commitments for the next 14 days (ads + supplier) and coverage in weeks.
- `scripts/pnl.py` (the `tresorerie` block) calculates coverage including TVA (VAT) on ads (`tva_pub_pct`) and reports « CASH À SEC » or « moins d'une semaine ».
- Deduct the month's URSSAF share (rate x net revenue) and next payment due (`statut-fiscal-fr.md` §8) from available funds before calculating coverage.

## 4. Edge cases
- December sales spike. More orders require more supplier advances and increase reserve risk. Cash falls as sales rise.
- Mass refunds after late deliveries hit simultaneously. Set aside funds before promising a Christmas delivery date.
- Chargebacks remove the amount and fees immediately even if the seller later wins the dispute.
- PayPal claims give the seller 10 days to reply. Otherwise the buyer wins and receives a full refund (ESTIMÉ, PayPal France Help in search results, 28/11/2026). Ignoring a dispute loses cash. ecom-retention drafts the response and the owner sends it.

## 5. Crisis plan when something breaks
Follow these four steps in order (adapted from a course, ESTIMÉ).
1. **Stop the loss** that day. Pause affected ads (all ads for cash issues) and suspend sales if the product or delivery time is at fault.
2. **Identify the cause** using figures and incoming messages (ad rejections, provider email, support tickets, reviews). Write it in one sentence.
3. **Fix the cause** (page, promise, displayed delivery time, supplier, complete response to the provider).
4. **Restart only after** the fix and official response, at a reduced budget.
Typical cases and references include a blocked ad account or Business Manager (ecom-ads, official appeal), frozen payments or held funds (§2 rule 4), failed agent or supplier and soaring delays (proactive customer email, corrected delivery estimate, ecom-retention), refunds above 8 % or rating below 3,5 (`pnl-tableau-de-bord.md` §3), exhausted cash (§2 rule 3) and a competitor copying the store (ecom-marque).
Never circumvent a restriction with a new account, Business Manager, backup page, company or provider (`pratiques-refusees.md` §4).
