# Sourcing outside China: EU, Turkey, India, Vietnam, United States

Version 0.6.0, written on 2026-11-29. Load with `sourcing.md` when China is ruled out, or when a Chinese quote does not pass gate 2 (duties, delivery time, season, "made in" mention). Nothing is recommended by country: compare landed costs. Sources: trade agreements read as search excerpts on 2026-11-29 (ESTIMÉ, official pages not reopened); every duty rate is INCONNU here and is read on the official page of the destination country, the day of the quote (`expert-ecom/references/regles-datees.md`). Re-check on 2027-05-29. The owner writes and pays; the agent prepares (forbidden to the agent).

## 1. When to leave China (4 quantifiable reasons, one is enough)
1. **Arrival duties or taxes**: the additional duty tied to the country of origin pushes landed cost above the gate 2 threshold. Test: re-run `scripts/porte2.py` with the alternative origin country's `droits_pct_valeur`.
2. **Delivery time**: the worst measured time exceeds 20 business days in paid ads (gate 4 ROUGE) or the season closes before arrival (`saisonnalite.md`).
3. **Origin claim**: the selling argument is "made in the country" (United States: FTC "Made in USA" rule in the register; EU: indication of origin): a product assembled in China does not carry it, the sheet writes "origine = country of actual manufacture".
4. **Quality or compliance**: the textile, food-contact or children's product requires tests that only a local or regional supplier makes easy to control.
Counter-rule: leaving China for a product that does not pass gate 2 BEFORE comparing landed cost is a waste of time; a landed cost outside China is ALWAYS compared with the Chinese line, not with a wish.

## 2. Compare by landed cost (one table, four lines, same product)
Landed cost per unit = purchase + transport per unit + import duties and taxes (non-recoverable) + share of returns and breakage. FICTITIOUS illustration (HYPOTHÈSE, product: linen tea towel, sale in France, parcel under 150 EUR, never prices to reuse):
| Origin | Purchase | Transport | Duties | Landed cost | Time (ESTIMÉ) | Remark |
|---|---|---|---|---|---|---|
| China | 3.20 | 4.20 | 3.00 (flat fee per category, `recherche-par-marche.md` §4) | 10.40 | 15 to 30 days | low minimum quantity, variable quality |
| Turkey | 4.60 | 3.80 | 0 or 3.00: INCONNU (does the flat fee apply to a parcel covered by a free circulation certificate? ask the forwarder) | 8.40 to 11.40 | 5 to 10 days | customs union with the EU, see §3 |
| Portugal | 6.90 | 2.90 | 0 | 9.80 | 3 to 6 days | higher minimum quantity, often prepayment |
| India | 3.90 | 4.50 | 3.00 | 11.40 | 12 to 25 days | EU-India agreement concluded in January 2026, not in force (§3) |
Reading: the cheapest to buy is not the cheapest landed; the time gap (3 days vs 30) is quantified in season days and ad account risk (`SKILL.md` §1 rule 5). Each line is redone with real quotes; the sheet's table keeps the Chinese line as reference.

## 3. Country by country: strengths, documents, traps (ESTIMÉ, operator knowledge and third-party guides)
| Country | Typical strengths | For arrival | Traps |
|---|---|---|---|
| EU (Portugal, Poland, Italy, Spain, Germany) | textile, footwear, leather, furniture, candles, soap making, wooden toys; short lead times, returns possible | no duty between EU countries; VAT of the delivery country; supplier and buyer liable: valid intra-community VAT numbers | minimum quantity often 100 to 500 pieces (ESTIMÉ); prepayment; white label rare; purchase price 1.5 to 2.5 times Asia's (HYPOTHÈSE) |
| Turkey | textile, home linen, jewellery, ceramics, leather, kitchen items | customs union with the EU: customs duties removed for industrial products in free circulation, proven by an A.TR certificate, which proves circulation and not origin (ESTIMÉ: forwarder guides, 2026-11-29); VAT, product and safety rules still apply | for origin: EUR.1 or declaration; some materials or steels have their own rules (ESTIMÉ); local inflation: quotes valid few days; to the United Kingdom and United States, different agreement and tariff rules: read separately |
| India | textile and embroidery, rugs, costume jewellery, leather, crafts, wood, brass | EU-India agreement concluded on 27 January 2026 but not in force, probably not before early 2027 (ESTIMÉ: a firm's analysis, 2026-11-29): today, usual duties of the destination country; UK-India agreement signed in 2025, entry into force to read (INCONNU); United States: additional duty tied to India, INCONNU here, to read on the official page | country of great quality diversity: sample mandatory; local holiday delays; payment by transfer or letter of credit; non-preferential certificate of origin |
| Vietnam | furniture, clothing, footwear, wood and bamboo objects, coffee (excluding pack) | EU-Vietnam agreement in force since 2020 (operator knowledge, ESTIMÉ: to re-read): reduced or zero duties on proof of origin; United States: additional duty tied to Vietnam, INCONNU here | many products "assembled" with Chinese components: preferential origin requires a rule of origin met; high minimum quantity |
| United States (domestic supplier) | furniture, clothing, candles, pet, outdoor; wholesale marketplaces (Faire); print on demand with local stock | no duty; resale sales tax: wholesaler's resale certificate; delivery in 2 to 5 days | purchase price 2 to 4 times Asia's (HYPOTHÈSE); narrower margins: re-run gate 2; "Made in USA" requires "all or virtually all" steps in the United States (FTC rule, register) |
| Mexico or Canada to United States | regional assembled products | rules of origin of the regional agreement: proof of origin, not a simple shipping country | origin confused with shipping: duty is paid on origin |
Common rule: the country of ORIGIN (where the product is made) sets the duty, not the country of SHIPPING (where the parcel leaves from). A parcel shipped from Turkey but made elsewhere does not get Turkey's duties.

## 4. Where to search (free first, no account created by the agent)
1. Free directories: Europages and Kompass (Europe), IndiaMART (India), Thomasnet (United States), exporter directories of the country's chamber of commerce; filter by product and region.
2. Wholesale marketplaces with country filter: Alibaba ("country of origin" field), Faire (United States), Ankorstore (Europe): a free account is created by the owner (forbidden to the agent), never by the agent.
3. Trade shows: exhibitor lists viewable without registration (Maison&Objet and Ambiente for home, for example): a supplier who exhibits already has a catalogue, a minimum quantity and a certification.
4. The same supplier sheets as in `sourcing.md` §2, with 3 more criteria: readable textile or safety certification, age of the company, proof of export to the target country (a customer already delivered there).
5. Paid tools (premium directories, agent subscriptions): proposed to the owner with the cost, never taken.

## 5. Quote: five more questions than with China (simple English, message sent by the owner)
1. "What is the MOQ per color and per size, and is a sample order possible below the MOQ?": the minimum quantity outside China is the first barrier.
2. "Which Incoterm is your price (EXW, FCA, DAP, DDP), and who pays duties and taxes at destination?": a price without Incoterm is not comparable.
3. "Can you supply the proof of origin required for <country of delivery> (A.TR, EUR.1, origin declaration), with the HS code you used?": without proof, no reduced duty.
4. "Are the product tests available (textile, food contact, toy, electrical) in the language of the destination market, with the test date?": compliance of the target country is read before the order.
5. "What are the payment terms: deposit, balance before shipping, or on delivery?": a 30% deposit is common, 100% in advance is a risk; the owner pays, never the agent.
Answer without points 2 or 3: the quote is INCOMPLETE; the sheet writes "coût rendu INCONNU" and does not mark gate 2 VERTE.

## 6. Edge cases
- Supplier offering "outside China" but whose photos come from a known Chinese factory: ask for a video tour of the workshop and a manufactured sample; disguised reseller = gate 4 ROUGE.
- A more expensive local supplier that moves a product from REFUSÉ to À TESTER: the sheet writes BOTH lines (Chinese reference and local) and the owner's decision on the extra cost.
- Country of origin and trade agreement change: each line of the §2 table carries its date and is re-read before the order, not only before the sheet.
