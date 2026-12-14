# Merchant Center and feeds across several countries: step by step

Version 0.8.0, written on 2026-11-29. Load when a second country, a second currency or a second language enters the plan. Google's rules (countries, currencies, tax, duties) are in `marches-google.md` §1 to §3: here, the ORDER of actions and the checks. Google rule VÉRIFIÉE on 2026-11-29: a single shipping policy can cover several countries that have the same costs and options; one policy per country is possible, up to 20 policies per country (support.google.com/merchants/answer/7050921); moving an account from one country to several removes country-specific options (calculated carrier). What the Shopify "Google & YouTube" app and Shopify Markets do changes often: third-party guides disagree with each other (old ones: a single currency; recent ones: one feed per market), so ESTIMÉ (claimed by third-party guides, 2026-11-29): read the app's state on screen, never in this file. Re-verify on 2027-05-29.

## 1. Before adding a country (gate, everything must be yes)
1. The first country is running: no open disapproval or warning for 30 days, at least one test order and one real sale with the correct value (HYPOTHÈSE of method).
2. The owner knows how to handle, for the added country, the tax, the business status, the payment and the returns (`expert-ecom/references/marches-monde.md`, `legal-vente-fr.md` §8).
3. Delivery achievable within the displayed time and customs known (`recherche-par-marche.md` of the research skill).
4. The product page exists in the country's language and currency (one URL per country or per language: Google rejects a page that changes according to the visitor's location, `marches-google.md` §2 point 7).
5. Budget: one more country does not split an already too small test budget (`google-ads-petit-compte.md`). A single country per paid test.

## 2. Which architecture (tree, only one branch applies)
| Situation | Architecture | What changes in the feed |
|---|---|---|
| Same language, same currency, two countries (e.g. France and Belgium in euros) | one data source; shipping per country in the same currency | price including tax of the target country: if VAT rates differ, the feed price follows the price paid in THAT country |
| Same language, different currencies (United States, United Kingdom, Canada, Australia in English) | one data source per currency, or the price per country managed by the app; one feed label per country (country code) | price in the country's currency; shipping in the same currency; United States and Canada excluding sales tax, United Kingdom and Australia tax included |
| Two languages, one country (Canada English and French, Switzerland, Belgium) | one data source PER LANGUAGE | titles translated with the words of the customer in that language (not a literal translation); one page per language |
| Two domains for two markets | one Merchant Center account per domain (one account manages one domain at a time) | each account has its own verification, legal pages and identity |
If no row fits: question to the owner, never a guessed architecture.

## 3. Step by step (the owner's actions, with what they must see)
1. **Markets in the store**: country, currency, language and URL of each market; check that a visitor from a country does not get a change of language or price on the same URL. See: the country's page shows the country's price.
2. **Business information**: countries added in the countries tab of Merchant Center; the address and identity are those of the business record. See: the country is listed in the settings.
3. **Shipping**: one policy per country, in the country's currency; a single policy for several countries only if costs and options are identical. See: each country has a non-empty rate, in its currency.
4. **Returns**: return policy filled in for each country (deadline, fees, return cost) and accessible from the site. See: no more « retours manquants » alert.
5. **Tax**: United States and Canada: sales tax set in Merchant Center or the platform, feed price excluding tax; EU, United Kingdom, Australia, Switzerland: price including tax in the feed. See: the test cart total equals the feed price plus the expected tax.
6. **Data source**: one source per language or per currency (§2), with the country's feed label if needed. See: each offer carries the right country.
7. **Bundles and identifiers**: identical bundle: `multipack` if the country requires it (help 6324488, per-country rule to read); GTIN: UPC in North America, EAN elsewhere (`flux-produit.md` §4).
8. **Diagnostics per country**: the "diagnostics" tab filtered by country; each BLOQUANT fixed before the campaign (`controle_flux.py` on the export).
9. **Campaign**: the location of the Shopping or PMax campaign includes the country; an excluded country makes the product invisible; separate budget per country (`google-ads-petit-compte.md`).
10. **Test order per country**: one test order for each open market before the first euro; value, currency, tax and shipping seen in the measurement tool (`mesure-google.md`).

## 4. The multi-country consistency table (to fill in for each country and each product)
| Pays | Langue | Devise | Prix page | Prix paiement | Prix flux | Taxe affichée | Port | Délai annoncé | Retours |
|---|---|---|---|---|---|---|---|---|---|
A cell different from another in the same row = BLOQUANT (price, shipping cost, delivery time, returns), except the "tax" column, which follows the country's rule. Most frequent cause of discrepancy: a currency conversion module that rounds, or a market that keeps the old return policy.

## 5. Beginner mistakes, in order of severity
1. Price automatically converted by Google: the offer reads as that of a non-local advertiser and must follow the rules of the currency's country; it is rejected if the price does not match the payment.
2. Shipping currency different from the offer's (offers in US dollars, shipping in Australian dollars).
3. Market that redirects according to the visitor's address: Google sees a different page from the customer.
4. Same offer identifier in several countries without a feed label: duplicates or overwriting; old guides advise one identifier per country.
5. Title translated word for word: the word used by the country's customer is missing (`ecom-etude-cible/references/sources-avis-par-pays.md`).
6. Country added without its own returns or delivery time: store quality disapproval (`merchant-center.md` §6).
7. Campaign targeting a country whose shipping is not set: the product shows, delivery is impossible: complaints and suspension.

## 6. When to go back to one country
An added country that gives neither sales nor impressions after 30 days: remove the country from the campaign, keep the data source (nothing is lost) and write why in the record (competition, price, delivery time). Never a new account (`refus-suspensions.md` §5).
