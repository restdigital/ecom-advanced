Version 0.6.0, 2026-11-28. Load as soon as an email, SMS, reminder, review or customer service reply goes to a customer of a market the project names (or does not name): `legal-email-sms.md` is written for France (CNIL, L34-5, FAQ of 22/07/2026) and is not valid elsewhere. Market, language, tax status, sending platform: read in the project, never "France" by default; nothing written: ask or present the options (§1). General atlas: `expert-ecom/references/marches-monde.md` (other agent; missing: say so). Labels: VÉRIFIÉ only for a page opened that day; the rest is ESTIMÉ (operator knowledge or unopened excerpt: to reopen before use, especially fines); HYPOTHÈSE; INCONNU. The agent writes messages and rules; it sends nothing (the owner sends, common rule 4) and gives no legal advice: a doubtful legal point goes to counsel.

# Retention by market

## 1. Entry question
"Who are we writing to, from which country, and through which channel?" The legal basis depends on the RECIPIENT'S COUNTRY (not the store's): a French store writing to Americans must respect US rules and vice versa. Options to present: a single country (one set of rules); several countries (the strictest applies to the whole list until segmented by country, with the country label recorded at collection); do not collect addresses from an uninvestigated country. The list is segmented by country from collection.

## 2. Email: legal basis, unsubscribe, sanction, by zone
| Zone | Principle | What each email carries | Sanctions (ESTIMÉ, to reopen) |
|---|---|---|---|
| United States (CAN-SPAM) | you may write without prior consent (opt-out), but no deceptive subject or masked sender address; unsubscribe honoured within 10 business days | sender's physical postal address, clear unsubscribe link, honest subject; no sale of an unsubscriber's list | civil fine per email, over $50,000 per message: ESTIMÉ; states (California: CCPA/CPRA) add data rights |
| Canada (CASL) | opt-in: express consent, or implied in limited cases (business relationship: in practice 2 years after a purchase, 6 months after an inquiry, ESTIMÉ); proof of consent is on the sender | sender identity, contact details, one-click unsubscribe honoured within 10 business days | administrative fines possibly up to 10 million Canadian dollars per violation for a business: the law, not confirmed by the search excerpt of 28/11/2026 (ESTIMÉ); largest individual penalty seen: 75,000 CAD (2021, unopened excerpt) |
| United Kingdom (UK GDPR, PECR) | opt-in for prospects; "soft opt-in" for existing customers: similar products, choice to unsubscribe offered at collection AND on each message | identity, simple and free unsubscribe | fine up to £17.5M or 4% of worldwide turnover under UK GDPR (ESTIMÉ); the 2025 data law (DUAA) brings PECR fines close to that level: ESTIMÉ |
| EU (GDPR, ePrivacy) | opt-in; "existing customer for similar products" exception transposed to different degrees by country (see §3) | sender identity, one-click unsubscribe, legal basis and retention period in the privacy policy | GDPR fine up to €20M or 4% of worldwide turnover (ESTIMÉ); additional national sanctions |
| Switzerland | opt-in, with exception for existing customers; sender mention; free unsubscribe (unfair competition law, ESTIMÉ) | same | criminal fine (INCONNU here) |
| Australia (Spam Act 2003) | express or inferred consent (existing relationship); unsubscribe honoured within 5 business days | identity, unsubscribe | high civil sanctions (INCONNU here) |
| New Zealand (Unsolicited Electronic Messages Act 2007) | express or inferred consent; unsubscribe | same | INCONNU |
| Gulf | recent data protection laws (Emirates: decree-law 45 of 2021; Saudi Arabia: law in force since September 2024, ESTIMÉ); consent expected; Arabic language | same | INCONNU |
| Brazil (LGPD) | legal basis to document (consent or legitimate interest); access and erasure rights | same | INCONNU |
For every zone: consent timestamped and kept; no bought list; no collection by pre-ticked box; unsubscribe = unsubscribe from ALL marketing lists except transactional messages; a cart abandonment is not transactional in the EU (France: CNIL FAQ of 22/07/2026; elsewhere: written basis by country).

## 3. EU: what countries change
| Country | Point of attention (ESTIMÉ) |
|---|---|
| France | opt-in, "similar products" exception; see `legal-email-sms.md` |
| Germany | double opt-in (email confirmation) required in practice by case law; § 7 of the unfair competition law; formal notices from competitors |
| Spain | prior consent (LSSI law), exception for customers; active data protection authority (AEPD) |
| Italy | strict opt-in; active Garante authority, high fines in cold outreach |
| Netherlands | exception for existing customers (same product or service, unsubscribe offered) |
| Belgium | consent; limited exception |
| Nordics | consent; exception for existing customers in Sweden (marketing law); Norway: outside EU but in the EEA |
| Poland | prior consent for any electronic outreach |
Rule of conduct: a double opt-in for every new EU country (cost: one more click, gain: proof of consent); the agent writes the flow and lets the owner decide.

## 4. SMS and messaging
| Zone | Main rules (ESTIMÉ) |
|---|---|
| United States | TCPA law: prior written consent with clear disclosure for marketing, allowed hours 8 am to 9 pm in the RECIPIENT's time zone, STOP honoured (any reasonable means of revocation, per the federal rule of April 2025), high statutory damages per message (order of $500 to $1,500: ESTIMÉ), additional state laws (Florida, Oklahoma, Maryland...); carriers: 10DLC registration or short code mandatory; cost per SMS higher than in Europe (INCONNU at date) |
| Canada | CASL also for SMS; express consent kept |
| United Kingdom | PECR: consent or soft opt-in; sender ID |
| EU | consent; time windows and days by country (France: see `sms.md`); Germany: double opt-in in practice |
| Australia | Spam Act, unsubscribe; windows to read |
| Gulf | sender IDs registered with the local authority (Emirates: TDRA; Saudi Arabia: CST; ESTIMÉ); promotional links and messages filtered |
| Latin America, Spain, Italy | WhatsApp Business dominates over SMS: opt-in mandatory, approved message templates, platform policy to read; cost per conversation (INCONNU at date) |
The script `retention.py` reads the time window and unsubscribe word from the input JSON: `{"marche": "...", "sms": {"mot_stop": "...", "plage": ["08:00", "20:00"]}}`. Without `marche`, it alerts: never a default window or word presented as a country's rule.

## 5. Deliverability: mail provider rules (valid for all markets)
Since February 2024, Gmail and Yahoo require of bulk senders (more than 5,000 messages per day: ESTIMÉ) SPF, DKIM, DMARC, one-click unsubscribe, complaint rate under 0.3% (ESTIMÉ; details and store thresholds: `delivrabilite.md`). A store writing to several countries keeps a sending domain separate from the store domain and monitors reputation by provider. Send times by recipient's time zone, never the store's time.

## 6. Data transfer and processors
US email and SMS tools process data of EU persons: framed transfer (EU-US Data Privacy Framework, validated by the Commission in 2023, challenged before European courts: state to re-read, ESTIMÉ); up-to-date privacy policy; processing contract with the tool (data processing agreement). The owner signs, never the agent.

## 7. Subscription, cancellation and automatic renewal
| Zone | Rule (ESTIMÉ) |
|---|---|
| Generic EU | clear information before purchase, easy cancellation; France: online cancellation (L.215-1-1); Germany: cancel button (since July 2022) |
| United Kingdom | DMCC Act 2024 subscription regime: entry into force to re-read (INCONNU at date) |
| United States | federal ROSCA law (clear consent, simple cancellation), state automatic renewal laws (California and others); the federal "click to cancel" rule was vacated on 8 July 2025 by an appeals court (unopened search excerpt, ESTIMÉ) and the US competition authority seeks to reinstate it (excerpt of May 2026, not confirmed) |
| Canada, Australia | provincial or federal laws on online contracts and guarantees: to read by country |
Renewal reminder: email before the date when the country's law requires it (INCONNU: the list of countries); subscription: pause and skip offered before cancellation (`ltv-fidelite.md`).

## 8. Customer reviews: rules by zone
Fake reviews, bought reviews, reviews conditional on a score, or hiding negative reviews: banned and sanctioned in all the zones below. United States: FTC rule on reviews and testimonials (in force since October 2024, warning letters in December 2025, civil penalty over $50,000 per violation: unopened search excerpts, ESTIMÉ). United Kingdom: fake reviews banned by the DMCC law (since 6 April 2025, ESTIMÉ). EU: Omnibus directive (information on review verification; France: L.111-7-2, already read). Everywhere, one review request: the same to all (never reserved for satisfied customers); thanking for a review with a discount: to read by zone (INCONNU for several countries).

## 9. Customer service, returns and disputes by zone
| Zone | What customer service must know (ESTIMÉ) |
|---|---|
| EU | 14-day withdrawal, online button since 19 June 2026 (VÉRIFIÉ, secondary source: hlc.com, 28/11/2026), refund within 14 days after withdrawal, 2-year legal guarantee |
| United Kingdom | 14-day cancellation; Consumer Rights Act rights; refund without undue delay |
| United States | written return policy, kept; card disputes (chargeback): reply within network deadlines; complaints to state authority |
| Australia | non-excludable consumer guarantees; refund or replacement for major defect |
| Outside zone | local rules: INCONNU |
Customs fees on delivery, unclaimed parcel, invisible refund: templates of `sav-retours-litiges.md` §3, to adapt to the market (currency, country carrier, language). Replies in the customer's language; announced reply time tenable (HYPOTHÈSE: 24 business hours); time zones: support hours written.

## 10. Retention calendar by market
Seasonal flows follow the market calendar (`ecom-offre/references/marches.md` §6): Black Friday everywhere, Boxing Day in the Commonwealth, Saint Nicholas in the Netherlands and Belgium, Ramadan in the Gulf, Mother's and Father's Day on different dates, inverted seasons in the southern hemisphere. Never a flow written for France reused as is elsewhere.

## 11. Dated rules of this file (to carry over to `expert-ecom/references/regles-datees.md`)
EU withdrawal button (VÉRIFIÉ, 2026-11-28, re-check 2027-02-01); FTC review rule, vacating of the subscription rule, CAN-SPAM, CASL, TCPA, UK GDPR fine amounts (ESTIMÉ, 2026-11-28, 2027-03-01); mail provider requirements (ESTIMÉ, 2027-03-01); EU-US transfer framework (ESTIMÉ, 2027-01-15).

## 12. INCONNU
Recent fines and decisions outside the United States, Canada, United Kingdom and EU; detail of SMS time rules outside the United States and France; real SMS and WhatsApp costs by country; British subscription regime at date; registration requirements for a foreign store in the Gulf.
