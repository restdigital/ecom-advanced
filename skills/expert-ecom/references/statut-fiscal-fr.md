# Legal status and tax: France in detail (§1 to §8), then all other countries (§9 to §12)

The pack assumes no legal status (`parametres-projet.md`). §1 to §8 detail the case of a French micro-entreprise (micro-business regime) that sells goods; they apply only if MON-ENTREPRISE.md (or the project equivalent) says so. For another status or another country: §9 to §12 and `marches-monde.md`.

Load this for « je dois facturer la TVA ? » ("must I charge VAT?"), « URSSAF » (French social contributions agency), « plafond micro » (micro turnover cap), « OSS », « IOSS », « ACRE » (start-up contribution relief), « CFE » (business property tax), « compte pro » (business account), « je passe en société ? » ("should I incorporate?"). Written on 2026-11-28, reviewed on 2026-11-28 (official sheets opened that day). Nothing here is tax advice: reread each point on the official source before use, and send every open point as a written question to the SIE (business tax office), URSSAF or a chartered accountant (the owner sends it). Recheck all thresholds every 1 January (next: 2027-01-01). Read the facts specific to the business (dates, options, numbers) THE SAME DAY in the business sheet of the store folder (`administratif/MON-ENTREPRISE.md`), never from memory or from this file; a dated snapshot (reading counter-example) is in a real case not published here.

## 1. Micro-entreprise: what changes everything for an ad-heavy model
- Contributions: 12.3 % of turnover for sales of goods in 2026; 13.3 % with the versement libératoire (optional flat income tax payment). VÉRIFIÉ (entreprendre.service-public.gouv.fr F36232, "checked on 01 January 2026", read on 28/11/2026). In addition, confirm on the first URSSAF notice: professional training contribution, 0.1 % or 0.2 % depending on the source (contradictory, ESTIMÉ); chamber of commerce (CCI) fee for traders, 0.015 % of turnover on sales of goods, possibly not due below 5,000 € turnover (ESTIMÉ, legisocial.fr and a private portal, 28/11/2026; autoentrepreneur.urssaf.fr did not respond that day). Calculation: use 12.3 in the plan, 12.52 in a worst case.
- **No expense is deductible**: ads, product and tools reduce neither contributions nor tax. A month with 10,000 € turnover and 9,500 € expenses pays contributions on 10,000 €. Rule: with a low margin and heavy ads, the micro regime is expensive; say so as soon as the MER drops toward break-even.
- Turnover cap for sales of goods: 203,100 € excl. VAT for 2026; the regime stays as long as the threshold is not exceeded two years in a row. VÉRIFIÉ (entreprendre.service-public.gouv.fr F32353, "checked on 21 February 2026", read on 28/11/2026). The 188,700 € figure from old guides is out of date.
- Versement libératoire of income tax: optional, 1 % of turnover excl. VAT for sales of goods, open only if the household's reference tax income of year N-2 stays below a cap (29,579 € for a single person). VÉRIFIÉ (F23267, "checked on 13 May 2026", read on 28/11/2026). Read the business's option in MON-ENTREPRISE.md.
- Keep a receipts book and a purchases register. ESTIMÉ (known rule of the regime, to read on entreprendre.service-public.gouv.fr).
- **Dedicated bank account**: for a COMMERCIAL activity (sale of goods), mandatory from the start, whatever the turnover (art. L.123-24 of the Code de commerce, French Commercial Code); the threshold of 10,000 € two years in a row applies only to non-commercial activities. VÉRIFIÉ (F35991, read on 28/11/2026). A separate account in the name of the EI (entreprise individuelle, sole proprietorship) is enough, not necessarily a paid "pro" offer (ESTIMÉ, same sheet, summarized). It is in the opening checklist; the dedicated account also lets you read cash without error (`tresorerie.md`).
- Registration of a commercial activity: a sworn declaration of no criminal conviction is among the documents (art. A.123-51 of the Code de commerce, VÉRIFIÉ on the document read by research J on 28/11/2026; exact requirement at the single business portal for a micro: INCONNU). Review it when moving to a company.
- "EI" mention next to the name on documents and the website: `legal-vente-fr.md` §5.

## 2. ACRE
- Deadline: apply within 60 days of the activity opening date shown on the creation certificate. Reduced rate: 75 % of the normal rate (25 % reduction). VÉRIFIÉ (entreprendre.service-public.gouv.fr F11677, "checked on 01 July 2026", read on 28/11/2026).
- Deadline calculation: activity start date read in MON-ENTREPRISE.md + 60 days (ESTIMÉ, calculation; the certificate date prevails).
- Duration: until the end of the 3rd calendar quarter after the activity start, so 10 to 12 months depending on the start month. VÉRIFIÉ (same sheet F11677, same reading). Calculation: quarter of the activity start, then 3 full quarters (a start in October, November or December ends on 30/09 of the following year). In a P&L, the « si ACRE accordée » ("if ACRE granted") column applies only to months before that date; after it, 12.3 % for all.
- Effect: 12.3 % becomes about 9.2 % over the relief period (ESTIMÉ, calculation). In a P&L, show it as the « si ACRE accordée » line (`cotisations_acre_pct`), never counted as granted until URSSAF has answered.
- Rule: until the application is filed, the base writes it at the top of every business answer with the number of days left; the agent files nothing (form, account and ID: the owner).

## 3. Franchise en base de TVA (VAT exemption for small businesses)
- Goods, 2026: 85,000 € turnover in the previous year (base threshold), 93,500 € in the current year (increased threshold). Exceeding the increased threshold = VAT due from the first day of the excess; exceeding only the base threshold = exemption ends on the following 1 January. Mention on every invoice in France: « TVA non applicable - article 293 B du CGI » ("VAT not applicable - article 293 B of the French General Tax Code"). VÉRIFIÉ (entreprendre.service-public.gouv.fr F21746, "checked on 01 January 2026", read on 28/11/2026). The 91,900 € figure from training courses is out of date; the drop to 25,000 € once planned did not happen.
- The same sheet cites a threshold of 100,000 € turnover in the EU for the cross-border exemption (VÉRIFIÉ, same reading): not relevant to a store that sells from France only.
- Under the exemption: no VAT charged, no VAT deductible on purchases (art. 293 E of the CGI; ESTIMÉ, BOFiP BOI-TVA-DECLA-40-10-20 read as an excerpt on 28/11/2026).

## 4. BLOQUANT case: exempt seller who ships from China and buys ads from Ireland
- Goods coming from a non-EU country bear import VAT. For a shipment of 150 € or less, the IOSS (Import One-Stop Shop) lets the seller collect this VAT at the sale; without IOSS, the carrier claims it from the customer at delivery. VÉRIFIÉ (secondary source: Indy guide « Dropshipping et TVA », 31/07/2025, opened by research A on 28/11/2026). Above 150 €, no IOSS: a large bundle or an upsell that pushes the parcel above it creates fees at the door (`economie-unitaire.md` §9).
- Several sources state that a dropshipper owes French VAT on these sales even under the exemption, or must pay a difference since the 2024 finance act. ESTIMÉ (Indy, accounting firm in excerpt; legal text not read).
- Consequence: « TVA non applicable » and a calculation without VAT can be wrong for this model. Rule: BEFORE the first sale, fill in the box « TVA du flux d'import : tranchée le <date> par <qui> » ("import flow VAT: decided on <date> by <who>"). While it is empty, every P&L carries the « à trancher » ("to be decided") line and the worst-case 20 % VAT column (`pnl.py --pire-cas-tva`).
- **Services bought from EU companies** (Meta, Google, TikTok, Shopify, most apps): cost x 1.2 by default (`economie-unitaire.md` §1 point 12). Open filing point: an exempt taxable person who receives a service from a provider in another EU country may have to register for VAT (intra-community number) and self-assess it, without deduction. ESTIMÉ (operator knowledge, BOFiP BOI-TVA-DECLA-10-10-20 on self-assessment read as an excerpt on 28/11/2026). Have it decided.
- Written question for the SIE (the owner sends it, in French): « EI au régime micro, en franchise de TVA, début d'activité le <date>. 1) Un fournisseur hors UE expédie directement à mes clients particuliers en France des colis de moins de 150 €. La TVA est-elle due, par qui, sur quelle base ; dois-je utiliser l'IOSS ; quelle mention porter sur la facture ? 2) J'achète de la publicité à Meta Platforms Ireland et un abonnement à Shopify International (Irlande). Dois-je demander un numéro de TVA intracommunautaire et autoliquider la TVA sur ces factures, et sur quelle déclaration ? »
- Sale to a business: another regime, out of scope.

## 5. Sales to other EU countries
- Sales to consumers in other EU countries: while their yearly total, all countries combined, stays below 10,000 € excl. VAT, the French rule applies; above it, charge the VAT of each customer's country and declare it through the OSS (One-Stop Shop) (rule in place since 01/07/2021). ESTIMÉ (impots.gouv.fr « Suis-je concerné ? » and European Commission, read as excerpts on 28/11/2026; open the page to upgrade to VÉRIFIÉ). The "per-country thresholds" of training courses date from before 2021.
- A good shipped from China falls under import (IOSS), not OSS. HYPOTHÈSE of interpretation, linked to §4.

## 6. Moving to a company: when to think about it (owner's decision, with a professional)
- The micro cap is approaching (at 80 % during the year, cautious HYPOTHÈSE).
- Expenses (ads, product) durably exceed half the turnover: in a company they are deductible, and a VAT-registered company recovers the VAT on ads (the ROAS floor of `economie-unitaire.md` §4 drops).
- A payment provider, a marketplace or a sales country requires a structure (`marche-pays.md`, `marches-monde.md` §12).
- The base prices both options side by side with decision-business (optional skill, if installed: decision-business (not published)); it does not choose the status.

## 7. What the base refuses
- Turning off Shopify's tax calculation "to save a hidden tax": Shopify Tax only calculates. Price for an EU store: free up to 100,000 € cumulative sales (all sales, all countries; for a store created after 13/05/2026 the threshold is lifetime, before that date it resets to zero every year until 31/12/2026), then 0.25 % per taxed order on Basic, Grow or Advanced, capped at 0.99 € per order, only in countries where collection is enabled. VÉRIFIÉ (help.shopify.com/manual/taxes/shopify-tax/pricing, opened on 28/11/2026). Read the store creation date in the Shopify admin. Turning it off does not change the VAT due; a Shopify help page also says the OSS can only be used with its tax service (ESTIMÉ, summary of research H). Recheck every 1 January.
- Announcing a threshold, rate or exemption without an opened official source: say « à trancher par un professionnel » ("to be decided by a professional").

## 8. Obligations calendar (recompute from MON-ENTREPRISE.md for every P&L)
| Obligation | Date or frequency | Label | If missed |
|---|---|---|---|
| ACRE application | activity start + 60 days | VÉRIFIÉ (F11677); date ESTIMÉ (calculation) | about 3 points of contributions lost over the relief period |
| **CFE: initial declaration 1447-C-SD** (form cerfa 14187), by POST to the SIE | no later than 31/12 of the creation year | VÉRIFIÉ (F23999, "checked on 26 March 2026", read on 28/11/2026) | loss of the creation-year exemption; prepared by the base, signed and mailed by the owner |
| CFE: afterwards | nothing in the creation year; base halved the following year; exemption if turnover excl. VAT of year N-2 did not exceed 5,000 € (first year recalculated pro rata) | VÉRIFIÉ (F23999, same reading) | surcharge; `autres_impots` line of the P&L as soon as the notice is received |
| Turnover declaration to URSSAF | frequency chosen at creation (read in MON-ENTREPRISE.md); first due date given by the URSSAF online space; every period, even at 0 € | VÉRIFIÉ (business sheet); due date INCONNU until the space is opened | late penalty (amount to read on autoentrepreneur.urssaf.fr, INCONNU) |
| Recheck of micro and VAT thresholds | every 1 January | pack rule | outdated threshold used |
| End of ACRE (if granted) | end of the 3rd calendar quarter after the activity start | VÉRIFIÉ (F11677); date ESTIMÉ (calculation) | contributions underestimated in the P&L if the ACRE column is kept after that date |
| Electronic invoices: receiving | since 01/09/2026, all businesses, micro included: be able to receive invoices from French suppliers through an approved platform (PA, formerly PDP) | VÉRIFIÉ (impots.gouv.fr « À partir de quand suis-je concerné », updated on 16/01/2026, opened on 28/11/2026); inclusion of VAT-exempt businesses: ESTIMÉ (the criterion is being a taxable person, not paying VAT) | invoices from French suppliers not received; possible fine (amount INCONNU) |
| Electronic invoices: issuing and e-reporting | 01/09/2027 for micro businesses and SMEs; sales to consumers: transmission of sales and payment data (e-reporting), no electronic invoice to the customer | date VÉRIFIÉ (same page); B2C regime and frequency for a micro: ESTIMÉ | sales data not transmitted; penalty INCONNU |
| Dedicated bank account | from the start (commercial activity) | VÉRIFIÉ (F35991) | non-compliance; cash misread |
| Kbis (company registration extract) less than 3 months old | request again for providers that require it | VÉRIFIÉ (MON-ENTREPRISE.md) | payment application refused |
The base writes the next due date and the number of days left in every P&L; the owner declares and pays. Invoicing platform: the agent compares the offers (list of approved platforms on impots.gouv.fr), the owner chooses and creates the account; a paid choice follows `outils-couts.md` §1.

## 9. Which status when nothing is written: questions and options by country
The base never chooses a status. It asks these questions in order (dated answers in DECISIONS.md):
1. In which country does the owner live and where is (or will) the business be registered?
2. Sole proprietorship or company? VAT-registered or not (exemption, threshold)?
3. Where are the customers (one or several countries) and where is the stock?
Consequence to price for each option: contributions or tax (`cotisations_pct`), sales VAT (removed from the price or not), ad VAT (recovered or lost), threshold overruns, formalities by country. Do the calculation with `pnl.py` (`statut_tva`, `pays`); a local professional decides.

## 10. Common statuses by country (markers, ESTIMÉ, operator knowledge; reread each point on the country's official source)
| Country | Common forms | What changes for an online store |
|---|---|---|
| France | micro-entreprise, EURL, SASU, SAS, SARL | §1 to §8; in a company ad spend is deductible and VAT is recovered |
| Germany | sole proprietorship (Gewerbe), UG, GmbH | small VAT threshold for "Kleinunternehmer" (reread name and threshold); Impressum and packaging register registration before selling |
| Spain, Italy, Netherlands, Belgium | self-employed (autónomo, ditta individuale, eenmanszaak), company | flat-rate VAT and contribution regimes specific to each country, INCONNUS here |
| United Kingdom | sole trader, Ltd | VAT registration threshold for an established seller: 90,000 GBP (ESTIMÉ, search result); foreign seller: no threshold if it holds the goods in the United Kingdom (VÉRIFIÉ gov.uk, `marches-monde.md` §5) |
| United States | LLC (pass-through taxation by default), C-corp | no VAT: sales tax by State; EIN number; US bank account; a non-resident can own an LLC; foreign-owned single-member LLC: form 5472 attached to a "pro forma" 1120 return, every year, even without sales, penalty of 25,000 USD per missing or very incomplete form (ESTIMÉ, tax firms cited by the research of 28/11/2026; IRS instructions not opened); profit tax: `impot_profit_pct` key of `pnl.py`, never a % of turnover (§11 bis) |
| Canada | sole proprietorship, corporation | GST registration from 30,000 CAD (ESTIMÉ); provincial taxes |
| Australia, New Zealand | ABN and company, GST registration | thresholds 75,000 AUD, 60,000 NZD for a foreign seller (`marches-monde.md` §6 and §7) |
| Switzerland | sole proprietorship, Sàrl, SA | liability from 100,000 CHF for distance selling of small shipments (VÉRIFIÉ, `marches-monde.md` §9) |
| Estonia, Ireland, others | local company, e-residency | a foreign company can sell across the EU; place of management and the director's tax residence remain subject to the rules of their country (ESTIMÉ, double taxation risk; professional advice) |

## 11. Opening a business abroad (when a country or provider requires it)
- **When to think about it**: the payment provider or marketplace requires a local structure; the country requires a tax registration (VAT, GST, sales tax); customers expect local support and returns; the owner moves.
- **What the base prepares** (the owner or a professional acts): list of documents, comparison of options (creation cost, yearly cost, accounting, registered address, bank account, VAT, double taxation risk), filing calendar, pricing in `pnl.py`.
- **What the base refuses**: choosing alone, opening an account, paying creation fees, using a nominee or fake address, setting up a "letterbox" company with no substance. Every payment or account creation is the owner's action (common rule 4).
- **Owner moving**: tax residence changes; the existing business may have to close, transform or continue under conditions; get advice from a professional of both countries before the departure date; keep the project's `statut-fiscal` up to date in MON-ENTREPRISE.md.
- **Brand and name**: check the country's register (INPI, EUIPO, USPTO, UKIPO) before any investment (ecom-marque).

## 11 bis. US LLC owned from abroad: documents, calendar, traps (ESTIMÉ unless stated; have it validated by a US accountant AND an adviser of the country of residence before creation)
- **Documents and steps** (owner's action, the base prepares): choose the State of formation (Delaware, Wyoming, New Mexico, or the State of the stock); articles of organization and operating agreement; registered agent in the State; EIN number from the IRS (form SS-4; without a Social Security number, apply by fax or mail, several weeks' delay); US bank account in the LLC's name; US address and phone for Shopify Payments, Stripe and the brand; sales tax registration in each State where a nexus exists (`marches-monde.md` §3).
- **Yearly calendar**: form 5472 + pro forma 1120 (April due date, 6-month extension possible with form 7004 filed on time, ESTIMÉ, single secondary source); annual report and annual State tax (amount by State, INCONNU here; order-of-magnitude example Delaware: annual LLC tax of a few hundred dollars, ESTIMÉ); sales tax returns at the frequencies set by each State; beneficial ownership report to FinCEN: removed for an LLC formed in the United States since 14/08/2026 (ESTIMÉ, KPMG, BDO, Davis Polk); the bank still asks for the identity of beneficial owners.
- **Tax**: a single-member LLC is by default "disregarded": no federal tax at the LLC level; the profit is taxed at the owner's level, in their country of residence under the tax treaty between the two countries, and in the United States only if there is "effectively connected" activity (stock, employee, office in the United States: to be decided by an adviser) (ESTIMÉ). An owner resident in France must generally declare the LLC's income in France and the foreign bank account (foreign account form); exact treatment: INCONNU here, advice from a Franco-American tax lawyer mandatory before creation.
- **Traps**: forgotten form 5472 (25,000 USD); LLC in one State and stock in another (two States to follow); bank account refused for lack of an address; currency conversion on each transfer; nominee or fake address: refused (§11).

## 12. Sales tax mechanisms, all markets (detail and thresholds: `marches-monde.md`)
| Mechanism | Where | What the seller does | Source label |
|---|---|---|---|
| OSS (EU One-Stop Shop) | EU | declares in their country the VAT of all EU customers above 10,000 EUR | VÉRIFIÉ (impots.gouv.fr) |
| IOSS | EU, imported goods of 150 EUR or less | charges the VAT of the customer's country at the sale, files monthly | ESTIMÉ (operator knowledge) |
| Customs duty of 3 EUR and fee of 2 EUR | EU, small parcels | includes these costs in `droits_colis` | VÉRIFIÉ (douane.gouv.fr) |
| UK VAT at the sale | United Kingdom, parcels of 135 GBP or less | registers, charges and declares | VÉRIFIÉ (gov.uk) |
| Sales tax and nexus | United States | registers by State from the threshold, collects on top of the price | ESTIMÉ (research, Wolters Kluwer) |
| GST, HST, PST, QST | Canada | registers from the threshold, tax depends on the province | ESTIMÉ |
| GST | Australia, New Zealand | registers above the threshold, charges on goods of 1,000 AUD or NZD or less | NZ threshold VÉRIFIÉ (ird.govt.nz); rest ESTIMÉ |
| Swiss distance-selling VAT | Switzerland | registers at 100,000 CHF | VÉRIFIÉ (estv.admin.ch) |
| Gulf VAT | Emirates, Saudi Arabia | INCONNU | INCONNU |
| Brazilian taxes | Brazil | platform regime or local company | ESTIMÉ |
Usage rule: the skill decides neither liability nor threshold; it drafts the written question to the competent tax office (sent by the owner) and prices both options.
