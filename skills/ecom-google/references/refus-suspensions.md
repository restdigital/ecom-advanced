# Disapprovals, warnings, suspensions: read, fix, get out

Loaded for "mon produit est refusé sur Google", "compte Merchant suspendu", "compte Google Ads suspendu", a received warning, and for the control routine of an online account. Written on 2026-11-28, completed in round 2 (suspended Google Ads, §2 bis); re-check on 2027-05-28.

## 1. Three levels, three responses
- **Disapproved product** (one product no longer serves): the reason is in the product diagnostics. Fix the data or the page, then the product is reviewed again at the next sync or on request. Severity: local.
- **Warning** (the whole account is threatened, with a date): Google warns at least 7 days before a suspension for an unavailable offer, a manipulated image or an unreliable claim (VÉRIFIÉ, support.google.com/merchants/answer/6150127, read on 2026-11-28). Handle it the same day, before any other task.
- **Suspended account**: nothing serves any more, free listings included. The reason is often broad ("misrepresentation") and without detail.

## 2. From symptom to cause (if X then Y)
- If "mismatched price": a variant, an automatic discount or a "compare at" price gives a different price from the page, or the `?variant=` link opens the preselected bundle instead of the advertised variant (`merchant-center.md` §2, point 11); fix in Shopify or the theme, never in Merchant Center alone (except the feed rule that neutralises a decided bundle crossed-out price, `flux-produit.md` §5).
- If "mismatched availability": wrong Shopify stock or product out of stock at the supplier; put the real stock.
- If "incorrect value [identifier exists]": Google thinks a code exists; get the real GTIN from the supplier or remove the product (`flux-produit.md` §4).
- If "invalid GTIN": check digit, length or prefix; run `scripts/controle_flux.py` again.
- If "image disapproved": text, added logo, watermark, border or image too small; redo the main image (`merchant-center.md` §5).
- If "landing page not accessible": password, country or bot blocking, redirect; open the page in private browsing from another network.
- If "unreliable claim": a promise without proof in the title, description or image; remove it everywhere, not only in the feed.
- If "misrepresentation": go through the WHOLE grid of `merchant-center.md` §2 again; in testimonies, the most cited causes are incomplete identity, missing or contradictory policies, a hidden lead time and differing prices (ESTIMÉ, Shopify forums, Search Engine Land, Feedonomics, read as search results on 2026-11-28).
- If serial disapprovals right after a promo: promo written in the title or image, or sale price without dates; remove, then dated `sale_price`.
- If "linked accounts" suspension: a linked account (same email, same payment method, same manager) is suspended; Google has a dedicated help page ("Linked account suspension", 13030286, title read in results, content not opened: ESTIMÉ).

## 2 bis. Suspended Google Ads (new account especially)
Rules read on support.google.com/adspolicy/answer/13704200 (payment and billing, opened on 2026-11-28, VÉRIFIÉ) and support.google.com/google-ads/answer/9841640 (overview, read on 2026-11-28, VÉRIFIÉ).
| Symptom | Cause | Owner's action (the agent prepares) |
|---|---|---|
| Ads paused, request to confirm the payment method (code, small payment or ID document) | payment activity judged suspicious; temporary pause, not yet a suspension | answer the request, on the same payment method, within 30 days; only an administrator restarts the account |
| Account suspended "suspicious payment" | same cause, not lifted | payment verification requested by Google, then ONE appeal, once verification is done; one appeal at a time, several appeals for the same suspension may not be processed, and abuse suspends appeals for 7 days |
| Account suspended "unpaid balance" | invoice or direct debit refused, doubt about future payments | pay the balance from the account (still possible when suspended), then ONE appeal ("unpaid invoices" procedure, help 3292269, title seen in results, ESTIMÉ) |
| Chargeback requested from the bank on a real Google debit | bank dispute = reason for suspension | never dispute a real debit; a billing error goes through billing support |
| "Circumventing systems" | new account after a suspension, linked accounts, data or site disguised for review | serious violation: no useful appeal without a real change; no new account |
Conduct: do not change cards in a loop or add several to "unblock" (each refused card adds to the history, ESTIMÉ, operator forums); never recreate an account: accounts sharing an email, payment method or administrator account are suspended with it, and a new account created by the suspended advertiser is too (VÉRIFIÉ, 13704200). The suspended account remains readable: read the reason and its date there, noted in the store's log with the card used and the date of the first debit. Prevention on a new account: a single card in the name of the sole proprietorship, same name and address as the advertiser verification (`google-ads-petit-compte.md` §9), no bought or stacked promo code (reason cited by 13704200).

## 3. Getting out of a suspension (exact order)
1. Create nothing new. At Google Ads, accounts linked to a suspended account may be suspended too, a new account may be suspended in turn, and circumventing systems is a serious violation after which you can no longer advertise (VÉRIFIÉ, support.google.com/google-ads/answer/9841640, read on 2026-11-28). Same logic on Merchant Center (ESTIMÉ). A second account is refused (`expert-ecom/references/pratiques-refusees.md` §4).
2. Read the exact reason and its date in Merchant Center; note, in the store's log, the date, the reason and the state of the site that day (screenshots).
3. Fix the whole site, not only the point named: full grid, legal pages re-read, feed run through the script again.
4. Wait until the fix is online (checked in private browsing), then ONE review request, made by the owner. Several failed requests lengthen the wait between two requests (about 7 days after a second refusal, ESTIMÉ, WooCommerce documentation and Shopify forum, 2026-11-28).
5. If the reason remains unclear after the fix: contact Merchant Center support (owner's action), with the dated list of fixes.
6. During the suspension: no Google budget, and the plan switches to the other channels.

## 4. Routine of an online account
- Every day a price or stock has moved, and every morning of a sale, 5 minutes: new disapproved or limited products; issues sorted by number of products affected, biggest first (one fix often lifts many); prices changed the previous day identical to the site; the 10 products making the sales approved and in stock (ESTIMÉ, agency routine read on 2026-11-28, adapted).
- Every week: search terms (negatives to add, words to take up in titles), impression share of selling products, reviews.
- Before a sale or holiday: zero disapprovals on selling products one week before; product data (dated sale price included) sent 3 to 5 working days before, never more than 30 days before; promotion submitted at least 24 h before, review up to 72 h (VÉRIFIÉ, support.google.com/merchants/answer/10878280, opened on 2026-11-28; detail in `flux-produit.md` §5); holiday assets of a Performance Max loaded at least 2 weeks before (VÉRIFIÉ, support.google.com/google-ads/answer/11546049, read by research G on 2026-11-28); no event word ("Black Friday") in titles.
- Every change of domain, name, address or policy: full check, like a connection.

## 5. Refused, even to get out faster
A new account or new entity, a mirror site shown to Google and another to customers, a borrowed GTIN, an invented address, a lead time shortened for the review then lengthened, a review request before the fix, copies of the same item in the feed. Each turns a suspension into a permanent closure. Merchant Center's "network abuse" policy explicitly names duplicate listings, new accounts or sites created after a disapproval or suspension, spreading non-compliant offers across several accounts and manipulating data to pass automated checks (VÉRIFIÉ, support.google.com/merchants/answer/6150118, opened on 2026-11-28). Common list and honest version: `expert-ecom/references/pratiques-refusees.md`.
