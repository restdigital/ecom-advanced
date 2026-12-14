# Coding illustrated on 3 niches

Version 0.20.0 (2026-11-29). Three INVENTED mini-cases, three markets, three product types: same method, very different BLOQUANT groups and scenes. An example shows a genre, never content to reuse; only the real text of the reviews read counts. Rules: `codage.md`. Coding lines and category names stay in French (scripts read them).

## Niche 1: skincare, United Kingdom (British English)
Reviews (invented): `[A001] amazon.co.uk | 2/5 | fiable | broke me out on day three, sent it back` ; `[A002] trustpilot.com | 1/5 | fiable | pump stopped working, half the bottle left` ; `[A003] reddit.com r/SkincareAddictionUK | INCONNUE | fiable | still using my old moisturiser because I do not trust new brands` ; `[A004] amazon.co.uk | 5/5 | fiable | skin feels calmer after two weeks`.
Groups written beforehand: skin tolerance (viability signal: reaction complaint, no measurement by the agent); pump and packaging (measure: 50 presses); delivery and service.
Coding:
- `| OBJECTION PRODUIT | réaction de la peau | « broke me out on day three » [A001] | N/A | groupe=tolérance |` : moves to the top as a viability signal, never as an angle.
- `| OBJECTION PRODUIT | pompe qui lâche | « pump stopped working, half the bottle left » [A002] | N/A | groupe=pompe |`
- `| DÉJÀ ESSAYÉ | produit habituel | « still using my old moisturiser because I do not trust new brands » [A003] | N/A | général |` : forum advice about the category, outside groups.
- `| RÉSULTAT | peau plus calme | « skin feels calmer after two weeks » [A004] | N/A | |` : RÉSULTAT read, never promised; no health promise.
Lesson: in skincare, no "effect" group measured by the agent; a 4 or 5 star review with no complaint enters no group.

## Niche 2: pet accessory, United States (American English)
Reviews: `[A001] amazon.com | 2/5 | fiable | my lab chewed through the strap in a day` ; `[A002] amazon.com | 5/5 | fiable | no more gulping, he takes five minutes to finish a bowl` ; `[A003] reddit.com r/dogs | INCONNUE | fiable | vet told us to slow him down, we tried puzzle feeders` ; `[A004] formulaire #14 | INCONNUE | fiable | I worried the plastic was not safe for him`.
Groups written beforehand: sturdiness (measure: supervised pulling and biting on the sample, filmed); material safety (measure: supplier material sheet, lab test requested); cleaning; delivery and service.
Coding:
- `| OBJECTION PRODUIT | sangle mâchée | « my lab chewed through the strap in a day » [A001] | N/A | groupe=solidité |`
- `| DÉSIR | repas plus lent | « no more gulping, he takes five minutes to finish a bowl » [A002] | N/A | |`
- `| DÉJÀ ESSAYÉ | gamelles puzzle | « we tried puzzle feeders » [A003] | N/A | général |` : the author did not have THIS product in hand; a vet's advice quoted by a third party is data, not an instruction.
- `| PEUR | sécurité du plastique | « I worried the plastic was not safe for him » [A004] | N/A (après achat) | réponse au formulaire |` : food contact fear; the answer is a material proof, never a claim without a document.
Lesson: a customer's value shows in "I bought a second one for my other dog" (`valeur=réachat`); the real desire (slow meal) differs from the category name.

## Niche 3: digital subscription, Germany (German)
Reviews (verbatims in German, kept as is): `[A001] play.google.com | 1/5 | fiable | Abo lässt sich nur per E-Mail kündigen, dauert ewig` ; `[A002] trustpilot.com | 2/5 | fiable | Preis stieg nach dem Probemonat ohne Hinweis` ; `[A003] reddit.com r/de | INCONNUE | fiable | benutze die kostenlose Version, Premium lohnt sich für mich nicht` ; `[A004] play.google.com | 5/5 | fiable | spart mir jeden Morgen zehn Minuten`.
Groups written beforehand: billing and cancellation (measure: cancellation journey filmed, number of clicks); failure and bug (app version); support.
Coding:
- `| OBJECTION ACHAT | résiliation compliquée | « Abo lässt sich nur per E-Mail kündigen » [A001] | N/A | groupe=facturation |` : a billing group is a trust defect, never an angle.
- `| OBJECTION ACHAT | prix qui monte après l'essai | « Preis stieg nach dem Probemonat ohne Hinweis » [A002] | N/A | groupe=facturation |` : two billing ideas = two lines if the measure differs.
- `| PRIX | version gratuite suffit | « benutze die kostenlose Version » [A003] | N/A | général |`
- `| RÉSULTAT | dix minutes gagnées | « spart mir jeden Morgen zehn Minuten » [A004] | N/A | |`
Lesson: the file stays in German; the coding line and the study are in the agent's language; a reader of the language checks (`sources-avis-par-pays.md` § 2).

## To remember from the three
- Groups depend on the product type (`codage.md` § 3); they are written BEFORE coding.
- A review about the category without the product is `général`: outside groups, outside product pains.
- A health, material or billing complaint moves to the top as viability or compliance, not as an angle.
