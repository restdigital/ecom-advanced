# SMS timing, content and costs

Load this whenever SMS comes up. Written on 2026-11-28 (0.1.0), expanded the same day (0.1.1, research H and J). Default decision — skip marketing texts in the first season. Require figures that justify them.

## 1. Legal requirements
- As with email, obtain prior consent from individuals unless the existing-customer exception applies (VÉRIFIÉ, cnil.fr, page dated 10/06/2026). Use a dedicated SMS checkbox separate from the email checkbox (`legal-email-sms.md` §4).
- End every marketing text with « STOP » or an equivalent free opt-out method. ESTIMÉ (carrier practice and the AF2M charter, original text not accessed). Always include it. The `retention.py flows` script rejects marketing texts without it.
- Sending hours. The AF2M 2026 “Business Messaging” charter, effective 01/03/2026, retains the 8 h - 21 h 30 window. It recommends Monday through Saturday and allows Sunday and public holiday sends without recommending them. Transactional messages (delivery, authentication) are exempt. ESTIMÉ (trade press, The Media Leader, search result read on 28/11/2026, charter not accessed, recheck on 2027-03-01).
- **Conservative rule**. Send Monday through Saturday, 10 h - 20 h, never on Sundays or public holidays. The script flags sends outside this window and rejects sends outside 8 h - 21 h 30.

## 2. Uses in descending order of profitability (operator HYPOTHÈSE)
1. Delivery tracking (transactional) reduces « où est mon colis » inquiries. Use only if the tool offers it without a subscription.
2. If a buyer abandons checkout for the most expensive bundle, send a single text 1 to 4 h later, provided the buyer consented.
3. Occasional announcements, such as the season opening or a genuine Christmas order cutoff.
Reject the training tactic of sending several texts within hours with progressively larger discounts. It generates complaints, costs money and teaches customers to wait.
Rejected benchmark (operator's guide and SMS subpage, read on 28/11/2026, ESTIMÉ, author's schedule) — 4 abandoned-cart texts, the first after 10 min, then 4 h, 6 h and 14 h after the previous text, offering a sitewide discount of 10 % to 20 %. For a cart abandoned at 18 h, the first messages would go out at 18 h 10, 22 h 10 and 4 h 10. Two fall outside the §1 window. This schedule only works if the tool can defer messages to the next permitted time slot. Use case 2 above instead (one text, SMS consent box checked, conservative window). Consider a second text only after measuring results in phase B.

## 3. Cost and break-even point
- Price per text to France under Klaviyo's new pricing model — INCONNU as of 28/11/2026. Research G found that the old model charged 7 credits per text to France versus 1 to the United States (VÉRIFIÉ via the cited Klaviyo Help page), or about 75 $ per 1 000 texts to France (ESTIMÉ, third-party guide). Check the actual price on the provider's page on the decision date.
- Profitable if (recovered orders x CM2 per order) > (texts sent x price per text) + subscription. Until data is available, estimate recovered orders conservatively (HYPOTHÈSE — 1 % of recipients). Reject the proposal if the calculation fails.
- Reported impact. The operator's guide read on 28/11/2026 claims SMS generated 188 000 $ in revenue over 12 months for one store, or 8,3 times the cost (ESTIMÉ, author's unverifiable claim, different store volume). Use this only as a rough indication of scale, never as a forecast.
- Suggested starting threshold — 100 orders and a known checkout abandonment rate (HYPOTHÈSE). Every subscription or SMS credit top-up requires owner approval (the agent may not make the purchase).

## 4. Writing a text
- Keep a single text to 160 characters at most. A longer message may count as two (ESTIMÉ, depending on the tool). Accents and emojis may lower the limit (ESTIMÉ).
- Start with the brand name, convey one idea, include one link and end with « STOP ».
- Match the page's price, lead time and promise. Never use a fake countdown.
