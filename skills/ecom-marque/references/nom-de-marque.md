# Finding a brand name

Load for "find a brand name", "is this name good?", "store name", and for MARQUE.md §2. Written on 2026-11-28. The brand name signs; the product name remains the customer's word (ecom-etude-cible, section 6).

## 1. Brand name vs product name
- The title of the listing, the Google feed and the ads carries the word the customer types ("bougie parfumée", "chaussette de compression", "litière": the customer's word, not a word of the brand or the supplier). The brand name comes after, or beside.
- If the brand name describes the product, it cannot be registered and locks in the range; if it says nothing, the ad must make the link: that is the price of a strong name.
- Variant names (heads, colours) follow a single convention and are never other people's trademarks or licensed names (character, game, series). Each passes two checks, written in MARQUE.md §2: close trademark for similar products (identical query on data.inpi.fr and eSearch plus, after consent if the name is the project's; a public place name may be searched without consent); suggested origin (a place or region name must not make people believe the product comes from there: no flag, no "made in", no protected designation).
- **Name of a national park, local authority, public entity or geographical indication** (brand or variant): their holder may oppose the filing of a trademark that harms the name, image or reputation of a local authority, or the name of a public entity in case of risk of confusion, or a geographical indication (art. L.712-4 of the CPI, version in force since 15/12/2019; VÉRIFIÉ, Légifrance, opened on 28/11/2026). National parks also have their own collective marks (art. L.331-29 of the Environment Code: ESTIMÉ, search excerpts, text in force not opened; rules of use of a park's name and emblem: INCONNU). Rule: the text specific to the place is read before use; such a name is never the brand nor filed; as a variant name, no emblem, logo, flag or "made in", and the line is written in MARQUE.md §2 with its label.

## 2. What a name must tick (filter)
1. 4 to 8 letters, 1 to 3 syllables (practitioner HYPOTHÈSE, no study on stores).
2. By ear, only one way to write it: whoever hears it in a video types it without error.
3. Said without hesitation in French as in English; no accent, "ç", digit, hyphen or misleading double letter.
4. No awkward meaning (vulgar, negative, ridiculous) in French, English, Spanish, German, and in the language of each target market.
5. Not descriptive of the product or its quality.
6. Does not close the door to a second neighbouring product: it covers the written niche (DECISIONS.md, product sheet) and survives the 2nd and 3rd product one would sell there, a sport word rather than a precise sport, a road word rather than "moto" (operator opinion, ESTIMÉ, research K). A city added to the name, a habit of fashion brands, only if the brand has a real tie to it: otherwise it is a suggested origin, refused (§1).
7. No resemblance in sound, meaning or image to a known brand of the same category, nor to the title or tagline of a competitor in the study (section 11).
8. Free as trademark, domain and social handles (`verification-depot.md`).
Criteria 1 to 3 are checked by `python scripts/controle_marque.py --nom <nom1> <nom2>`; 4 to 8 by hand.
**Decision**: criteria 1 to 3, one miss = reserve, two = discarded. Criteria 4 (awkward meaning), 5 (descriptive), 7 (resemblance) and 8 (taken): a single miss is enough to discard. Criterion 6 (closed door): reserve, unless the owner wrote there will be only one product.
**French ear**: the script does not see how a French person writes what they hear. An English ending ("oo", "ee", final "y") is often written "ou", "i" or "é": list the probable spellings in MARQUE.md §2 and make the 5-person test (§5) the priority check; buying or redirecting the most probable spelling as a domain is an expense to propose, not a reflex.
Why pronunciation matters: on the stock market, stocks with names simple to say started better than others, then the gap disappeared (ESTIMÉ, Alter and Oppenheimer, Princeton, 2006, in excerpt); it is a hint about ease of reading, not proof for a store.

## 3. Strength of a name before the office
Benchmark: the US office's distinctiveness scale (ESTIMÉ, USPTO page "strong trademarks" read as excerpt on 28/11/2026), which also serves as a benchmark in France, where INPI refuses a sign with no distinctive character or that describes a characteristic of the product (art. L.711-2 of the Intellectual Property Code, ESTIMÉ, INPI publications in excerpt).
- **Generic** (the category name): never registrable. Refused.
- **Descriptive** (says what the product does): weak, almost impossible to defend. Refused.
- **Evocative** (suggests the world without naming the product): registrable, helps the ad. The best compromise at launch.
- **Arbitrary** (real word unrelated to the product): strong, needs more advertising to create the link.
- **Invented** (word that does not exist): the strongest, domains and handles often free; to be loaded with meaning through content.

## 4. Method (about 2 hours)
- If the audience study exists, start from its words (sections 2 and 6) and the targeted tone (`ton-de-marque.md`); otherwise, say so at the top and keep no name before the study.
- If a word describes the category, it is banned from candidates: start from use, gesture, emotion, a sound.
- If the list is under 40 candidates, it is too short for 3 to remain after verification: keep going. Useful processes: glue two roots, cut a word, change a letter, borrow a short foreign word.
- If a generator is used (Shopify connector `generate-business-names`, language model), it gives leads, never the choice; it sends the brief outside: owner consent first if the brief contains the project name.
- If a candidate fails an eliminatory criterion of §2, it falls immediately, with its reason in one line. Aim for 5 to 8 survivors, then 3 to 5 verified (`verification-depot.md`), then the §5 test.
- Output in MARQUE.md §2: the chosen one, 2 verified reserves, the reason for each drop.

## 5. 5-person test (done by the owner; the agent contacts no one)
- Say the name aloud, without writing it, to 5 people of the target audience; they write it. Keep if at least 4 of 5 write it correctly (practitioner HYPOTHÈSE threshold).
- Show them the wordmark next to that of the study's competitor no. 1: it must not look less serious. Note the words they associate with the name; an awkward word cited twice = name in reserve.
- Result written in MARQUE.md §2 with the date; without a test, the name is "retained with reservation".

## 6. Pitfalls
- Falling in love before checking, then renaming after the first sales: reviews, followers, pixel and domain start from zero.
- Believing that one changed letter is enough: against a brand known for neighbouring products, likely confusion counts, not exact identity.
- English name in France: allowed; a slogan or promise in a foreign language has its French translation (law no. 94-665, art. 2, `expert-ecom/references/copy/mots-fr.md` §5).
- Trendy name or drawn from a licence: it ages and belongs to someone else.
- Changing the store name in Shopify changes neither the domain, the handles nor the descriptor: everything is redone by hand (pack, `pack-lancement.md`).

## 7. Fictitious case (for illustration, no name verified)
Fictitious store: foldable water flask for trail runners, France. Brief: weekend runners who hate a flask that sloshes; direct tone, informal "tu". Source words: souffle, crête, léger, pli, gorgée. 48 candidates. Lightning filter: "Plixo" (5 letters, 2 syllables, one spelling) passes; "Crête-Up" comes out of the script as RÉSERVE (accent and hyphen), then falls by hand (said badly in English: two missed criteria); "TrailBottle" comes out as RÉSERVE (11 letters), then falls by hand (descriptive); "Gorj" passes the script but falls by hand (by ear, one writes "gorge": two spellings for one sound). The script only sees criteria 1 to 3: a script OK is never a validated name. The 3 remaining go to verification, then to the 5-person test; the chosen one and 2 reserves go into MARQUE.md §2.
