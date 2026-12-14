# AI creative factory: produce fast without lying about the product (0.16.0, 2026-11-28)

Load for « usine à créas IA », « génère-moi 10 statiques », « fais des visuels de pub avec l'IA », « vidéo IA ». Operator principle: AI only gets good with real references, written rules and corrections accumulated in the same shop folder; the gain comes from the corrections log, not from a prompt. Any tool or API-credit spend = owner's agreement for THIS purchase (forbidden to the agent). Principles taken from a training course (see SOURCES.md), rewritten as rules; neither its chain of steps nor its templates are reused.

## 1. Why it pays off for a small account
At Motion's Micro tier, the quarter of accounts that produces the most launches 4.8 creatives per week versus 2.8 on average (VÉRIFIÉ, Motion Creative Benchmarks 2026, read 28/11/2026; association, not a proven cause). At equal budget, the difference comes from production capacity. "Text only" and "product + text" statics top the visual types in the same study (VÉRIFIÉ, runneth.com, read 28/11/2026): they are also the easiest to produce.

## 2. Rule no. 1: the real product first
- Product in hand: photograph the REAL product from every angle (worn, material, package, to scale); AI only touches the setting, the light and the staging.
- Product not yet received (preparation mode): working visuals only, marked « visuel de travail, non publiable » in their file name; no ad launched with a generated product (ecom-ads, preparation mode).
- If AI changes the shape, colour, printed pattern, logo or stitching, then the image lies about the delivered product: it goes to the bin, never into an ad.

## 3. Factory rules (one `media/ia/` folder per shop)
No recipe to follow step by step: "if... then" rules that protect three things, the truth of the product, the readability of the test and the memory of the factory.

**Truth of the product**
- If a material, technology, certification or protection is not visible on the real product nor written by the supplier, then it goes into neither an image nor a text. Write it once in a page "what is true / what is unknown / what AI never touches" kept in the folder, and every generation rereads it.
- If no clean image of the real cut-out product has been approved by the owner, then nothing is generated for the ad: all images start again from that reference image, never from a previous generation (drift accumulates).
- If MARQUE.md is missing, then say so (ecom-marque produces it) and do not invent a style guide. Otherwise, the shop's style guide also carries its list of what we refuse to see (fictional example Lisière: too-perfect catalogue bedroom, deformed hands, books of real brands, fake luxury).

**Readability of the test**
- If two creatives in the batch differ only by setting or title, then Meta treats them almost as one (ESTIMÉ, agency consensus on Andromeda): before generating, write each creative of the batch in one line (TOFU, MOFU or BOFU role, angle from the study, opening, proof, offer from OFFRE.md) and two lines must differ on at least 4 of the 6 axes (angle, opening, person, setting, format, proof).
- If a field of the generation request is empty (role, angle, text of 8 words at most, product placement, proof, ratio, forbidden items), then do not generate: an empty field lets the tool invent.
- If a format is missing (1:1, 4:5, 9:16), then recompose the image for that format, do not crop it; the text stays in the safe zone (`execution-video.md` §2).
- If a following batch starts from results, then each new creative names its source creative, what is kept, the single variable changed and the hypothesis that can lose.

**Memory of the factory**
- If an image fails, then write why before relaunching, say what is approved and change only one thing.
- Every correction that worked becomes a numbered rule of the style guide, with its date: that is the reusable asset, even when changing tools. The file name carries the style guide version (`AAAAMMJJ_produit_angle_hookNN_format_vN_charte-vK`).
- Only if the creative passes the §5 check does it leave the working folder.

## 4. AI video
- AI video serves small retouches, animated illustration shots (mechanism, cartoon) and assemblies; it does not replace a life scene with the delivered product.
- References (images, videos) give more realism than a prompt alone. ESTIMÉ (announced by a practitioner, live of 02/10/2026).
- Tool names cited by courses are roles, not purchase recommendations; price INCONNU; any subscription or credit = owner's agreement. Prefer pay-as-you-go while you do not know how much you generate.
- Voice: never clone a real person's voice without written agreement. Generated music: check that the tool's plan allows commercial use; never imitate a real artist.
- Refused: pulling shots off social networks to "remix" them. Instead: shots filmed with the product, banks under a noted licence, generated and labelled animation, UGC under contract.

## 5. Check of a generated creative (one "no" = redo)
1. Product identical to the real one (shape, colours, pattern, proportions), compared with the master image.
2. Every letter reread: AI still deforms words, logos and hands (cautious HYPOTHÈSE).
3. Text readable on a phone, 8 words at most.
4. Price and offer identical to OFFRE.md (section cited, date).
5. No proof we do not have (review, figure, press, customer).
6. Realistic person or scene generated: AI label (`conformite-pub.md`), never presented as a customer or a customer photo.
7. Style guide and blacklist respected; preview sheet never published (10 separate files).

## 6. Scripts in series with AI
- AI writes from the study (verbatims, culprit, mechanism, objections), the style guide, the truth page and compliance; writing protocol: `expert-ecom/references/copy/protocole-ia.md`.
- If you ask for final text straight away, then you get 10 variants of the same script: first ask for a concept grid (role, angle, opening declined in a direct, curious, counter-intuitive or identity tone, proof on screen), reread by another agent (duplicates in substance, forbidden promises, non-existent proofs), then one script per concept kept in the format of SKILL §7.
- If all structures come from a single advertiser, then you are copying them: cross at least 3 sources (same problem, same niche, another niche).
- AI does not predict the winner: the pre-test with 15 simulated viewers judges clarity and compliance (readable without sound, object visible before 3 s), the market judges performance.
