Version 0.7.0, 2026-11-29. Original texts written for this skill (anti-copy: no template from a source). Load at step 4 of SKILL: the agent COPIES the block in the store's language, replaces each `<A_REMPLIR : ...>`, then passes the flow as JSON into `scripts/retention.py flows`. This file gives the text; when, to whom and why: `flows-email.md`; legal footer per country: §0 below; sending remains the owner's job.

# Ready-to-paste flows, French and English

## 0. Usage rules (read before pasting)
1. **One language per recipient**, the store's for that market (`marches.md`); a store selling in two languages has two flows, never a bilingual e-mail. English: the country's spelling (US: color, ship; UK, CA, AU: colour, post), price and date in the country's format, `<A_REMPLIR>` identical in both languages.
2. **Tu or vous**: that of MARQUE.md §7; the FR blocks are written with vouvoiement, replace « vous / votre » with « tu / ton » if MARQUE.md says so (make verbs agree). English has no such choice: the register is set by contractions (« we're » for direct, « we are » for sober).
3. **Bans taken from SKILL §7**: no « Re: » or « Fwd: », no fake countdown, no stock « selling fast », no discount without a « Relances » line in OFFRE.md. The blocks contain none; the line `<A_REMPLIR : remise OFFRE.md §... ou supprimer cette phrase>` only appears in the last e-mail of a flow.
4. **Proof**: `<PREUVE>` = ONE fact of THIS store (a buyer's review with their consent, measured delay, written guarantee). Never a review from another store or a marketplace. Without proof: delete the line, invent nothing.
5. **Transactional (A1b, A2, A1c, A1d)**: no product pushed, no code, no `/products/` link. Marketing: legal basis of the flow in the JSON.
6. **Legal footer to add to every marketing e-mail** (transactional ones carry only identity and contact address):
| Recipient zone | Block to paste in the footer |
|---|---|
| UE, Royaume-Uni (FR / EN) | « Vous recevez ce message parce que vous avez accepté de recevoir nos actualités. Se désinscrire : <LIEN>. <A_REMPLIR : raison sociale, adresse postale, e-mail de contact> » / « You are receiving this because you agreed to hear from us. Unsubscribe: <LINK>. <A_REMPLIR: legal name, postal address, contact email> » |
| Germany, Austria (DE) | German footer with Impressum and reminder of the confirmed double opt-in: `textes-allemand-et-pays.md` §2; no marketing flow active without `double_opt_in: true` |
| United Kingdom (EN) | EN block above with legal name, Companies House number and registered office if Ltd (`expert-ecom/references/identite-par-pays.md`); « soft opt-in » only for a customer or a person negotiating a purchase (PECR) |
| United States (EN) | same + valid physical postal address mandatory (CAN-SPAM, `marches.md` §2); the unsubscribe link works at least 30 days after sending (ESTIMÉ, `marches.md` §2, to reread) |
| Canada (EN / FR) | sender identity, postal address, means of contact and unsubscribe mechanism (CASL, `marches.md` §2); Quebec: French version too |
| Australia, New Zealand (EN) | sender identity and contact details + working unsubscribe (`marches.md` §2) |
Other zones: `marches.md` §2 and §12 (INCONNU: ask the owner for a local opinion before sending).

## A1b. Shipping with tracking (transactional, trigger: tracking number entered, delay 0)
**FR** : Objet 1 : « Votre commande <A_REMPLIR : numéro> est en route » · Objet 2 : « Colis expédié : suivez-le ici » · Aperçu : « Livraison estimée entre <date min> et <date max>. »
> Bonjour <prénom>,
> Votre commande est partie. Voici son suivi : <LIEN DE SUIVI>.
> Livraison estimée : entre <date min> et <date max> (jours ouvrables). Le suivi peut mettre jusqu'à <A_REMPLIR : 24 à 48> h à se mettre à jour après l'expédition : c'est normal.
> Une question ? Répondez à ce message, nous répondons sous <A_REMPLIR : 24> h ouvrées.
> <signature MARQUE.md>

**EN** : Subject 1: "Your order <number> is on its way" · Subject 2: "Shipped: track your package" · Preview: "Estimated delivery <min date> to <max date>."
> Hi <first name>,
> Your order has shipped. Track it here: <TRACKING LINK>.
> Estimated delivery: <min date> to <max date> (business days). Tracking can take up to <FILL: 24 to 48> hours to update after dispatch; that's normal.
> Questions? Just reply to this email and we'll get back to you within <FILL: 24> business hours.
> <signature>

Edge case: tracking stuck at « label created » for more than 4 days: after-sales template (`sav-scripts-pret-a-coller.md`, case 4), not a new automatic e-mail.

## A2. « Still on the way » (transactional, trigger: no delivery scan at shipping + `<pire délai mesuré> - 2` days)
**FR** : Objet 1 : « Votre colis voyage encore, voici où il en est » · Objet 2 : « Un point sur votre livraison »
> Bonjour <prénom>,
> Votre colis n'est pas encore arrivé : c'est dans le délai annoncé (jusqu'au <date max>). Dernière position connue : <STATUT DU SUIVI> (<date>). Suivi : <LIEN>.
> S'il n'est pas là le <date max>, écrivez-nous en répondant à ce message : nous regardons avec vous et nous proposons une solution sous <A_REMPLIR : 24> h ouvrées.

**EN** : Subject 1: "Your package is still on the move; here's where it is" · Subject 2: "A quick update on your delivery"
> Hi <first name>,
> Your package hasn't arrived yet, and it's still within the delivery window we gave you (up to <max date>). Last known status: <TRACKING STATUS> (<date>). Track it: <LINK>.
> If it isn't with you by <max date>, reply to this email and we'll look into it together and come back with a fix within <FILL: 24> business hours.

## A3. Abandoned checkout (marketing on ticked consent; 1 h then 25 h; a single e-mail per 24 h)
Principle: lift objection no. 1 of the study (section 5), never a discount here unless OFFRE.md « Relances »; the second e-mail changes angle (proof, then question).
**FR 1 (1 h)** : Objets : « Votre commande est restée en plan » / « <prénom>, il reste une dernière étape » · Aperçu : « Votre sélection est gardée au chaud. »
> Bonjour <prénom>,
> Vous avez choisi <produit> et le paiement n'a pas abouti. Votre sélection est conservée : <LIEN DE REPRISE>.
> Un doute ? Voici la réponse à la question qu'on nous pose le plus : <A_REMPLIR : objection n°1 de l'étude, réponse en 2 phrases, avec la source de la preuve>.
> Livraison : <délai>. Retours : <PHRASE SÛRE de sav-retours-litiges.md §3>.

**FR 2 (25 h)** : Objets : « Une question avant de commander ? » / « <produit> : ce que disent nos clients »
> Bonjour <prénom>,
> <PREUVE : verbatim d'un acheteur de cette boutique, avec accord, ou fait mesuré>.
> Votre panier est toujours là : <LIEN>. Si quelque chose vous retient (taille, délai, matière), répondez ici : une vraie personne vous lit.
> <A_REMPLIR : remise OFFRE.md « Relances » ou supprimer cette phrase>

**EN 1 (1 h)** : Subjects: "Your order didn't go through" / "<first name>, one last step" · Preview: "We've saved your selection."
> Hi <first name>,
> You picked <product> and checkout didn't finish. Your selection is saved: <RESUME LINK>.
> Not sure yet? Here's the answer to the question we get most: <FILL: objection #1 from the study, 2-sentence answer, with the proof source>.
> Delivery: <time>. Returns: <SAFE WORDING from sav-retours-litiges.md §3>.

**EN 2 (25 h)** : Subjects: "Any questions before you order?" / "<product>: what customers say"
> Hi <first name>,
> <PROOF: verbatim from a buyer of THIS store, with permission, or a measured fact>.
> Your cart is still here: <LINK>. If something is holding you back (size, shipping time, material), reply to this email; a real person reads it.
> <FILL: offer from OFFRE.md "Relances" or delete this line>

## A6. Welcome (signup outside purchase, free box; 0 h, then 49 h)
**FR 1** : Objets : « Bienvenue chez <marque> » / « Voici comment <marque> fonctionne » · Aperçu : « Trois choses à savoir avant de commander. »
> Bonjour <prénom>,
> Merci de nous rejoindre. Trois choses à savoir sur <marque> :
> 1. Ce que nous vendons et pour qui : <A_REMPLIR : une phrase de l'étude de cible>.
> 2. Comment nous livrons : <délai mesuré>, suivi à chaque étape.
> 3. Si ça ne convient pas : <PHRASE SÛRE retours>.
> Pour voir la sélection : <LIEN>. Vous pouvez vous désinscrire à tout moment (pied de ce message).
**FR 2 (49 h)** : Objet : « La question qu'on nous pose le plus »
> Bonjour <prénom>, la plupart de nos clients se demandent : <objection n°1>. Réponse courte : <réponse + preuve>. <LIEN FICHE ou FAQ>.

**EN 1** : Subjects: "Welcome to <brand>" / "How <brand> works" · Preview: "Three things to know before you order."
> Hi <first name>,
> Thanks for joining us. Three things to know about <brand>:
> 1. What we sell and who it's for: <FILL: one sentence from the audience study>.
> 2. How we ship: <measured time>, tracked every step.
> 3. If it's not right for you: <SAFE RETURNS WORDING>.
> Browse the range: <LINK>. You can unsubscribe at any time (footer of this email).
**EN 2 (49 h)** : Subject: "The question we get most"
> Hi <first name>, most customers wonder: <objection #1>. Short answer: <answer + proof>. <PRODUCT OR FAQ LINK>.

## A4. After purchase: use it well (existing customer, filter `filtre_case_cochee`; actual delivery + 1 day)
Written only if the gesture is validated on the sample; otherwise `<A_VALIDER échantillon>` and flow OFF.
**FR** : Objets : « Pour profiter au mieux de <produit> » / « 3 gestes pour bien démarrer »
> Bonjour <prénom>, votre <produit> est arrivé. Pour qu'il vous serve longtemps : <GESTE 1 validé>, <GESTE 2 validé>, <GESTE 3 validé>. Un souci à la réception ? Répondez ici, avant tout retour.
**EN** : Subjects: "Getting the most from your <product>" / "3 quick tips to start"
> Hi <first name>, your <product> has arrived. To get the most from it: <TESTED TIP 1>, <TESTED TIP 2>, <TESTED TIP 3>. Any problem on arrival? Reply here before sending anything back.

## A5. Review request (existing customer; actual delivery + 3 to 7 days; same message for all, no filtering of happy ones)
**FR** : Objets : « Votre avis nous aide, et il aide les suivants » / « Comment s'est passé votre <produit> ? »
> Bonjour <prénom>, vous utilisez <produit> depuis quelques jours. Racontez-nous, en une minute : <LIEN AVIS>. Nous publions tous les avis, bons ou moins bons. <MENTION DE CONTRÔLE DES AVIS de la page légale>. Un problème ? Écrivez-nous d'abord à <contact>, nous réglons.
**EN** : Subjects: "Your feedback helps us, and the next customer" / "How's your <product> working out?"
> Hi <first name>, you've had <product> for a few days now. Tell us how it's going in a minute: <REVIEW LINK>. We publish every review, good or not so good. <REVIEW-POLICY NOTE from the policy page>. Something wrong? Email <contact> first and we'll fix it.
Banned: reward in exchange for a positive review, different link depending on the rating, asking to remove a review.

## B2. Abandoned cart (phase B; identified contact + cookies accepted; 4 h, then 26 h)
**FR** : Objets : « Votre panier vous attend » / « <prénom>, vous aviez oublié quelque chose ? »
> Bonjour <prénom>, vous avez laissé <produit> dans votre panier : <LIEN>. Livré en <délai mesuré>, <PHRASE SÛRE retours>. <PREUVE>. 
**EN** : Subjects: "Your cart is waiting" / "<first name>, did you forget something?"
> Hi <first name>, you left <product> in your cart: <LINK>. Delivered in <measured time>. <SAFE RETURNS WORDING>. <PROOF>.

## B3. Complete the order (phase B; paid order + 7 days; only if OFFRE.md has a real bundle or add-on)
**FR** : Objets : « Ce qui va bien avec <produit> » / « Pour aller plus loin avec <produit> »
> Bonjour <prénom>, beaucoup de clients qui ont pris <produit> ajoutent ensuite <complément>, parce que <RAISON FACTUELLE, mesurée ou issue de l'étude>. <LIEN>. Aucune obligation : votre première commande suffit déjà.
**EN** : Subjects: "What goes well with <product>" / "Take <product> a step further"
> Hi <first name>, many people who bought <product> go on to add <add-on>, because <FACTUAL REASON, measured or from the study>. <LINK>. No pressure: your first order is plenty on its own.
The figure « beaucoup de clients » (many customers) requires `chiffre_source` (Shopify); without measurement, write « certains » (some).

## C1. Repurchase or next season (phase C; consumable: expected end of use; seasonal: 6 to 8 weeks before the season)
**FR** : Objets : « C'est bientôt le moment de <action du client> » / « Votre <produit> : on prévoit la suite ? »
> Bonjour <prénom>, vous avez reçu votre <produit> en <mois>. Il dure en général <durée mesurée ou HYPOTHÈSE dite>. Pour ne pas en manquer : <LIEN>. <A_REMPLIR : offre de réachat OFFRE.md ou supprimer>
**EN** : Subjects: "Almost time for <customer action>" / "Your <product>: planning the next one?"
> Hi <first name>, you got your <product> in <month>. It typically lasts <measured duration or stated ASSUMPTION>. So you don't run out: <LINK>. <FILL: repurchase offer from OFFRE.md or delete>

## C2. Inactive (winback; 12 months without purchase, or product cycle x 2; two e-mails then stop)
**FR 1** : Objets : « Ça fait un moment, <prénom> » / « Du nouveau chez <marque> depuis votre dernière visite »
> Bonjour <prénom>, nous ne nous sommes pas écrit depuis <durée>. Depuis, <NOUVEAUTÉ RÉELLE, une seule>. <LIEN>. Si nos messages ne vous servent plus, un clic suffit pour les arrêter : <LIEN DÉSINSCRIPTION>.
**FR 2 (+10 jours)** : Objet : « Dernier message de notre part, sauf si vous le voulez »
> Bonjour <prénom>, on ne veut pas encombrer votre boîte. Voulez-vous continuer à recevoir <marque> ? Oui : <LIEN>. Sans réponse de votre part, nous arrêterons les envois.
**EN 1** : Subjects: "It's been a while, <first name>" / "What's new at <brand> since your last visit"
> Hi <first name>, we haven't been in touch for <duration>. Since then: <ONE REAL NEWS ITEM>. <LINK>. If our emails aren't useful anymore, one click stops them: <UNSUBSCRIBE LINK>.
**EN 2 (+10 days)** : Subject: "Our last email, unless you want more"
> Hi <first name>, we don't want to crowd your inbox. Want to keep hearing from <brand>? Yes: <LINK>. If we don't hear back, we'll stop sending.
After the second: really unsubscribe (C4), do not follow up through another channel.

## C3. VIP (3 orders or cumulative basket at the measured threshold; a single e-mail, no increasing discount)
**FR** : Objet : « Merci, <prénom> : une petite attention » 
> Bonjour <prénom>, vous êtes l'un de nos clients les plus fidèles. Merci. <A_REMPLIR : avantage réel et déjà écrit dans OFFRE.md (accès anticipé, échantillon, livraison), jamais un chiffre de rareté inventé>.
**EN** : Subject: "Thank you, <first name>: a little something"
> Hi <first name>, you're one of our most loyal customers, and we're grateful. <FILL: real perk already written in OFFRE.md (early access, sample, shipping), never an invented scarcity figure>.

## Paste check (30 seconds)
- [ ] All `<...>` replaced; figures with `chiffre_source`; verbatim with `verbatim_source` (store buyer).
- [ ] Two subjects, preview, one button, one exit; legal footer of the recipient's zone (§0.6).
- [ ] Same promise, same prices, same delays as the page and OFFRE.md; language and spelling of the country.
- [ ] `python scripts/retention.py flows <fichier.json>`: 0 errors.
