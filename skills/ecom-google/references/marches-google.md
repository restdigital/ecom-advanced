# Google and Merchant Center by market

Version 0.6.0, written on 2026-11-28. Load as soon as the plan touches a country, currency, tax or several markets. Profile of each market (taxes, law, payments, business status): `expert-ecom/references/marches-monde.md` (written by another agent: referred to by name, nothing copied here). Here: what changes FOR GOOGLE. Market, currency, language, status: read in THE store's files; absent = question to the owner or options with their consequences, never a default.

## 1. Countries, currencies, languages (VÉRIFIÉ, support.google.com/merchants/answer/160637, opened on 28/11/2026)
- Target countries for Shopping and free listings (currency; † = Shopping tab): Australia† AUD, Austria† EUR, Belgium† EUR, Brazil† BRL, Canada† CAD, Chile† CLP, Colombia† COP, Denmark† DKK, Emirates† AED, Spain† EUR, United States† USD, Finland† EUR, France† EUR (mainland only, not overseas territories), Germany† EUR, Greece† EUR, Hong Kong† HKD, Hungary† HUF, India† INR, Indonesia† IDR, Ireland† EUR, Israel† ILS, Italy† EUR, Japan† JPY, Malaysia† MYR, Mexico† MXN, Norway† NOK, New Zealand† NZD, Netherlands† EUR, Philippines† PHP, Poland† PLN, Portugal† EUR, United Kingdom† GBP, Romania† RON, Saudi Arabia† SAR, Singapore† SGD, Slovakia† EUR, South Africa† ZAR, South Korea† KRW (business registration number required on the account), Sweden† SEK, Switzerland† CHF, Taiwan† TWD, Thailand† THB, Czechia† CZK, Turkey† TRY, Vietnam† VND; without Shopping tab: Bahrain, Kuwait, Oman, Egypt, Jordan, Nigeria, Kenya and others.
- Languages: Arabic, Brazilian Portuguese, Chinese, Czech, Danish, Dutch, English, Finnish, French, German, Hebrew, Hindi, Hungarian, Indonesian, Italian, Japanese, Korean, Greek, Norwegian, Polish, Portuguese, Romanian, Russian, Slovak, Spanish, Swedish, Thai, Turkish, Ukrainian, Vietnamese. Any supported language can target any supported country.
- Russia cannot be targeted (Google pause, page read on 28/11/2026). A country absent from the list: "not supported, INCONNU"; do not promise delivery.

## 2. Selling in several countries (step by step in `flux-multi-pays.md`; VÉRIFIÉ, support.google.com/merchants/answer/15404838, opened on 28/11/2026)
1. Two methods: (a) countries added in Merchant Center (Business information > Countries, or the "Countries" setting of each data source); (b) `shipping` attribute per product in the feed (country and cost); if the account already has shipping services per country, the country code alone is enough.
2. Countries sharing a language: a single data source (English for United States, United Kingdom, English Canada, Australia...); one more language = one more data source (translated feed).
3. **One shipping service per country**, whose currency matches that of the offers (offers in USD: shipping in USD, not AUD).
4. **Price**: in the target country's currency, or automatic conversion if not possible; a converted offer signals a non-local advertiser and must follow the rules of the country of the chosen currency. Feed price = page and checkout price.
5. **Tax**: only VAT-type taxes (VAT, IVA, TVA, MWST, GST) and sales tax count; follow the country's display mode (Germany displays tax included, Canada tax excluded; Australia displays "+tax" when not included). Another country's rate: the rate of the home country or target country, provided the price equals that of checkout on the site.
6. **Duties and customs**: separate from tax; in the `shipping` attribute, or added to the price (in which case the offer only holds for that country); a duty paid by the buyer must appear at checkout, not necessarily in the feed.
7. **Landing pages**: they change neither language nor currency according to the visitor's location (a badly set Shopify Markets can cause a rejection: one URL per country or language). Each country has its Shopping rules: read them before listing.
8. **Campaigns**: a data source creates no ad; a Shopping or Performance Max campaign whose location includes each added country is needed (excluded country = invisible product); `shoppingAdsExcludedCountries` excludes a country from a product for ads; free listings cannot be excluded.

## 3. What changes country by country for a store
| Market | Price and tax in the feed | To plan on the Google side |
|---|---|---|
| United States | price excluding sales tax; tax set in Merchant Center or the platform (ESTIMÉ) | identifiers: UPC (GTIN-12); shipping by state; online return policy mandatory for offers (ESTIMÉ, to verify in help); Prop 65 (warning on the page) |
| Canada | price excluding tax; taxes by province | English and French: two data sources if both languages; shipping in CAD |
| United Kingdom | price including tax (UK VAT included) | Google surcharge of 2% (§4); UKCA; shipping GBP; own withdrawal rule |
| European Union (euro zone) | price including tax of the target country; VAT: delivery country rate for a seller under the OSS scheme | one data source per language; Google surcharge: France, Italy, Spain, Austria (§4); GPSR; legal notices by country |
| Germany | price including tax; base price (per kilo, litre, metre) required for certain categories (ESTIMÉ) | full legal pages (notices, withdrawal) in German; packaging and recycling (register); unfair competition: cautious titles |
| Switzerland | price including tax in CHF | shipping in CHF; import duties and VAT borne by the recipient (ESTIMÉ) |
| Australia, New Zealand | price GST included ("+tax" display otherwise) | feed in AUD or NZD; shipping in currency; therapeutic products: frequent rejection |
| Nordic countries, Poland, Netherlands, Belgium | price including tax in the currency (DKK, SEK, NOK, PLN: local currencies) | local language advised; local payment on the page (BLIK, iDEAL, Bancontact) |
| Gulf (Emirates, Saudi Arabia) | price including tax, local currency (AED, SAR) | Arabic and English; cash on delivery common; product restrictions; Kuwait, Bahrain, Oman without Shopping tab |
| Latin America (Brazil, Mexico, Chile, Colombia) | complex taxes (Brazil); local currency | Portuguese or Spanish; slow cross-border shipping, heavy duties; local payment |
| Asia (Japan, Korea, Singapore, Hong Kong, Taiwan, India...) | local currency | Korea: registration number required; Japanese: feed entirely in Japanese |
Every ESTIMÉ in this table is checked in the country's Merchant Center help before being applied; an unverified point is called "to read in the country's help".

## 4. Google surcharges by country (VÉRIFIÉ, support.google.com/google-ads/answer/9750227, opened on 28/11/2026)
- France 2% then 3% on 01/01/2027; Italy 2.5% then 3% on 01/01/2027; Spain 3%; Austria 5%; United Kingdom 2%; Turkey 4.5% then 2.25% on 01/01/2027; Canada: removed (since 01/07/2025); India: removed (01/09/2024).
- Billed according to impressions or clicks served in the country, whatever the seller's country; added at month end; VAT or tax is added on top; not refunded if the impression matches targeting; to avoid it, exclude the country in location. To enter in the plan's maximum CPA (surcharge = extra cost per click).

## 5. Performance Max, Shopping and search by country
- A test budget judged per country: a small budget spread over 4 countries judges nothing (`google-ads-petit-compte.md`). First country = the one where the owner has verified payment, delivery and taxes.
- Search words in the country's language, taken from reviews and the country's target study (`ecom-etude-cible/references/sources-avis-par-pays.md`); a literal translation of a title does not reuse the customer's word.
- Costs: real CPC and CPA by country unknown before any account (INCONNU); high purchasing power countries have higher bids (operator HYPOTHÈSE); enter a range and date it.
- Bidding and measurement: conversion value is in the account currency; a multi-currency account is read by country.
- Exclusions: exclude countries where delivery is not ensured (otherwise the product is promised without possibility of delivery: rejection and complaints).

## 6. Feed: attributes that change by country
- Clothing: `age_group`, `gender`, `color`, `size` mandatory in most target countries (United States, United Kingdom, France, Germany, Brazil, Japan and others, ESTIMÉ); `controle_flux.py` checks them.
- Identifiers: GTIN (UPC in North America, EAN in Europe); `identifier_exists` only for a product without a real GTIN; brand mandatory; MPN.
- Title and description in the page's language; feed language = page language.
- Energy, size, material, unit base price: required in certain countries and categories (ESTIMÉ; EU: energy label depending on product).
- Returns and shipping: filled in Merchant Center for each country; legal sheet accessible from the site (contact, returns, refunds).

## 7. Rejections and suspensions: what varies
Restricted products policy by country (alcohol, tobacco, health, adult products, weapons, counterfeits, dangerous products), the country's legal pages, payment and price compliance: see `refus-suspensions.md`. A product accepted in one country may be rejected in another: exclude that country for that product rather than removing it from the feed. Never a new account to get around a suspension.

## 8. Still INCONNU (as of 2026-11-28)
Real CPC and CPA by country; mandatory return policy by country (to read in help); Shopping conditions of each country outside the opened list; exact VAT rule on Google Ads spend according to account billing country (accountant or `marches-monde.md`); re-verify the country list every quarter and surcharges every 1 January (to be recorded in `expert-ecom/references/regles-datees.md` by its owner).
