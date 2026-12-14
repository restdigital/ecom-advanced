# Collecting reviews, market by market and language by language

Version 0.20.0 (2026-11-29). Complements `collecte.md` (order of source value, legal) and `sources-avis-par-pays.md` (list of sources for 16 markets). Here: concrete STEPS to read and copy, with no paid tool. Every interface step below is ESTIMÉ (operator habit, pages not reopened that day): open the source, observe, and write the date in the header of the review file. Source closed or behind a login: *inaccessible (reason)*, a step for the owner. Legal: `collecte.md` § 1 ter; manual reading, no scraping.

## 1. Rules for any collection
- One review file per market AND per language (`avis-bruts-AAAA-MM-JJ-<pays>.md`). Verbatim never translated; the translation goes next to it, labelled.
- Target quotas in EXPRESS: 30 full reviews, 10 of them negative; in COMPLET: 100, one third negative, at least 3 distinct sources. Fewer than 10 negatives: widen the collection before any verdict.
- The studied product has few reviews: read the 3 direct competitors (same use, same price within 30 %), and write it at the top (*neighbouring products*).
- For each site note the number of reviews displayed, the average rating, the date, and whether all negatives were read.

## 2. Marketplaces
| Source | Step (ESTIMÉ) | Trap |
|---|---|---|
| Amazon.com (US English) | product page, reviews link, filter 1 to 3 stars, then read "most recent"; repeat with "verified purchase" | products grouped by variants: reviews of another variant count as neighbouring-product reviews; free-product reviews: `douteux (produit offert)` |
| Amazon.co.uk (British English) | same step; note British vocabulary (boot, trainers, hoover) in the lexical field | the review may come from another country in the Amazon family: note the site displayed |
| Amazon.de (German) | same step; read reviews in the language; an automatically translated review is `douteux (traduction automatique)` | keep "Rezension" untranslated in the copied text |
| Walmart, Target, Etsy, Otto, Allegro, Mercado Libre | filter by rating; same quota | syndicated reviews (same text on several sites): count only one |
Markets in other languages: same step, a reader of the language is mandatory (`sources-avis-par-pays.md` § 2); otherwise *inaccessible (language)*.

## 3. Shop and brand reviews
- Trustpilot: the brand's page, filter 1 to 3 stars, also read the brand's replies (reply time is a fact for the delivery and service group). A young brand has few reviews: say so.
- Review pages on a shop's own site: `douteux (avis affiché par la marque)`, never on their own.

## 4. Discussions
- Reddit: search `<produit> review`, `<produit> worth it`, `<catégorie> regret`; read whole threads, copy one author's whole comment. Advice about the category without the product = `général`. Subforum cited in the source.
- Niche forums (parents, car, garden, kitchen, sport): same rule; one forum = one site for trust.
- Buyer questions and answers on the marketplace: class A, rating INCONNUE.

## 5. Short video and social networks
- TikTok and Instagram: comments under competitor ads = class C, counted separately. Copy the text, the ad id, the number of likes; never copy a name. Questions such as "does it fit..." are level 4 awareness (`conscience-sophistication.md`).
- YouTube: comments under a test or an unboxing, class C.

## 6. App and software reviews (digital product or connected accessory)
- App Store and Google Play: filter 1 to 3 stars, sort "most recent"; note the app version (a review of an old version = `douteux (ancienne version)`).
- Online tools and subscriptions: billing and cancellation complaints are the `livraison et service` group; they never become an angle.

## 7. By language: what to look for in the words
| Market | Complaint words to look for (ESTIMÉ) | Note |
|---|---|---|
| United States | `broke`, `returned`, `waste of money`, `smells`, `doesn't fit`, `slides` | fear vocabulary: `scam`, `fake reviews` |
| United Kingdom | `rubbish`, `fell apart`, `sent back`, `not as described` | `Royal Mail`, `Evri`: delivery complaints |
| Germany | `Mangel`, `zurückgeschickt`, `riecht`, `Qualität` | demand for an invoice, free returns |
| France | `déçu`, `renvoyé`, `arnaque`, `fuite` | see `objections-confiance-fr.md` |
A starting list, never a list of evidence: only the text of the reviews read counts.

## 8. Check before coding
- 30 full reviews? 10 negatives? At least 2 sites? One language? Collection date in the header? Classes declared? No name or e-mail?
- No: widen the collection (another site, another competitor) before coding, otherwise write *BASE FAIBLE* at the top.
