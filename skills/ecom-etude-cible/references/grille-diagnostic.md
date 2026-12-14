# Diagnostic grid for a study (before delivering, and for rereading someone else's)

Version: 0.17.0 (history: CHANGELOG.md). Each line is answered yes / no / not verified. A "no" on a BLOQUANT line stops delivery. The grid complements the two scripts; it does not replace them.
In short:
1. Each line is answered yes, no or not verified; a no on a BLOQUANT line stops delivery.
2. The two scripts first, at the skill's version (lines 1, 2, 61); the grid does not replace them.
3. Lines A to E: evidence, sections, hard rules, compliance, delivery; F to I: additions of versions 0.14.0 to 0.17.0.
4. EXPRESS: reduced grid below, other lines *non vérifié (mode EXPRESS)*.
5. Refused practices: single list from expert-ecom, cited by its line.
**Reduced grid for EXPRESS mode** (`demarrage.md` § 1): lines 1, 2, 3, 6, 21, 22, 23, 26, 27, 28, 29, 34, 46, 47, 51, 52, 53, 54, 59, 61 and 65 (51 and 52 only if it is an update). The other lines are written *non vérifié (mode EXPRESS)*.

## A. Evidence
1. `verifier_verbatims.py` with 0 errors on the real files, not only `--test`. BLOQUANT.
2. `compter.py` with 0 discrepancies on the real files: each count written `*libellé* n/N`, each id list, the list of negatives and the group ratios are recounted; no percentage under 30 reviews. BLOQUANT.
3. The base status is written at the top: *BASE SUFFISANTE* (30 reliable full reviews or more) or *BASE FAIBLE* (fewer, or fragments: counts as HYPOTHÈSE), per the recount (`codage.md` § 1).
4. Source biases are written (which sources dominate the file).
5. External figures state their country and date (Baymard and Spiegel = United States, never presented as French).
6. Units written: full reviews or fragments; one source = one site; thresholds (30, 5) are only crossed with full reviews. BLOQUANT if the BLOQUANT or the sufficient base rest on fragments without saying so.

## B. Reading the customer
7. The dominant desire is named, with n/N and confidence (ÉLEVÉE, MOYENNE, FAIBLE, output of `compter.py`).
8. The 4 forces are filled in; the main anxiety has its answer AND its proof.
9. Each avatar has its previous attempts and why they failed, its spectator, and who pays / uses / decides; minor user: the leading avatar is the adult buyer.
10. The customer's language is recorded as is; no translated verbatim in the word-for-word column; each verbatim in section 6 carries its origin (our customers / third parties).
11. The product name is the customer's; any gap with the site title is at the top.
12. Section 6: 5 to 15 CUSTOMER words, one line each, with n/N in the reviews (of which reliable, of which in the market's language), the Google, Amazon and TikTok suggestions containing it (exact text, dated, or *non relevé* with the reason) and the Trends index with the compared terms; no synonym attached to another word; suggestions without a customer word listed apart, *non rattachées*; accented seeds recorded encoded in UTF-8, with and without accent; title head = suggestion containing the customer's name; volume INCONNU without Keyword Planner; no competitor brand (`collecte.md` § 5).
13. Awareness is given twice (cold ad, page arrival), from pre-purchase sources; with no base, INCONNU and the inference apart as HYPOTHÈSE; laughter alone coded N/A.

## C. Market
14. Sophistication stage measured, dated, with the number of ads and shops recorded and the check of 5 promises by a second agent (otherwise ESTIMÉ); if the signs push the stage up, both stages are written and the higher one drives the register.
15. The culprit is true and new; the mechanism is true, visible, specific to the product, otherwise N/A and the proof to go and get.
16. The 6 beliefs at most are written, each linked to a page block or an ad scene.
17. Section 11: 3 to 5 competitors chosen and justified (leader, 2 direct, 1 indirect, floor price), dated and sourced sheet for each, matrix, map, and 3 page decisions + 3 ad decisions with their proof. No competitor text or visual copied.
18. Competitor no. 1 per `analyse-concurrents.md` § 1: same product or same job, generalists and marketplaces excluded, distinct concepts counted, most recent record of the folder, dated; a single record, partial or outdated record stated as such.
19. The market price map is dated; no angle is led by price where we are more expensive.

## D. Angles and trust
20. Each angle passes the 8 filters of `angles.md`; those without 5 reliable reviews on 2 sites are À TESTER.
21. No angle or hook assigns a personal attribute to the reader. BLOQUANT.
22. Product used by a minor: no hook addresses the minor, no targeting is proposed on them. BLOQUANT.
23. No third-party verbatim (review or comment not from a customer of the shop) is proposed for display in quotes, attributed or presented as a review or testimonial. BLOQUANT.
24. No angle is already taken word for word by competitor no. 1 (without a record: not verified).
25. Each objection has its family (1 to 7, single key), its answer, its proof and its place; answers to « qu'est-ce qui a failli t'empêcher d'acheter ? » are counted apart, or the 3 questions are delivered ready if the shop has not sold.
26. The BLOQUANT defect is at the top with, for each group written before counting, its three figures (reliable negatives, all negatives, all reviews) and the verdict returned by `compter.py` (*non mesurable* under 10 negatives, *fragile* per the fixed sensitivity, *minoritaire* under 5 % of reviews: `codage.md` § 3 bis), its exact measure and who does it; never « aucun BLOQUANT » under 10 negatives. BLOQUANT.
27. No fake review, fake stock, fake timer, fake crossed-out price, fake post, fake comment, celebrity without proof or right. BLOQUANT.
28. Each angle has its role (FROID or PAGE); a FROID reassurance carries its exception sentence; FROID angles have their image 0 and 3 hooks from different families with their type number.
29. No performance untested on the sample (warmth, anti-fog, waterproofness, durability) in an angle or hook, unless marked CONDITIONNEL.
30. Each hook's type follows the measured awareness level, the register follows the stage; spoken hook sentence of 8 to 10 words, on-screen text of 8 words at most.
31. FROID angles ranked by reliable count, then total, then known margin; remaining tie written; FONDÉ only with 5 reliable full reviews on 2 sites or more.
32. The last DIAGNOSTIC-PUBS is cited (or *aucun angle testé*); each tested angle carries GAGNANT or MORT with date, metric and file; no MORT angle reclassified without the written reason.

## E. Delivery
33. The owner's instruction on avatar and hooks is cited with its date; without it, avatar and hooks go out as PROPOSITIONS. The *décisions lues* table covers DECISIONS.md, retours.md and STATE.md in full (`demarrage.md` § 4).
34. The mode (EXPRESS or COMPLET) is written at the top with its reason, and the skill version; in EXPRESS, sections not delivered carry *non faites, à faire avant le passage à l'échelle*; an update says of which file.
35. The 3 things still missing and where to find them are written at the end of the study.
36. Reread by an agent who did not do the study (independent reviewer, called per `demarrage.md` § 0; otherwise *relecture demandée le <date>, non faite* at the top): it reruns both scripts, draws 5 coding lines and rereads them against the original review (category, scene, group), and checks the complaint groups.
37. The live page was compared with the owner's decisions; each contradiction is listed and reported. Viability signals (image rights, trademark, compliance, supplier, generic product) are at the top.
38. A blocker that loses a dated window is written at the top with the deadline and what it costs.
39. Any quoted sentence that is not a verbatim is in italics: the output of `verifier_verbatims.py` gives no short word to italicise and lists only hooks and questions.
40. Verbatims from doubtful lines carry « (douteux) »; cited V and M lines carry « (vendeur) » or « (propriétaire) ».
41. Each section title carries the fixed number and name of § 3 of SKILL.md (reading contract).
42. Existing file not read in full, review file copied over, unpublished page, inaccessible source (login required): each is stated at the top with what was read instead.
43. No owner action done by the agent (sign-up, login, order, app install, address created); expected actions are listed at the end of the study.
44. After-sales tickets, form and survey answers pasted without name, e-mail, phone or address.
45. No training-course sentence quoted in the study; no course name presented as proof (a course benchmark = ESTIMÉ).

## F. Additions of 0.14.0
46. No data identifying a person in the review file or the study (name, full pseudonym, photo, age and town and measurement together); the source is written by site and thread (`collecte.md` § 1). BLOQUANT.
47. No hook rests on a formula of the saturated market (guaranteed, seen on TV, limited time, last chance, new and improved); they are counted as a stage sign in section 7. BLOQUANT if the formula is false (a guarantee, novelty or deadline that does not exist).
48. If competitor sources dominate: *plaintes sous-représentées (sources filtrées)* at the top; seeded comments, sorted invitations and probable imported reviews marked `douteux (raison)` (`collecte.md` § 1 bis); no « aucun BLOQUANT » drawn from them alone.
49. Each angle carries the type of its proof (demonstration, social proof, transformation, contrast, emotion) and the FROID angles cover at least 2 of them; an angle from another country has its scene counted in the targeted country.
50. Awareness level is measured on the targeted country; no creative quota per level before a GAGNANT angle; in COMPLET before scaling, one angle per reachable level is proposed. The *journal des ajouts* is dated, with no verbatim between « » or count (`demarrage.md` § 8).

## G. Additions of 0.15.0
51. Update: the old study is intact; section 0 carries the mapping of old numbers and the table of differences (section, before, now, cause); no old count without a source line in a section or at the basis of a ranking, ratio or angle (`demarrage.md` § 2 bis). BLOQUANT.
52. Update: what the current version requires and the old one did not have (image 0 and 3 hooks per FROID angle, role, status, targeted offer, search words, objection families, written groups) is done, or listed in the gaps at the end with the action that unblocks it.
53. No objection answer, proof, angle or hook contradicts an owner decision in the *décisions lues* table (unasserted performance, removed question, market, photos); each removal carries *retiré : décision du <date>*. BLOQUANT.
54. The BLOQUANT groups are written in section 0 before coding, each with its measure and entry rule; each complaint is in the group whose measure would settle it; no group merged or split after reading the ratios without both calculations (`codage.md` § 3). BLOQUANT.
55. No `général` line (forum or advice about the category) is counted as negative, as a product pain or in a group (`codage.md` § 2); the reviewer checks it on their 5 drawn lines.
56. Section 12 has the fixed columns of `angles.md` (Table of section 12); no angle with confidence AUCUNE or held by a single reliable review is ranked FONDÉ or proposed as a page title.

## H. Additions of 0.16.0
57. No skill threshold (full list: `codage.md` § 1) is labelled VÉRIFIÉ or ESTIMÉ: it is written *seuil du skill, non validé sur ventes* (`codage.md` § 1).
58. Reviews from before a known change of version or supplier are `douteux (ancienne version)`; a group where half the complaints are old says so (`codage.md` § 2).
59. No collection by a robot that sucks up a whole site, no login circumvention; survey or form via an app: trackers handled (app without tracker or behind consent) (`collecte.md` § 1 ter). BLOQUANT.
60. TikTok and Trends columns of section 6: dated record pasted by the owner, or *non relevé (geste du propriétaire)*; the title head never depends on a missing record (`collecte.md` § 5).

## I. Additions of 0.17.0
61. `--version` of both scripts returns the version of SKILL.md; otherwise the source scripts were used and the top says so (*copie installée périmée*) (`demarrage.md` § 0). BLOQUANT.
62. Main desire and scene of each avatar carry `dont r à forte valeur` (recounted by `compter.py`) when the value is known; at equal count, the avatar with the higher r leads (`codage.md` § 2).
63. Section 12 has the *taille du public* column (source, date, or INCONNU); it only breaks ties before margin and is never presented as proof of profitability (`angles.md`).
64. Site with more than 300 reviews: layer table at the top of the review file, or *échantillon non tiré*; no rate on displayed reviews without this table (`codage.md` § 1 bis).
65. Regulated category (cosmetics, supplement, health) written at the top with its obligations and who meets them; no health scene turned into an angle; no named comparison without archived proof of each criterion (`demarrage.md` § 6, `analyse-concurrents.md` § 4). BLOQUANT.

## Refused practices
The single list is `expert-ecom/references/pratiques-refusees.md`: a practice seen at a competitor or in a course is written « refusé : <ligne> », with the honest version from the « à la place » column. Line 27 of this grid: BLOQUANT if the study adopts one. The new practices of research H, I and J (hidden complaint comments, sorted review invitations, satellite pages, reuse of competitors' videos, third-party personal data in an ad...) are carried by expert-ecom, not here; this skill recognises them as collection biases (`collecte.md` § 1 bis) and cites them by their line.
Four practices seen in this skill's sources and not yet in the single list (proposed to the expert-ecom writer on 28/11/2026). Meanwhile they are refused here; as soon as expert-ecom carries them, they are moved from this file to `_archives/` with a written trace:
- displaying the name or comment of a celebrity without proof it is real or the right to use it (right to name and image);
- showing "handmade" manufacturing for a product you did not make;
- presenting another shop's views or sales as your own (imported reviews are already in the list, § 1);
- displaying on the page or in an ad a verbatim taken from a third party's review or comment (competitor, marketplace), in quotes or attributed, as if it came from one of our customers (L.121-4 point 28).
