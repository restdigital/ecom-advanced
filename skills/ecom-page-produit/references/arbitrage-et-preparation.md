# Arbitration with the owner's decisions, and PREPARATION mode

Version 0.16.0, 2026-11-28 (history: `CHANGELOG.md`). Reason: the role-play stumbled 5 times on owner decisions without knowing who wins, and ended in endless blocking (no sample, so page never publishable). This is the NORMAL case of a store before its first sale: the skill must say what to deliver and what to ask.

## 1. Priority order (the same for the whole skill, and common rule of the 3 ecom skills: ecom-etude-cible and ecom-ads refer to this table)
| Rank | Source | Can the owner lift it? |
|---|---|---|
| 1 | Prohibitions (section 5 of SKILL.md) and established legal rule (official source read) | No. A contrary decision does not apply: write its cost and submit it to the owner with the rule and its source. |
| 2 | Owner's written decision: DECISIONS.md, retours.md, OFFRE.md, validated charter, caps (budget, target ROAS) | It applies over rank 3 rules, with the gap quoted and dated in the output (e.g. "présélection Duo, décision du JJ/MM ; écart de marge estimé : X € par commande"). |
| 3 | Skill rule (preselection, length, block order, date rather than delay...) | Yes, by a written decision. |
Special cases:
- A legal point that is a legal HYPOTHÈSE (e.g. struck-through price on a bundle, `legal-fr.md`) is not an established rule: the owner decides, with the risk written and the mention "à faire valider par un professionnel".
- Proof blockers (size not measured, central promise without photo) are strong skill rules: lifted only by the measurement done and written, or by a WRITTEN owner decision, taken after the cost calculation (section 3) and the opposing opinion, and with the visible label required in section 3. Never lifted to display something false.
- Two owner decisions contradict each other: the most recent, dated one wins; the conflict is flagged.
- The agent never settles a conflict between rank 1 and rank 2 itself: it submits it.

## 2. PREPARATION mode
When to use: sample not in hand, business not registered (no SIRET), payments not active, return address or delay not validated. Each condition is checked in the latest dated file that carries it (SIRET: `administratif/MON-ENTREPRISE.md`; payments, sample: STATE.md; returns, delay: DECISIONS.md), never taken from the request, a checklist or an older project document; an outdated condition in the request is flagged as a gap, then ignored.
Permitted deliverable, marked at the top `NON PUBLIABLE : conditions = <list>`:
- texts of each block, 3 proposals of promise and title;
- page built as a draft in an unpublished copy of the theme, or an HTML mock-up for text only;
- list of images and videos to produce (shot list, `shot-list.md` §5), margin and preselection line copied from OFFRE.md §3 (or "offre à construire avec ecom-offre" if missing);
- list of points already lost on the grid (no score out of 100 on a mock-up; if the request requires a figure: "note INDICATIVE, maquette, sans valeur de publication");
- image 1 of the draft: the best real or authorised photo of the product itself; a generated scene of people wearing the product does not go there (SKILL.md, section 0), even for a preview;
- any line whose information is missing is removed from the draft shown, and listed in the `[À COMPLÉTER]` of the output.
Forbidden in PREPARATION mode: 15-visitor test counted as a measurement (its gate is not passed; done anyway, it is PARTIEL and only serves to find structure and method flaws), any ad sending to the page, any publication.
`Terminé` of the mode: `brouillon complet, chaque [À COMPLÉTER] relié à un geste du propriétaire, coût du blocage chiffré, plafond de la grille rendu, page de tête au format court (§2 bis)`.

## 2 bis. Short output format in PREPARATION
Reason: in PREPARATION, most checks are "not done"; listing them all at the top buries the decision (blind test of 28/11/2026: a correct output, but where the pages to write came in section 3, after a 30-line grid). The owner must know in 30 seconds what to paste and what to do.
Head page, 25 lines at most, in this order:
1. What could not be read or done, with the cause (one line, transparency rule).
2. One-sentence verdict: `NON PUBLIABLE`, and the condition that blocks longest.
3. **Ready to paste today**: the pages and blocks written, each with its location in the store and its pointer to the appendix.
4. **The owner's first 5 actions**, in the order that unblocks: action, cost (in € with label, or INCONNU), what it unblocks. The following ones go in the appendix.
5. **Cost of waiting**: quantified when possible (sales of the lost window x margin per order from OFFRE.md, ESTIMÉ), otherwise "non chiffrable : il manque <data>, produite par <skill>"; written deadline of a season or holiday (`structure-boutique.md` §4 bis).
6. Grid cap in one line (`grille-100.md`, "Rendu en PRÉPARATION").
Appendices, in order: files read and dates; gaps between files; full texts; state of the pages; bundles and preselection; page check and consistency table; grid detail; planned A/B tests; `[À COMPLÉTER]`. A table only when it compares at least 3 lines of the same kind; never a list with more than two levels.

## 3. The owner refuses or delays the sample (or another blocking input)
1. Cost it with decision-business (optional skill, if installed: decision-business (not published)): cost of the input (e.g. a few sample units) against the revenue of the lost window (deadline of a season or holiday, calculated on the maximum delay).
2. Devil's advocate on the calculation.
3. Present the owner, who decides, at most 3 options:
   - A (recommended by default): order the sample, measure, film;
   - B: display the supplier's written measurement, labelled "mesure du fournisseur, non vérifiée par nous", written proof kept in the folder, and compensate the risk (free exchange or return for this cause) if the margin allows; the grid keeps 0 points on "Tailles";
   - C: honest pre-order page (written shipping date and conditions): legal HYPOTHÈSE to be validated, and impossible before the business is registered.
4. Write the decision and its date in the project's DECISIONS.md (by the owner or at their request), then apply.

## 4. Owner-only actions, in the order in which they unblock the page
1. Order the sample (money action).
2. Measure and film the sample in real use (or have it done).
3. Register the business before the first sale, obtain the SIRET.
4. Activate payment methods, give the list of those that are active.
5. Set the return address (country included), the validated delay and the return policy; obtain the supplier's written answer on charges at reception (shipping from outside the EU).
6. Subscribe to a consumer mediator (spend).
7. Test order on a phone, for each bundle.
Each day of delay has a cost written in the output when an occasion date exists (§2 bis, point 5). An action already done per the latest STATE.md or MON-ENTREPRISE.md is not relisted; an action without known cost carries INCONNU and where to read it.

## 5. What is not yet proven, and how to write it meanwhile
| Unproven element | In the publishable draft |
|---|---|
| Mechanism (e.g. "reste visible sous le casque") | Block absent, or labelled category argument; never an invented name |
| Central promise | Out of title and promise while its real photo is missing |
| Size | Section 3 above; never "taille unique" alone |
| Warmth, material, washing | Only what the label or spec sheet says; otherwise nothing |
| Delay | Range validated by the owner, labelled ESTIMÉ internally; two contradicting sources: the latest bound of each |
| Charges at reception (shipping from outside the EU) | Line removed while the supplier's written answer is missing; page NON PUBLIABLE (grid, blocker 12) |
| Seller's location | Never alone: with the shipping country, in the trust line; undeclared seller = line removed, blocker 4 |
| Image of the product worn | Real photo or nothing; generated image only lower down, discreet "Illustration" label |
| Warmth or category's no. 1 criterion | What the label or spec sheet says; otherwise nothing, and the comparison table goes |
| Usage time | Only if measured on the sample; otherwise not written |

## 6. Upstream file missing, or written before the pack
Normal case of a store started before the pack: OFFRE.md without a calculated §3, sections not numbered, MARQUE.md absent, upstream skill (ecom-offre, ecom-marque) written but not installed.
1. Read the file by the names of its sections, as the reading contract provides for an old study; quote its date at the top.
2. For each value the page will display (price, bundles, returns, delivery, number of variants, bonus), find the most recent dated decision that touches it (DECISIONS.md, retours.md, STATE.md). The most recent wins (§1, special cases), the gap is written with both dates. Examples of values that drift: return period, delivery threshold, number of models, promised bonus.
3. A value no file gives stays `[À COMPLÉTER : <value>, <skill that produces it>]`; the page does not calculate it (price, margin, preselection: never).
4. A bonus, gift or discount promised by an old file without proof of existence (bonus file, Shopify setting) is not displayed; a discount that makes one bundle cheaper than another (wheel, code) is flagged to ecom-offre as a self-cannibalising offer.
5. In the owner's actions: "refaire <file> avec <skill>", with what the redo unblocks (often: blocker 8 of the grid).
