# Campaigns, calendar and segments

Load for a newsletter, a holiday, a Black Friday, a calendar, a segment or a frequency question. Written on 2026-11-28 (0.1.0), completed the same day (0.1.1: Black Friday, research H and J). A campaign = a dated send to a segment; a flow runs on its own (`flows-email.md`). Holiday offers themselves (price, bundle, code, dates) are decided by ecom-offre and read in the "calendrier" section of OFFRE.md (§7 if the file follows ecom-offre's plan); this file keeps no second calendar. Revised in 0.4.0: sections cited by name, vocabulary made general, a single "seasonal product" box.

## 1. When to run campaigns
- No campaign as long as the marketing list has fewer than 200 consenting contacts (operator HYPOTHÈSE: the time spent brings less than a well-written flow). This threshold only targets campaigns: the welcome (`flows-email.md` A6) goes out from the first signup through a free checkbox.
- A campaign = one idea, one segment, one measurable objective (clicks, orders). A "newsletter" with no offer, no story and no real news is not sent.
- Subjects worth a send: real news, return of a sold-out model, season opening, holiday order deadline computed on the worst lead time, customer photo (with written agreement), offer from the "calendrier" section of OFFRE.md with a real end date.

## 2. Frequency
- Starting pace (HYPOTHÈSE): weekly during the selling season, monthly the rest of the year.
- Step up only if, over the last 4 sends, complaints stay under 0.1% and unsubscribes under 0.3% per send (thresholds and volume floors: `delivrabilite.md` §4, `mesure-suivi.md` §2).
- Step back down as soon as one send exceeds either alert threshold.
- Never two campaigns less than 72 h apart to the same segment, and never on the day the contact is in an abandonment flow (24 h rule, `flows-email.md` §1).

## 3. Calendar: one line of OFFRE.md's "calendrier" section = one campaign to write
1. Read the "calendrier" section of OFFRE.md (latest dated version). Each period written by ecom-offre (dates, true reason to buy, mechanics, end) gives one campaign; a period without a line has no campaign.
2. For each line, this skill adds only what is specific to email: the segment (§4), the send date, the order deadline taken from OFFRE.md (computed on the worst lead time, never by eye), the subject and preview, the body.
3. OFFRE.md without a "calendrier" section: say so at the top of the deliverable, no holiday campaign, refer to ecom-offre.
Email safeguards, whatever the calendar:
- **No "soldes" (statutory sales) without stock bought and paid for at least a month** (art. L.310-3 of the Code de commerce, VÉRIFIÉ per `ecom-offre/references/calendrier-offres.md` §4). In dropshipping, the word is forbidden in the subject as in the body; an ordinary promotion remains possible in January, with the 30-day reference price rule.
- Crossed-out price: single rule of `ecom-page-produit/references/legal-fr.md`.
- No clearance in dropshipping (there is no stock).
**Black Friday and end of year: email's share** (offers, their dates and amounts stay with ecom-offre, "calendrier" section of OFFRE.md). Benchmarks read on 28/11/2026: the operator guide builds a 4-step sequence (announcement that the event is coming, invitation to join a priority list, preview for that list around mid-November, weekend sends) and starts about 2 weeks before the date; an agency's Q4 guide (2024 edition, mostly North American data) collects the priority list from mid-October to mid-November and gives it about 24 h early access. ESTIMÉ (stated by both sources). Version retained here:
1. **Priority list** = signup through a free, unticked checkbox that says what the person will receive and until when; never a contest that requires signup (`legal-email-sms.md` §4). It feeds the "early access" segment (§4), even for a contact who is not VIP by their purchases.
2. **One line of the "calendrier" section = one send.** Without a dated line, no preview. A stronger offer later on the same product is not written by this skill: it comes from ecom-offre or does not exist (same logic as the follow-up that does not escalate, `flows-email.md` §5).
3. **Discount announcements**: "up to -X%", "-X% today" or a crossed-out price are only written with the reference price, the lowest of the 30 days before the reduction (art. L.112-1-1 of the Code de la consommation; VÉRIFIÉ, secondary source: research J of the project, DGCCRF sheet re-read on 28/11/2026; single rule: `ecom-page-produit/references/legal-fr.md`). Store open for less than 30 days: the lowest price since opening.
**Box: seasonal product (typical case).** A product sold in a single season (winter, summer, back to school): (a) the frequency of §2 follows the season, monthly off season; (b) the Black Friday falling at the start of the season replaces the opening campaign, it does not add to it (HYPOTHÈSE); (c) one send per school holiday zone only if the address gives the zone and the "calendrier" section writes the dates; (d) inactive = 12 months without purchase (`flows-email.md` C2); (e) repurchase is made with the next season's new items and gifting (`ltv-fidelite.md` §3).
Dated example (store not open, empty list, next season prepared for the following year): a real case not published here.

## 4. Segments: who receives what
Start from the send decision, not from a list of criteria. Under 1,000 contacts, 3 segments at most (HYPOTHÈSE: a group of a few dozen people gives no readable figure); add a segment only when it changes the message.
- **May we send them marketing?** Box ticked, or existing customer under the exception (`legal-email-sms.md` §1). No: they receive only transactional messages. This sort comes before all others.
- **Season opening or new items announcement**: all consenting contacts who clicked in the last 180 days; last season's buyers get the "what you took last year, here is what is new" version.
- **Christmas deadline**: last season's "gift" or "group" buyers, read in the customer metafield `pour_qui` (values `cadeau`, `groupe`), filled by the "for whom" question of the post-purchase form (`flows-email.md` B4); without an answer, the bundle bought (bundle of 3 and more = "group", HYPOTHÈSE); then the rest of the active consenting contacts.
- **Early access**: VIP (2 orders or top bundle, `flows-email.md` C3) and priority list signups (§3).
- **By zone** (seasonal product, box of §3): consenting contacts whose address gives the zone; the others get the general send.
- **Inactive**: no click for 180 days, they leave campaigns and go through sunset (`flows-email.md` C4).

## 5. Common mistakes
- Sending to the whole base, consenting or not, "just this once": legal offence (`legal-email-sms.md` §1) and complaints.
- Judging a campaign on opens: rely on clicks and orders.
- Stacking 3 offers in one send: nothing is readable, none is tested.
- Copying the calendar of a consumable product (monthly follow-up) onto a seasonal product.
- Promising a delivery date before Christmas that the worst lead time cannot hold.
- Writing "soldes" in the subject of a store without stock.
