# Step-by-step routes: 30 minutes, 2 hours, 1 day

Version 0.20.0 (2026-11-29). Load first, before any other file. A beginner knows what to do first within one minute: choose your line below, follow the steps in order, do not skip. Durations = skill threshold, not validated on sales (a slow agent or a closed source doubles them).
Choice rule: product never studied and no review in hand = 30 min first, then the rest. Money on the table (ad budget, stock) or stage 3 and above = 1 day. The mode written at the top of the study is EXPRESS (30 min and 2 h) or COMPLET (1 day); section details are in SKILL.md § 3.

## A. 30 minutes: express study on 30 reviews (verdict "dig further or not")
1. (3 min) Write `Terminé = ...` (SKILL.md § 0). Read product, price, market in the store's files; absent: ask the owner and write the hypothesis.
2. (15 min) Collect 30 whole reviews in ONE language and ONE market: 20 on the page of the product or competitor no. 1 (sorted by ascending rating), 10 on a forum or Reddit (`collecte-par-marche.md`). At least 10 negative. One line per review, text copied as is (`gabarits.md` § 1).
3. (7 min) Write the BLOQUANT groups (4 lines: name, measure, entry rule), THEN code one line per idea (`gabarits.md` § 2).
4. (3 min) Run `compter.py` and `verifier_verbatims.py`, correct until 0 discrepancy.
5. (2 min) Return the short template (`gabarits.md` § 6): verdict, the 3 most counted scenes, any BLOQUANT, what is missing.
30 min output: status *BASE SUFFISANTE* (30 reliable reviews) or *BASE FAIBLE*, every count as HYPOTHÈSE if weak. No angle is ranked GAGNANT; only "to test" is proposed.

## B. 2 hours: full EXPRESS (sections 0, 3, 5, 6, 7, 12, 13)
1. Steps 1 to 4 of A, with 60 reviews including 20 negative, including 10 of class C (comments under ads) and 5 buyer questions if the site shows them.
2. Section 5: one line per objection of families 1 to 7, with the proof to produce (`objections-confiance-fr.md` for France, `sources-avis-par-pays.md` § 3 elsewhere).
3. Section 6: ten verbatims, the product name as the customer says it, the search words (`collecte.md` § 5).
4. Section 7: awareness of cold ad and of page arrival, `n/N` or INCONNU (`conscience-sophistication.md`).
5. Section 12: at least one FROID angle and one PAGE angle, image 0 and 3 hooks of different families for FROID, as proposals.
6. Checks at 0, reduced grid (`grille-diagnostic.md`), proofreading requested.

## C. 1 day: COMPLET (16 sections)
1. Steps of B with 100 targeted reviews, one third negative, at least 3 distinct sources (marketplace + forum + comments), form and survey ready (`collecte.md` § 2 to § 3 bis).
2. Competitors: sheet of no. 1, dated record, market price (`analyse-concurrents.md`).
3. Sections 1, 2, 4, 8 to 11: `methode-expert.md`, one section after another, each with its proof or N/A.
4. Section 14 (new angle) if the market is saturating (`angle-neuf-usure.md`), section 16 (owner's intuitions).
5. Checks, full grid, proofreading by another agent (independent reviewer).

## D. Updating a study (30 min to 2 h)
No new collection: `demarrage.md` § 2 bis. New collection: new dated review file, old study untouched, original mode kept.

## E. The 6 breakdowns that cost the most time (seen while playing through an American case)
- Quoting a piece of verbatim without id in section 0: `verifier_verbatims.py` returns it FAUX. Write in *italics* everything that is not a full verbatim with id.
- Writing a group verdict from memory: copy `compter.py` output word for word, qualifiers included (*fragile*, *minoritaire*, *non mesurable*).
- Counting a word the customer does not say: the script returns 0/N, the word becomes "seller's word, to avoid" (`codage.md` § 5).
- Filing a complaining 4 or 5 star review among the negatives: the known rating decides (`codage.md` § 2); the complaint stays coded in the group, counted in "all reviews".
- Setting the groups after seeing the ratios: forbidden. Write the groups BEFORE the first coding line.
- Mixing two markets or two languages in one file: one review file per market and per language.

## F. Why an already-made study does not work (veteran's diagnosis, 5 questions)
1. Did the reviews come from a single site or only from the competitor's buyers? (bias, `collecte.md` § 1 bis)
2. Was the BLOQUANT measured on the sample, or only read in reviews?
3. Was the angle a reassurance sent as a cold ad? (`angles.md`, PAGE role)
4. Was the market at stage 3 or 4 with a stage 1 promise? (`conscience-sophistication.md`)
5. Is the study more than 60 days old or does it predate a change of product, price or competitor no. 1? (`demarrage.md` § 8)
