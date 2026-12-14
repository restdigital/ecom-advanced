# Project parameters to read from the store folder, never from the skill

Read whenever a calculation, plan or verdict depends on a market, currency, legal status, supplier or cap (shared rule 5). Rewritten 2026-11-28. The design principle is that the pack serves ANY store in ANY country and ANY niche. No default comes from a project.

## 0. Principle
- The pack has no project defaults for country, currency, language, company status, supplier origin or cap. Read everything TODAY from THIS store's folder (STATE.md, DECISIONS.md, OFFRE.md, FICHE-PRODUIT, `administratif/`). Record the filename and date of each entry consulted.
- Never silently choose a missing parameter. Use these two approaches in order.
  1. **Ask.** Ask one short question at a time. For a choice, give three A/B/C options and explain each consequence (taxes, delays, language, cost). Group launch questions in the §3 worksheet.
  2. **Show alternatives side by side** if the missing answer does not block work. Calculate or plan every plausible option (for example two VAT columns), labeled « option, non décidée ».
- The only exceptions are CONSERVATIVE CALCULATION ASSUMPTIONS, never decisions. (a) Unknown supplier origin means imported (worst case for duties, import TVA or VAT and delivery). (b) Unknown status means non assujetti à la TVA (outside VAT liability), with unrecoverable advertising VAT in the worst case. (c) Undocumented ROAS ceiling means the script's `ROAS_PLAFOND_DEFAUT` benchmark (practitioner HYPOTHÈSE stated alongside the figure). Every response using these assumptions must state « position prudente du pack, non décidée par le propriétaire ».
- Never use values from an example or counterexample as parameters, even from a real project.

## 1. Parameter table
| Parameter | Where to read it | If undocumented | What depends on it |
|---|---|---|---|
| Store in scope | STATE.md (named folder) | Ask which store | Everything |
| **Sales market(s)** (one or more countries) | DECISIONS.md, OFFRE.md (shipping) | Ask and present options from `marche-pays.md` §2. Avoid country figures until documented. Use `marches-monde.md` profiles to inform the choice without making it. | Taxes, law, payments, shipping, tone, ads |
| **Sales currency** and supplier purchase currency | OFFRE.md, FOURNISSEUR.md | Infer from the documented market and ask for confirmation. Include `devise` in `pnl.py` inputs for amounts with units. | Price, exchange rates, currency fees (`economie-unitaire.md` §10) |
| **Customer language** | DECISIONS.md, MARQUE.md | Infer from the market and confirm. In multilingual countries (Belgium, Switzerland, Canada, Finland) decide separately for each language. | Page, ads, support, disclosures |
| **Business status** (country, legal form, VAT liability or equivalent) | `administratif/MON-ENTREPRISE.md` or equivalent | Ask using country-specific options (`statut-fiscal-fr.md` §9 to §12). Use assumption (b). | Sales VAT, advertising VAT, contributions or tax, thresholds, filings |
| Cotisations (social contributions) or tax as a percentage of CA (revenue) (`cotisations_pct`) | MON-ENTREPRISE.md, official assessment | Ask. For a company, LLC or Ltd use a labeled 0 for `cotisations_pct` and supply `impot_profit_pct` (profit tax rate from the accountant). If both are missing, `pnl.py` warns « impôt sur le bénéfice NON compté ». | Net margin, after-tax profit |
| Sales tax in the market (VAT, GST or sales tax rate) | Country profile in `marches-monde.md`, cross-checked against a dated official source | Use the script's `TVA_STANDARD` benchmark (ESTIMÉ) or refuse a calculation requiring the rate. US and Canada add tax by state or province. | TTC (tax-inclusive price), CM2, worst case |
| Supplier origin (same customs area as customer or imported) | FICHE-PRODUIT, FOURNISSEUR.md | Assumption (a) | Duties, import VAT, delivery, origin marking |
| Advertising budget cap (amount, HT excluding tax or TTC including tax, period, currency) | THIS store's DECISIONS.md | No default. Mark the plan « NON LANÇABLE » pending a written cap. Show the minimum budget for assessing hooks alongside it (`ecom-ads/scripts/plan_test.py`). | Test plan |
| Cap interpretation (HT or TTC) | Same line | Calculate both versions (`mode-business.md` §3) | Plan |
| ROAS ceiling (highest the owner believes sustainable) | DECISIONS.md | Assumption (c) | Two verdict lines at the owner's ceiling and the benchmark, « REFUSÉ par le plafond seul » |
| Priority product | DECISIONS.md | None, no « dispersion » warning | Loss of focus |
| Store stage | STATE.md | Unopened, 0 sales | Opening blockers first |
| Creative instructions (hook writer, tone) | DECISIONS.md, retours.md | Skill proposes, owner decides | Nothing |
| Cash available for ads | STATE.md or answer | INCONNU | Coverage cannot be calculated |
| Niche and product type | FICHE-PRODUIT | Classify using a row in `reglementation-par-type.md` §1 and `regard-critique-types.md` §3. The pack has no default niche. | Law, evidence, delivery, economics |

## 2. Effects of origin, status and market on calculations (`pnl.py`, `offre.py`, `porte2.py`)
Place these keys at the input root (full list in the `scripts/pnl.py` docstring) — `pays`, `devise`, `statut_tva` (`franchise` | `assujetti` | `taxe_en_sus`), `taux_tva_vente_pct`, `tva_pub_pct`, `origine` (`importe` | `local`, legacy names `hors_UE` and `UE` accepted), `feries`, and for unit economics `droits_pct_valeur`, `taux_change_achat`.
- **Imported** (conservative assumption). Include duties (per parcel and percentage of value where applicable, see `marches-monde.md`), possible handling fees, import VAT or transaction tax requiring a decision and a worst-case column, and long lead times.
- **Local** (same customs area as customer). No import duties or import VAT. Supplier tax is a cost if the seller cannot recover it.
- **Non assujetti** (franchise exemption or below threshold). Sales tax is excluded from the price. Advertising and purchase tax is a cost. The worst case is crossing the threshold.
- **Assujetti** (VAT liable). Remove country-specific sales tax from the TTC price. Advertising and purchase tax is recoverable (`tva_pub_pct` 0). Compare ROAS benchmarks from courses run through a company only against this column, never the non assujetti column.
- **Taxe en sus** (US and Canada, sales tax added to displayed price and collected for the government). Seller revenue excludes tax. Tax affects neither margin nor contributions. Determine where tax is due (nexus, US profile in `marches-monde.md`).
- If country, status or origin is unknown, the script flags fragile inputs and refuses operations requiring a missing rate (assujetti without a rate).

## 3. Launch worksheet when nothing is documented
Ask these questions in order, one at a time, with options and consequences. The core skill records dated answers in the store's DECISIONS.md for owner approval.
1. Où vit le propriétaire et où est (sera) immatriculée l'entreprise ? (`statut-fiscal-fr.md` §9 on setting up abroad)
2. Quel marché ou quels marchés de vente, dans quel ordre ? (`marche-pays.md` §2, `marches-monde.md`)
3. Quel statut : personne physique, micro, société, LLC, Ltd ? Assujetti ou non à la TVA ?
4. D'où vient le produit : fabricant local, même zone douanière, hors zone, stock en pays tiers ?
5. Quelle devise de vente et d'achat ? Compte de paiement, passerelle et pays de la passerelle ?
6. Quelle niche ou quel type de produit, et quel prix visé ?
7. Quel plafond de test, HT ou TTC, dans quelle devise ? Quelle trésorerie ?
8. Quelle langue, quel ton, qui écrit les textes en natif ?
Record « je ne sais pas » verbatim as INCONNU and document the cost of the uncertainty.

## 4. Reading rules
- If two files disagree, use the most recent dated entry and flag the discrepancy at the top.
- Apply a parameter documented for another market or product unchanged and add « ce plafond vaut-il pour <produit, marché> ? » to the owner's action list.
- Never present a conservative assumption as a decision. Write « position prudente du pack (parametres-projet.md) » alongside the figure.
- For multiple markets, prepare separate inputs PER market because taxes, shipping, fees and exchange rates vary. Never average them.
- Carry over each market figure's label and recheck date from `marches-monde.md`. After that date, consult the source again before use.
