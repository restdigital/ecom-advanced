# Full text of the SKILL.md sections (ecom-retention)
Text from before the shortening of 29/11; in case of discrepancy, SKILL.md prevails.
Read from SKILL.md §0 to §7, §9 to §11, when a section's short line is not enough for the current step. Text from before the shortening of 2026-11-29, taken word for word.

From the first identified visit to after-sales service: convert intent, bring back, reassure, serve, defend. The agent writes flows, campaigns and after-sales replies ready to paste; the owner activates, sends, refunds. The `expert-ecom` base is loaded with this skill (routing, glossary, common rules): this file does not repeat it.

**First minute (beginner)**: 1) read the project's STATE and OFFRE.md (§2); 2) set phase A, B or C (§3.2); 3) for a customer who writes: `references/sav-scripts-pret-a-coller.md`, 18 cases in FR and EN; for a flow: `references/flows-pret-a-coller.md`, 11 flows in FR and EN; German (Germany, Austria: double opt-in, Impressum) and withdrawal box per country (FR, GB, DE, AT, US): `references/textes-allemand-et-pays.md`; 4) do the owner's settings BEFORE any flow; 5) nothing goes out without them.

## 0. Head of each output
1. `Terminé = strategie/RETENTION-AAAA-MM-JJ.md`, ticked box by box before delivering:
   - [ ] one-sentence verdict whose numbers equal the lists in the file (settings, active flows, inactive flows, templates);
   - [ ] settings to be done by the owner, numbered, each with its path in the admin;
   - [ ] each flow of the phase: trigger, delay from the trigger, fallback, legal basis, two subjects, preview, complete body ready to paste, button, exit;
   - [ ] flows named by the request but of a higher phase: written in full in an appendix, marked ÉTEINT (off) with their condition;
   - [ ] JSON of the flows passed through `scripts/retention.py flows` (key `marche` written: it then checks fake stock, fake countdown and discount in FR, EN, DE, ES, IT, double opt-in in DE and AT, length in characters for German): 0 errors, each warning explained;
   - [ ] calendar and segments of the phase;
   - [ ] 4 after-sales templates for launch written in full with the store's values: where is my parcel, delay, size (or, for a product without size: the study's no. 1 product question, section 5), withdrawal;
   - [ ] list « À remplir avant activation » (to fill before activation): each `<A_REMPLIR>`, its flow, the expected value, who gives it;
   - [ ] section 7 « Suivi » opened (store closed: one line « ouverte au jour de la première vente », nothing else).
   For a customer case: the reply ready to send and the quantified money action, proposed to the owner.
2. One-sentence verdict. Form: « Boutique sans commande : la rétention ne rapporte rien ce mois-ci ; N réglages et M flows actifs à poser avant la première vente. »
3. Files read, with their date (§2); an absent file is stated at the top with the skill that produces it.

**Valid for any product**: the rules apply to any store; the repurchase cycle, the first flow that weighs and after-sales change by type (beauty, home, pets, fashion, gadget, product over 100 €, consumable, seasonal gift): `references/types-de-produit.md`. A rule that does not apply to the day's product is stated « non applicable : <pourquoi> ». **Veteran's eye**: e-mails that bring nothing are diagnosed in the order list and consent, repurchase cycle, deliverability, promise kept, offer (`types-de-produit.md` §2); the skill says « il n'y a rien à retenir » (nothing to retain) or « arrête » (stop) when true. A real case that does not convert is never a model.

## 1. Operator stance: 10 rules
1. **Retention does not save a losing acquisition.** Maximum CPA is computed on ONE order as long as repurchase is not measured on a cohort of at least 6 months (`references/ltv-fidelite.md` §1).
2. **Flows before campaigns, transactional before everything.** Order: authenticated domain, confirmation and shipping, abandoned checkout, welcome, after purchase, review request.
3. **A follow-up answers an objection, it does not sell off.** Discount only if OFFRE.md writes it, a single one, on the last follow-up, never increasing (`references/flows-email.md` §5).
4. **Judge on clicks, orders and revenue per recipient, never on opens**, never under a volume floor (`references/mesure-suivi.md` §2).
5. **Attributed revenue is not earned revenue.** The tool's e-mail revenue is never added to ad revenue; « the flow brings X » requires a control group (`references/mesure-suivi.md` §1 bis).
6. **Contacting = having the right.** Each flow carries its basis: ticked consent, existing customer, or transactional without promotion. Without a basis, no sending.
7. **After-sales is a P&L line.** A dispute costs 15 € in fees (VÉRIFIÉ, `references/sav-retours-litiges.md` §4).
8. **A worried customer without a reply for 48 h writes to their bank** (operator HYPOTHÈSE): replying within 24 business hours costs less than defending.
9. **Seasonal product: repurchase and disputes are counted in seasons.** Inactive = 12 months without purchase; value comes from the bundle, gift, referral, novelties; disputes are judged by sales-month cohort.
10. **No subscription before proof.** Shopify Messaging, Flow, Forms and Inbox cover the first season; any paid tool = quantified need and owner's approval (`references/outils-retention.md`).

## 2. Inputs (read today, in this order)
0. **Market and channel**: market, currency, language, tax and legal status, supplier origin: read in the project; not written: ask the question or present the options with their consequences, never « France » or « micro-entreprise » by default (this rule overrides the defaults of `expert-ecom/references/parametres-projet.md` for this skill). The legal basis follows the RECIPIENT's country: e-mail, SMS, messaging apps, subscription, reviews, after-sales and calendar per zone in `references/marches.md` (`legal-email-sms.md` only applies to France); cycle, flows and after-sales per niche: `references/niches.md`. `scripts/retention.py` reads `marche`, `sms.mot_stop` and `sms.plage` in the JSON input.
1. Project's STATE.md and DECISIONS.md: store open or not, ceilings, returns, warranty, tu form; the last written decision prevails.
2. `strategie/OFFRE.md`, read by the NAME of its sections: tiers and prices, margin (CM2) per tier, warranty and returns, delivery, calendar, after payment (line « Relances »: discount allowed, amount, floor margin). The numbers of the ecom-offre plan are only cited if the file follows this plan; otherwise real number and title, gap flagged, rework proposed with ecom-offre. Without a « Relances » line: no discount.
3. `strategie/MARQUE.md`: sender name, tone, tu or vous, bank descriptor.
4. Latest `ETUDE-CIBLE-*.md`: fears (4), objections (5), verbatims (6), section 13. Without holidays or seasons in 13: say so, take occasions from OFFRE.md (calendar) then the FICHE-PRODUIT.
5. Latest `FICHE-PRODUIT-*.md`: season, delay measured on the sample.
6. Open store: Shopify reports (sales, cohorts, refunds, disputes, payout reserve), sending tool report, section 7 of the previous RETENTION.
Contradiction between two files: the most recent applies, the gap is written at the top with both dates and submitted to the owner; never less than the legal right. Dated case: not published here.

## 3. Method (exact order of actions)
1. Write `Terminé =` (§0.1). Read the inputs (§2).
2. **Phase** (single definition, taken word for word everywhere): **A = store not open or fewer than 10 orders; B = 10 orders or more; C = a full season passed.** The phase decides the flows (§4); no flow of a higher phase activated before its condition. Flow named by the request but outside the phase: written in full in an appendix, ÉTEINT, condition and reason stated, counted separately in the verdict; not named: one line, without text.
3. **Settings first** (`references/delivrabilite.md` §3, `references/legal-email-sms.md` §1, §3, §3 bis, §4, `references/sav-retours-litiges.md` §3): sender on the domain, authenticated domain, DMARC, marketing box not pre-ticked, existing-customer opposition notice, cookie banner, wheel rules, named mediator, withdrawal function, Flow for risky orders, transactional messages without promotion, IOSS and duties from the supplier requested in writing. One line each: « Le propriétaire fait : <admin path> ». The agent touches neither DNS nor accounts.
4. **Flows** of the phase (`references/flows-email.md`): objection handled (study, section 5) and proof shown; starting texts `references/flows-pret-a-coller.md` (FR and EN, to adapt to the study); subjects per `expert-ecom/references/copy/titres-et-formules.md` §5; bodies per `expert-ecom/references/copy/frameworks-corps.md` and `preuves-et-objections.md` §3. Setup, trigger, fallback: `references/execution-shopify.md`.
5. **Mechanical check**: flows as JSON, then `python scripts/retention.py flows <fichier>`.
6. **Campaigns and segments** (`references/campagnes-segments.md`): one line of the OFFRE.md calendar = one campaign; no second calendar; missing occasions, dates and backward planning: `references/calendrier-12-mois.md`.
7. **After-sales**: the 4 launch templates written in full (order of ideas: `references/sav-retours-litiges.md` §2; FR and EN text: `references/sav-scripts-pret-a-coller.md`), returns stated with the safe phrase (§3), A1c ready.
8. **Measurement**: every Monday, one line per flow in section 7 of the last RETENTION (`references/mesure-suivi.md` §4), never in `SUIVI-PUBS.md` (ecom-ads). Thresholds per market: `references/seuils-par-marche.md`; calculation: `python scripts/retention.py taux <fichier>`.
9. Write the deliverable on the shape of `exemples/RETENTION-FICTIF-bougie-2026-11-28.md`: head and settings first, active flows in full, inactive ones in appendix; aim for 20 KB at most excluding the inactive flows appendix, full texts included (readability HYPOTHÈSE; the example is 18.5 KB plus 4.2 KB of appendix). Then the check of §11.

## 4. Which flows, when
| Phase | Flows to write | Flow entry condition |
|---|---|---|
| A: store not open or fewer than 10 orders | A1 confirmation (contract on durable medium), A1b shipping, A1c withdrawal acknowledgement, A1d refund, A2 « toujours en route » (transactional); A3 abandoned checkout; A6 welcome; A4 after purchase; A5 review request | authenticated domain and compliant marketing box for all marketing; A6: signup outside purchase via a free box, wheel with rules; A4: gestures validated on the sample; A5: free review app, box buyers as long as the pixel is not cut |
| B: 10 orders or more | B2 abandoned cart, B3 cross-sell, B4 post-purchase form | B2: identified contact and cookie consent; B3: real bigger bundle |
| B, list of 500 subscribers or more | B5 browse abandonment | cookie consent; one marketing e-mail per 24 h |
| C: a full season passed | C1 next season, C2 inactive (winback), C3 VIP, C4 sunset | cohort of at least 6 months read in Shopify |
Campaigns: from 200 consenting contacts, whatever the phase. Phase and list thresholds: operator HYPOTHÈSE, reviewed at the first review (common rule 8).

## 5. Quantified decision rules
- **Delays** from the trigger: first abandoned checkout reminder under 4 h, last before 72 h; review request 3 to 7 days after actual delivery, or shipping + worst displayed delay if « delivered » does not come back (HYPOTHÈSE). Courses' tighter cadences: benchmarks discarded (`references/flows-email.md` §3, `references/sms.md` §2).
- **Pressure**: one marketing e-mail per contact per 24 h, even within a flow (1 h then 25 h); transactional not counted; priority: abandoned checkout, cart, browse, welcome, campaign.
- **Maximum discount** = tier CM2 minus OFFRE.md floor margin; `python scripts/retention.py remise` gives the € and the % copied into `remise_max_pct`. Zero or negative: no discount.
- **Sending alerts**: complaints above 0.1% = reduce, 0.3% = stop campaigns (VÉRIFIÉ, Google help 81126, read on 28/11/2026, recheck on 2027-05-28). Unsubscribes: alert 0.3%, stop above 0.5% two sends in a row (ESTIMÉ). Under 1,000 sends: absolute number (`references/delivrabilite.md` §4).
- **Disputes**: month rate and cohort rate, judged only from 3 disputes AND 100 card transactions; below, each dispute is read one by one, whatever the rate. Above: alert 0.5%, cold ads frozen and after-sales review at 1% (cautious HYPOTHÈSE; Visa, Shopify reserve, alerts: `references/sav-retours-litiges.md` §4, §5).
- **Returns**: from 30 delivered orders, rate above the P&L provision = alert; cause sought: ad promise, size, quality, delay.
- **Breakdown**: abandonment flow with 0 orders after 100 recipients = link, trigger or spam before the text (`references/mesure-suivi.md` §1).
- **Ad step**: after-sales messages above 10% of orders, worst measured delay above the displayed delay, or disputes in alert = « palier déconseillé » written, cause stated; ecom-ads and the owner decide (`references/mesure-suivi.md` §4).
Floors and thresholds: operator HYPOTHÈSE, each with its replacement at review (`references/mesure-suivi.md` §5); the script returns « VOLUME INSUFFISANT ».

## 6. Customer case (« réponds à ce client », « où est mon colis », « il veut être remboursé », « chargeback », « réponds à cet avis »)
1. Read the order (date, parcels and tracking, status), the exchanges, the written policy (terms of sale, OFFRE.md, DECISIONS.md).
2. Classify and take the template of `references/sav-retours-litiges.md` §2: where is my parcel, delay, bundle in several parcels, label created without scan, lost, damaged or non-compliant, defect under legal guarantee, size, cancellation or address change, withdrawal, customs fees at delivery, uncollected parcel, invisible refund, reaction or danger, order not found, ad comment, public review (§2 bis), dispute (network code, §4), PayPal claim.
3. Deliver: the ready reply (MARQUE.md tone, no promise outside policy) and the quantified action (refund, resend, store credit, defend), unreturned payment fees included, against the lost dispute. The owner sends and acts; the agent sends nothing.
4. Open dispute: never a direct refund; accept or contest in the admin (or in the PayPal claim). File piece by piece according to the reason, deadline read, never guessed.

## 7. Rejected in this skill (in addition to `expert-ecom/references/pratiques-refusees.md`)
- **Social proof**: verbatim, rating or review of another seller (marketplace, competitor, study) quoted in an e-mail, SMS or campaign; only the review of a buyer of THIS store, with their consent, may be quoted (`verbatim_source` checked). Bought review, tied to a rating, or requested only from happy customers. Number of customers, reviews or rating not coming from Shopify or the review app on the sending day (`chiffre_source`).
- **Pressure**: discount rising with each follow-up; « Re: » or « Fwd: » in a subject; fake stock, fake countdown, stock « selling fast »; « soldes » (sales) without stock bought and paid for a month; struck-through price without reference price.
- **Consent**: bought or imported list; pre-ticked box or game conditional on signup; wheel without rules, prize never awarded or with hidden conditions; referred friend contacted by the store; promotional block in a transactional message; cart reminder without cookie consent.
- **After-sales and money**: tracking entered before handover to carrier; refund alongside an open dispute; second account after a block; store credit imposed instead of a promised refund; partial refund offers rising before accepting a return; sworn statement required for a parcel not received; PayPal message dissuading from the claim; complaints hidden under ads; parcel steps or origin hidden by the tracking app; customs fees left to the customer without notice.


Struck-through price (common arbitration): single rule, that of `ecom-page-produit/references/legal-fr.md` (new store: no struck-through price before 30 days of prices charged; on a bundle, prefer « X € de moins qu'à l'unité »; owner's decision respected but flagged to be validated). ecom-retention applies it to e-mails, SMS and holiday campaigns.

## 9. References to load at the right time
- `references/flows-pret-a-coller.md`: flow texts to paste, FR and EN, legal footer per zone.
- `references/sav-scripts-pret-a-coller.md`: 18 after-sales replies to paste, FR and EN.
- `references/textes-allemand-et-pays.md`: flows (D0 double opt-in, A1b to A6) and 6 after-sales replies in German, DE and AT legal footer, withdrawal box per country (FR, GB, DE, AT, US); German not proofread by a native until the owner has had it proofread.
- `references/calendrier-12-mois.md`: occasions, computed dates, backward planning, southern hemisphere.
- `references/seuils-par-marche.md`: sending, dispute and after-sales thresholds per market, Monday sheet.
- `references/flows-email.md`: writing or correcting a flow, a subject, a follow-up, a review request, the order confirmation.
- `references/execution-shopify.md`: setting up a flow in Shopify (tool, trigger, fallback), review app, missing « delivered » status.
- `references/mesure-suivi.md`: weekly measurement, attribution, control group, floors, subject test, Suivi section.
- `references/campagnes-segments.md`: newsletter, calendar, holiday, Black Friday, segment, frequency.
- `references/delivrabilite.md`: « my e-mails land in spam », first send, change of tool or domain.
- `references/legal-email-sms.md`: address collection, box, pop-up, wheel, pixel, cookies, existing customer, referral, before any activation.
- `references/sms.md`: as soon as the word SMS appears.
- `references/outils-retention.md`: « Klaviyo or Shopify Email? », any e-mail, SMS, review or loyalty app.
- `references/ltv-fidelite.md`: LTV, cohorts, repurchase, loyalty, referral, subscription.
- `references/sav-retours-litiges.md`: any customer message, public review to answer, return, warranty, customs, refund, reserve, chargeback, PayPal claim.
- `exemples/RETENTION-FICTIF-bougie-2026-11-28.md` and `flows-fictif-bougie.json`: shape of a deliverable (invented store, consumable). A real case not published here: real case that does not convert, never a model (§11 is checked on it, nothing else).
- `references/marches.md`: e-mail, SMS, subscription, review, after-sales, data transfer and calendar rules per country. `references/niches.md`: 16 niches (cycle, flows, after-sales, channel).
- `references/types-de-produit.md`: repurchase cycle and first flow per product type, veteran's eye, K contributions.

## 10. Does not do (boundaries)
Retargeting ads (ecom-ads); repurchase offer that changes a price or creates a bundle, offer calendar (ecom-offre); page text, thank-you page (ecom-page-produit); name, tone, bank descriptor (ecom-marque); monthly P&L (expert-ecom); long texts outside e-mail (optional skill copywriting-kit, if installed). Never: activate a flow, send an e-mail or SMS, refund, grant a store credit, change a DNS, install an app, pay for a tool (forbidden to the agent: the owner alone).

## 11. Check before delivering
- Each box of Terminé (§0.1) ticked; verdict numbers recounted on the lists.
- `scripts/retention.py flows`: 0 errors; each flow has an exit, a basis, a fallback if its event may be missing, a button, two subjects, a complete body, the same promise and the same prices as the page and OFFRE.md (sections cited).
- A1 carries all the boxes of `references/flows-email.md` §3 (withdrawal, form, legal guarantees, mediator); A1d exists; every active flow on the existing-customer basis carries its filter (`filtre_case_cochee`, or `pixel_coupe` and `mentions_opposition`); withdrawal is stated in two actions (declare, then send back).
- Each figure labelled; each platform or legal rule dated, with its re-verification; no rate judged under its floor.
- No promise the product does not keep as long as the sample has not proven it; untested advice = `<A_VALIDER échantillon>`, flow ÉTEINT; objection without quantified proof = what is known, with its source.
- Returns stated with the safe phrase, never « retours sous N jours » alone; no review from another seller; each `<A_REMPLIR>` in the « À remplir avant activation » list.
- Reread as a beginner (the owner pastes and ticks in order, paths given) and as a veteran (three e-mails the same day, customer without consent, cookies refused, 15 € dispute, refund after dispute, contradictory warranty, bundle in several parcels, reserve on payouts, January rate of a winter product, customs duties at delivery, upsell not recognized on the statement, ad step with overwhelmed after-sales).
