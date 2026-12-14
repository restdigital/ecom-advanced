# Advertising by market (all online selling countries)

Version 0.19.0, written on 2026-11-28. Load as soon as the plan touches a country, a currency or a platform whose rule changes by country. Full market profile (size, payments, law, taxes, business status): `expert-ecom/references/marches-monde.md` (written by another agent: refer to it by file name, never copy it here). This file only holds what changes FOR ADVERTISING.

## 1. The market is read, not assumed
- Target market(s), currency, language, seller status and billing country of the ad account: read in DECISIONS.md, OFFRE.md, STATE.md and `administratif/` of THE store. None of these points has a default value in this skill.
- A missing point: one short question to the owner, or the options with their consequence (e.g. "deliver in the United States: highest CPM in table §2, sales tax to handle, no Meta fees; deliver in the United Kingdom: 2% Meta and Google fees, UK VAT to plan for"). Never write "France" or "franchise" to fill a gap.
- A multi-country plan: one ad set or campaign per country or per language (CPM, VAT, fees and creative differ); the `plan_test.py` script is run once per country, with `pays`, `tva_pub_pct`, `devise`.

## 2. Indicative CPM by country (Meta, e-commerce)
Source: Lebesgue, "Facebook Ads CPM by Country", e-commerce benchmark 2026, page dated 27/07/2026, opened on 28/11/2026 (VÉRIFIÉ, secondary source; method, sample and calculation period not published: ESTIMÉ for any calculation use). Values in USD per 1,000 impressions.
| Level | Countries (CPM) |
|---|---|
| Very high | United States 16.08; Qatar 12.67; Saudi Arabia 12.01 |
| High | United Kingdom 11.81; Australia 11.63; Canada 11.47; Emirates 10.00 |
| Medium-high | Germany 9.05; New Zealand 9.01; Denmark 8.74; Austria 8.63; Netherlands 8.58; Switzerland 8.40; Ireland 8.26; Sweden 8.12; Belgium 7.96; Finland 7.72; Norway 7.31 |
| Medium | France 6.95; Spain 6.65; Italy 6.06; Portugal 6.02; Japan 6.73; Singapore 7.21; Poland 5.55; Czechia 5.70 |
| Low | Mexico 3.92; Brazil 2.63; Chile 2.44; Colombia 2.00; India 1.36 |
- Another dataset (Superads, 13-month rolling window, opened through an excerpt) gives France at 8.06 for a world average of 20.59: the two sources cannot be compared (different measure and period). Conclusion: the order of countries is stable, the absolute value is a range. Write "CPM X to Y, ESTIMÉ" and enter `cpm` in three cases in the script; replace with the account's CPM from the first test.
- A high CPM is not a bad market: basket, margin and conversion decide (maximum CPA, `seuils-economie.md`). A low CPM with a low basket and very widespread cash on delivery (Gulf, Latin America) often gives a harsher real CPA: the effective delivery rate enters the calculation (ESTIMÉ).
- Season: November and December x 1.3 (script rule), Black Friday - Cyber Monday week x 1.66; outside the holidays, local peaks (§8) also count.

## 3. Fees and taxes the platform adds depending on the country
- **Meta, location fees**: announced on 10/03/2026, in force on 01/07/2026: United Kingdom 2%, France 3%, Italy 3%, Spain 3%, Austria 5%, Turkey 5% (ESTIMÉ: matching specialized press via search excerpts, Meta help page not opened). Computed by the country of the audience, not of the seller; VAT applies on the total. Not listed: 0 as of 28/11/2026; recheck every quarter (the script's `FRAIS_PAYS` table).
- **Google Ads, surcharges** (VÉRIFIÉ, support.google.com/google-ads/answer/9750227, opened on 28/11/2026): France 2% then 3% on 01/01/2027; Italy 2.5% then 3% on 01/01/2027; Spain 3%; Austria 5%; United Kingdom 2%; Turkey 4.5% then 2.25% on 01/01/2027; Canada and India: no more surcharge (Canada: removed since 01/07/2025, repeal of the tax confirmed on 26/03/2026). Billed on impressions or clicks served in the country, whatever the seller's country.
- **VAT or tax on advertising**: billed according to the billing country of the ad account and the seller's status; it becomes a cost for a non-VAT-registered seller, and is reclaimed or reverse-charged for a registered seller (exact rule: `expert-ecom/references/marches-monde.md` and the accountant). Enter `tva_pub_pct`: the script no longer has a safe default and counts 20% with a warning when it is absent.
- **Currency**: the ad account has a currency; it cannot be changed after creation (operator's HYPOTHÈSE: verify in the platform's help); a USD account delivering in Europe exposes the seller to exchange risk. Enter `devise` in the plan.

## 4. Advertising rules by market (open on the official source before use; everything ESTIMÉ here = operator knowledge not reopened that day)
| Market | What governs advertising | Specific traps |
|---|---|---|
| United States | FTC Act, Endorsement Guides (disclosure of a material connection: readable #ad), FTC rule on fake reviews and testimonials (in force since Oct. 2024); state laws on automatic renewal; FDA and FTC for health claims; TCPA for SMS | "made in USA": strict rule; before/after requires evidence; prices shown without sales tax (normal); Prop 65 in California |
| United Kingdom | CAP and BCAP codes enforced by the ASA; DMCC Act 2024 (commercial practices, fake reviews, prices, fines proportional to turnover); HFSS food ads regulated | prices shown including VAT; "free" and comparisons watched; health claims: authorized list |
| European Union | Unfair Commercial Practices Directive and its annex of always-banned practices; Omnibus directive: struck-through price = lowest price of the previous 30 days (ESTIMÉ, to open); nutrition and health claims regulation; cosmetics rules | each country adds its layer: Germany (UWG, unfair competition; paid warnings between competitors, ESTIMÉ), France (L121-1 and following, present in `conformite-pub.md`), Italy, Spain, Netherlands (ACM) |
| Canada | Competition Act (prices, misleading representations, displayed prices); Quebec: Charter of the French Language, advertising aimed at children under 13 banned (ESTIMÉ) | bilingualism in Quebec; prices in CAD shown excluding taxes depending on the province |
| Australia | Australian Consumer Law (ACCC); therapeutic goods: very strict TGA rules on advertising | health or weight-loss claims: high risk; statutory guarantees cannot be excluded |
| New Zealand | Fair Trading Act; Advertising Standards Authority | prices including tax; verifiable claims |
| Switzerland | Unfair Competition Act; price indication ordinance | prices including tax in CHF; three national languages |
| Gulf (Emirates, Saudi Arabia, Qatar, Kuwait) | Licenses or permits for creators and influencer advertising (Emirates: creator advertising permit; Saudi Arabia: creator license; ESTIMÉ, to open); content subject to cultural and religious norms | banned or restricted products per country; cash on delivery very common; Ramadan season |
| Latin America (Brazil, Mexico, Chile, Colombia) | Brazil: consumer code, 7-day right of withdrawal, CONAR self-regulation; Mexico: PROFECO (ESTIMÉ) | local payment (Pix, boleto, OXXO), slow delivery and heavy customs for international shipping, volatile currencies |
Agent rule: for a country absent from the table (Japan, Korea, India, Turkey, South Africa, Southeast Asia...), write "rules not read: INCONNU" and do not deliver ads before reading the country's official source.

## 5. Sensitive categories: what changes from one country to another
| Category | United States | EU and United Kingdom | Australia, Canada | Gulf |
|---|---|---|---|---|
| Supplements, weight loss, health | health claims: FDA and FTC; Meta and TikTok restrict | lists of authorized claims (EU: regulation 1924/2006, ESTIMÉ); United Kingdom: ASA | TGA (AU) very strict; Health Canada | often banned or licensed |
| Cosmetics | treatment claims = regulated product (FDA, ESTIMÉ) | responsible person and notification (EU: CPNP; UK: SCPN) | own rules | registration per country |
| Alcohol, vape, tobacco, CBD | permits by state; platforms: banned or limited | EU: tightly regulated; CBD: varies by country | strong restrictions | generally banned |
| Children and babies | COPPA, CPSC | toy and childcare standards, GPSR | own rules; Quebec: ads to under-13s banned | import checks |
| Weapons and accessories | banned in ads on Meta and TikTok | banned | banned | banned |
| Adult products, gambling, crypto | restricted or banned; licenses | restricted; national licenses | restricted | banned |
Meta's special categories (credit, employment, housing, social issues) limit targeting in the United States, Canada and other countries (ESTIMÉ): a product store normally does not fall into them. An ad rejected in one country may pass in another: never work around it with a new account (`comptes-blocages.md`).

## 6. TikTok and TikTok Shop by country
- **TikTok Shop**: TikTok announcement of 28/05/2026 (newsroom, opened through an excerpt: ESTIMÉ): Austria, Belgium, the Netherlands and Poland join on 15/06/2026 France, Germany, Ireland, Italy, Spain and the United Kingdom, i.e. 10 European countries, with a seller account for "Sell across Europe" (ESTIMÉ). Other markets according to blogs that contradict each other: United States, Southeast Asia (Indonesia, Malaysia, Philippines, Singapore, Thailand, Vietnam); Japan, Mexico, Brazil: affiliate program or shop, INCONNU; Canada and Australia: INCONNU (not confirmed). The list moves: open the country's official seller page before any plan, and date it.
- **Seller conditions** (local or cross-border entity, documents, warehouse, VAT): specific to each country, INCONNU until the country's seller page is read; a business status that does not exist in the country can block registration.
- **Ads**: GMV Max is the only TikTok Shop ad type since July 2025 (VÉRIFIÉ, `organique.md` §8); the rest of the TikTok plan (outside the shop) applies in every country where the app is available. Content, category and ad disclosure rules: those of the delivery country.
- **Spark Ads and creators**: contracts and rights: law of the creator's country; "Publicité" (advertising) disclosure according to the country (ASA, FTC, DGCCRF...).

## 7. Creative and page by market
- The country's language, not a literal translation: the target study is done in the language of the reviews (`ecom-etude-cible/references/sources-avis-par-pays.md`); hooks written in the country's register (tu, vous, Sie, du, tu/usted); humor, units (cm versus inches, kg versus lb, °C versus °F), date format, currency and symbol.
- Price: North America, price without sales tax; EU, United Kingdom, Australia, New Zealand, Switzerland, Gulf: price including all taxes. The ad price is that of the page and in the page's currency.
- Shipping: announce a realistic delay to THE country (customs, local carrier); a 3 to 4 week delay suits poorly a market used to 2 days (United States, United Kingdom, Germany): say it frankly or change supplier; the delivery agreement is not a creative argument.
- Payment: show on the page the country's methods (`expert-ecom/references/marches-monde.md`); in Poland, the Netherlands, Switzerland or Germany, a checkout without BLIK, iDEAL, Twint or invoice/Klarna loses orders (ESTIMÉ).
- Creators and UGC: a creator from the country, with their own voice; a product shot by a single actor for ten markets wears out in each of them.

## 8. Season and calendar by market (dates to recompute every year)
- Common: Black Friday and Cyber Monday (end of November); Christmas; Valentine's Day (14/02); regulated sales in some countries (France: legal calendar; Germany: no more state sales; United Kingdom: Boxing Day, 26/12; Australia: Boxing Day and Click Frenzy; China and Asia: Singles Day, 11/11).
- Mother's Day: United States, Canada, Australia, Netherlands: May; United Kingdom and Ireland: March; France: end of May or June; Father's Day: June in most; Australia: September; Netherlands: Sinterklaas on 5/12; Nordic countries: Lucia on 13/12 (ESTIMÉ, dates to check against the country's calendar).
- Southern hemisphere (Australia, New Zealand, Brazil, Chile, South Africa): reversed seasons; a winter product sells in June-August; Christmas falls in summer.
- Ramadan and Eid (Gulf): period of heavy buying and high CPM; Ramadan 2027 starts around 8 February 2027 (ESTIMÉ, astronomical calculation, to confirm with an official calendar).
- Ad season = CPM: multiply by the country's measured coefficient as soon as you have an account; without a measurement, `coef_saison` written with its source.

## 9. What does not change from one country to another
Economics before creative, one test at a time, cut and keep rules written beforehand, the hook that gets the views and the offer that makes the sales, nothing fake, only the owner launches and pays. The `plan_test.py` script applies to any country, with its inputs (`pays`, `tva_pub_pct`, `devise`).

## 10. Still INCONNU (as of 2026-11-28)
Real CPMs per country for a given product (no account); exact list and conditions of TikTok Shop outside Europe; advertising rules of Japan, Korea, India, Southeast Asia, Africa; fee schedules of Gulf creator permits; recheck: Meta and TikTok 2027-02-28 (TikTok Shop) then 2027-05-28; location fees every quarter; Google surcharges every 1 January. To be recorded in `expert-ecom/references/regles-datees.md` by the agent who owns it.
