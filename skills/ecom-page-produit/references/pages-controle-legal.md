# Store pages, criteria, market legal, checks (detail of §3 bis, §4, §5, §6)

Read from SKILL.md §3 bis, §4, §5 and §6, before reviewing a store page, loading a market's legal rules or scoring a page.

## §8 Boundaries
- Offer, price, bundles, guarantee, delivery, post-purchase: ecom-offre. E-mails, SMS, review requests, after-sales, disputes: ecom-retention. Name, tone: ecom-marque. Study: ecom-etude-cible. Product: ecom-recherche-produit.
- Ads and test budget: ecom-ads. Feed: ecom-google. Legal of the sale: `expert-ecom/references/legal-vente-fr.md`. Long texts: optional skill copywriting-kit, if installed. Going live: publication-check (optional skill, if installed: https://github.com/horizonchapter/publication-check). Launch: decision-business (optional skill, if installed: decision-business (not published)).
- **Layout and visual style: design-horizon (optional skill, if installed: https://github.com/horizonchapter/design-horizon)**, after the texts and the first screen budget; this skill keeps the block order, the texts, the heights and the grid. Never: install, pay, publish.

## §3 bis Store pages
- Model decided first (star product or niche), built in the order of its §2; no ad to the home page; legal notice with "EI", terms of sale, returns, delivery, privacy, two-step withdrawal.
- Existing pages reread with text in hand (their §4 and `references/legal-fr.md`), never "OK" without rereading; missing pages all written; D211-2 box copied from the official source.
- Apps and speed: `references/applis-vitesse.md` (native first, one app = one measured gain, purchase = the owner); payment account and disputes: `references/confiance-et-paiement.md` §9.

## §4 Measurable criteria
- First screen at the levels of §1, in px, at 390 x 664 and in the in-app browser, two batches; about 80 words at most (ESTIMÉ); 16 px, price and conditions 14 px, labels 13 px; AA; 48 px button.
- Human 3-second test (what, how much for ONE, return, what you receive, when): 3 people outside the project, 2 of 3 right; simulated tests excluded from the score until calibrated.
- Contradictions: place, delay, cost, return, unit, numbers of reviews and customers read side by side on the product page AND the store pages; one primary action per screen.
- Speed: lab, no more than 10% regression against the base theme copy (method HYPOTHÈSE); web.dev thresholds on field data only.

## §5 Market legal and bans
- Load the legal rules of the market READ in the project: France `references/legal-fr.md`; other country: `references/marches.md` and `expert-ecom/references/legal-vente-fr.md` §8, risky words `expert-ecom/references/copy/mots-en-us.md`, `mots-en-gb.md` or `mots-autres-langues.md`; before a struck-through price, a review, a guarantee, a delay, an urgency, a split payment, a legal notice, a game, a known person, a claim, a comparison.
- Never: fake reviews, imported or filtered reviews, fake stock, fake countdown, cart timer, "X people are viewing", customer figure without proof, celebrity without a contract.
- Never: fake doctor, fake author, fake media, fake update date, fake press logo, health or slimming promise, rigged before/after, comparison with another use.
- Never: staged scarcity, struck-through price never charged, ticked paid option, unvalidated delay, hidden parcel steps, "no customs fees" without proof, misleading generated image.
- Never: "garantie" (warranty) for the legal right alone (France: L.121-4 10°, VÉRIFIÉ; elsewhere: written warranty with its conditions, Magnuson-Moss in the United States, non-excludable statutory guarantees in the United Kingdom, Australia and New Zealand), theme default text. Reasons: `expert-ecom/references/pratiques-refusees.md`; blockers: head of `references/grille-100.md`.

## §6 Checks
- HTML mockup: points lost and `[À COMPLÉTER]`, never a score; preview: score in % of applicable points, under 85% "test launch" at best; without a capture: ceiling only (`references/grille-100.md`).
- Before and after captures (390 x 664, in-app browser, full page, 1440 px) read as images; then owner's try on a phone from the ad preview (`references/premier-ecran.md`).
- From about 100 real visits, session recordings take precedence over any simulated test (`references/diagnostic.md` §1 and §4). State as of 28/11/2026: method replayed on mockups and one real first screen measurement; thresholds not calibrated, each gap in the first use is reported to the skill.
- Ranked A/B tests (image 1, title, preselected card, then no. 4), judged on profit per visitor, volume computed beforehand; native only from the Grow plan (`references/diagnostic.md` §5).

## §7 Which request, which files (old table)
Base of any request that writes or scores a page: `legal-fr.md` and the head of `grille-100.md` (13 blockers). Then 3 files at most; a cited section is read alone, in addition.
| Request | In addition to the base |
|---|---|
| New or redone product page; texts, description | `premier-ecran.md`, `offres-lots.md`, `types-produits.md` (`peu-de-texte.md` for texts) |
| Measuring or building the first screen | `premier-ecran.md`, `mise-en-oeuvre-shopify.md` |
| Page that does not sell, audit | `diagnostic.md`, the whole `grille-100.md`, `premier-ecran.md` |
| Store, legal pages, terms of sale; PRÉPARATION | `structure-boutique.md`, `confiance-et-paiement.md`, `arbitrage-et-preparation.md` |
| Reassurance, reviews, cart, payment, gift; bundles, Christmas | `confiance-et-paiement.md`, `offres-lots.md`, `mise-en-oeuvre-shopify.md` |
| Landing page, educational page, listicle, advertorial, collection | `pages-dediees.md`, `peu-de-texte.md`, `exemples-pages.md` |
| Theme, apps, slowness; photos, shot list, new type | `applis-vitesse.md` or `shot-list.md`, `types-produits.md`, `exemples-pages.md` |
All in `references/`. Counter-examples (what does not convert and why; never a model or a source; opened only for the example store itself or a diagnostic, never to write another product's page).

## Output
- PRÉPARATION: short format first (`references/arbitrage-et-preparation.md` §2 bis), detail in appendices. Otherwise, at the top: targeted level and remaining conditions, files read and their dates, dated gaps.
- Then: text of each block ready to paste; 3 promises and 3 titles; preselection line of OFFRE.md §3; shot list (in `strategie/`); page plan; first screen positions in px.
- Then: score out of 100 with points lost and N/A; page check; tests done and not done; remaining `[À COMPLÉTER]`; A/B tests planned with their volume.
- End: owner's actions in order, each with its cost (sample, mediator, EPR, EU responsible person, domain, payments, app, test order).
