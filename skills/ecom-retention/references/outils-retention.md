# Retention tools, costs and when to switch

Load this for « Klaviyo ou Shopify Email ? » and before choosing any email, SMS, review or loyalty app. Written on 2026-11-28 (0.1.0). Follow the shared purchasing rule in `expert-ecom/references/outils-couts.md` §1. Start with free tools, measure the gain from each tool and obtain the owner's approval for EACH specific purchase. The agent must never create an account or start a trial that requires a card.

## 1. Prices checked on 28/11/2026 (recheck the page on the decision date)
- **Shopify Messaging** (the name Shopify Help uses for the former Shopify Email) includes 10 000 free emails per calendar month on Basic, Grow, Advanced and Plus. Additional emails cost 1 $ per 1 000 up to 300 000, then 0,65 $ per thousand and 0,55 $ per thousand above 750 000. VÉRIFIÉ (help.shopify.com, “Shopify Messaging cost”, accessed 28/11/2026, undated page, recheck before use).
- **Klaviyo Free** includes up to 250 active profiles, 500 email sends per month and 5 $ in monthly mobile messaging credits. **Klaviyo Email** costs 20 $ per month for 500 active profiles and 5 000 emails. VÉRIFIÉ (klaviyo.com/pricing, accessed 28/11/2026, undated page, prices in dollars before tax).
- **Review apps**. Shopify discontinued its free Product Reviews app (ESTIMÉ, between 2023 and 2024 depending on the source). A5 therefore requires a review app with a free plan, such as Judge.me or equivalent (free plan advertised by the vendor, ESTIMÉ, 28/11/2026, see `execution-shopify.md` §3 for selection and terms). The owner installs the app and accepts the terms.
- **Loyalty, post-checkout and parcel tracking apps**. Prices are INCONNU in this skill. See ecom-page-produit and ecom-offre for page apps and `execution-shopify.md` §2 bis for branded tracking.
- **Competitive research**. A research tool or the store's page source can reveal the apps a competitor with sales uses for parcel tracking, upsells, reviews and SMS (ESTIMÉ, paid tool demo video viewed on 28/11/2026). Treat the combination as an idea to test. It provides no evidence of profitability. Paid research tools require owner approval.
Practical assessment — Klaviyo's free plan (500 emails per month) cannot even cover phase A flows once a store is making sales. Shopify Messaging can.

## 2. Choosing a tool
- **Phases A and B**. Use Shopify Messaging, customer notifications, Shopify Flow, Shopify Forms and Shopify Inbox. Templates for abandoned checkouts, abandoned carts, welcome messages and post-purchase messages are available under Marketing > Automatisations (ESTIMÉ, verify the list in the admin). Cost at this volume is 0 €. See `execution-shopify.md` §2 for which tool handles each flow and what to do when the « livré » status never arrives.
- **Switch to a paid tool (Klaviyo or another provider) when all three conditions hold** (operator HYPOTHÈSE). (1) Describe in one line a need the built-in tools cannot meet, such as detailed browse abandonment targeting, behavioral segmentation, SMS in the same tool or flow A/B testing. (2) The store has at least 1 000 consenting contacts or 100 orders per month. (3) The estimated monthly gain in euros, calculated using measured RPR, exceeds 3 times the subscription cost.
- **Comparing other tools** (Brevo, Omnisend and others). No comparison here, so the result is INCONNU. Compare prices at the actual contact count, domain authentication, consent management and pixel management (`legal-email-sms.md` §3).

## 3. Migration (after owner approval)
1. Export contacts WITH consent status and date. Never import a contact without consent as a subscriber.
2. Authenticate the new sending domain before sending anything (`delivrabilite.md` §3).
3. Rebuild the flows, then turn off the old ones the same day. Never let two tools send reminders for the same cart.
4. Keep read-only access to the old tool for 30 days to compare RPR.

## 4. Apps to reject before the first sale
Reject points-based loyalty programs, paid SMS, paid review app plans (the free plan is sufficient), fake countdowns or fabricated purchase notifications marketed as a « boost de conversion » (prohibited practices), and paid email tools when built-in features suffice. These add fixed costs before there are sales to protect (`expert-ecom/references/erreurs-debutant.md`, mistake 11).
