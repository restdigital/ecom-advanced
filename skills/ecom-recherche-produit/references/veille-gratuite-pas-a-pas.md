# Free step-by-step monitoring, market by market

Version 0.6.0, written on 2026-11-29. Load for gate 1 as soon as a country is targeted and no paid tool is authorised. Complements `veille-produit.md` (reading an ad, a shop, spreadsheet): here, the ORDER of steps, what each country makes visible, and the minimum evidence per country. Market read in the files of THE shop, never assumed. What is said about countries is ESTIMÉ (third-party guides and operator knowledge, 2026-11-29, official pages not reopened) unless marked VÉRIFIÉ: reopen before a decision, reverify on 2027-05-29.

## 1. The 8 steps (90 minutes per candidate, in this order, each step can stop the following ones)
1. **Customer's words (10 min)**: 3 ways of naming the product in the country's language (not the translation of the factory name), taken from titles on the local marketplace and from reviews. Write the 3 words; everything after uses them.
2. **Country marketplace (15 min)**: best-seller ranking of the category, number of reviews, price to pay, 5 reviews of 2 and 3 stars read (recurring defects). Price outside the range of the targeted price or product absent from the ranking: note it, continue. Product present in 10 listings repeating the same promise: saturation.
3. **Search curve (10 min)**: Google Trends set to the country and language, 5 years, the 3 words from step 1 compared with each other. December peak every year: seasonal product, go through `saisonnalite.md` before anything.
4. **Meta library (20 min)**: `veille-produit.md` §2; filter by targeted country; search by domain; count distinct advertisers.
5. **Google library (10 min)**: Ads Transparency Center, domain of each advertiser from step 4, region of the country (`veille-produit.md` §4). An advertiser absent from Google is not a bad sign: they may sell only through video.
6. **TikTok (15 min)**: Commercial Content Library if the country is in the European Economic Area, Switzerland or the United Kingdom (VÉRIFIÉ elsewhere in this skill, `veille-produit.md` §4); elsewhere, Creative Center and the country's TikTok Shop stores if they exist. Nothing readable: write "TikTok not read, country outside the library".
7. **Two spaced screenshots (5 min on day 0, 5 min on day 14)**: see §3, mandatory outside the EU and the United Kingdom.
8. **One spreadsheet row per candidate**: `exemples/veille-produit-modele.csv`, with country, date, number of advertisers, date of the oldest active ad, market price, status of gate 1.
Early stop: after step 2, no comparable product on sale in the country AND no search at step 3 = "empty market" or "no desire"; do not conclude yet (`niches-pieges.md` §2, trap 2): look for a sign of desire elsewhere (same product in a neighbouring country with the same language) before writing REFUSÉ.

## 2. What each market makes visible, and the minimum evidence for gate 1
| Market | Readable Meta ads | Other libraries | Marketplaces to read (operator knowledge) | Minimum evidence (operator HYPOTHÈSE) |
|---|---|---|---|---|
| European Union | active AND ended, one year after last delivery, with reach, age, gender, location and payer (ESTIMÉ) | TikTok Commercial Content Library, Google Ads Transparency | the country's Amazon, Cdiscount (France), Otto and Zalando (Germany), bol (Netherlands, Belgium), Allegro (Poland), Etsy for personalised items | gate 1 of `validation-5-portes.md` §1 as is |
| United Kingdom | same as EU (ESTIMÉ: third-party guides) | TikTok Commercial Content Library, Google | Amazon UK, eBay, Etsy, OnBuy, Argos for prices | same as EU |
| United States | ACTIVE ads only; no ended ad, no payer (ESTIMÉ) | Google Ads Transparency; TikTok Creative Center and TikTok Shop US | Amazon US (Best Sellers, Movers & Shakers), Walmart, Target, Etsy, eBay | 3 active advertisers with two screenshots (§3) AND a stable or rising curve AND the product on a marketplace with more than 100 reviews |
| Canada | active ads only (ESTIMÉ) | Google Ads Transparency | Amazon.ca, Walmart.ca, Canadian Tire, Etsy; two languages: reread in French for Quebec | same as United States, in the language of the targeted page |
| Australia, New Zealand | active ads only (ESTIMÉ) | Google Ads Transparency | Amazon AU, Kogan, eBay AU, The Iconic (fashion), Trade Me (New Zealand) | same as United States, reversed season (`saisonnalite.md` §4) |
| Gulf (Emirates, Saudi Arabia) | active ads only, often in Arabic AND English | Google Ads Transparency; TikTok depending on the country | Noon, Amazon (AE, SA), Namshi (fashion), Carrefour online | same as United States, plus: cash on delivery possible among advertisers (refusal rate on the margin) |
| Latin America (Brazil, Mexico, Chile, Colombia) | active ads only | Google Ads Transparency; TikTok Shop depending on the country | Mercado Libre (first indicator), Amazon BR and MX, Shopee depending on the country, Americanas | same as United States, plus: the country's lead time and customs (`recherche-par-marche.md` §4) |
Two more columns are read in each tool's help before use: the list of covered countries changes without notice. An "ESTIMÉ" cell becomes VÉRIFIÉ only when the tool's help page has been opened and the fact is there; an agency guide is not enough for a money decision.

## 3. Outside the EU and the United Kingdom: replacing the missing history
An ended ad is not visible: you know neither how many the advertiser cuts, nor what lived 3 weeks. You build the history yourself:
1. Day 0: for each advertiser kept, screenshot the list of their active ads with the "active since" date of each and the number of variants; note the day and time.
2. Day 14 (at least): same screenshot. An ad still there and already seen on day 0 has lived at least 14 days; a vanished ad was cut; a new ad is a relaunched creative.
3. Reading: at least 2 advertisers with an ad still alive on day 14 AND at least one new creative at one of them = the two windows of `veille-produit.md` §2 bis are filled without a paid tool. No ad alive: gate 1 stays ORANGE, never VERTE, until day 14 has passed.
4. Day 14 is scheduled at the top of the sheet (« reprise de la veille le <date> »); the agent does not launch a scheduled task itself.
Urgent case (short season): a single pass + 2 advertisers with "active since" over 30 days (date read on the ad) gives ORANGE, not VERTE, and the sheet writes the cost of waiting (day 14) in lost season days.

## 4. Country-specific reading traps
- A product successful in the United States with no advertiser yet in the United Kingdom or Germany is not "free": look for the reason (product rule, tax, electrical plug, language) before shouting opportunity. Reason found in 10 minutes in `recherche-par-marche.md` §3: legal gate ROUGE; otherwise ORANGE "window open, reason unknown".
- Country with two languages (Canada, Belgium, Switzerland): a local advertiser may use one page per language; count ONE advertiser, two pages.
- Advertiser targeting several countries with a single ad: the ad counts for the targeted country only if the country appears in its readable reach (EU, United Kingdom) or if the price and currency of its page are the country's (outside the EU).
- Price read in the country's currency, tax included or not depending on the country (United States, Canada: excluding sales tax; EU, United Kingdom, Australia: tax included): bring all prices in the table to the same basis before comparing.
- Local holidays: a search peak may be a national event (Thanksgiving, Singles Day, Ramadan, back to school); the same product sold outside the holiday does not have that curve.

## 5. When to stop
After 90 minutes without 3 advertisers, without a market price and without a curve, the sheet writes « porte 1 non mesurée : <ce qui manque> » and moves to another candidate (mode a); it does not prolong the monitoring. What was read goes into the spreadsheet with its date: next week's monitoring starts from a row, not from zero.
