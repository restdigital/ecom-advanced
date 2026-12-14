# Deliverability: getting the email into the inbox

Load for "my emails go to spam", before the first send, on every change of tool or domain. Written on 2026-11-28 (0.1.0). Touching DNS or account settings = owner's action; the agent prepares the values and the path, it enters no key or password.

## 1. Why it comes first
An order or shipping email that goes to spam creates "I have no news", then "not received" disputes (€15 fee each at Shopify Payments France, `sav-retours-litiges.md` §4). Deliverability protects transactional first, marketing second.

## 2. What mail providers require (dated rules)
- **Gmail, all senders**: SPF or DKIM on the sending domain, valid forward and reverse DNS, TLS connection, spam rate under 0.3% in Postmaster Tools. **Above 5,000 messages per day to Gmail**: SPF AND DKIM, DMARC (policy `p=none` is enough), alignment of the "From" domain with SPF or DKIM, one-click unsubscribe (List-Unsubscribe and List-Unsubscribe-Post headers) and visible link in the body. The same page advises staying under 0.1%. VÉRIFIÉ (support.google.com/a/answer/81126, opened on 28/11/2026; in force since 01/02/2024; re-check on 2027-05-28).
- **Yahoo**: similar requirements since 2024; **Microsoft (Outlook, Hotmail)**: similar requirements for large senders since 05/05/2025. ESTIMÉ (concordant secondary sources, research G of 28/11/2026; re-check on 2027-05-28).
- Rule: even at 50 sends per day, set everything up like a large sender from the first send; anti-spam filters rate each domain, whatever its volume (ESTIMÉ, consensus).

## 3. Settings on Shopify (the owner does, the agent ticks off)
1. **Sender address on the store domain** (contact@<domain>), never a gmail or outlook address. With a free address, Shopify usually sends from its own authenticated domain and puts the merchant's address as reply-to (ESTIMÉ, Shopify help "Setting up your email" seen in a search result on 28/11/2026, to verify): order emails arrive, but in Shopify's name, with a brand barely recognisable to the customer, and a consumer free-mail address as sender would fail Gmail's DMARC check; marketing cannot be authenticated in the store's name. A store that displays a free address (gmail, outlook) replaces it before opening.
2. **Authenticate the domain**: Settings > Notifications > Sender email > authenticate domain; Shopify displays CNAME records (they set both SPF and DKIM), to paste at the domain manager; a green check confirms. ESTIMÉ (Shopify help "Setting up your email" seen in a search result on 28/11/2026; number of CNAMEs varies, take those from admin; path to verify, the interface changes). Domain bought at Shopify: records set automatically (ESTIMÉ, community).
3. **DMARC**: a TXT record `_dmarc.<domain>` of the form `v=DMARC1; p=none; rua=mailto:<A_REMPLIR>`; move to `p=quarantine` only after 4 weeks of reports without failure from a legitimate sender (operator HYPOTHÈSE).
4. **One more tool = one more domain to authenticate** (Klaviyo: dedicated sending subdomain, ESTIMÉ). As long as the record is missing, the tool sends no marketing.
5. **Test**: trial send to a Gmail and an Outlook address of the owner; headers "SPF: PASS, DKIM: PASS, DMARC: PASS" read in "show original". Without all 3 PASS, no activation.

## 4. Thresholds and actions
| Indicator (per send) | Green | Alert: reduce and investigate | Stop campaigns |
|---|---|---|---|
| Complaints (spam) | under 0.1% | 0.1 to 0.3% | 0.3% and more (VÉRIFIÉ, Google) |
| Unsubscribes | under 0.3% | 0.3 to 0.5% | above 0.5% two sends in a row (ESTIMÉ, operator benchmark) |
| Hard bounces | under 1% | 1 to 2% | above 2%: list to clean before any send (ESTIMÉ) |
The script `scripts/retention.py taux` computes these three rates from the tool's report (states "vert", "ALERTE", "ROUGE" = the three columns; for unsubscribes, ROUGE on two sends in a row = stop). **Below 1,000 sends, the rates cannot be read**: judge the absolute number per send (complaints: 1 = read the cause, 2 = alert, 3 = stop; unsubscribes: 3 = alert, 6 = stop; hard bounces: 10 = alert, 20 = stop), and the script returns "VOLUME INSUFFISANT" instead of a false ROUGE (floors are operator HYPOTHÈSE, `mesure-suivi.md` §2). Google Postmaster Tools (free) is connected when daily volume allows (ESTIMÉ).

## 5. List hygiene
- Never a bought, rented or imported list without consent: illegal (`legal-email-sms.md` §1) and ruins the domain's reputation.
- Ramp-up (HYPOTHÈSE): start with sign-ups of the last 30 days who clicked, then open to the rest of the list over 2 to 4 weeks.
- Sunset click-inactive contacts (`flows-email.md` C4).
- Double confirmation (double opt-in) for sign-ups outside purchase: Settings > Notifications > Customer notifications > Customer marketing confirmation (VÉRIFIÉ, help.shopify.com "Collecting customer contact information", opened on 28/11/2026). It is not required in France (ESTIMÉ, the CNIL asks for unambiguous consent), but it filters fake addresses.

## 6. Diagnosis "my emails go to spam", in order
1. Free sender or unauthenticated domain? Fix first (§3).
2. SPF, DKIM, DMARC in PASS on a trial send?
3. Complaints or bounces above the §4 thresholds? Stop sends to 90-day non-clickers.
4. Content: subject in capitals or burst of "!", a single large image without text, shortened link, deceptive "Re:": remove (`expert-ecom/references/copy/titres-et-formules.md` §5).
5. Frequency ramped too fast: go back to the rhythm of §2 of `campagnes-segments.md`.
Beginner error: changing tool to "start from zero". Reputation follows the domain, not the tool.
