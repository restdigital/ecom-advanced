# Product research market by market

Version 0.4.0, written on 2026-11-28. Load as soon as gate 1 or 2 touches a country: a "winning" product is winning in a country, not in the world. Full profile of each market (size, payments, law, taxes, business status): `expert-ecom/references/marches-monde.md` (written by another agent: referred to by name, nothing copied here). Market, currency, seller status and supplier origin are read in THE store's files; absent: question to the owner or options with consequences, never "France" or "China" by default.

## 1. Measuring demand in THE country
1. **Google Trends and Keyword Planner**: set on the country AND language (the same query changes volume from one country to another); record 12 months and 5 years for season.
2. **Local marketplaces** (best sellers, number of reviews, price): United States, United Kingdom, Germany, France, Italy, Spain, Canada, Australia, Netherlands, Poland, Sweden, Emirates, Saudi Arabia, Brazil, Mexico, Japan: the country's generalist marketplace (the country's Amazon if it exists; Allegro in Poland, bol in the Netherlands and Belgium, Otto and Zalando in Germany, Cdiscount in France, Trendyol in Turkey, Noon in the Gulf, Mercado Libre in Latin America, Rakuten in Japan: ESTIMÉ, shares not measured); they say what already sells and at what price, never whether a newcomer can win their share.
3. **Ad library** (Meta, TikTok) filtered to the country: local advertisers, run duration, language; a product with no local advertiser is an ambiguous signal (empty market: `niches-pieges.md` §2 trap 2).
4. **Country cart and price**: the plausible price is read on the country's marketplaces in local currency, taxes included or not depending on the country (§3); a price designed for France does not convert.
5. **Local competitors**: announced delivery, returns, guarantees, payment methods: the country's minimal trust offer (`marches-monde.md`).

## 2. Same product, different countries
- **Season**: inverted hemispheres (Australia, New Zealand, Brazil, Chile, South Africa); local holidays (Mother's Day in March in the United Kingdom, in May in the United States; Sinterklaas in the Netherlands; Ramadan and Eid in the Gulf; Thanksgiving in the United States; Singles Day in Asia); `saisonnalite.md` gives the method, not a universal calendar.
- **Market size**: United States (first Western online sales market, several times the size of Western Europe, ESTIMÉ), European Union (27 distinct markets: language, law, taxes, payments), United Kingdom (mature market, strong mobile conversion, ESTIMÉ), Canada (two languages, close to the United States), Australia and New Zealand (narrow markets, distant delivery, GST), Switzerland (high purchasing power, three languages), Gulf (cash on delivery, religious seasons), Latin America (local payments, heavy customs). Exact size figures: INCONNU until `marches-monde.md` is read.
- **Returns**: a market with a high return rate (Germany for fashion, ESTIMÉ) changes gate 2; the right of withdrawal is 14 days in the EU, 14 days in the United Kingdom (ESTIMÉ) and does not exist by law in most US states (the seller decides, but platforms and cards expect a clear policy).
- **Product preferences**: sizes, plugs, units, standards, colours and uses vary (e.g. fashion: American, European and British sizes): a product sheet is checked country by country.

## 3. Product regulation by market ("legal" gate of `grille-produit.md`)
| Market | General regime | Points that get a product rejected |
|---|---|---|
| European Union | CE depending on product; GPSR (responsible person established in the EU, labelling, documentation); EPR packaging, electronics, textile by country; cosmetic: responsible person and CPNP | without an importer or representative established in the EU: INCONNU to settle; toy, PPE, electrical, cosmetic: documents before the first shipment |
| Germany, Austria | EU common base; Germany: LUCID (packaging), ElektroG (electrical), BattG (batteries), Impressum; Austria: its own packaging take-back system, FAGG for withdrawal (`expert-ecom/references/marches-monde.md` § 8.2 and § 8.2 bis) | packaging register missing from the first parcel (Germany); health advertising (HWG); VAT 19% (DE) against 20% (AT), Meta country fees and 5% Google surcharge in Austria, counted by `porte2.py` on the `pays` key |
| United Kingdom | UKCA or CE accepted depending on case; British GPSR (own rules); cosmetic SCPN | marking to check per product (ESTIMÉ) |
| United States | CPSC (consumer products, children: CPSIA, conformity certificates); FDA (cosmetic, food, devices); FCC (radio); Prop 65 in California | children's product without testing; health claim; lithium battery |
| Canada | Consumer product safety law; Health Canada; bilingual labelling | labels in English and French; cosmetic: notification |
| Australia | Australian Consumer Law; mandatory standards (e.g. baby products); TGA (therapeutic goods) | advertising and sale of unregistered therapeutic product |
| New Zealand | Fair Trading Act; product safety standards | to read per product |
| Switzerland | rules close to EU, Swiss representative depending on product (ESTIMÉ) | to read per product |
| Gulf | own conformity marks (e.g. G-Mark, SASO) depending on product (ESTIMÉ) | product restrictions; content |
| Latin America | own approval in Brazil (ANATEL for radios) and elsewhere (ESTIMÉ) | import subject to licence for some products |
This table only serves as an alert map: each ESTIMÉE cell is reopened on the country's official source before the decision; `expert-ecom/references/reglementation-par-type.md` gives the regime by product type.

## 4. Duties, taxes and customs on arrival (used by `scripts/porte2.py`, key `marche`)
- **European Union**: end of the 150 € exemption; flat duty of 3 € per item (per goods category in a parcel), temporary until 1 July 2028, in force since 1 July 2026 (ESTIMÉ: European Commission, Regulation (EU) 2026/382, search excerpts, page not reopened); import VAT or IOSS for a consignment of 150 € or less; 150 € threshold and handling fee per category: exist in the `porte2.py` model for `marche = "UE"` only.
- **United States**: 800 $ "de minimis" exemption suspended indefinitely, all shipping modes, by the executive order of 20/02/2026 and CBP rules of 24/06/2026; informal entry and bond for postal (ESTIMÉ: Federal Register, search excerpts, postal dates discordant between sources); customs duties by tariff code and country of origin, additional duties possible; sales tax by state (economic nexus: revenue or transaction threshold per state).
- **United Kingdom**: 135 £ exemption to be removed by March 2029 at the latest, brought forward to October 2028 according to the press; administrative fee planned, amount INCONNU; British VAT on goods of 135 £ or less collected by the seller (ESTIMÉ).
- **Australia**: GST of 10% on goods of 1,000 AUD or less sold by a non-resident exceeding 75,000 AUD of Australian revenue (ESTIMÉ: ATO, search excerpts); **New Zealand**: registration threshold of 60,000 NZD, value cap to confirm (INCONNU).
- **Canada**: GST, HST and provincial tax by province; non-resident seller rules: INCONNU, to read on the Revenue Agency site.
- **Switzerland**: Swiss VAT due by a foreign distance seller exceeding 100,000 CHF of small consignments (ESTIMÉ: federal administration, excerpts); one source speaks of a removed threshold, unconfirmed.
- **Gulf, Latin America, Asia**: duties and VAT or equivalent specific to each country, INCONNU; do not quantify without a freight forwarder quote.
- For any market outside the EU, `porte2.py` does not calculate the customs regime: enter `droits_colis`, `taux_tva_vente_pct` and `tva_flux` according to the country, with dated source; otherwise alert "marché non écrit".
- Every market: `porte2.py` counts the ad network's country fees (Meta by default, `"canal": "google"` for Google) read on `pays` in the dated table of `expert-ecom/scripts/pnl.py` (Austria 5%, France, Italy, Spain 3%, United Kingdom 2% on Meta as of 28/11/2026); `frais_pays_pct` written by hand replaces them (multi-country targeting: spend-weighted average). Payment: `mix_paiement` when PayPal, invoice or instalments weigh heavily (Germany, Austria, Netherlands, Nordic countries); an unknown key is rejected.
- Capital company (Ltd, GmbH, LLC, SAS): `cotisations_pct` at 0 labelled; the output says "marge lue AVANT impôt sur le bénéfice"; tax is counted in the month's `pnl.py` (`impot_profit_pct`).

## 5. Supplier and delivery by market
- A supplier in the country or zone (EU for Europe, United States for North America, United Kingdom for the United Kingdom) avoids customs and shortens delivery time; a distant supplier costs weeks and duties (§4); the choice = quantified consequence, presented to the owner.
- Expected delivery time: 2 to 5 working days is the norm in the United States, United Kingdom and Germany (ESTIMÉ); 2 to 4 weeks is accepted mainly for a new or cheap product with tracking; said frankly in the offer.
- Local carriers and pickup points by country; cash on delivery in the Gulf, Poland and Central Europe (ESTIMÉ): refusal-on-delivery rate to plan in the margin (HYPOTHÈSE).
- Returns: local address or not; international return cost often higher than the value of a cheap product: "refund without return" policy to quantify (`sop-decisions.md`).

## 6. Which country first
Criteria written before the choice: (1) the owner knows how to manage payment, taxes and business status of the country (`marches-monde.md`); (2) mastered language or reliable translation; (3) CPM and cart compatible with maximum CPA (`ecom-ads/references/marches-pub.md` §2); (4) supplier and delivery time sustainable; (5) product authorised and compliant; (6) local competition measured. A single country for the first test; add a second country only when the first runs. A country ranking given by a training course = data, never a decision (`marche-pays.md` of the base).

## 7. Still INCONNU (as of 2026-11-28)
Real search volumes by country for a given product; return rates by country and category; customs rules of Canada, New Zealand, the Gulf, Latin America, Asia; mandatory markings by product outside the EU; re-verify: EU every quarter, United States every month while the exemption suspension evolves, United Kingdom at each Treasury announcement (to be recorded in `expert-ecom/references/regles-datees.md` by its owner).
