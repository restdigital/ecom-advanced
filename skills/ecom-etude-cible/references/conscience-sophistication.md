# Measuring the awareness level and the sophistication stage

Version: 0.17.0 (history: CHANGELOG.md). Load for section 7 of the study (always). Both scales come from Schwartz (*Breakthrough Advertising*, 1966; book not opened, summaries read on 28/11/2026: ESTIMÉ); their crossing applied to e-commerce is taken from a course. Rule: MEASURE on the data, do not guess, and date the result.
In short:
1. Two awareness measures, never one: cold ad (C comments, forums) and arrival on the page (§ 1).
2. Pre-purchase sources only; targeted country and language only.
3. Market stage on 20 ads and 10 stores, checked by a second agent, dated (§ 2).
4. The awareness x stage crossing gives the ad format, the length and the proposed page type (§ 3).
5. Output of section 7: last line of the file.

## 1. Customer awareness level ("conscience" column of the coding)
| Level | Signs in the data | What the ad and the page do first |
|---|---|---|
| N1 Unaware | No lack stated before purchase; purchase for a planned occasion; comment telling a desire without naming a lack ("I need this for the trip") | Tell a life scene, not the product |
| N2 Problem aware | They name the problem; forum threads complaining | Name the cause, point to the culprit |
| N3 Solution aware | They compare families of solutions; "idea + occasion" searches | Comparison against their attempts, and why they failed |
| N4 Product aware | They hesitate between brands; "what's the difference with..."; "seen on social media" | Proof, mechanism, guarantee, offer |
| N5 Most aware | They know the brand, ask for a code | The offer directly, the delivery date |
Source rule: awareness is measured on PRE-purchase sources (comments under ads and videos, search suggestions, forum threads where people look for a solution). A review written after purchase is coded N/A, unless it tells the before ("seen several times on social media" = N4 on arrival).
A pre-purchase source that talks neither about the product nor its category (thread about costumes in general, about fogging): it is coded, counts for the cold ad only if it talks about the same job (same occasion, same problem), written separately ("other subject"); never for arrival on the page.
Two measures, never just one (the page visitor does not have the cold audience's level):
- **Cold ad**: the audience that sees the ad without having looked for it. Sources: class C comments under competitor ads, forum threads. With no comment at all: INCONNU; an inference is written separately, as HYPOTHÈSE, never in place of the measure.
- **Arrival on the page**: where the visitor comes from (video, product search, retargeting). Sources: verbatims telling of the discovery, product queries in search suggestions.
Method:
1. Code each pre-purchase verbatim with a level. The dominant level = the most frequent among the reliable ones, written as n/N, for each of the two measures.
2. Read 30 comments under the 3 oldest still-active competitor ads (an ad that runs a long time is probably profitable: ESTIMÉ (announced as common practice, without measurement)).
   - Code only comments that state a lack, a comparison or a question: question about the problem (N2), comparison (N3), question about brand, size, delay, product care (N4), request for a code (N5).
   - A laugh alone, an emoji or a "too funny" is a reaction, not awareness: N/A, counted separately as a thumb-stopping sign.
   - A comment hesitating between two levels is written with both ("N2 or N4") and counts for neither while the base is under 10.
   - If the free tools return 0 comments: `collecte.md` § 6 (the owner pastes the comments).
3. Look at what people type (Google and TikTok search suggestions, free): product query = N4; occasion query = N3 for the "gift" job.
4. Write both results as n/N with the label, the date and what each changes (cold: ad register; arrival: order and length of the page).
Hard rule: a hook that names the problem is never N1; showing the product in action before 3 s remains allowed in N1.
**Targeted country only.** A product that sells strongly in the United States may arrive too early in Europe: the audience has not yet learned what it is for (ESTIMÉ, a practitioner's finding). The level is therefore measured on sources from the targeted country and language; American comments only say what the market could become (HYPOTHÈSE, written separately). A dominant N1 in the targeted country = ads that educate, more expensive to convert: also flag it to ecom-recherche-produit ("demand" gate).
**Measure yes, apportion no (arbitration between two course benchmarks, 28/11/2026).** One benchmark advises, when scaling, to aim at all levels, otherwise the already-aware audience is exhausted with discounts; another benchmark from the same author says not to work on distribution by level before a very large volume, the algorithm itself distributing varied creatives (ESTIMÉ, announced by a course). Skill decision: the measured level always drives the hook type and the page length; no creative quota per level is set before a GAGNANT angle; in COMPLET mode before scaling, section 12 proposes at least one angle per level reachable in the country (N1 to N5, each with its counted scene or À TESTER), to widen the audience instead of discounting.
Consequence for reading the market: a static ad with a discount code that works at a competitor reaches an N5 audience that others (often big brands) have already educated; it does not prove the cold market is N5.

## 2. Market sophistication stage
| Stage | What you see | What is needed |
|---|---|---|
| 1 Virgin market | Few competitors, simple promises | A simple, direct promise |
| 2 Promise race | One-upmanship ("the most", "guaranteed") | Enlarge, quantify, dramatize the promise |
| 3 Saturated promises | Everyone promises the same, nobody believes it | A new, named mechanism |
| 4 Saturated mechanisms | Everyone has their "secret" | An amplified, more precise mechanism |
| 5 General distrust | Slashed prices, "scam" in comments, copies | Identity and belonging: the customer buys who they are |
Measurement method (about an hour, free tools):
1. Meta Ad Library by hand (and TikTok Commercial Content Library when the niche is played on TikTok, `analyse-concurrents.md` § 1), 20 to 30 minutes, market country, as many keywords as possible (category name, synonyms, occasions). Paid tools miss at least 30% of advertisers: ESTIMÉ (announced by a course).
2. Record 20 active ads and 10 stores: main promise (title, 1st sentence, text on the image), price, offer.
3. Rank each promise from 1 to 5. Check: a second agent ranks 5 randomly drawn promises without seeing the first ranking; the gap is written ("4 of 5 identical"). More than one gap out of 5, or no second agent: the stage comes out as ESTIMÉ, never as measured.
4. Market stage = the most frequent; also note the highest reached by the leader.
5. Signs that raise the stage by one: identical promises; bundle war; comments "same thing on AliExpress", "scam"; vocabulary "new", "V2", "original"; one-upmanship formulas everywhere on ads and pages (guaranteed, as seen on TV, limited time, last chance, new and improved): this is the noise of a market at least at stage 2, and as soon as everyone uses them, at stage 3. These formulas are counted in the reading; they never enter our hooks (§ 4 of SKILL.md). Decision: write both ("2 measured, 3 with the signs"); the highest stage drives the register of ads and page, because a promise too simple for the market burns money (rule 3 of SKILL.md).
6. Date it: a stage is only true at a date.
7. Another agent's reading: reusable if it is less than 14 days old and lists its ads and stores (advertiser, date, promise); otherwise redo it. Write its age and author. The 14 days is a *skill threshold, not validated on sales*, chosen because creatives decline in 2 to 3 weeks (ESTIMÉ, `ecom-ads/references/usure-innovation.md`). Recent but incomplete reading (advertisers and dates without each ad's promise): the stage comes out as ESTIMÉ, written "promesses non classées pub par pub", and the reading to redo goes into the 3 missing things.
8. Without access to the Meta library (no browser): stage = that of stores only, written "pubs non relevées", and angle filter 6 becomes "non vérifié".
Most frequent error: a stage 1 promise on a stage 3 or 4 market. A saturated market is not bad: saturation proves there is money, it requires a higher register. Title type per level and register per stage: `expert-ecom/references/copy/titres-et-formules.md` § 2 and § 3.

## 3. The crossing gives the format and the length
| | Young market (1-2) | Saturated market (3-5) |
|---|---|---|
| Low-awareness customer (N1-N2) | Life scene + simple promise | Content that tells and explains (article or "explainer" style) + named mechanism |
| Highly aware customer (N4-N5) | Product page + strong offer | Proof, amplified mechanism, guarantee, identity; offer as support |
Practical benchmark (ESTIMÉ, expert rule of the internal research of 28/11/2026, not measured): a funny, cheap impulse product sells mostly in N1 to N3; the offer (N5) serves retargeting and holidays.
**Proposed page type** (the study proposes, ecom-page-produit decides):
- visual product, understood in 2 s, N4-N5 customer: product page;
- many variants (flavors, colors, models): collection page;
- category unknown to the customer (dominant N1 on the category) or health and wellness: educational page. A product that creates its category: it defines the product before praising its benefit (definition, mechanism, how to use in 3 steps, uses by situation), price at the moment of the offer;
- market that compares (N3, stage 3 and above): listicle page of reasons;
- already established single-product brand: home page. Never for a store launching a single angle.
Benchmark drawn from 17 example pages of a course, screenshots 2024-2025 (ESTIMÉ: observed structures, no conversion figure).
- **One page per avatar**: as soon as 2 avatars each have a FONDÉE scene and different awareness levels, propose one page per avatar (same product, different angle and order). A competitor that scales sends its ads to distinct pages according to the targeted profile (seen in a monitoring demonstration, ESTIMÉ, one case).
Fictional example (for form, never an answer to reuse): insulated bottle, cold N3 on 18/40 reliable comments ("which one really holds 24 h?"), arrival N4 on 6/40; stage 3 measured on 20 ads. Consequence: cold ad = comparison against what they already tried, then named mechanism; page = proof of the mechanism, guarantee, short.

## What the study returns (section 7)
`conscience pub froide (n/N, dont fiables, ou INCONNU) + preuve [id] · conscience à l'arrivée sur la page (n/N) + preuve · stade du marché + date + nombre de pubs et boutiques relevées + âge du relevé · stade du leader · format de la pub, longueur et type de page proposés qui en découlent (un par avatar si deux avatars FONDÉS)`
