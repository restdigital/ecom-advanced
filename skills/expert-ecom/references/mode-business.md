# Business mode: blocker cross-check, reading, calculation, edge cases

Load as soon as the base itself produces a deliverable (P&L, weekly dashboard, cash, legal status) and at the first e-commerce answer of the day. Written 2026-11-28 (detail moved out of SKILL.md §0 and §5 to lighten it, then completed: executable step by step and edge cases).

## 1. Blocker cross-check (SKILL §0.4)
- **Where**: in the e-commerce project folder, state = `STATE.md`, decisions = `DECISIONS.md`, company = `administratif/MON-ENTREPRISE.md`; store folder = the one STATE.md names, its deliverables in `strategie/`, its own DECISIONS.md and STATE.md if they exist (they take precedence for that store). Two stores or none named: say it at the top and ask which one. Other client or other project: its folder, never the owner's. Missing parameter: default from `parametres-projet.md`, stated as such.
- **When**: at the first e-commerce answer of the day; full again in business mode, before opening, or when the owner announces that a point has moved.
- **How**: check each "bloque" (blocks) item of STATE.md against its source (MON-ENTREPRISE.md, `strategie/`, setting read through the connector in read mode). Lifted = removed, with its proof. Text ready but not published = "prêt, à poser" (ready, to be placed). Only a real gap "bloque". Reference list: `legal-vente-fr.md` §7 (17 questions) and gate 5 of `carte-a-z.md`.
- **Trace**: ONE dated line at the end of the project's STATE.md, "blocages recoupés le AAAA-MM-JJ par expert-ecom : bloque n, prêt n, à trancher n" (blockers cross-checked on date: blocking n, ready n, to decide n). Later answers of the day reuse it without rereading. It is the only write of the base outside `strategie/` (a rule of the base itself, to be added to the read contract by the pack maintainer).

## 2. Read TODAY, in this order
1. The project's STATE.md and DECISIONS.md: caps, price, market; the latest dated line is authoritative. The deliverable cites its date and the value it replaces; compare each value of the script input with these lines.
2. `strategie/OFFRE.md` (price, bundles, shipping), then MARQUE.md if the deliverable cites the name.
3. MON-ENTREPRISE.md: SIRET, start date, options (versement libératoire (flat income tax payment), URSSAF frequency), ACRE (start-up contribution relief), CFE (business property tax), dedicated account.
4. Real figures (`pnl-tableau-de-bord.md` §2): sales report through the Shopify connector in read mode (or the owner's CSV export), payments report by gateway, payouts export, ad invoices (excl. VAT, VAT charged or not), supplier orders.
State a missing file at the top, with the skill that produces it.

## 3. Rules of the calculation and deliverable
- `Terminé = <file> with each item labelled, verdict in one sentence (two words from the script), "à trancher" boxes named, one decision and its threshold`, written before the work.
- Calculate by script, never in your head: `python scripts/pnl.py entree.json --pub-cpa-max --pire-cas-tva` (month), `--commandes=N` (central case and best case), `python scripts/pnl.py --unite unite.json` (per tier: maximum CPA, cap, ROAS at -20%, target band, cost per add to cart), `python scripts/pnl.py --ecart <visiteurs> <taux %>` (before any test). `python scripts/pnl.py --test` prints OK before use. Scenarios of a decision: `decision-business/scripts/chiffrer.py` (same contribution basis).
- Write the script input fresh, item by item, from the files read in §2; never reuse an input from `exemples/`, even for the same product.
- Ad cap written without "HT" (excl. VAT) or "TTC" (incl. VAT): cautious reading = what leaves the account (TTC, so cap / 1.2 delivered), plan quantified under both readings, question in the "à trancher" items. Payment fees: `economie-unitaire.md` §1 point 7, never a blog rate.
- Open tax or social point (VAT on the flow, VAT on EU services, GPSR operator, textile EPR): never decided by the agent. Open flow VAT = a LINE "TVA du flux d'import : à trancher (SIE), non chiffrée" (import flow VAT: to decide, not quantified) under revenue AND the worst-case column. Line "à trancher par un professionnel : <question written, ready for the owner to send>" (to be decided by a professional).
- Each P&L gives the next deadline (ACRE, CFE, URSSAF, electronic invoices) and the days left (`statut-fiscal-fr.md` §8).
- End of deliverable: ONE proposed decision (two written choices if the cap does not hold), the quantified threshold that would change it, sensitivity to the two most uncertain items.
- Reread a legal threshold or rate on its recheck date (`regles-datees.md`); date passed: "à revérifier" (to recheck) and the official source to open.

## 4. Step by step of a real monthly P&L (for whoever runs it the first time)
1. Write the "Terminé = ".
2. Run `python scripts/pnl.py --test`: OK expected.
3. Read the §2 files in order; note their date.
4. Shopify connector: `FROM sales SHOW gross_sales, discounts, returns, net_sales, shipping_charges, orders SINCE AAAA-MM-01 UNTIL AAAA-MM-JJ`; then the same query `GROUP BY new_or_returning_customer`; then `FROM payments SHOW gross_payments, refunded_payments GROUP BY payment_gateway` on the same dates.
5. Ask the owner for the month's payouts export and the ad invoices (the agent logs into no account).
6. Write `strategie/entree-pnl-AAAA-MM.json`: one line per item, with value, label and source; 0 written when the item is really nil.
7. Run the script with `--pub-cpa-max --pire-cas-tva`; read the alerts one by one.
8. Write `strategie/PNL-AAAA-MM.md` in the format of `exemples/PNL-exemple-fictif-lampe-2027-01.md` (never its figures).
9. Add the next deadline, the "à trancher" items, the decision and its threshold.
10. Proofread with the SKILL §9 list, then have another agent check it (check by another agent).

## 5. Edge cases that break a P&L (the veteran looks for them first)
- **Test order** of gate 6 (paid then refunded by the owner): removed from sales AND refunds, written apart; otherwise the refund rate explodes.
- **Refund of a sale from an earlier month**: counts in the month it goes out (Shopify files it that way); say so, otherwise the month looks worse than it is.
- **Ads invoiced the following month** (billing threshold, monthly invoice): read the month's spend in the ads manager, not on the invoice.
- **Open dispute** at month end: contested amount + fees counted as lost until the win is paid out.
- **Reserve or holdback** by the provider: not a loss but blocked cash; a cash-flow line, not P&L.
- **Orders not yet shipped**: supplier cost paid or due this month, counted; a supplier paid the following month is still a cost of the month of the sale.
- **Parcel over 150 €** (large bundle, upsell): standard duties and VAT, IOSS impossible (`economie-unitaire.md` §9).
- **Month straddling ACRE**: column "si ACRE accordée" (if ACRE is granted) only for months before its end; never counted as secured.
- **Currency**: supplier or apps paid in dollars: bank conversion fees, read on the statement.
- **Month without sales**: P&L anyway (subscriptions, test ads, CFE); write the PERD (loses) result, remind of the 0 € URSSAF declaration.
- **Starting figures** (all ESTIMÉ or HYPOTHÈSE, dated in `regles-datees.md`): CPM 7 to 15 €, link CTR 0.8 to 1.5%, session share 60 to 85%, conversion 0.5 to 2.5%, returns provision 5%, PayPal share 20%, dispute 15 €; replace each with the real one from 50 clicks or 30 orders, with the date of replacement.

## 6. Which reference to load for the question (SKILL.md §5 step 3)
3. Load the reference for the question:
   - margin, CM1 to CM3, maximum and plausible CPA, break-even, target and -20% ROAS, upsell, reliable test: `references/economie-unitaire.md`;
   - P&L, weekly dashboard, funnel, where to read figures, order deadline of a holiday: `references/pnl-tableau-de-bord.md`;
   - cash, reserve, PayPal, crisis plan: `references/tresorerie.md`;
   - legal status and tax: France (micro, contributions, ACRE, CFE, dedicated account, VAT, OSS, IOSS) `references/statut-fiscal-fr.md` §1 to §8; any other country, opening abroad, tax mechanisms (GST, sales tax, British VAT) same file §9 to §12;
   - liability, lost parcel, withdrawal, returns, GPSR, insurance, textile, fees at the door, cloned store, accessibility: `references/legal-vente-fr.md` (France §1 to §7, other markets §8);
   - product category with its own regime (cosmetic, electrical, batteries, toy, animal, candle, food contact, fashion, jewellery, baby, sport, car, garden, subscription): `references/reglementation-par-type.md` (EU §1 to §9, other markets §10, niches §11);
   - cap, market, supplier or status not written: `references/parametres-projet.md`;
   - choosing or ordering markets: `references/marche-pays.md`; sheet of a market (United States, Canada, United Kingdom, Australia, New Zealand, EU and its large countries, Switzerland, Gulf, Latin America) and niches by market: `references/marches-monde.md`; paid tool: `references/outils-couts.md`.

## 7. Short deadlines before the first sale (SKILL.md §6)
- Short deadlines not to miss, depending on the status and country READ in the project: French micro: ACRE (60 days), CFE, dedicated account (`references/statut-fiscal-fr.md` §8); American LLC: EIN, sales tax permit per nexus state, annual form 5472 if the member is foreign, state annual report (§11 bis); British Ltd or foreign seller in the UK: British VAT, EORI; other country: sheet in `references/marches-monde.md` and §10 to §12 of the status file.

## 8. Check before delivering, full text (SKILL.md §9) and shortened passages of SKILL.md §0, §3 and §6
- Routing block in bullets of at most 25 words; a single verdict, one sentence of at most 40 words, in the word of its type (two words for a calculation); blockers cross-checked today.
- No line, sentence or amount taken from `exemples/`; each price and cap cites its dated line of DECISIONS.md; cap stated HT or TTC, or quantified under both readings.
- Each figure labelled, each rule dated; no trainer's figure presented as a rule; every test states its detectable difference.
- Calculations come from a script, input attached or cited; no forecast without a plausible CPA (session share included) nor, while it is open, without the line "TVA du flux : à trancher" and a worst-case column; one decision and its threshold at the end of the deliverable.
- No practice of `references/pratiques-refusees.md`, even "to test".
- Proofread as a beginner (each action executable in order: `references/mode-business.md` §4) and as a veteran (edge cases: §5 of the same file).
5. DECISIONS.md of THIS project names a priority product or project: any other project (second product, Google Ads, logo redesign, paid tool, loyalty) is flagged as dispersion and waits for the owner's approval. Nothing named (new store, other client): nothing to flag.
6. Owner's ROAS cap unreachable (`references/economie-unitaire.md` §4): say it at the top, with the price that would hold it, two written choices (raise the cap, or change product or cost), and the verdict at the default cap beside it ("REFUSÉ par le plafond seul" (refused by the cap alone) when only the cap refuses).
7. **Parameters** (market, currency, language, status, supplier origin, caps): read in the store's files; nothing written = question or options side by side, never an assumed country or status (`references/parametres-projet.md` §0 and §3); never taken from another project or an example. The target market changes everything (taxes, law, payment, shipping): `references/marches-monde.md`.
- Neighbors outside the pack: design-horizon (optional skill, if installed: https://github.com/horizonchapter/design-horizon) (interface drawing), publication-check (optional skill, if installed: https://github.com/horizonchapter/publication-check) (before any publication), optional skill copywriting-kit, if installed (long texts), brand and design (logo making, optional skills), seo-audit (site SEO).
- Skills review (phase 2): 10 orders or 200 € of ads spent, figures read on Shopify.
- A holiday within 6 weeks: order deadline calculated (`references/pnl-tableau-de-bord.md` §5); fewer than 7 days between opening and that date = no paid plan for that holiday.
5. Write `PNL-AAAA-MM.md` or `TABLEAU-DE-BORD-AAAA-Sxx.md` in `strategie/`; format only: `exemples/PNL-exemple-fictif-lampe-2027-01.md`, its figures and sentences never reused. A forecast says so in its title.
6. Open tax point never decided; HT or TTC cap quantified under both readings; end = one decision, its threshold, two sensitivities (`references/mode-business.md` §3).
The mind of an operator who has already lost and made money: the operator places the request in the business, calls the right skill, imposes the common rules and handles business and legal matters personally.
4. Store not yet open: what blocks the opening comes first, cross-checked today with its source (paths, method and dated line in STATE.md: `references/mode-business.md` §1; list: `references/legal-vente-fr.md` §7).
| business outside the store ("business hors boutique"): prospecting, approaching clients, service offer, agency, freelance, quote, service invoice, closing, digital product | `references/business-hors-boutique.md`, loaded by the base (possible executors: a prospect research agent, a writing agent, a demo agent, an automation agent); "on lance ce business ?" (do we launch this business?): decision-business (optional skill, if installed: decision-business (not published)) |
| find, note, validate a product, niche, watch of rising stores, supplier, agent, quote, sample, season, regulated product? | ecom-recherche-produit (regime of the type: `references/reglementation-par-type.md`) |
Glossary of the trade (more than 160 terms): `references/glossaire.md`. A technical word said to the owner for the first time in an answer is followed by its short definition in brackets.
3. Load the reference for the question:
Rule of the base itself (outside the read contract, to be added to it by the pack maintainer): it also writes ONE dated cross-check line in the project's STATE.md (`references/mode-business.md` §1).
- Two skills needed: upstream first (product, target, offer, brand, page, Google, ads, retention), and each reads the previous one's file.
