# Criteria by niche: what you measure, what you test, what kills

Version 0.6.0, written on 2026-11-29. Load with `niches-etendues.md` (entry rule, flags, season) as soon as the niche is known. Here, what `niches-etendues.md` does not say: the question that settles the niche, the niche-specific sample test (gate 4), what you count in 1 to 3 star reviews, and the saturation sign. Everything is ESTIMÉ (operator rule): a real result from the product sheet prevails. No market or status here: `recherche-par-marche.md`. A niche absent from the list: take the closest line and say so.

## 1. The starting price threshold, valid everywhere
Minimum landed price of a paid test = (parcel landed cost + payment + returns provision) / (1 - targeted margin share); in practice, run `scripts/porte2.py` and read the break-even ROAS: above 2 on the lead tier, a cold ad has little chance (operator HYPOTHÈSE, `validation-5-portes.md` §2). Rule of thumb to rule out fast: customer price below 3 times landed cost (purchase + shipping + duty, before payment and ads) = almost always ROUGE (red) on paid; between 3 and 4 = to calculate; above 4 = room for manoeuvre (operator HYPOTHÈSE, to recalibrate after 3 products). A product that fails this threshold sometimes passes as a bundle (`ecom-offre`): say so, do not set the price.

## 2. Table by niche
| Niche | Question that settles it | Sample test (gate 4) | To count in 1 to 3 star reviews | Saturation sign |
|---|---|---|---|---|
| Jewellery and accessories | does the finish withstand a close-up and 2 weeks of wear? | wear 7 days including a shower; colour after sweat; nickel test with kit; weight weighed against the listing | "ternit" (tarnishes), "allergie", "taille" (size) | 30 listings with the identical photo on the marketplace |
| Kitchen and tableware | time or space saving demonstrable in 5 seconds? | 10 dishwasher cycles; smell when hot; food contact: supplier document read | "odeur" (smell), "déforme" (deforms), "rouille" (rust) | the product is in big retailers' permanent promotions |
| Non-medical health and wellness | is a promise without health claim still sellable? | 5 days of use; read the label: no unproven promise | "sans effet" (no effect), "douleur augmentée" (more pain) | ad whose whole text is a claim |
| Sport and outdoor | is the usage precise (visible mechanism)? | use in real conditions (cold, rain); seam and closure under load; size measured | "taille", "se décolle" (comes unstuck), "casse en 2 sorties" (breaks in 2 outings) | category dominated by 3 established brands |
| Auto and motorbike | does exact compatibility fit in a readable list? | trial on the cited model; mounting after 100 km | "ne va pas sur mon modèle" (does not fit my model) | vague compatibility at all advertisers |
| Garden and outdoor | does the parcel stay small and sturdy? | weighing and packed dimension; 48 h rain test; UV if outdoor | "casse au transport" (broke in transit), "rouille" | season over: search volume under half of peak |
| Baby and child | do compliance documents exist BEFORE ordering? | test report read and dated; small parts; smell; pull test | "petite pièce" (small part), "odeur chimique" (chemical smell) | the whole market is in an old, reassuring brand |
| Electronics and accessories | is a radio, battery or charging standard written? | full charge; temperature after 30 min; capacity measured against the listing | "ne charge pas" (does not charge), "chauffe" (heats), "batterie faible" (weak battery) | half-price copy found in under 6 weeks |
| Fashion and shoes | is size settled without return (measured guide, 2 listed sizes)? | 3 washes; tape measurements; fitting by 3 people of different sizes | "taille trop petite" (too small), "tissu fin" (thin fabric), "couleur différente" (different colour) | returns announced above 25% at advertisers |
| Pets | is the material in contact with the animal and food proven? | smell; sturdiness under chewing; tipping test; substances requested in the quote | "le chien l'a cassé" (the dog broke it), "odeur" | the product is copied by supermarket brands |
| Beauty and care | responsible person, safety report and notification before sale? | skin trial on at least 3 people; ingredient list read | "irritation", "effet nul" (no effect) | identical claims at 10 advertisers |
| Gifts, personalised | does the manufacturing time meet the deadline? | personalisation proof; real end-to-end lead time | "arrivé trop tard" (arrived too late), "faute d'orthographe" (spelling mistake) | December with no deadline displayed at competitors |
| Expensive products (over €300) | can trust be proven (guarantee, financing, verified reviews)? | 14 days of use; contact with supplier support | "support absent" (no support), "panne" (breakdown) | a single major advertiser, surviving through its brand |
| Consumables and subscriptions | is a 2nd purchase measurable before opening? | use until depletion; container duration measured | "ne dure pas" (does not last), "goût" (taste), "intolérance" | repurchase price below acquisition cost at everyone |
| Add-on digital products | is the value delivered without human after-sales service? | purchase journey from scratch, refund test | "ne marche pas sur mon appareil" (does not work on my device) | free equivalent found in 10 seconds |
| Home and decor | does the object change a room in one photo? | colour under 2 lights; measurement; stability; smell | "couleur différente", "plus petit" (smaller) | category covered with identical ambience photos |

## 3. How to use it
1. Skill action 1: read the niche's line, note the question that settles it in the sheet (section 0) with today's answer or "non réponse" (no answer).
2. Gate 4: the line's test adds to the protocol of `sourcing.md` §4; a negative result on this test is a presumed BLOQUANT (same rule as the BLOQUANT defect of SKILL).
3. Review study: the words of the "To count" column are counted as n/N (`ecom-etude-cible`); more than 25% of the same defect = BLOQUANT.
4. Saturation: a sign from the last column = gate 3 ORANGE at best, written mechanism or bundle required.
5. A niche where the settling question stays unanswered after gate 1: verdict "À TESTER sous condition", condition = the proof that settles it.

## 4. Edge cases
- Product covering two niches (home object for a pet): both lines, the strictest wins for test and compliance.
- Niche absent from the 16: take the line of the closest object and add a "test specific to this product" line in the sheet; propose it to the pack maintainer as an addition.
- Product with its own regime (cosmetic, electrical, toy, food contact): `expert-ecom/references/reglementation-par-type.md` before any test.
