# Logo, colours, fonts

Load for "fais le logo de la boutique", "favicon", "quelles couleurs", "quelle police", and to check an existing logo; MARQUE.md §5 and §6. Written on 2026-11-28. This skill sets the rule and checks; production goes through `brand`, `design` or a free tool (Figma, Inkscape), with the owner's agreement as soon as a paid tool or an account is involved.

## 1. Logo rules
1. **Wordmark first**: the name in a strong font, letter spacing adjusted by hand, a single weight. That is enough to look serious; a name left as default text in the header looks amateur.
2. **Legible very small (32 px) and without colour.** If the shape becomes a blot, simplify, or the favicon version switches to the symbol alone.
3. **No effects**: no shadow, gradient, relief, thin outline, or slogan in the logo (everything disappears when small and costs at printing).
4. **One ornament at most** (pictogram, or retouched letter). If it does not survive 32 px, it leaves the favicon version.
5. **Font with a clear commercial licence**: Google Fonts are generally under the free OFL licence; read each font's page before use (ESTIMÉ, check font by font).
6. **Nothing traced**: if a known brand in the category has a font, shape or shade associated with it, take none of them.
7. **A single vector source file**; all versions come from it. Never a logo redone from a screenshot.

## 2. The 5 variants (MARQUE.md §5, one line each: file, state, by whom)
Start from the place where the logo will be seen, and deduce the version:
- If the logo is seen very small (browser tab, social network circle, video watermark): the **letter or symbol alone**, square, exported as vector and around 512 px per side.
- If the space is square but comfortable (profile photo, round sticker): the **stacked block**, symbol above the name, around 1,000 px per side.
- If the space is wide (site header, top of emails, invoices): the **horizontal version**, transparent background, around 2,000 px wide.
- If the background is dark or brand-coloured: the **light version** (negative).
- If printing has only one ink (stamp, document, cardboard): the **black-only version**, as vector and PDF.
Sizes: export benchmarks (ESTIMÉ, trade convention). All come from the same source file; export larger than the minimum, subject centred.

## 3. 32 px test (2 minutes, to run on every logo, new or existing)
1. Export the symbol and wordmark at 32 px high, then 16 px: `python scripts/controle_marque.py --logo <png> --sortie <dossier>` produces the four views (32 and 16 px, light and dark background, enlarged x4 to the exact pixel) on one sheet; `--zone x0,y0,x1,y1` crops the symbol or a variant from a logo sheet. Any PNG of the logo present in the project is enough: the absence of the source file never prevents the test. Pillow required; without it, say so at the top and run the test by hand.
2. Open the sheet and look at it (the agent reads it as an image); the script's contrast line says whether the main colour holds on a dark background (under 3:1 = negative or black version for that background).
3. Legible = you recognise the shape or letter without knowing it in advance. Otherwise: favicon version = initial alone, or simplified symbol.
4. Result written in MARQUE.md §5 with the date, the file tested and what you see ("wordmark lisible à 32 px, ornement perdu à 16 px").
Shopify reduces any uploaded favicon to 32 x 32 px; the ideal size is 16 x 16 or 32 x 32 (VÉRIFIÉ, help.shopify.com "Adding a favicon", 28/11/2026). The favicon is set in the theme editor (theme settings, Logo or Favicon section depending on the version); an unpublished theme does not change the live store's favicon (ESTIMÉ, third-party guide).

## 4. Logo made by a tool (risk for registration)
- **Template or elements from a design tool's image bank** (Canva or other): non-exclusive, so not registrable as a figurative mark (ESTIMÉ, Canva help centre read as excerpt on 28/11/2026). Fine for a temporary text logo; for a figurative filing, draw from scratch.
- **AI logo generator** (Shopify's included): the publisher itself warns that another user may get a similar design and refers to a prior-art search before any filing (VÉRIFIÉ, tool page on shopify.com, opened by research D on 28/11/2026). Used to find an idea, never to file.
- **Logo commissioned from a designer or freelancer** (online platform included): paying for creation does not transfer copyright. A written assignment is required where each assigned right is named separately and its exploitation delimited in scope, purpose, place and duration (art. L.131-3 of the Code de la propriété intellectuelle, in force since 03/07/1992; VÉRIFIÉ, Légifrance, version as of 19/04/2026 opened on 28/11/2026). A platform's terms may not be enough (HYPOTHÈSE, to read case by case). Without assignment, use on the site, on the parcel or in a figurative filing is fragile. Signing the assignment before any use or filing: owner's action; the agent lists the rights to assign (reproduction, adaptation, filing as trademark, media, territory, duration).
- Consequence: file the word mark (`verification-depot.md` §4); the logo can change without losing protection of the word.

## 5. Colours
- What is established: a colour that "goes" with the product is better judged (functional colours for a utilitarian product, sensory colours for a social or pleasure product; ESTIMÉ, Bottomley and Doyle, Marketing Theory, 2006, abstract only). "Blue = trust, red = urgency" tables rest on little evidence: HYPOTHÈSE at best, never a rule.
- Rule: if the visitor must recognise the category in one second, reuse the category's usual palette; add ONE colour absent from competitor no. 1 of the study (section 11), so they are not confused.
- Observation benchmarks (ESTIMÉ, to compare with the study's competitors): sport and outdoor = black, white, one bright colour; funny gift = contrasting flat colours; beauty = warm neutrals; home = earth tones; tech = dark and one electric colour; high end = deep black and a single light touch. The common trap: too many bright colours = gadget effect; too pale = failed contrast.
- Number: four in all, two that sign the brand and two neutrals (a dark one for text, a light one for background); their HEX values go in MARQUE.md §6.
- **Where the HEX values come from** (existing store): first the theme, because that is what the customer sees. Shopify stores the colours chosen in the editor in the settings_data.json file of the theme's config folder, and the theme exposes them as CSS variables (HYPOTHÈSE on the exact names, which vary from theme to theme: search `color` in these files). Read in the theme = VÉRIFIÉ (file, date); measured by `--logo` on a PNG = ESTIMÉ (an export may differ from the theme); estimated by eye on a screenshot = never written, the cell stays INCONNU. The action colour is read from the buy button's style, not from a mockup.
- **Action colour**: a single colour for all buy buttons, on the site, the cart and emails, and no other area of the page in that colour (no banner, heading or icon); the eye finds the button without searching. Review stars and reassurance ticks take another colour (HYPOTHÈSE of method, drawn from a course mockup where only the button carries the bright colour; no measurement). It is one of the 2 brand colours, reserved for action, or a 5th colour; its HEX goes in MARQUE.md §6, line "couleur d'action", read by ecom-page-produit and design-horizon (optional skill, if installed: https://github.com/horizonchapter/design-horizon).
- Action colour checks: button text on the colour at least 4.5:1 (criterion 1.4.3); button on the page background at least 3:1, a benchmark we set (criterion 1.4.11 requires 3:1 for a button's shape only if no text identifies it, but always requires it for the focus indicator; VÉRIFIÉ, w3.org WCAG 2.2, "Understanding 1.4.11", opened on 28/11/2026). Measurement: `--contraste`.
- "Colour by niche" lists from courses: an observed convention, not proof of effect. That of a 2025 video (ESTIMÉ, author's observation, research K): auto, motorbike and sport in black, blue, brown, orange; pets in orange, blue, brown; home in black and brown; beauty in pink and purple; health in green and "pharmacy" blue-green; fashion in black, brown, beige. Use: it gives a first idea of the "category codes"; the real codes are those of the study's competitors (section 11), recorded on their pages, and they prevail. Then the rule above: category codes + one distinguishing colour. A brand that wants to stand out does not copy the convention; a health brand that takes "pharmacy" green must never let people believe it is a pharmacy product (`expert-ecom/references/pratiques-refusees.md`).
- Contrast: body text at least 4.5:1 on its background, large text (18 pt, or 14 pt bold) at least 3:1, AA level; the logo itself is exempt, not the text around it (VÉRIFIÉ, w3.org WCAG 2.2, criterion 1.4.3, opened on 28/11/2026). The exemption falls when low contrast is a choice and not a brand-guideline constraint, or when the logo serves as a button (link to home): more contrasted version then (VÉRIFIÉ, same source, 1.4.11). Mandatory for prices, conditions and notices. Measurement: `python scripts/controle_marque.py --contraste "#RRGGBB" "#RRGGBB"`.

## 6. Fonts
- 2 at most: one for headings, one for text. Sizes and weights fixed once (interface tokens belong to design-horizon and the `design-system` skill).
- Benchmarks (ESTIMÉ): heavy condensed for sport and energy; rounded for funny and children; contrasted serif for high end; humanist sans-serif for care and wellness.
- The wordmark's font may differ from the site's; the text font, never from one channel to another.

## 7. Checking an existing logo (mode B)
Do not redo it if the owner set it aside (dated decision). Check only: 32 px test (§3, on the file present, even a sheet); presence of the 5 variants (missing = to export from the source); favicon set (not the default icon); logo contrast on real backgrounds; absence of ®; resemblance to a competitor. Each gap: proposed fix, cost (€0 targeted), who does it.
