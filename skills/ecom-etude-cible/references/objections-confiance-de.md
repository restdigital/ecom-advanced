# Fears, objections and trust-building for a German or Austrian buyer

Version 0.21.0, written on 2026-11-29 (template: `sources-avis-par-pays.md` § 5). Germany, Austria, German. Load for sections 4 and 5 of a study in German, instead of `objections-confiance-fr.md`. Recheck on 2027-05-29.
In short:
1. One study for Germany and Austria as long as the reviews come from the same sources (amazon.de above all); Austria is written as one HYPOTHÈSE line in section 0. Two studies as soon as prices, sources or objections diverge.
2. Own fears: store without complete legal notice, payment in advance, paid returns, too familiar a tone, slow delivery.
3. Compound words: `compter.py --sous-chaine` (*Plastik* counts "Plastikgeruch").

## 1. Trust facts (with country, source and label)
| Fact | Source and status | What it changes in the study |
|---|---|---|
| PayPal 28.5% and purchase on invoice 25.8% of German online revenue 2024 | EHI study via mobiflip.de, read on 28/11/2026: VÉRIFIÉ (secondary source) | "Vorkasse" (payment in advance) only = seller objection; invoice or PayPal = answer. Payment cost to enter in `porte2.py` (`mix_paiement`) |
| Complete legal notice (Impressum) expected on every page; paid warnings between competitors (Abmahnung) | operator knowledge, `expert-ecom/references/marches-monde.md` § 8.2: ESTIMÉ | a store without an Impressum is read as a scam before any product argument |
| Store labels read: Trusted Shops, eKomi; Stiftung Warentest tests for tested categories | operator starting name (`sources-avis-par-pays.md` § 1): ESTIMÉ | never a label displayed without a real contract (rejected practice); a competitor's Stiftung Warentest test sets the quality bar |
| Free returns expected, delivery in 1 to 3 days for local stock | operator knowledge: ESTIMÉ | delay from Asia stated before payment; "Rücksendung kostenlos" or return cost written |
| Austria: same language, same dominant marketplace, VAT 20%, Meta country fee 5% | `marches-monde.md` § 8: ESTIMÉ and VÉRIFIÉ (secondary source) | same presumed objections; different Austrian price incl. VAT (20% versus 19%) |

## 2. Country-specific fears (in addition to the 7 families)
| Fear (HYPOTHÈSE wording) | Family | Reassuring answer | Proof to show | Trap |
|---|---|---|---|---|
| "Kein Impressum, wer steckt dahinter?" | seller | Complete Impressum: name, address, register, VAT number, contact | link in the footer | invented address or register |
| "Nur Vorkasse? Nein danke." | seller | PayPal, invoice (Klarna, Rechnung) | logos at checkout | logo of a method not activated |
| "Rücksendung auf eigene Kosten nach China?" | what if it goes wrong | return address in the EU or cost written before purchase | return policy (Widerrufsbelehrung) | withdrawal limited below 14 days |
| "Riecht nach Plastik / billig verarbeitet" | credible | material and test filmed, sample measurement | video, photo of the received product | quality promise not measured |
| "Lieferzeit 2 Wochen?" | seller | measured delay, estimated date | DHL tracking or equivalent | displayed delay shorter than measured |

## 3. Order of attack (operator HYPOTHÈSE, to validate with the reviews)
1. Visible legal identity (Impressum). 2. Payment methods without advance. 3. Clear returns and withdrawal. 4. Honest delay. 5. Sober, quantified product proof.

## 4. Tone and language
Formal address (Sie) by default in sales; precise sentences, figures, materials and dimensions; exaggeration and exclamation marks go down badly (operator HYPOTHÈSE). Austria: vocabulary sometimes differs (Jänner, Paradeiser); say so if the Austrian reviews show it.

## 5. Still INCONNU
PayPal share in Austria; real weight of Trusted Shops in the decision; return rate per category; effect of the withdrawal button mandatory since 19/06/2026 on trust.
