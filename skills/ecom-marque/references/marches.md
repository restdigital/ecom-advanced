Version 0.6.0, 2026-11-28. Load as soon as the brand sells, or will sell, outside the country the registration is planned for: `verification-depot.md` (INPI, EUIPO) and `marque-us.md` exist, this file completes them with other regions and with language, tone, labelling law and the holder's status. Market, language, currency, status, supplier: read in the project, never "France" by default; nothing written: ask the question or present the options (§1). General atlas: `expert-ecom/references/marches-monde.md` (another agent; absent: say so). Labels: VÉRIFIÉ only for a page opened that day; office fees and delays below are ESTIMÉ (operator knowledge, to reopen on the office's site before any filing). The agent files nothing, pays nothing: it prepares the list and the file, the owner performs the act.

# The brand by market

## 1. Entry question
"In which countries does the brand sell, and which will come within two years?": a brand registered only in one country does not exist elsewhere; the first filer wins in most systems ("first to file": China, EU, United Kingdom...) whereas in the United States use founds the right, with the filing that proves it. Options to present: one country now (minimal cost); the sales country + the EU or the United States when 3 months of sales exist; an international filing through the Madrid system (WIPO) from a first national filing, to designate several countries (base fee + fee per designated country: ESTIMÉ). Priority: where the sale happens and where the supplier is (§5).

## 2. Where and how to file (regions, ESTIMÉ, amounts read in search results of 2026-11-28, office pages not reopened; each line to reopen on the office's site before the act, re-verify on 2027-05-28)
| Region | Office | Principle | Order of magnitude of a filing (ESTIMÉ) | Particularities |
|---|---|---|---|---|
| France | INPI | first to file; Nice classes | 190 € for one class, online | opposition by a third party; see `verification-depot.md` (opposition 400 € + 150 €, 2 months: already read) |
| European Union | EUIPO | EU trademark valid in all member states, an opposition in a single country can block it | 850 € for one class, +50 € the 2nd, +150 € the following ones | 3-month opposition after publication (see `verification-depot.md` §4) |
| United Kingdom | UKIPO | separate British trademark since Brexit | about 170 £ for one class | the EU trademark does not cover the United Kingdom |
| United States | USPTO | use-based right, filing in actual use or intent to use; examiner who refuses for likelihood of confusion | about 350 $ per class | a filer residing outside the United States must be represented by a US attorney (USPTO rule since 2019: ESTIMÉ); details `marque-us.md` |
| Canada | CIPO | since 2019, use not required before filing | about 450 CAD for one class | French and English for the description |
| Australia | IP Australia | first to file | about 250 to 400 AUD per class | |
| New Zealand | IPONZ | same | about 150 to 250 NZD per class | |
| Switzerland | IGE | first to file | about 550 CHF up to three classes | outside EU: an EU filing does not cover |
| Gulf | national offices (Emirates, Saudi Arabia...) | separate filings per country; Arabic language for the local version | INCONNU | Arabic (transliteration) to check with a local counsel |
| Latin America | national offices (Brazil INPI, Mexico IMPI) | first to file, long delays | INCONNU | local Portuguese or Spanish |
| China (supplier) | CNIPA | first to file; third parties file Western brands before their owners | INCONNU | if the supplier is in China, a Chinese filing blocks brand piracy: to decide with the owner |
Useful Nice classes for a store: 3 cosmetics, 5 supplements and hygiene products, 9 electronic devices, 12 vehicles and parts, 14 jewellery, 18 leather goods and pet articles, 20 furniture, 21 kitchen utensils, 24 household textiles, 25 clothing, 28 toys and sports articles, 35 online retail (class covering the store service). A multi-product store brand: class 35 + classes of the dominant products; a single-class filing does not protect the others.

## 3. Name: what language and market change
- Double language test (borderline case of markets with different languages, United Kingdom and Germany for example): the name is read (1) in the language of EACH targeted market, (2) in the language of the supplier or factory that prints it (typing error, local meaning); `scripts/controle_marque.py --nom` flags the known traps of `references/pieges-sens.csv` (EN, DE, FR, ES, IT), never proof of absence: a native proofreads. Fictional example: "Ordnix" sounds tidy in English, but "nix" means "nothing" in colloquial German.
- Name checked in each market language: meaning, sound and connotation in German, Spanish, Portuguese, Italian, Dutch, Polish, Arabic (transliteration), American and British English; a name harmless in French can mean something else elsewhere (INCONNU: the skill does not know all languages, it lists the languages to have proofread by a native).
- Name pronounceable in all market languages (simple vowels, no accent or letter specific to one language): rule of `nom-de-marque.md` §2, strengthened as soon as international is targeted.
- Domain: market extension (.com for the United States and Canada, .co.uk, .de, .fr, .es, .it, .nl, .com.au, .ch); buy a market's extension before selling there; price and availability to read at the registrar (never bought by the agent).
- Social account names: same handle everywhere; check availability per platform.
- Company name: in France (INPI and registry), in the United States (state register; a trade name is declared separately), in the United Kingdom (Companies House): an available company name does not mean an available trademark.

## 4. Tone, colours and images by market (`ton-de-marque.md` and `logo-couleurs.md` set the general rule)
| Market | Brand tone | Colours and images |
|---|---|---|
| United States | enthusiastic, direct, benefit and proof up front; humour passes, irony is risky | strong contrasts; diversity of faces |
| United Kingdom | deadpan, sober, modest; American emphasis seems fake | |
| Germany, Austria, German-speaking Switzerland | precise, factual, quality and certifications; formal address | sobriety, not garish colours |
| France | elegant, slightly literary, clarity (see `ton-de-marque.md`) | |
| Spain, Italy | warm, expressive, aesthetics and conviviality | |
| Netherlands, Belgium | direct, simple, no frills | |
| Nordic countries | minimalist, durable, honest; no ecological claim without proof (greenwashing monitored) | calm palettes, nature |
| Poland and Central Europe | direct, practical, value for money, trust (reviews, easy returns); native Polish, never English only (ESTIMÉ, operator knowledge) | concrete photos of the product in use; prices in PLN or local currency |
| Australia, New Zealand | relaxed, familiar | outdoors, light |
| Gulf | respect for cultural norms, family, generosity, Arabic and English bilingual (right-to-left writing: the logo must have an Arabic version or stay legible in mirrored layout) | avoid images deemed indecent; green appreciated; sensitive religious periods |
| Brazil, Latin America | warm, close, expressive; local language | bright colours |
Colours: a symbol can change meaning by culture (white and mourning in several Asian countries, green in Muslim countries, red in China): check if targeting these markets (operator HYPOTHÈSE, to be validated by a native).

## 5. Labelling, manufacturer's name and claims by zone (what the brand carries on the product)
| Zone | What must be readable on it | Note |
|---|---|---|
| EU | name and address of the manufacturer or importer, and of the responsible person in the EU (General Product Safety Regulation, since 13 December 2024: ESTIMÉ), batch number, country language on the instructions; textile composition, CE marking; "made in..." optional except for products that require it | a white label sold under one's own name makes the store the "manufacturer" in the eyes of the law unless the manufacturer's written mandate (`types-de-produit.md`) |
| United Kingdom | responsible person in the United Kingdom; UKCA or CE depending on family | market separate from the EU |
| United States | country of origin on the product; "Made in USA": strict FTC criterion ("all or virtually all"); health or organic claims regulated (FDA, USDA, FTC); written warranty = Magnuson-Moss; cosmetic label in English with ingredient list | a false "Made in USA" or "organic" claim is a risk of FTC action |
| Canada | bilingual label (English and French) for prepackaged products | |
| Australia, New Zealand | country of origin: "Australian Made" rules (ESTIMÉ) | |
| Gulf | Arabic label for certain categories, conformity certificates (SASO, ESMA...) | INCONNU for detail |
| Latin America | local-language label, import certificates | INCONNU |
Brand claims ("premium", "ecological", "natural", "without...", "clinically proven"): proof on file before use, valid in every country where the sentence is seen (a promise allowed in one country may be forbidden in another).

## 6. Status of the trademark holder
The holder of the filing is the person or company controlling the brand: a filing in an individual's name is possible but blocks a transfer to a future company; a filing in a future company's name (LLC, Ltd, SASU...) requires the company to exist first (owner's decision, money and formalities: never executed by the agent). Status to write in MARQUE.md §10: micro-enterprise or company in France; company abroad (US LLC, British Ltd: costs and advantages in ecom-offre `marches.md` §7). A change of holder or status after filing: assignment recorded at the office (cost and delay INCONNUS here). The agent writes the comparison, never the decision.

## 7. Platforms and brand protection
Platform brand protection programmes (Amazon, Meta, TikTok, Shopify: ESTIMÉ) require a registered or pending trademark; without one, the store has no simple way to have a copy removed. A fake site taking over the brand: removal procedure with the host and registrar (UDRP for a domain: 1,500 $ for one person, already read in `verification-depot.md` §6). Watching for similar filings: opposition within each office's deadline.

## 8. Dated rules and INCONNU
Office fees, US attorney requirements, classes: ESTIMÉ, read on 2026-11-28, to re-verify on 2027-03-01 on each office before filing; EU general product safety rule: ESTIMÉ. INCONNU: Gulf and Latin American office costs, examination delays by country, transliteration risks in Arabic, China's current good-faith filing rule. A filing abroad: the agent writes the sheet (classes, countries, known costs, advice to seek) and the owner decides; business decision before any expense.
