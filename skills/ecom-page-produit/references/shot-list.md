# Store photos and videos, specifications and shot list

Load this for « quelles photos faire », « shot list » or « brief de tournage », before building any gallery and as soon as the sample arrives. Version 0.16.0, 2026-11-28 (history in `CHANGELOG.md`). The overriding rule (shared decision 12) is to prioritize real photos. Save a store's COMPLETED shot list in its `strategie/` folder (e.g. `strategie/SHOT-LIST-AAAA-MM-JJ.md`), never in this skill. For a worked counterexample, the real case is unpublished here.

## 1. Decisions before the shoot
1. **Image 1 must address the visitor's main concern**. Show the product alone if visitors already know what it is. Show the context, mechanism or a demonstration if they need an explanation. When buyers want visual impact or other people's reactions (novelty items, costumes, surprise gifts), an ACTUAL photo or video of someone wearing the product is a publication requirement (scorecard, blocker 13). See `types-produits.md` for each product type.
2. **Every product page must show scale and include a shot of someone wearing or using the item** (Baymard guidance in `types-produits.md` §1).
3. **One idea per image**. Use at most 6 words of overlay text, legible at 390 px.
4. **Keep the background and lighting consistent** throughout the gallery. Reshoot an image that looks out of place. A filter cannot fix it.
5. **Compare every product image with the sample** before publication. Keep images in draft until the sample arrives. Images that look better than the delivered product drive returns.
6. **Promise only what you can show on film**. Make claims about warmth, fog resistance, how well the product stays in place or how long it lasts only after measuring them on the sample.

## 2. Rights, faces and AI (blocking issues)
- Use assets we shot ourselves or supplier assets with written permission for commercial use, including variant thumbnails. Without permission, put `[VISUEL À PRODUIRE]` in the deliverable and omit the image. Never use photos or videos from another store, a competitor, TikTok or an ad intelligence database (infringement and droit à l'image, the right to control use of one's likeness, `expert-ecom/references/pratiques-refusees.md`).
- For each identifiable face, keep written consent in the store folder covering the store AND paid advertising if the face appears in ads. For a child, obtain written consent from both parents if possible, otherwise at least one (conservative legal HYPOTHÈSE requiring validation).
- For paid creators, negotiate usage rights in writing (media, duration, territory and whether paid ads are covered). Flag « usage illimité » without a time period for validation (legal HYPOTHÈSE). See ecom-ads for creator briefs and pricing.
- In drafts, mockups and staged examples, use existing real product photos and assets from the store's media folder. Use a gray placeholder only when there are no images. Testing a page without photos on visitors cannot tell you how the finished page performs.
- **AI-generated images**. The owner creates or commissions them (DECISIONS.md). This skill never runs a generator. Allow generated settings, atmosphere and diagrams explaining the mechanism. Never substitute generated images for demonstrations, measurements, selectable variants or people presented as customers. A scene showing people wearing the product counts as a demonstration. If generated, never use it as image 1 or in the buy box, even in a draft shown to visitors. Lower down the page, label it « Illustration » discreetly in a corner. Without a real photo of someone wearing the product, use the best real or authorized photo of the product itself as image 1. For transparency about generated content, see article 50 of the règlement européen sur l'IA (EU AI Act), in force since 02/08/2026 (ESTIMÉ, `legal-fr.md`).
- **Original assets and copy also protect us**. If another store copies ours, a takedown request (Shopify DMCA form, hosting provider or registrar) must identify each copied element. The request carries weight only if our photos and copy are original. Otherwise it can backfire (ESTIMÉ, process described in training). Assign monitoring and evidence preparation to ecom-marque. The owner submits the request. Never bypass protections to download competitors' images. Analysis is permitted, reuse is prohibited.
- For rights to the product itself (design, printed face, third-party trademark), see the « Droits du produit vendu » row in `legal-fr.md`. If in doubt, mark NON PUBLIABLE.

## 3. Technical specifications
- **File uploaded to Shopify**. Recommended square size is 2048 x 2048 px. Maximum dimensions are 5000 x 5000 px (25 megapixels), with file size under 20 MB (VÉRIFIÉ, help.shopify.com “Product media types”, read on 28/11/2026, recheck on 2027-05-28). Check that the version SERVED to mobile is under 200 KB using the browser's Network tab in preview (methodological HYPOTHÈSE for image 1, confirm against measured LCP). Shopify compresses the served image, so avoid uploading an already degraded file.
- Gallery — 6 to 8 square images (SKILL.md §3). Force a square media ratio in the theme (`mise-en-oeuvre-shopify.md` §5). A training template suggests 800 x 800 px (ESTIMÉ), too small for zoom. Keep Shopify's recommended 2048 x 2048 (VÉRIFIÉ above). Optimize based on the measured download size rather than the upload dimensions.
- For ads and social networks, capture full-screen vertical and feed formats. See ecom-ads (`references/plateformes.md`) for exact sizes and areas covered by overlays. Shoot vertically AND allow enough room for a square crop.
- Use about 125 characters of alt text (ESTIMÉ, common accessibility guideline, no known Shopify limit). Describe what is visible using the term the customer searches for. Avoid keyword lists.
- Phone — use standard photo mode, no beauty filter, the main lens (ultrawide lenses distort faces), and locked focus and exposure.
- Lighting — use daylight from a side window (never direct sunlight on the item) or two diffused lamps. Place white cardboard opposite to reflect light (equipment HYPOTHÈSE at 0 €).
- Video — shoot stabilized 1080p or 4K footage at 30 frames/s and record ambient sound. Burn in subtitles for speech. Gallery videos must make sense on mute.

## 4. General shot list (adapt using `types-produits.md`, in shooting order)
Group shots by setup to finish each setup in one session.
- **Tabletop (plain background, consistent light)**. Capture a sharp front view, then turn the item a quarter turn. Shoot an extreme close-up of the material, the distinguishing feature (print or mechanism), the item beside a tape measure or familiar object, each variant lined up against the same background, all items together for each OFFRE.md bundle, the real parcel opened exactly as received (no composite), and gift wrapping if relevant.
- **Hands and body (written consent)**. Show the item held in a hand, a full-frame shot of it worn or used, two different body types if size matters, and a genuine before-and-after with identical angle and lighting only if the product changes something.
- **On location**. Show the product where people actually use it, the group if the selling point involves a group, and the founder if the owner agrees (À propos page).
- **Videos**. Shoot a 10 to 20 s demonstration that works on mute (gallery image 2), the action in one continuous unedited take as proof, a 5 s view around the product, the actual unboxing, a live measurement with a tape measure, the previous solution and ours framed identically, real reactions for products sold on their impact, and three different 3 s openings for ad tests (ecom-ads).

## 5. Writing a store's shot list (save the deliverable in `strategie/`)
Use one row per shot — `n° | plan (qui, où, geste) | usage (image n de la galerie, accueil, pub, bloc) | condition (échantillon, accord écrit, mesure, après test) | fait ou non`. Number shots in SHOOTING order, grouping everything at the same location regardless of page order. Link each shot to the page block it enables. Omit a block until its shot is complete (SKILL.md §2).

## 6. Beginner mistakes
1. Using supplier photos without written permission or editing them until they no longer resemble the product.
2. Omitting the scale shot or the shot of someone wearing the product.
3. Mixing backgrounds and lighting across the gallery.
4. Showing AI-generated people in image 1.
5. Requiring sound to understand a video.
6. Scheduling shots in page order, doubling shooting time.
