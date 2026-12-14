# LTV, repeat purchases, loyalty and referrals

Load this for LTV, cohorts, repeat purchases, loyalty, referrals or subscriptions. Written on 2026-11-28 (0.1.0). See `expert-ecom/references/glossaire.md` §7 for definitions of margin-based LTV and cohorts. Use ecom-offre to price offers such as family bundles and preorders.

## 1. Calculate LTV, never assume it
- **Margin-based LTV** = average CM2 per order x orders per customer over 12 months (24 months for a seasonal product) - retention discounts per customer - tool and SMS costs per customer (monthly subscriptions and credits / active customers) - referral gifts per customer. Revenue gives a misleading picture. Omitting these costs inflates LTV and justifies excessive CPA. Always use margin after retention costs.
- **With less than 6 months of data**, set orders per customer = 1 (conservative HYPOTHÈSE). Keep the maximum CPA at the single-order limit (`expert-ecom/references/economie-unitaire.md`).
- **Raise the maximum CPA based on LTV** only if you have tracked a cohort of at least 100 customers for at least 6 months, measured the repeat purchase rate and confirmed that cash reserves cover the payback period (`expert-ecom/references/tresorerie.md`). Otherwise reject the increase. These thresholds are an operator HYPOTHÈSE.
- Run `python scripts/retention.py taux <fichier>` with fields `cm2_moyen`, `commandes_par_client`, `fenetre_mois` (12, or 24 for a seasonal product, shown in the output), `remises_retention_par_client` and `couts_outils_sms_par_client`. Include referral gifts in discounts.

## 2. Where to find cohort data
- In the free Shopify admin cohort report (`expert-ecom/references/outils-couts.md` §2), select customers acquired in month M and read the share who order again at M+1, M+3, M+6 and M+12.
- Do not interpret cohorts of fewer than 30 customers (HYPOTHÈSE — one more or fewer order changes the rate by several percentage points).
- Third-party benchmark across industries — average repeat purchase rate of 25 to 28 % (ESTIMÉ, Rivo, Opensend and a study of Shopify stores, research G dated 28/11/2026). Expect a low-priced winter item to fall well below that figure (HYPOTHÈSE). Never use this benchmark for planning.

## 3. Encouraging repeat purchases for infrequently replaced products (seasonal or durable goods)
Ranked by likely value (HYPOTHÈSE to test).
0. **Post-payment upsell**. This is the first retention purchase, made within a minute of payment. A training video viewed on 28/11/2026 describes two approaches (ESTIMÉ, the revenue the creator attributes to a single app cannot be verified). While you know little about the buyer persona, offer the same product at an introductory discount. Once you understand customers well, offer a complementary item that addresses a shortcoming of the first product. This is the stronger approach. Leave the offer, price and reference price to ecom-offre (base advertised discounts on the actual price charged, L.112-1-1). This skill measures the effect on LTV, returns and disputes. Check that confirmation A1 includes the added item or send a second confirmation email. The délai de rétractation (withdrawal period) applies to that item too. Customers must recognize the extra charge on their bank statement (statement descriptor, MARQUE.md). Disable the app if the « non reconnue » dispute rate rises after installation (operator HYPOTHÈSE). The app requires owner approval.
1. **Bundles**. A group can buy more in a single transaction than an individual would ever purchase. This is where first-season LTV comes from (ecom-offre).
2. **Gifts**. Someone who bought for themselves may buy a gift the following Christmas. Use the « pour qui » segment (`campagnes-segments.md` §4).
3. **New designs each season**, offered to existing customers. Give them a reason to return through new releases rather than subscriptions (paraphrased from research A §13).
4. **Simple referrals** (§5).
5. **Preorders for new releases** for existing customers, only with a realistic written delivery commitment and clear payment terms (ESTIMÉ, delivery and disclosure rules, `expert-ecom/references/legal-vente-fr.md` §1).

## 4. Defer points-based loyalty programs
Reject them in the first season because repeat purchases are rare, the app costs money, the system adds complexity and the store must honor its promises. Reconsider once the store has at least 300 customers and a cohort's 6-month repeat purchase rate exceeds 10 % (operator HYPOTHÈSE). Until then, a manually sent VIP email serves the same purpose (`flows-email.md` C3).

## 5. Referrals
- Customers share their own personal link or code. Offer rewards to both the referrer and the referred customer only if the tier's margin covers both (calculate with `scripts/retention.py remise`).
- Issue rewards after the referred customer's purchase, once the withdrawal and return periods have expired, to prevent abuse.
- Never contact a referred customer until they personally consent (`legal-email-sms.md` §6).
- Reject referrals that reward reviews, fake referrers and promises of rewards that do not yet exist.

## 6. Subscriptions
Subscriptions make no sense for a product that never wears out. For consumables later on, require a history of 1 000 to 5 000 orders before offering subscriptions (ESTIMÉ, training benchmark cited in research A §13 due to a wave of disputes at the first automatic charge). Make cancellation easy and available online, notify customers before each charge and show the brand on bank statements. Reread the French résiliation en ligne (online cancellation) rules before planning any subscription (HYPOTHÈSE, not verified here).
