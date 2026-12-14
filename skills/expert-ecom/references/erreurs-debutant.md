# Beginner mistakes ranked by cost

Read for test reviews, beginner plans, « pourquoi je ne gagne rien alors que je vends » and « qu'est-ce que je fais de travers ». This covers the whole business. Use ecom-ads for a specific underperforming ad and ecom-page-produit for a page that fails to convert. Each mistake has a corresponding check. Written 2026-11-28, expanded 2026-11-28. This summarizes research A to J (`SOURCES.md`) in our own words. Several entries revisit common mistakes covered in training courses (origins in `SOURCES.md`), rewritten, quantified against our cap and expanded.

## 1. Mistakes that close the store or account
1. Fake reviews, false stock levels, fake timers and appropriated content can lead to fines, ad account closure and removal. Check `pratiques-refusees.md` and every skill.
2. Scaling with a new payment provider, no support and missed delivery promises leads to chargebacks and frozen funds. Check the expert-ecom dashboard and ecom-retention.
3. Opening another account (Merchant Center, advertising, payments) after suspension can trigger cascading closures. Check ecom-google and ecom-ads.
4. Selling regulated products (protective goods, toys, cosmetics) without documentation. Check `legal-vente-fr.md` §4 and ecom-recherche-produit.
5. Ignoring import TVA (VAT) or the GPSR operator can result in tax reassessment or withdrawal. Check expert-ecom.

## 2. Mistakes that burn through the budget
6. Launching ads without a fully costed maximum CPA (omitting duties, payment costs, returns or social contributions). Check `economie-unitaire.md` and the ecom-ads economics gate.
7. Drawing conclusions from too small a test (10 € per day, 1 or 2 creatives) or declaring « ça marche » after 2 sales. Check test power in ecom-ads.
8. Judging a single day or changing budget, offer or targeting during a test. Check ecom-ads.
9. Doubling the budget at once or increasing it daily without a new winning creative. Check ecom-ads scaling.
10. Judging performance by platform ROAS while ignoring MER and Shopify sales. Check expert-ecom P&L.
11. Paying for tools and apps before the first sale (competitive intelligence, paid email, SMS, loyalty, reviews). Check `outils-couts.md`.
12. Ignoring cash flow and spending everything on ads. Check `tresorerie.md`.
13. Applying course budgets and thresholds (cash reserves of 2 000 or 5 000 €, 50 to 100 € per day, ROAS 1,3) as rules for a 150 € budget. Check expert-ecom rule 8 and `tresorerie.md` §2 rule 9.
13 bis. Quoting a course example without recalculating it (profit excluding VAT and social contributions, totals rounded up). Check `economie-unitaire.md` §7.
13 ter. Running an underpowered A/B test or comparing different periods. Check `economie-unitaire.md` §7 (`pnl.py --ecart`).

## 3. Mistakes that waste weeks
14. Studying or searching for the perfect product without testing anything.
15. Choosing a funny or attractive product without evidence of paying demand. Check ecom-recherche-produit.
16. Launching a product without handling it or displaying the supplier's delivery estimate. Check the ecom-recherche-produit sample gate.
17. Switching niches every two weeks (stay in a niche for at least 3 months, training benchmark, ESTIMÉ).
18. Ignoring seasonality by launching a winter product in December without a summer plan. Check seasonality in ecom-recherche-produit.
19. Writing the page before researching the audience or using the seller's vocabulary over the customer's. Check ecom-etude-cible and `copy/`.
20. Combining a new offer, page and creative in one test makes the result impossible to interpret. Check ecom-offre and ecom-ads.
21. Trusting competitive intelligence tools' revenue, traffic and spend estimates. Spend assumes a CPM and tools often underestimate traffic for small growing stores. Check ecom-recherche-produit.
21 bis. Launching in Europe based solely on US evidence when local demand has yet to develop. Check `carte-a-z.md` gate 1 (evidence in the target country).
21 ter. Choosing the wrong time zone or currency when creating an ad account requires a new account. Check `carte-a-z.md` gate 8.

## 4. Mistakes that cost sales daily
22. Disconnect between ad and page (different scene, offer or tone). Check ecom-page-produit.
23. Including promotions or prices in Google titles or showing different prices in the feed and page. Check ecom-google.
24. Offering a discount in every follow-up email. Check ecom-retention.
25. Leaving a worried customer unanswered for 48 h can trigger a dispute over a 15 € order. A PayPal claim unanswered within 10 days is lost by default. Check ecom-retention and `tresorerie.md` §4.
26. Missing SPF, DKIM and DMARC can send order emails to spam and prompt « jamais eu de nouvelles ». Check ecom-retention.
27. Filing the trademark too late or displaying ® without registration. Check ecom-marque.
28. Delegating all customer knowledge to AI. Read the research yourself. Check `copy/protocole-ia.md`.

## 5. Mistakes with a second product or another store (added 2026-11-28 to test general applicability)
29. Reusing the cap, market, supplier or tax status of another project or example makes the verdict meaningless for this product. Check `parametres-projet.md`.
30. Selling products with specific regulatory requirements (cosmetics, electrical goods, lamps, toys, candles) before reviewing supplier documents risks withdrawal, fines and frozen payment accounts. Check `reglementation-par-type.md`.
31. Forcing a bundle of 2 for a product people own only once (harness, lamp, device) leaves the preselected option unsold and the page inconsistent. Check the bundle composition tier in ecom-offre.
32. Shipping to a second country « parce que c'est la même langue » without a country profile (VAT above the OSS threshold, local payment method, delivery time) causes incorrect margins and abandoned carts. Check `marche-pays.md` §4 bis.
33. Judging a product above 100 € using a cold-audience ad test costing a few hundred euros. The central CPA estimate often exceeds the price, making a loss inevitable in the test. Check `porte2.py` (warning) and ecom-ads.
