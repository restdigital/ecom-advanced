# Detail moved from SKILL.md (ecom-google)
Text from before the shortening of 29/11; in case of discrepancy, SKILL.md prevails.

Read from SKILL.md §1, §2, §3, §4, §6 and §10, when the corresponding step starts. Text moved word for word.

## §1. How the Google operator thinks (8 decision rules, full text)
1. **Google harvests, it does not sow.** It serves those who are already searching. An impulse product sold by video finds its demand on Meta and TikTok; Google takes free listings and the brand first.
2. **The Merchant Center account is not replaceable.** A suspension is repaired on the same account; a new account risks being suspended in turn (VÉRIFIÉ, Google Ads help 9841640, read on 2026-11-28). So connect nothing until the site is clean.
3. **One figure everywhere.** Price, shipping, lead time, returns, identity: the same value on the page, at checkout, in the terms of sale, in Shopify, in Merchant Center and in emails. Most suspensions come from a mismatch, not from fraud (ESTIMÉ, testimonies).
4. **The title is the targeting.** In Shopping, you do not buy keywords: Google matches the query to the title. Customer's word first, never the brand in the first 3 words, the meaning in the first 70 characters, the space up to 150 filled only with proven or counted words, never stuffing (`flux-produit.md` §3).
5. **Nothing unverifiable in the feed.** Real GTIN or declared absence, no promise the sample has not proven, no crossed-out price without history.
6. **Not one euro without measurement checked the same day**: a test order, a conversion, the right value.
7. **Climb step by step**: free listings, brand Search, standard Shopping with manual CPC, automated bidding from 15 conversions over 30 days in Shopping and Search (VÉRIFIÉ, Google Ads help 6268637, opened on 2026-11-28; other campaign types: different thresholds, to read), Performance Max afterwards. Skipping a step makes the test budget pay for the algorithm's learning.
8. **The CPC ceiling is computed on the offer the ad shows** (the feed price, not the bundle preselected on the page): deliverable CPA (max CPA excl. VAT / (1 + surcharge of the targeted country: `references/marches-google.md` §4)) x expected conversion; observed average order value only after 30 Google orders. If the market bid is above, paid Shopping loses on every sale: stay free.

## §2. Order of work (detailed actions)
1. Read today (reading contract): `OFFRE.md` (price, bundles, delivery, guarantee), `MARQUE.md`, section 6 of the study (customer's words), `FICHE-PRODUIT` (regulated category?), the project's STATE.md and DECISIONS.md (cap, markets, opening, password; not written: question to the owner or options with consequences, no default country: `references/marches-google.md`), the project's `administratif/MON-ENTREPRISE.md` (business identity: name, country's legal identifier, address, tax regime; supporting documents filed alongside), then the real pages: delivery, terms of sale, returns, contact, legal notices. A missing file is stated at the top, with the skill that produces it.
   1a. Identity: it is read in the company sheet, never in draft legal notices: a SIRET present in the sheet and absent from the notices is a carry-over gap (action: copy the value), never "wait for the SIRET"; notices required per country (Ltd, GmbH, LLC...): `expert-ecom/references/identite-par-pays.md`; in France, "TVA non applicable, art. 293 B du CGI" written in the sheet = exemption established, never "TVA à confirmer" (other country: number and tax regime read the same way in the company sheet) (`merchant-center.md` §2, point 8).
   1b. Decisions: read STATE.md's "Décidé" block and ALL DECISIONS.md lines on price, shipping, returns and crossed-out price: a rule already given by the owner is carried everywhere, it is never asked again; two contrary decisions: the most recent by date wins, otherwise question to the direct lead, the owner only if the lead does not know; the agent copies it itself into the store's local files, reports to its skill any `strategie/` file of another skill, and leaves to the owner only the fields that only they can modify (`merchant-center.md` §2).
2. Choose the mode (`references/merchant-center.md` §1): a single PRÉPARATION condition is enough.
3. Fill in the consistency grid (`merchant-center.md` §2), 14 points across 7 places, plus the "written decision (date)" column; each mismatch is BLOQUANT, quoted with the sentence read and its file.
4. Feed: product export (Shopify, Products > Export, by the owner), otherwise file rebuilt today through the Shopify connector in read mode (`flux-produit.md` §8), then, from the repository root, `python -B scripts/controle_flux.py <chemin complet de l'export.csv>` (or, once the pack is installed: `python -B ~/.claude/skills/ecom-google/scripts/controle_flux.py`, README; old and new Shopify export headers accepted). A demonstration or draft written by the agent does not judge the store: the deliverable writes "flux non jugé" (feed not judged), never "0 BLOQUANT" in the verdict, and the real export becomes the owner's action no. 1 and a condition for leaving PRÉPARATION (`flux-produit.md` §8). Each BLOQUANT gets its fix.
5. Category, identifiers (GTIN, otherwise real MPN + brand, otherwise `identifier_exists=false`), titles, price and bundles: `references/flux-produit.md`; the `link` of each offer opens the product page, never an educational page, a listicle or an advertorial (`merchant-center.md` §2 bis). One rewritten title per product, each word passed through the filter of `flux-produit.md` §3 (proven fact or counted word); 80 true characters are better than 150 filled ones; length counted by script.
6. Google plan: current step (`references/google-ads-petit-compte.md` §2), missing gates, reference offer, max CPA reconciled line by line with the margin written in STATE or OFFRE (`google-ads-petit-compte.md` §3), CPC ceiling and target ROAS computed, budget within the cap cited with its file and line (not found = INCONNU, never taken from an example), date of the next review.
7. Write `strategie/GOOGLE-AAAA-MM-JJ.md`, with the numbered list of the owner's actions. The agent connects, creates, pays and requests nothing online.


### Sections of the `GOOGLE-AAAA-MM-JJ.md` deliverable (full text)
0. Verdict, mode, files read with their date, missing files.
1. Consistency grid: 14 points across 7 places, owner's written decision (date) alongside, each BLOQUANT mismatch with the sentence read.
2. Feed: export source and date, script output, fix for each BLOQUANT or À CORRIGER line.
3. Chosen category and attributes, with their label.
4. Titles: before, after, character count, study words used (`n/N`).
5. Images: check of the main image, metadata of generated images.
6. Google plan: current step, missing gates, reference offer, deliverable CPA, CPC ceiling against the market CPC benchmark, target ROAS, budget within the cap, review date.
7. Measurement: dated line of the last test-order check (value seen, shipping included or not, network check), or "pas faite" (not done).
8. Owner's actions, numbered, each with what they must see on screen.
9. Dated rules cited and their re-check date. A rule taken from this skill without reopening the page is written "VÉRIFIÉ (source secondaire : ecom-google 0.4.0, lu le 2026-11-28)"; one that decides a BLOQUANT or a euro is reopened the same day.

**Valid for every product**: the rules apply to every store; what changes by type (beauty, home, pets, fashion, gadget, product over €100, consumable, seasonal gift) is in `references/types-de-produit.md`. A rule that does not apply to today's product is said "non applicable: <why>". **Veteran's eye**: a campaign that does not convert is diagnosed in the order demand, economics, feed, page, measurement (`types-de-produit.md` §2); the skill says "stop" or "the product has no query" when it is true, instead of validating what exists. A real case that does not convert is never a model.

## §3. Decision gates (full text)
- **Connecting Merchant Center**: green grid, feed judged on the real export or the API, publication-check (optional skill, if installed: https://github.com/horizonchapter/publication-check) PASSE, password removed, test order done. Otherwise PRÉPARATION.
- **First euro at Google**: the 5 gates of `google-ads-petit-compte.md` §1. Otherwise "step 0: free listings, €0", with the missing gate.
- **Budget of a Shopping test**: at least 3 deliverable CPA of the reference offer per tested group (HYPOTHÈSE of method). A single formula: daily budget = test budget / number of days (at least 7), the number of days chosen so that 2 times this budget, the possible spend on a given day, fits within the rest of the cap; end date entered; 30.4 serves only to check a permanent campaign over a calendar month (`google-ads-petit-compte.md` §4). Beyond the rest of the cap after the Meta plan: "exceeds the cap, owner's agreement required".
- **Cut and reading of a finished test**: 3 deliverable CPA spent with no sale and no add to cart, group cut; adds with no sale, diagnose the page first. Test finished: ROAS read against three thresholds computed by a single formula (target margin 15%, 0%, -20%), one written extension only if cost per add to cart stays under 20% of the order value (`google-ads-petit-compte.md` §4 bis; a Meta trainer's benchmarks, ESTIMÉ, transposed: HYPOTHÈSE).
- **Target ROAS entered in Google** = break-even ROAS of the reference offer (ad VAT included) x (1 + surcharge), because the cost displayed by Google includes neither surcharge nor VAT; same value basis as the conversion sent (`mesure-google.md` §4).
- **Moving to PMax**: two thresholds side by side, 15 conversions over 30 days (Google, VÉRIFIÉ 6268637) then about 50 purchases and 7 profitable days in a row (agency, ESTIMÉ); the second decides on a small account (`performance-max.md` §1). Since October 2024, with no automatic priority of PMax over a standard Shopping, Ad Rank decides (VÉRIFIÉ 15535462): keeping both is valid.
- **Agency budget ($30 to $50 per day, ESTIMÉ, agency method)**: presented as a benchmark, never imposed; the owner's cap prevails and the gap is written down (`google-ads-petit-compte.md` §2).
- **Judging an automated bid or a PMax**: not before 6 weeks (PMax with feed: VÉRIFIÉ, help 13776350 opened on 2026-11-28; other bidding: HYPOTHÈSE of method), unless measurement is broken or spend absurd.

## §4. Edge cases and beginner mistakes
- Bundles as Shopify variants (Solo, Duo, Bande): each variant becomes a Google offer. Bundle of identical products: `multipack` required in France (VÉRIFIÉ, help 6324488); bundle of models to choose, or where each unit has its colour or size: in the feed only with an image of the bundle and the number in the title, otherwise the single unit only (`flux-produit.md` §5). "Compare at" price in Shopify: the app sends it as original price, so a crossed-out price (§6).
- Bundle preselected on the page (common ruling 4, §6), unit shown by the ad: the `?variant=` link must open the variant and price of the ad, otherwise "mismatched price", then risk of suspension (`merchant-center.md` §2, point 11).
- AI-generated photos decided by the owner: IPTC metadata kept, required by Google (VÉRIFIÉ, help 6324350); the image served by the store is checked, not the original file.
- Product close to a regulated category (ski goggle-glasses: probable PPE; cosmetic: responsible person in the EU and CPNP notification before sale; supplement: authorised claims only, ESTIMÉ): no promise of protection or care in the feed, documents in hand before connecting (`merchant-center.md` §4).
- Foreign-language category not confirmed by Google's taxonomy of the country: do not force it; let Google classify and write it at the top of the deliverable ("category left to Google, taxonomy <language> not read"), except clothing or an attribute depending on it (`flux-produit.md` §2).
- Category copied from a competitor: the category follows the object (a garment is never classed as ski goggles, 3550). A category or title word shared with a sensitive section ("masque": medical masks, long restricted by Google; "lunettes": PPE) is stated as a risk, with its countermeasure (`flux-produit.md` §2).
- Title test: simple version only (one title changed, 14 days, compared with the previous 14 days); never a copy of the same item in the feed, which Google classes as network abuse (VÉRIFIÉ 6150118; `flux-produit.md` §3).
- Sale or holiday: data sent 3 to 5 working days before (never more than 30), promotion 24 h before, `sale_price_effective_date` with time zone, otherwise UTC (VÉRIFIÉ 10878280 and 6324460; `flux-produit.md` §5). Opening after mid-January for a winter product: clean feed, free listings, Google budget kept for the next season (seasonal HYPOTHÈSE, Google Trends to read).
- Copycat site bidding on the store's name: brand Search and dated monitoring; a Google complaint targets only the brand written in the ad, with proven rights (VÉRIFIÉ adspolicy 6118; `google-ads-petit-compte.md` §5, file by ecom-marque).
- Several stores of the same owner: one Merchant Center account per domain; same email, same card or same manager link the accounts, a suspension can affect the others; never a new store connected to an already warned account; who manages which account, written in DECISIONS (`merchant-center.md` §3 bis). Automatic item updates enabled by default: state read at connection, feed price = page = checkout checked anyway (`merchant-center.md` §3, point 9); Google Ads suspended (suspicious payment, unpaid balance): `refus-suspensions.md` §2 bis.
- Reviews and proof: all reviews go into the review feed, negatives included; no review written by the store, imported from another site or generated (VÉRIFIÉ, help 6098512); customers, reviews and rating consistent on the page, in the feed and in structured data (`merchant-center.md` §2, point 12).
- Long lead time (5 to 15 working days) against neighbours delivered in 2 to 3 days: store quality rates lead time, delivery and return fees against other merchants (VÉRIFIÉ, help 14261098) and the click goes to the fastest (ESTIMÉ): written in the opportunity verdict, never hidden by a shortened lead time. Microsoft Ads (import of Shopping and feed): operator reflex from step 2, spending therefore owner's agreement (`google-ads-petit-compte.md` §2).
- Mistakes never to repeat: connecting an unfinished site then chaining re-reviews; invented GTIN, or `identifier_exists=false` on a product that has a code; PMax without conversions judged in 5 days; ROAS of a campaign living off the brand; surcharge and VAT forgotten in the CPA; CPC computed on the bundle while the ad shows the unit; description and photos copied from the supplier; new account after a suspension.

## §6. Crossed-out price and common rulings
Crossed-out price: single rule of ecom-page-produit (`ecom-page-produit/references/legal-fr.md`), applied to visuals and texts: new store, no crossed-out price before 30 days of actually charged price; on a bundle, write "X € de moins qu'à l'unité" (X € less than per unit); an owner's decision to show a crossed-out BUNDLE price (legal HYPOTHÈSE, so not "established as legal", common rule 3) is respected, cited with its date and flagged to be validated by a professional; a price-drop crossed-out price on a new store remains forbidden even if decided. Texts written by the skill use "X € de moins qu'à l'unité".
In the feed, `sale_price` and Shopify's "compare at" price are crossed-out prices; for the sale annotation in France, Google additionally requires a base price charged for at least 30 days out of the last 200 (VÉRIFIÉ, help 9017019, read on 2026-11-28). The Google rule is not a legal rule: in France, the reference price is the lowest of the 30 days before the reduction (`legal-fr.md`); both conditions are required. A bundle crossed-out price decided by the owner stays in Shopify and leaves the feed through a feed rule or supplemental feed, checked in the product detail (`flux-produit.md` §5).
Common rulings copied (same words as in the other skills; only the "Here" sentences are specific to ecom-google):
- **Lengths** (common ruling 2): product title on the page = 8 words at most. On-screen text of an ad = 8 words at most. Spoken hook sentence = 8 to 10 words. Here: the page title stays at 8 words, the Google title can go up to 150 characters (`flux-produit.md` §3, point 6).
- **Preselection** (common ruling 4): preselection = the card with the highest margin in euros per order among the bundles an ordinary buyer may want (often the middle one; never chosen at the lowest break-even ROAS), written with the calculation, then A/B test no. 3 decides; a written decision of the owner prevails (applied, margin gap noted). Here: it holds without a `variant` parameter; the ad and its calculations follow the feed offer (§1, rule 8).
- **Images** (common ruling 12): real photos first. Here: main feed image = real photo as soon as the sample exists (`merchant-center.md` §5).

## §10. Check before delivering (full text)
- Mode at the top; 14-point grid filled with the sentence read and the file of each place (content not copied from the supplier, consistent proof, GPSR and textile included); BLOQUANT mismatches listed with their fix; identity and VAT compared with the company sheet, no action waiting for a value already written.
- Script output attached (real export, or demonstration stated as such, "flux non jugé"); no BLOQUANT without a fix.
- Max CPA reconciled with the STATE margin in a table, item by item (charged shipping included as revenue, each item labelled, remaining gap quantified, under 10% of CM2); titles with no word or promise the study or sample does not prove.
- Category justified by the object, marked HYPOTHÈSE when two choices hold; each `link` opens a product page.
- Each Google rule cited with its reading date; past 2027-05-28, "to re-check" and page reopened.
- No euro planned without the 5 gates; CPC ceiling and target ROAS written on the offer the ad shows, surcharge included; cap held; owner's written decisions cited with their date, none asked again.
- Re-read as a beginner (each owner action doable in order) and as a veteran (the case that gets you suspended: a differing lead time, a crossed-out bundle price, a link opening the Duo, a Gmail email, a copy of an item to test a title).
- Every agency or course benchmark (budget, threshold, numbered case) written ESTIMÉ, beside the Google rule or the cap, never instead of it.

## Headings, introduction and references (original text of SKILL.md, §0 and §7)
# ecom-google (0.9.0, not validated on real data)

Google serving the store, without premature spending: a clean Merchant Center before opening, an error-free feed, then Google Ads step by step. Single deliverable: `strategie/GOOGLE-AAAA-MM-JJ.md`.
**In 1 minute**: (1) read identity, price, shipping, returns in the store's files; (2) consistency grid then `scripts/controle_flux.py` on the export (it also flags EN, DE, FR, ES, IT health claims, result promises and keyword stuffing); (3) €0 as long as a BLOQUANT remains; (4) paid only after the 5 gates, one country at a time, the largest first (Germany before Austria, United States before Canada: `references/flux-multi-pays.md`); outside France: identity `expert-ecom/references/identite-par-pays.md`, surcharge and country rules `references/marches-google.md`, PMax only if the calculation of `references/pmax-petit-budget.md` §1 passes.

## 0. Head of reply
1. The routing line is written by expert-ecom, loaded with this skill; ecom-google adds none.
2. Before work: `Terminé = GOOGLE-AAAA-MM-JJ.md avec le mode (PRÉPARATION, RACCORDEMENT, PILOTAGE), la grille de cohérence remplie endroit par endroit avec la décision écrite du propriétaire et l'identité lue dans la fiche entreprise, la sortie de controle_flux.py (export réel, fichier rebâti par l'API, ou démonstration et brouillon dits « flux non jugé »), le CPA rapproché de la marge du STATE, l'étape Google actuelle et sa porte suivante, chaque chiffre étiqueté`.
3. Verdict in one sentence, true even if unwelcome ("Google n'est pas ton premier canal payant ; ton Merchant Center, si : propre avant l'ouverture, il donne des fiches gratuites à 0 €").

## 1. How the Google operator thinks (8 decision rules)
## 2. Order of work (the actions, in order)
### Sections of the `GOOGLE-AAAA-MM-JJ.md` deliverable (fixed numbers, read by the other skills)
## 3. Decision gates
## 4. Edge cases and beginner mistakes
## 5. What we refuse, and why
## 6. Crossed-out price and common rulings
## 7. References to load at the right time
- `references/merchant-center.md`: modes, consistency grid (own content, proof, GPSR, textile included), feed landing page, connection actions, business information, images, reviews, store quality; before any connection and at every change of price, shipping or returns.
- `references/flux-produit.md`: category, Shopping titles, GTIN, crossed-out price, promotions, bundles, labels; before the script and for each new product.
- `references/refus-suspensions.md`: refusal, warning, Merchant Center or Google Ads suspension, routine of an online account.
- `references/marches-google.md`: any country, currency, tax, multi-country, surcharges, feed by market; `references/niches-etendues.md`: niche outside the 8 types (load with `types-de-produit.md`).
- `references/google-ads-petit-compte.md`: gates, ladder and step 0 thresholds, Microsoft Ads, market CPC benchmark, reading a finished test (§4 bis), reflexes of a delivering account (priorities, item ids, impression share, margin value), reference offer, margin reconciliation, invoice of a micro-business under VAT exemption, CPC ceiling, target ROAS, budget, seasonality and data exclusions, starting negatives, CSS, YouTube, season, opening the account without leaks (§9); before any paid plan and before account creation.
- `references/performance-max.md`: as soon as the word PMax is said. `references/pmax-petit-budget.md`: small budget, calculation before creation, step by step, day 0 to 42 calendar. `references/flux-multi-pays.md`: second country, currency or language, step by step and consistency table.
- `references/mesure-google.md`: basic Consent Mode, tag, test order, network check, value basis; before the first euro and after every app or banner change.
- `references/types-de-produit.md`: variants by product type, "why Google does not convert" diagnosis, counter-example.
- `references/diagnostic-google.md`: "why Google does not sell", repair order of a stagnating account (feed, titles, segmentation, budget), weekly audit.
- Base: `expert-ecom/references/copy/titres-et-formules.md` (title check, with the Google limits above), `expert-ecom/references/glossaire.md` §6, `expert-ecom/references/legal-vente-fr.md` (regulated category), `expert-ecom/references/regles-datees.md`.

## 10. Check before delivering
