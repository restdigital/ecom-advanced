Version 0.7.0, 2026-11-28. Load as soon as the offer is made for a market the project names or does not name: `calendrier-offres.md` (French commercial calendar), `garantie-livraison.md` and `construire-offre.md` §6 (French law) hold only for France. Market, currency, tax status, supplier origin: read in the project (`strategie/`, DECISIONS.md, `administratif/`), never "France" or "micro-enterprise" by default; nothing written: ask the question or present the options with their consequence on margin (§1). General atlas: `expert-ecom/references/marches-monde.md` (written by another agent; absent: say so). Labels: VÉRIFIÉ only for a page opened that day; otherwise ESTIMÉ or HYPOTHÈSE; INCONNU when nothing is found.

# The offer by market

## 1. Market parameters to write in OFFRE.md (section 3, JSON block) before any calculation
| Block key | Meaning | If absent |
|---|---|---|
| `marche` | sales country or zone | ask; the script alerts |
| `devise` | sales currency and currency of the block amounts | ask; the script alerts |
| `tva_pire_cas_pct` (or `taux_tva_vente_pct`, key of pnl.py) | VAT, GST or sales tax rate to remove from price if the store is liable | the script takes 20% as example fallback, flagged: replace it |
| `statut_tva` | `franchise`, `assujetti` or `taxe_en_sus` (price excluding tax, sales tax added at checkout: United States, Canada) according to status read in `administratif/`; same vocabulary as `expert-ecom/scripts/pnl.py` | question to the owner |
| `origine` | `hors_UE` or `importe` (worst case); supplier in the sales zone: `UE`, `domestique`, `meme_zone` or `local` (no flow duties or VAT) | `hors_UE` stated as worst case |
| `seuil_forfait_douane` | parcel value beyond which the market's flat rate or exemption no longer holds | 150 (example value): replace it |
| `tva_import_tranchee` | written decision on import-flow VAT; `non_applicable` if no taxed import | worst-case VAT column |
No value is a decision until a project file carries it; "pack default" next to an unsourced figure.

## 2. Price, currency and tax: what the price contains by market
| Market | Does the displayed price include tax? | Consequence on margin | Pricing habit (ESTIMÉ, operator HYPOTHÈSE) |
|---|---|---|---|
| United States | no: sales tax is added at checkout; the store collects only in states where it has a "nexus" (most frequent economic threshold: 100,000 $ in sales, or 200 transactions depending on state; California, New York, Texas: 500,000 $; Alabama and Mississippi: 250,000 $; 2026 search excerpt not opened, ESTIMÉ) | margin is calculated on the displayed price; tax is collected for the state, not revenue | prices ending .99 or .95; round tiers as gift |
| Canada | no (GST, HST, PST, QST depending on province) | same; GST registration threshold of 30,000 CAD of Canadian sales (ESTIMÉ) | .99 |
| United Kingdom | yes (VAT 20%); a foreign store selling consignments of 135 £ or less collects British VAT at checkout (regime in place since 2021, ESTIMÉ) | remove VAT from price if the store is liable | .99 or .95 |
| EU | yes (VAT of the delivery country, 17% to 27%); one-stop shop (OSS and IOSS) for consignments of 150 € or less | remove delivery-country VAT, rate differs by country: one grid per country; threshold of 10,000 € of cross-border EU sales before applying the customer's country VAT (ESTIMÉ) | France .90 or .99; Germany .95 or .99; common psychological prices |
| Switzerland | yes (VAT 8.1%: ESTIMÉ); threshold of 100,000 CHF (VÉRIFIÉ, estv.admin.ch, 28/11/2026) | same | rounded prices, often .00 or .90 |
| Australia, New Zealand | yes (GST 10% and 15%: ESTIMÉ); foreign seller registered from 75,000 AUD over 12 months (ATO excerpt not opened, ESTIMÉ) | same | .95 or .99 |
| Gulf | yes (VAT 5% and 15%: ESTIMÉ) | same; price in local currency (AED, SAR) or dollars | round prices; strong promotions on fixed dates |
| Latin America | yes, with heavy import taxes in Brazil (INCONNU for detail) | duties on delivery break margin or conversion: landed-cost quote | payment in N interest-free instalments displayed |
Calculation rules: (1) always compare two lines, the price including all taxes and the price excluding tax; (2) the amount collected is read after removing tax for a liable store, without removal for a franchise (the script does this with `tva_vente_pct`); (3) a price in foreign currency carries a dated exchange rate and an exchange margin (ESTIMÉ: 1 to 3% conversion fees at the provider, to read in the store); (4) a single price converted "at the day's rate" varies: set local prices per market, never an unread automatic conversion.

## 3. Delivery cost, duties and customs by market (the "transport" and "duties" lines of the JSON block)
| Market | What changes | Label |
|---|---|---|
| United States | duty exemption on small parcels removed: suspension of the "de minimis" exemption (800 $) for non-postal consignments by decision of 24 June 2026, for postal consignments from 24 July 2026; customs duties of the tariff in force paid at import (subject to rapid change); landed quote, store or carrier declaring | ESTIMÉ (Federal Register and law firm excerpts, not opened); re-verify before each offer |
| European Union | flat duty of 3 € per distinct item (per tariff code) for parcels of 150 € or less, from 1 July 2026 to 1 July 2028, paid by the seller or importer; VAT via IOSS or on delivery; above 150 €: normal duties | VÉRIFIÉ (commission.europa.eu, 28/11/2026) for the flat duty; France announces a separate handling fee per parcel: INCONNU here, line to reopen |
| United Kingdom | 135 £ duty exemption being removed (announced 13/07/2026, effective date INCONNUE: the page does not give it); VAT already applies to all values | VÉRIFIÉ (gov.uk) for the announcement |
| Canada | exemption limited to consignments of 20 CAD or less; above, import duties and taxes (ESTIMÉ) | ESTIMÉ |
| Australia | GST collected by the store for consignments of 1,000 AUD or less; above, collected at the border | ESTIMÉ (ATO excerpt not opened) |
| Switzerland | small consignments exempt as long as the store is not liable; beyond the threshold, every consignment carries Swiss VAT | VÉRIFIÉ (estv.admin.ch) for the threshold |
| Gulf, Latin America | exemption thresholds and duties specific to each country | INCONNU: carrier quote mandatory |
Free shipping above a threshold is calculated in currency and per market: threshold = above that market's average cart (`garantie-livraison.md` §3, which follows the same method); the value of this threshold is never copied from one market to another (United States: thresholds often 50 to 100 $, Europe: 50 to 100 €, operator HYPOTHÈSE to test).
Delivery mode abroad: DDP (store pays duties and taxes, "all included" price to the customer) or DDU (customer pays on delivery: parcel refusal and bad rating frequent, operator HYPOTHÈSE); the offer writes which one and the cost of both.

## 4. Payment methods and cost (line `paiement_pct` and `paiement_fixe`)
Each method has its own cost: cards, PayPal, instalments (Klarna, Afterpay, Affirm), iDEAL, Bancontact, BLIK, TWINT, Pix, cash on delivery. Values: read in the provider's dashboard for THIS country (never an average from another country); without reading, HYPOTHÈSE with the ±1 point spread in the script's sensitivities. Instalments often cost more than card (operator HYPOTHÈSE: 3 to 6% of cart) but raise the cart; costed as a mechanic. Cash on delivery: add carrier fees, refusal rate (operator HYPOTHÈSE 15 to 30% depending on market) and parcel return into the cost per real order. Methods per market: `ecom-page-produit/references/marches.md` §4.

## 5. Guarantee, returns and withdrawal: the promise according to country law
| Market | Minimum right the offer cannot remove | Consequence on the offer |
|---|---|---|
| EU | 14 days of withdrawal for distance selling (extended to 12 months if information is missing), 2-year legal guarantee of conformity, online withdrawal button since 19 June 2026 (VÉRIFIÉ, secondary source: hlc.com) | a commercial guarantee adds, does not replace; return costs: the consumer may bear them if informed; personalised product excluded |
| United Kingdom | 14 days to cancel (Consumer Contracts Regulations); Consumer Rights Act rights on quality | same |
| United States | no federal right of withdrawal; the return policy is a commercial promise to keep, published; written warranty subject to the Magnuson-Moss Act | "satisfaction or money back" is an offer choice, hence a cost to quantify; its absence reduces conversion (operator HYPOTHÈSE) |
| Canada | varies by province (Quebec: consumer protection law) | written policy per province if targeted sales |
| Australia, New Zealand | consumer guarantees cannot be excluded; forbidden to write "no refunds" | the offer guarantee adds; never contradict it |
| Switzerland | no legal withdrawal for online sale of goods (ESTIMÉ) | return = commercial promise |
| Gulf, Latin America | local rules (Brazil: 7 days of distance withdrawal, ESTIMÉ) | INCONNU: to investigate per country |
The cost of a return (shipping both ways, restocking or loss, product loss) enters the tier's CM2; a return rate by niche is read in the store, never taken from another market (operator HYPOTHÈSE: fashion has the highest rate, consumables the lowest).

## 6. Commercial calendar by market (replaces the French calendar outside France)
| Event | Markets | Benchmark (ESTIMÉ; dates to recalculate by script for the year) |
|---|---|---|
| Black Friday and Cyber Monday | United States (origin), EU, United Kingdom, Australia, Canada, Brazil; "White Friday" in the Gulf | fourth Friday of November; year's peak sales in most markets |
| Boxing Day | United Kingdom, Canada, Australia, NZ | 26 December |
| Mother's Day | United States, Canada, Australia: second Sunday of May; United Kingdom: mid-Lent Sunday (March); France: last Sunday of May; Germany: second Sunday of May; Spain: first Sunday of May | different holidays: never a common date |
| Father's Day | United States, Canada, United Kingdom: third Sunday of June; Australia and NZ: early September; Germany: Ascension | same |
| Valentine's Day | almost everywhere on 14 February | |
| Ramadan and Eid | Gulf and Muslim countries: lunar dates advancing about 11 days per year | gift, home and fashion sales peak; lunar calendar to read |
| 11.11 (Singles' Day) | Asia, adopted in the Gulf | |
| State-regulated sales | France (windows set by law), Italy and Spain (regional), Germany and United Kingdom: no legal window | a store addressing France announces "soldes" only within legal windows |
| Back to school | United States: August; United Kingdom: September; Australia: January | |
| Saint Nicholas, Sinterklaas | Netherlands, Belgium: 5 December | gifts before this date |
| Children's Day | Poland: 1 June | |
| Christmas | northern hemisphere: winter; Australia and NZ: summer | seasonal products reversed |
| Order deadline | by carrier and by country | script `calendrier-offres.md` §5 with the country carrier's delivery time, not France's |
An "event" offer for several markets: one version per market, with its date and currency.

## 7. Legal status of the sale and what it changes for the offer (the owner decides; the agent quantifies)
| Status | Effect on the offer | Label |
|---|---|---|
| Micro-enterprise (France) | annual revenue cap; VAT exemption as long as not exceeded: no sales VAT to remove, but no VAT recoverable; selling in other EU countries beyond 10,000 € of cross-border sales imposes the customer's country VAT (one-stop shop) | ESTIMÉ; quantified rule to reread: `expert-ecom/references/statut-fiscal-fr.md` |
| Company in France (SASU, SAS, SARL) | sales VAT remitted, purchase and ad VAT recovered; director's social charges outside CM2 | ESTIMÉ |
| US company (LLC) | sales tax collection by state according to thresholds, EIN number, US bank account, payments in dollars, no VAT; repatriation of money to a foreign resident: tax to investigate (INCONNU, accountant's opinion) | ESTIMÉ |
| British company (Ltd) | remote registration possible; VAT at 20% above registration threshold (90,000 £ in 2024: ESTIMÉ, to reopen) | ESTIMÉ |
| Company in another country (UAE free zone, Estonia...) | opening, domiciliation, accounting costs: not quantified here | INCONNU |
Opening a company abroad: never decided or executed by the agent (account creation, money); it writes the quantified comparison (opening and upkeep costs, VAT, bank, payments) and submits it to the owner (decision-business for the verdict). A status not written in the project: question, never a silent assumption.

## 8. Advertising rules constraining the offer (by market)
An offer promise (guarantee, trial, "free", struck price) must pass the platform's AND the country's rules. Meta, Google and TikTok have policies by category (health, finance, restricted products) and by country; TikTok Shop is open only in certain countries (list: to read on the platform on the date, INCONNU here). Complements: `ecom-ads/references` and `expert-ecom/references/regles-datees.md`. Health claims, before/after, "up to" discounts and promotion durations: zone rules (EU: reduction announcement against the lowest price of the last 30 days; United Kingdom: all-inclusive price and ban on fake reviews since 6 April 2025, ESTIMÉ; United States: genuine comparison price and truthful advertising, FTC reviews rule in force, civil penalty possibly exceeding 50,000 $ per violation, search excerpt not opened, ESTIMÉ).

## 9. Dated rules of this file (to carry over to `expert-ecom/references/regles-datees.md`)
3 € flat duty in the EU (VÉRIFIÉ, 2026-11-28, re-verify 2027-01-15); end of British exemption (announced 2026-07-13, effective date INCONNUE, 2027-01-15); suspension of the US "de minimis" exemption (ESTIMÉ, 2026-11-28, 2027-01-15); EU withdrawal button (2026-11-28, 2027-02-01); Swiss threshold (2026-11-28, 2027-03-01); all other rates and thresholds of this file: ESTIMÉ, 2026-11-28, re-verify 2027-03-01.

## 10. What remains INCONNU
National handling fees on top of the European flat duty; effective date of the end of the British exemption; cash-on-delivery refusal rates in the Gulf and Latin America; Brazilian and Mexican import duties; local withdrawal rules outside the EU and United Kingdom; exemption and thresholds of non-EU Nordic countries.
