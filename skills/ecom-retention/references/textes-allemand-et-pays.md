# German texts (Germany, Austria) and legal boxes by country

Version 0.9.0, 2026-11-29. Original texts written for this skill (anti-copy). Load as soon as a store writes to customers in German, and for every confirmation (A1) or withdrawal e-mail outside France. Completes `flows-pret-a-coller.md` (FR, EN) and `sav-scripts-pret-a-coller.md` (FR, EN): same order of ideas, same usage rules (§0 of each), same `<A_REMPLIR>`. Texts written by the agent, NOT proofread by a native: proofreading by a native German speaker before activation, to be requested by the owner (HYPOTHÈSE of quality as long as it is not done). Formal address (Sie) by default; « du » only if MARQUE.md §7 says so. Re-verify the rules on 2027-05-29.

## 1. Box on the right of withdrawal, by country (at the top of A1 and A1c)
| Country | Reference text | What A1 contains in addition to the list in `flows-email.md` (A1) | Exception to know |
|---|---|---|---|
| France | Consumer Code, L.221-5, L.221-13, standard form of the annex to art. R221-1 (Légifrance) | see `flows-email.md` (VÉRIFIÉ list) | goods unsealed after delivery that cannot be returned for reasons of hygiene or health protection (L.221-28): ESTIMÉ, to reread |
| United Kingdom | Consumer Contracts (Information, Cancellation and Additional Charges) Regulations 2013 (legislation.gov.uk); Consumer Rights Act 2015 | 14 days from delivery; model information and cancellation form from the annexes of the text; right to reject a faulty good within 30 days | same hygiene exception for a sealed good (cosmetic, underwear) opened after delivery, to be written BEFORE purchase on the page, never discovered at return: ESTIMÉ, text to reread |
| Germany | BGB § 312g, § 355 and following; model information (Muster-Widerrufsbelehrung) and form (Muster-Widerrufsformular) of the EGBGB, annexes 1 and 2; online withdrawal button (§ 356a BGB) since 19/06/2026 | complete Widerrufsbelehrung and Muster-Widerrufsformular in the e-mail or attached as PDF; link to the withdrawal button | hygiene exception (§ 312g Abs. 2 Nr. 3 BGB); a false or missing Widerrufsbelehrung extends the period to 12 months and 14 days and attracts paid warning letters (Abmahnung): ESTIMÉ, gesetze-im-internet.de to reread |
| Austria | FAGG (distance selling law) §§ 11 to 18 and its model (ris.bka.gv.at) | information and form of the Austrian model (not the German one, even though it looks alike) | hygiene exception also provided: ESTIMÉ, to reread |
| United States | no federal right of withdrawal for online sales; state rules and store policy | the store's return policy, as written in OFFRE.md | FTC: deliver within the announced time or offer cancellation (Mail Order Rule): ESTIMÉ |
Rule: the legal text is copied from the country's official source on the day of writing (date in the output); the agent never translates it from another language.

## 2. Consent and legal footer in Germany and Austria
- **Double opt-in** for any marketing address (sign-up, checkout box): unticked box, then confirmation e-mail (template D0 below), proof kept (date, time, IP address, text of the box). Germany: UWG § 7 and case law of the Federal Court (BGH, 10/02/2011, I ZR 164/09); Austria: TKG 2021 § 174 (ESTIMÉ, texts to reread). `scripts/retention.py flows` refuses an active `consentement` flow without `double_opt_in: true` when `marche` is DE or AT.
- **Abandoned checkout or cart**: in Germany and Austria, the person has not bought, the existing customer exception does not apply; without confirmed double opt-in, the flow stays OFF (risk of formal notice between competitors: ESTIMÉ).
- **Existing customer** (Germany, UWG § 7 Abs. 3): similar products, address obtained at the sale, opposition offered at collection AND in every e-mail (ESTIMÉ).
- **Legal footer to paste** (marketing): « Sie erhalten diese E-Mail, weil Sie sich für unseren Newsletter angemeldet und Ihre Anmeldung bestätigt haben. Abmelden: <LINK>. Impressum: <A_REMPLIR : Firma, Rechtsform, Anschrift, Vertretungsberechtigte, Registergericht und -nummer, USt-IdNr., E-Mail> » (notices: `expert-ecom/references/identite-par-pays.md`).
- **United Kingdom** (PECR): consent, or « soft opt-in » for a customer or a person in purchase negotiation, similar products, refusal offered at collection and in every message (ESTIMÉ, ico.org.uk to reread); footer: the one in `flows-pret-a-coller.md` §0.6 with legal name, Companies House number and address.

## 3. Flows in German (same order, same delays as `flows-pret-a-coller.md`)
**D0. Sign-up confirmation (double opt-in, transactional, delay 0)** : Betreff 1: « Bitte bestätigen Sie Ihre Anmeldung » · Betreff 2: « Nur noch ein Klick » · Vorschau: « Ohne Bestätigung senden wir Ihnen nichts. »
> Guten Tag <Vorname>,
> bitte bestätigen Sie, dass Sie E-Mails von <Marke> erhalten möchten: <BESTÄTIGUNGSLINK>.
> Wenn Sie sich nicht angemeldet haben, ignorieren Sie diese E-Mail einfach; Sie erhalten dann keine weiteren Nachrichten.

**A1b. Versandbestätigung (transactional)** : Betreff 1: « Ihre Bestellung <Nummer> ist unterwegs » · Betreff 2: « Versendet: hier können Sie Ihr Paket verfolgen » · Vorschau: « Voraussichtliche Lieferung zwischen <Datum min> und <Datum max>. »
> Guten Tag <Vorname>,
> Ihre Bestellung wurde versendet. Sendungsverfolgung: <TRACKING-LINK>.
> Voraussichtliche Lieferung: zwischen <Datum min> und <Datum max> (Werktage). Die Sendungsverfolgung kann bis zu <A_REMPLIR : 24 bis 48> Stunden brauchen, bis sie aktualisiert wird.
> Fragen? Antworten Sie einfach auf diese E-Mail; wir melden uns innerhalb von <A_REMPLIR : 24> Stunden an Werktagen.
> <Signatur MARQUE.md>

**A2. Noch unterwegs (transactional)** : Betreff 1: « Ihr Paket ist noch unterwegs: der aktuelle Stand » · Betreff 2: « Kurzes Update zu Ihrer Lieferung »
> Guten Tag <Vorname>,
> Ihr Paket ist noch nicht angekommen, liegt aber im angekündigten Zeitraum (bis <Datum max>). Letzter Status: <STATUS> (<Datum>). Sendungsverfolgung: <LINK>.
> Ist es am <Datum max> noch nicht da, antworten Sie auf diese E-Mail: Wir kümmern uns darum und schlagen Ihnen innerhalb von <A_REMPLIR : 24> Stunden an Werktagen eine Lösung vor.

**A3. Abgebrochener Kauf (marketing, confirmed double opt-in only; 1 h then 25 h)**
1 (1 h) : Betreff: « Ihre Bestellung ist noch nicht abgeschlossen » / « <Vorname>, es fehlt nur noch ein Schritt » · Vorschau: « Ihre Auswahl ist gespeichert. »
> Guten Tag <Vorname>,
> Sie haben <Produkt> ausgewählt, die Zahlung wurde aber nicht abgeschlossen. Ihre Auswahl ist gespeichert: <LINK>.
> Noch unsicher? Die Frage, die uns am häufigsten gestellt wird: <A_REMPLIR : Einwand Nr. 1 der Zielgruppenstudie, Antwort in 2 Sätzen, mit Beleg>.
> Lieferung: <Lieferzeit>. Rücksendung: <SICHERE FORMULIERUNG aus sav-retours-litiges.md §3, übersetzt und geprüft>.
2 (25 h) : Betreff: « Noch eine Frage vor der Bestellung? » / « <Produkt>: was unsere Kunden sagen »
> Guten Tag <Vorname>,
> <BELEG: Bewertung eines Käufers DIESES Shops, mit Zustimmung, oder gemessene Tatsache>.
> Ihr Warenkorb ist noch da: <LINK>. Wenn Sie etwas zögern lässt (Größe, Lieferzeit, Material), antworten Sie hier: Ein Mensch liest Ihre Nachricht.
> <A_REMPLIR : Rabatt aus OFFRE.md « Relances » oder diesen Satz löschen>

**A6. Willkommen (confirmed double opt-in; 0 h then 49 h)**
1 : Betreff: « Willkommen bei <Marke> » / « So funktioniert <Marke> » · Vorschau: « Drei Dinge, die Sie vor der Bestellung wissen sollten. »
> Guten Tag <Vorname>,
> danke für Ihre Anmeldung. Drei Dinge über <Marke>:
> 1. Was wir verkaufen und für wen: <A_REMPLIR : ein Satz aus der Studie>.
> 2. Wie wir liefern: <gemessene Lieferzeit>, mit Sendungsverfolgung.
> 3. Wenn es nicht passt: <SICHERE FORMULIERUNG Rücksendung>.
> Zum Sortiment: <LINK>. Abmelden können Sie sich jederzeit (Link unten).
2 (49 h) : Betreff: « Die Frage, die wir am häufigsten hören »
> Guten Tag <Vorname>, die meisten Kunden fragen sich: <Einwand Nr. 1>. Kurz gesagt: <Antwort + Beleg>. <LINK PRODUKT oder FAQ>.

**A4. Nach dem Kauf (existing customer)** : Betreff: « So haben Sie lange Freude an <Produkt> » / « 3 Tipps für den Start »
> Guten Tag <Vorname>, Ihr <Produkt> ist angekommen. Damit es lange hält: <TIPP 1 geprüft>, <TIPP 2 geprüft>, <TIPP 3 geprüft>. Ein Problem bei der Lieferung? Antworten Sie hier, bevor Sie etwas zurücksenden.

**A5. Bewertung (existing customer; same message for everyone)** : Betreff: « Ihre Meinung hilft uns und den nächsten Kunden » / « Wie gefällt Ihnen <Produkt>? »
> Guten Tag <Vorname>, Sie nutzen <Produkt> seit einigen Tagen. Erzählen Sie uns in einer Minute, wie es Ihnen gefällt: <LINK BEWERTUNG>. Wir veröffentlichen alle Bewertungen, gute wie weniger gute. <HINWEIS ZUR PRÜFUNG DER BEWERTUNGEN aus der Rechtsseite>. Ein Problem? Schreiben Sie uns zuerst an <Kontakt>, wir finden eine Lösung.

## 4. After-sales replies in German (cases of `sav-scripts-pret-a-coller.md`, same number)
**1. Wo ist mein Paket** : Guten Tag <Vorname>, Ihre Bestellung vom <Datum> ist unterwegs: <Status>, zuletzt aktualisiert am <Datum>. Sendungsverfolgung: <Link>. Der angekündigte Lieferzeitraum läuft bis <Datum max>; ist das Paket dann nicht da, antworten Sie auf diese Nachricht und wir schlagen Ihnen innerhalb eines Werktags eine Lösung vor.
**2. Verspätung** : Guten Tag <Vorname>, Sie haben recht: Ihr Paket sollte bis <Datum max> ankommen, und das ist nicht passiert. Letzter Status: <Status>. Neue Schätzung: <Datum> (oder: wir kennen noch kein neues Datum). Sie können wählen: weiter warten oder eine vollständige Erstattung: <A_DÉCIDER>. Ohne Antwort verfolgen wir das Paket weiter und schreiben Ihnen am <Datum>.
**6. Beschädigt oder nicht wie beschrieben** : Guten Tag <Vorname>, das tut uns leid; so soll keine Lieferung ankommen. Können Sie uns ein Foto des Artikels und der Verpackung schicken? Danach schlagen wir Ihnen vor: <A_DÉCIDER : Ersatz, Erstattung, ohne Rücksendung wenn diese mehr kostet als der Artikel>.
**7. Größe, Passform oder Produktfrage n°1 de l'étude** : Guten Tag <Vorname>, danke für Ihre Nachricht. An unserem gemessenen Muster entspricht <Größe oder Merkmal> <Maße>. Nach Ihren Angaben (<Angaben des Kunden>) empfehlen wir <Größe oder Lösung>. Möchten Sie lieber zurücksenden, so geht es: <Link oder Widerruf>.
**8. Widerruf oder Rücksendung** : Guten Tag <Vorname>, wir haben Ihren Widerruf vom <Datum> erhalten. So geht es weiter: 1) <Schritt des Kunden>, 2) Rücksendeadresse: <Adresse>, 3) Rücksendekosten: <wer zahlt, laut AGB und Widerrufsbelehrung>, 4) Erstattung innerhalb von 14 Tagen nach Eingang des Widerrufs; wir dürfen sie zurückhalten, bis die Ware bei uns ist oder Sie den Versand nachweisen. Bitte bewahren Sie den Versandbeleg auf.
**11. Zoll oder Steuer bei Lieferung verlangt** : Guten Tag <Vorname>, danke für den Hinweis. Laut unserer Bestellbestätigung waren <Zoll und Steuern im Preis enthalten / nicht enthalten, Satz aus OFFRE.md>. Schicken Sie uns bitte das Foto des Zahlungsbelegs; wir antworten bis <Datum> mit <A_DÉCIDER : Erstattung des Betrags oder Erklärung>.
Rules: first name, or « Guten Tag » without a first name if unknown; never « Sehr geehrte Damen und Herren » when the name is known; signature = first name + brand.

## 5. Paste check (German)
- [ ] Proofread by a native, or marked « non relu par un natif » in the output and the flow OFF.
- [ ] DE or AT: `double_opt_in: true` on each `consentement` flow of the JSON, D0 active before any other marketing flow.
- [ ] Widerrufsbelehrung and form copied from the official model of the country (Germany or Austria), dated.
- [ ] Impressum in the footer, identical to the site (`expert-ecom/references/identite-par-pays.md`).
