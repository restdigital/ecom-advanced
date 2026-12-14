# Rejected, output, references and checks (detail of §5, §7, §8, §10)

Read from SKILL.md §5, §7, §8 and §10, before delivering MARQUE.md or looking for the right reference.

## §5 Rejected, and why (complete list)
® before registration; badge, label or "certifié" logo not obtained (instead: active payments, guarantee from OFFRE.md); Canva template or AI logo filed as figurative; third-party logo without written assignment; name, font or color copied from a known brand; origin or address without reality; fake founder, story or press; domain "for anonymity"; bought followers, likes or comments, "like bait" ad; page reviews hidden by reflex; takedown requested on content that is not one's own; "official store" block without a dated clone; project name typed outside without approval. This list is authoritative for the brand as long as it has not been carried into the common list of expert-ecom (README §1); the rest (unproven number of customers or reviews, tracking that hides the parcel's origin, pre-ticked option) is already there: `expert-ecom/references/pratiques-refusees.md`.

## Vocabulary
Vocabulary: `expert-ecom/references/glossaire.md` §7 (bank descriptor) and §8 (word or figurative trademark, Nice class, prior rights); wordmark = logo made of the written name only; TSDR = file of a trademark at the USPTO. A term new to the owner is followed by its short definition.

## §7 Output (sections of MARQUE.md)
Line **Verdict**, then: 0 En tête (date, mode and sections touched, files read, decisions cited, ceiling, channel, approvals) · 1 Modèle et palier (brand measurements from tier 2) · 2 Nom de marque et du produit (intention, variants, ear, Supplier) · 3 Vérification (5 dated steps, domain and expiry, monitoring) · 4 Dépôt (office, classes, cost, aid and its deadline, when, approval, due dates) · 5 Logo (variations, dated 32 px test, rights) · 6 Couleurs et polices · 7 Ton · 8 Descripteur in quotes, senders · 9 Emballage · 10 Identité légale of the registration country (EI, Ltd, GmbH, LLC: legal notices of `expert-ecom/references/identite-par-pays.md`), market product responsible person (EU: GPSR operator; United Kingdom: importer and, for a cosmetic, responsible person and SCPN) · 11 Pack (file, size, label, status, by whom; reserved handles, identity on the ad side) · 12 Test des 6 écrans · 13 À trancher par le propriétaire.

## §8 References and script (annotated list)
- `references/modele-de-boutique.md`: generic or brand, tiers, branded niche, sub-niching, "real brand" budget, resale value.
- `references/nom-pas-a-pas.md`: 9-step naming method, 8 processes, grid out of 20, availability by region, candidate record.
- `references/pack-profil-tailles.md`: file order form (sizes per platform, names, brief, acceptance); `--pack <marque>` of the script.
- `references/identites-par-niche.md`: 12 fictional identity cards (name, logo, measured colors, fonts, tone) and what each avoids.
- `references/nom-de-marque.md`: finding and filtering a name, variants, 5-person test.
- `references/verification-depot.md`: availability, close-names protocol, offices, classes, costs and aid, ® and ™, domain, clones, squatters, cease-and-desist.
- `references/logo-couleurs.md`: logo, favicon, variations, rights of a commissioned logo, colors, fonts.
- `references/ton-de-marque.md`: tone, tu or vous, sample sentences, public reply to a complaint.
- `references/pack-lancement.md`: profiles, social networks, Shopify, descriptor, senders, parcel, packaging, EI, GPSR, 6-screen test.
- `references/marque-us.md`: selling or filing in the US, close American brand.
- `references/marches.md`: filing by region (INPI, EUIPO, UKIPO, USPTO, CIPO, IP Australia, IGE, Gulf, Latin America), name by language, tone, labelling, holder's status. `references/niches.md`: 16 niches (class, name, claims, label).
- `references/types-de-produit.md`: brand variants by product type, stores to study, diagnostic "why it does not convert", counter-example.
- Script: `ecom-marque/scripts/controle_marque.py` from the repository root (`~/.claude/skills/ecom-marque/scripts/` once installed): `--nom`, `--descripteur [--suffixe]`, `--contraste`, `--plafond` (dated, sorted lines, "fait foi" (authoritative)), `--logo <png> [--zone x0,y0,x1,y1] [--sortie dossier]`, `--fichier [--exemple]`, `--pack <marque>`; `--test` prints OK.

## §10 Check before delivering
- Verdict at the top; approvals requested; decisions cited with their date; no local fact left INCONNU; no reference fact presented as seen; no "holds for France" without the EU looked at; no lock placed on "the first ad" alone.
- Each cost, deadline and rule labelled and dated.
- `--fichier <MARQUE.md>` without error: verdict, sections, `<A_REMPLIR`, ®, EI, descriptor, §0 ceiling cited or INCONNU, dated 32 px test in §5, untouched sections "non traité" in mode C.
- Aid deadline and EU responsible operator stated in §13 if they are open.
- Reread as a beginner (who does what, where) and as a veteran (conflict, statement, payment, GPSR, cost of a name change, squatted domain, proof of use).
