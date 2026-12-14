# Completed output templates (short examples with fictional products)

Version 0.20.0 (2026-11-29). Each template includes a short COMPLETED example. The products are fictional. Use the examples to understand the structure. Never copy their content. Full-length examples: `exemples/ETUDE-CIBLE-2026-11-28-fictif.md` (France) and `exemples/ETUDE-CIBLE-2026-11-29-fictif-us.md` (United States, English, EXPRESS). The scripts reported 0 errors for both.

Write the template lines in French: the scripts read their words. The text in brackets after a French term explains it; do not write it in the files.

## 1. Review file entry
`[A017] source | note/5 | date | fiabilité | texte copié tel quel` (rating out of 5 | date | reliability | text copied as is)
Examples include `[A004] amazon.com #4 | 3/5 | 2026-10-09 | fiable | holds a lot but the handle stitching came loose after a month`, `[A013] formulaire #212 | INCONNUE | 2026-11-02 | fiable | I almost did not buy because...` and `[C001] TikTok pub concurrente id 0007, 52 j'aime | INCONNUE | 2026-11-24 | fiable | does it slide when you turn tho`.

## 2. Coding table row
`| catégorie | scène | « verbatim exact » [id] | conscience | note |` (category | scene | exact quote [id] | awareness | note)
Example: `| OBJECTION PRODUIT | odeur de plastique | « strong plastic smell, my whole car stunk for days » [A015] | N/A | groupe=odeur |`
Possible notes include `plainte` (complaint), `général` (general), `groupe=<nom>` (group), `valeur=réachat|lot|unité` (repurchase, bundle, unit) and `réponse au formulaire` (answer to the form). Use one row per idea. A review expressing two ideas gets two rows.

## 3. BLOQUANT groups (at the top, before coding)
`<groupe> (mesure : <test filmé ou relevé> ; entre : <règle d'entrée>)` (measure: filmed test or reading; enters: entry rule)
Example: `finition (mesure : levage de 15 lb x 20 fois, filmé ; entre : sangle, couture, poignée qui lâche)`. After coding, copy the result from the script, for example `finition 3/13 négatifs fiables · 3/14 tous négatifs · 3/32 tous avis : non bloquant fragile`.

## 4. Objection row (section 5)
`| objection | famille 1-7 | *scène* n/N, dont k fiables | « verbatim » [id] | réponse | preuve | où | statut de la preuve |` (objection | family | scene count, k reliable | quote | answer | proof | where | proof status)
Example: `| Prix | 4, le bon prix | *prix* 1/32, dont 1 fiables | « 35 bucks for a fabric box seemed like a lot » [A014] | durée d'usage | comparatif | sous le prix | à produire |`

## 5. Angle row (section 12)
Use these columns in order: rôle, statut, raison d'acheter, désir, avatar, conscience, offre visée, verbatim, n/N, taille du public, preuve, filtres ratés (role, status, reason to buy, desire, avatar, awareness, targeted offer, quote, count, audience size, proof, failed filters). Assign FONDÉ (grounded) only with 5 reliable reviews. Otherwise use À TESTER (to test). Short example: `FROID | À TESTER | Courses debout dans un virage | ne plus ramasser les œufs | conducteur de SUV | froide INCONNU | INCONNU | « finally my groceries stay upright » [A003] | 1/32 | INCONNU | test filmé | 6 non vérifié`.

## 6. 30-minute deliverable (one-page express study)
```
Étude express, <produit>, <marché>, <date>, ecom-etude-cible 0.20.0
Base : <BASE SUFFISANTE | BASE FAIBLE> (<n> avis entiers fiables, <m> négatifs) ; biais : <sites qui dominent>
Verdict : <une phrase : on creuse / on ne creuse pas / à mesurer d'abord>
3 scènes les plus comptées : 1) <scène> n/N 2) <scène> n/N 3) <scène> n/N
BLOQUANT : <groupe, trois chiffres, verdict du script> ou « aucun mesurable (moins de 10 négatifs) »
Peur à lever avant achat : <verbatim + id>
À produire : <preuve, test filmé, question du formulaire>
Manque : <3 choses> ; gestes du propriétaire : <liste>
```
Completed example (three lines): `Verdict : à mesurer d'abord, la glisse passe le seuil. 3 scènes : glisse 7/32, odeur 3/32, couture 3/32. BLOQUANT : glisse 5/13 · 5/14 · 6/32, BLOQUANT.`

## 7. Post-purchase survey (3 questions, adapt to the market's language)
« Pourquoi as-tu acheté ? » / « Qu'avais-tu essayé avant ? » / « Qu'est-ce qui a failli t'empêcher d'acheter ? ». In English: « Why did you buy this? » / « What had you tried before? » / « What almost stopped you from buying? ». Deliver the survey ready to use without installing anything. The owner handles setup.
