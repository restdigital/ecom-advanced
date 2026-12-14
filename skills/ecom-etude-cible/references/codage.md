# Coding and counting (§ 1 and § 2 of SKILL.md, in detail)

Version: 0.17.0 (history: CHANGELOG.md). Load before filling in the `codage` table, and to reread another agent's coding.
In brief:
1. One review per line in `avis-bruts-AAAA-MM-JJ.md`, classes A (counted), C (apart), V and M (never) (§ 0).
2. Negative, reliable, general and value are four independent fields (§ 2); large volume: stratified sampling (§ 1 bis).
3. BLOQUANT groups fixed before coding (§ 3); three-figure verdict computed by `compter.py` (§ 3 bis).
4. Confidence of a scene = distinct sites among its reliable reviews (§ 4); words counted with the script (§ 5).
5. Only verbatims, hooks and questions go between « » (§ 6); rules by study section (§ 7).

## 0. Review file (moved out of § 1 of SKILL.md)
- New collection = new file `avis-bruts-AAAA-MM-JJ.md` dated at collection; the study cites the exact name of the file it counts. Update without collection: the last file, under its name.
- Line: `[A017] source | note/5 | date | fiabilité | texte`, on ONE line. The first word of the source = the site (`amazon.fr #3`, `formulaire #1043`); missing rating: `INCONNUE`; never an elision « [...] »: split into two fragments. An id is used only once.
- Classes declared at the top of the file. A: reviews, buyers' questions, forums, form, survey, calls, customer service and returns without name or e-mail; probably arranged review: `douteux (raison)`. C: comments under ads or posts. V: sellers and brands, competitor e-mails included. M: the owner's words. V and M never counted.
- Also at the top: reviews displayed per site (number, average rating, date, *négatifs tous collectés : oui/non*), basis of the displayed rate of § 3 bis.
- The « mot pour mot » (word for word) column is never translated; a translation goes beside it, labelled.

## 1. Units
- A review = the whole text of an author. A fragment = a piece of a review; N then counts fragments and states it at the top. The original review is noted in the source; unknown: say so at the top.
- A source = a site. Several messages from the same site = a single source for confidence.
- The thresholds (30 reviews, 5 reviews for a FONDÉ avatar or angle) can only be crossed with reliable whole reviews. In fragments, everything remains HYPOTHÈSE.
- **Base status** (at the top of the study; a status, not a fact label): *BASE SUFFISANTE* = 30 reliable whole reviews or more; otherwise *BASE FAIBLE*, and every count of the study is HYPOTHÈSE. Same definition everywhere (SKILL.md § 1, Output, grid line 3).
- **Skill thresholds** (seuils du skill): decision rules chosen by the pack, not facts. They are written *seuil du skill, non validé sur ventes*, never VÉRIFIÉ or ESTIMÉ, even when an operator benchmark inspired them. The 25% comes from a method arbitration. Full list:
  - base and avatars: 30 reliable whole reviews; 100 targeted in COMPLET; one third negatives; 5 reliable reviews for a FONDÉ avatar or angle;
  - BLOQUANT: 25% (a quarter); 10 negatives; 30 negatives (end of sensitivity); 5% (minority);
  - age and duration: 18 months (old review); 14 days (reusable record, no. 1 outdated); 7 days (gap between two records); 5 days (ad too recent to count); 60 days (redo the study);
  - volumes: 300 reviews, 150 negatives per site, 5 reviews per stratum (large volume, § 1 bis); 3 comments (objection that keeps returning under our ads); 10 form answers; 30 comments read for awareness;
  - time: 3 h (EXPRESS), 5 h (stop), 1 to 2 days (COMPLET).

## 1 bis. Large volume (site with more than 300 displayed reviews)
Common case with a leader. Coding 1,000 reviews by hand brings nothing more than a well-drawn sample; a badly drawn sample distorts everything.
- **Negatives (ratings 1 to 3)**: all collected up to 150 per site; they carry the BLOQUANT. Beyond that, stratified sampling as below.
- **Strata**: rating (1, 2, 3, 4, 5) x period (quarter of the review) x site. In each stratum, take the reviews in chronological order, one in k (k = displayed in the stratum / targeted), never the "most helpful" ones (extremes).
- **Target size**: 100 A reviews in COMPLET, of which at least one third negatives; at least 5 reviews per non-empty stratum, or the whole stratum if it has fewer.
- **At the top of the review file**: a table `site | note | période | affichés | collectés | k`. Without this table, the study is not a sample: it is written *échantillon non tiré (choix de l'agent)* and gives no rate on displayed reviews.
- **What `compter.py` knows**: nothing about weights. It recounts the file as it is (unweighted n/N) and computes the verdict on N, which stays cautious (negatives are over-represented there).
- **Rate on displayed reviews** (by hand, next to the group line): ê = sum, stratum by stratum, of (group complaints in the stratum x displayed / collected), written `· ê ≈ <x>/T avis affichés (pondéré, ESTIMÉ, calcul)`. It informs; it never changes the script's verdict.
- **Scene counts** (desire, pains, avatars): n/N of the file, with the mention *échantillon par couches, négatifs surreprésentés* at the top; a scene held mostly by negatives is never called "majority among buyers".

## 2. Negative, reliable, general, value
These four fields are independent: *reliable* (fiable) says whether the author is credible, *general* (général) says what they talk about, *negative* (négatif) says whether they complain, *value* (valeur) says what they bring in.
- **Word label and compound-word languages**: `*mot* n/N` counts the reviews whose text contains the whole word (s/x plural included). In German, Dutch and Nordic languages the customer writes compounds (« Plastikgeruch », « Hartplastik »): run `compter.py --sous-chaine`, which counts the word anywhere in the text, and write it in section 0. A word that is too short (« Box ») as a substring catches too much: use a coding scene instead.
- **Negative**: rating 1 to 3. Rating INCONNUE: negative only if the text describes a flaw, a disappointment, a return or a complaint; the coding line then carries `plainte`. Mixed sentence (good but flaw) = negative only when the rating is INCONNUE; with a known rating of 4 or 5, the rating decides: the review is not negative, but the complaint stays coded in its group (`groupe=`) and counts in « tous avis ». Advice, question, intended effect = not negative.
- **Reliability**: `fiable`, or `douteux` followed by the reason (duplicate, review for a free product, machine translation, no verified purchase, generic text, several reviews the same day, review displayed by the brand on its site). A doubtful one is kept and counted apart.
- **Age**: review from before a KNOWN change of supplier, version or product size: `douteux (ancienne version)` (removed from the reliable ratio, kept in all negatives). Review older than 18 months (skill threshold, not validated on sales) with no known change: `fiable ; ancien (plus de 18 mois)`; it counts normally. A BLOQUANT group where more than half the complaints are old writes it next to its ratios (*plaintes surtout anciennes : défaut peut-être corrigé, mesure sur l'échantillon d'abord*). Review date unknown: nothing to mark, say it at the top.
- **General**: forum message, advice or question about the category in general (« les gourdes fuient dans le sac »), not about a purchased product. The coding carries `général` in the note. Decision rule:
  - never `plainte`, never in a `groupe=` of the BLOQUANT, never in the ranking of product pains;
  - it counts in FEAR (in use), BELIEF, ALREADY TRIED, VOCABULARY or TRIGGER (PEUR, CROYANCE, DÉJÀ ESSAYÉ, VOCABULAIRE, DÉCLENCHEUR), and can found an objection to pre-empt on the page;
  - advice to avoid a problem proves a fear of the category, not a market flaw: it is written that way in the study.
- Quick test before each line: "has this author had THIS product (or the same item) in their hands?" No: `général`.
- **Customer value** (note `valeur=`, on at least one line of the review): `valeur=réachat` (they say they bought again, or the Shopify order shows it), `valeur=lot` (they took a bundle of 2 or more, or talk about it), `valeur=unité` (a single unit, often on promotion). Sources: review text, order export without names, form answer. Unknown: nothing. A store that scales lives on customers who come back and who take the bundle: their voice weighs more.
  - Sub-count written next to a count: `*scène* n/N, dont k fiables, dont r à forte valeur` (r = `réachat` or `lot` reviews), recounted by `compter.py`; always written right after `dont k fiables`, otherwise the script does not read it. Mandatory for the main desire (section 1) and for the scene that founds each avatar (section 2) as soon as a value is known; otherwise *valeur INCONNUE*, written once in section 7 or 2.
  - Decision rule: at equal count (gap of 2 reliable reviews at most), the avatar or desire with the highest r leads. An r never makes FONDÉ a scene under 5 reliable reviews.
  - Third-party reviews (competitors, marketplaces): value almost always unknown; only a written « j'en ai racheté » counts.

## 3. BLOQUANT groups (written in section 0 BEFORE coding)
A group = complaints settled by the same measurement or the same proof. The list is fixed before coding, each with its measurement and its entry rule in one line; it is what the reviewer checks.
- A complaint goes into the group whose measurement would settle it. A seam that pinches the nose = fit (a dimension settles it); a seam that rips = finish (a strength test settles it); « pas de relief, image plate » = visual conformity (photo of the product received).
- Two measurements for one complaint: two coding lines, one per group (`compter.py` only reads the first `groupe=` of a note).
- A new group discovered during coding: added to the list with the mention *ajouté pendant le codage* and its reason, before any ratio calculation.
- Forbidden: merging or splitting groups after seeing the ratios in order to pass or miss the threshold. A regrouping made after the fact is written with both calculations, before and after.

Starting list by product type (to adapt, never to fill by force):
| Product type | Starting groups and their measurement |
|---|---|
| Worn on the body (clothing, sock, beanie, jewellery, accessory) | fit (tape measure, min and max dimensions); visual conformity (unretouched photo of the product received against the visuals); material and comfort (measured thickness, feel, smell, itch); finish (seam, print after washing: wash test); announced performance (warmth, waterproofing: filmed test) |
| Object that functions (gadget, small appliance) | does not work or breaks (test over several cycles); run time; ease of handling and instructions; noise; conformity and safety (marking, GPSR: `expert-ecom/references/legal-vente-fr.md`) |
| Container, home, decor | leak or watertightness (filmed test); actual dimensions against photo (measurement); material and smell; sturdiness; cleaning |
| All products, in addition | delivery and lead time (order and receipt date); customer service and returns (actual reply time); price and perceived value (record of market prices) |
Care, cosmetics, wellness: no "effect" group measured by the agent; a reaction or tolerance complaint goes to the top as a viability signal (conformity), never as an angle.

## 3 bis. Verdict of a group (computed by `compter.py`, copied as is)
Three figures per group, on one line: `<groupe> a/b négatifs fiables · c/d tous négatifs · e/N tous avis`. a and c = complaints of the group among the negatives; e = A reviews coded in the group, negative or not; N = all A reviews of the file. The third figure says how many buyers complain, the first two only what the unhappy complain about.
1. **Threshold** (skill threshold, arbitration RC3 point 5): above if a x 4 > b or c x 4 > d.
2. **Fewer than 10 negatives**: no verdict, neither BLOQUANT nor « aucun BLOQUANT ». A group above the threshold is written *BLOQUANT non mesurable (n négatifs), à vérifier en priorité*; it is treated as a BLOQUANT (measurement on the sample due before any launch) and the collection of negatives goes into the final gaps. The other groups: *non mesurable*.
3. **Sensitivity, from 10 to 29 negatives** (fixed method): group above the threshold, remove 1 complaint from the group and add 1 negative outside the group, on both ratios; if it goes back under the threshold: *BLOQUANT fragile*, which remains BLOQUANT. Group under the threshold: add 1 negative in the group; if it goes above: *non bloquant fragile*, to watch in the next batch of reviews. From 30 negatives, no sensitivity.
4. **Absolute rate** (floor threshold, skill threshold): BLOQUANT with e x 20 <= N (5% of reviews or less): *BLOQUANT minoritaire*. It stays BLOQUANT (same measurement, same lifting), but it is treated as a PAGE objection at the button: never a viability signal, never the angle of a cold ad. When the review file header gives the number of reviews displayed on each site (dated record) and ALL the negatives of these sites have been collected, the line adds `· e/T avis affichés` (ESTIMÉ, calcul) and the 5% test is done on T; otherwise on N (the file, which over-represents negatives, gives a higher rate: cautious). Reading example: 4 size complaints out of 12 negatives of a product rated 4.8 on 300 displayed reviews = *BLOQUANT fragile, minoritaire* (4/300).
5. Each qualifier returned by the script (*non mesurable*, *fragile*, *minoritaire*) is written in the study, otherwise `compter.py` exits with code 1. They accumulate (*BLOQUANT fragile, minoritaire*).

## 4. Confidence of a scene (output of `compter.py`)
Distinct sites among the scene's RELIABLE reviews: ÉLEVÉE = 3 or more; MOYENNE = 2, or a single site that is the form or survey (answer to a question); FAIBLE = 1; AUCUNE = 0 (scene held only by doubtful ones or C lines).
- AUCUNE: the scene can feed a À TESTER proposal, never lead an avatar, a COLD angle ranked ahead of another, or a page headline.
- A theme may group scenes if this is written, with each scene's counts next to it.

## 5. Counting a word (lexical field, product name, search words)
- `*mot* n/N, dont k fiables`: `compter.py` counts the reviews whose text contains the whole word, s or x plural included. The word is written as in the reviews (with its accents); the form typed without accents is noted beside it, in italics, without a count.
- Language: in a study of France, a word found only in reviews in English is not a word of the French customer. Write after the count `, dont j en français` (counted by hand, the script does not read it); a word with j = 0 leads neither the headline nor a hook.
- Synonym: a suggestion word (*humour*) is never attached to the count of another word (*délire*). They are two lines, one with its count, the other at 0/N.
- Old count from another study or file, without a source line: never written `*libellé* n/N` (the script would read it); it is written `13 sur 28 (ancien, non recomptable)`, once, in section 0.

## 6. Quotes and output of `verifier_verbatims.py`
- Between « »: only the verbatims (with id), the proposed hooks and questions. Everything else (isolated word, search suggestion, decision sentence, old count, instruction) goes in *italics*.
- The script lists separately the sentences without id of fewer than 3 words: each one is a forgotten italic, to fix before delivering. Longer sentences and questions remain to check by hand: each must be a hook or a question of section 5 or 12.
- Error seen: quoting between « » the owner's instruction or a word like *pourquoi*; the script's list grows and the reviewer stops reading it.

## 7. Counting rules by section (outputs of SKILL.md)
- A heavily liked comment counts once; its reactions go in the source.
- An avatar rests on at least 5 reliable reviews that carry its trait; in fragments, no threshold is crossed (HYPOTHÈSE). Age, first name, income absent from the reviews: N/A or grounded HYPOTHÈSE. Minor user: the adult buyer leads.
- Biases written at the top: extremes over-represented, customer service and returns = problems, comments = non-buyers, form and calls = objection already overcome; dominant sources.
- Doubtful line quoted: « (douteux) » after the verbatim; V or M line: « (vendeur) » or « (propriétaire) », never presented as a customer.
- Section 3: no pre-purchase pain in the reviews: write *0/N douleur d'avant l'achat*, then the table titled *frictions d'usage*.
- Section 4: each box of the 4 forces lists its themes with their `n/N`, without adding them up; then fears before purchase and in use.
- Section 5: key = the family (1 to 7, `expert-ecom/references/copy/preuves-et-objections.md` § 2); product objections then purchase objections, blocking ones first; answers to the 3rd question, the survey and calls counted apart; store without sales: questions ready. List of negative ids (reliable, doubtful) copied from section 0.
- Section 6: each verbatim carries its **origin** (our customers / third parties). Product name: the customer's word for the product and the category, against the site's title (8 words at most); gap at the top.
