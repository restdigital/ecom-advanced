# Execution on Shopify: which native tool, which trigger, which fallback

Load when making the flows ready to set up (actions 4 and 5 of the SKILL), and as soon as the owner asks "where do I set it?". Written on 2026-11-28 (0.1.0), completed the same day (0.1.1, research H; 0.4.0: A1d, self-serve returns, anti-fraud Flow, branded tracking page). This whole table is ESTIMÉ until the row has been read in the store's admin (Shopify community help pages and threads seen on 28/11/2026; re-verify on 2027-05-28 or at the first setup). The agent writes the texts and the line « Le propriétaire fait : <chemin> »; the owner sets up, activates, installs.

## 1. The "delivered" status trap in direct shipping
- The Shopify Flow trigger "Fulfillment event created" reacts to tracking updates (picked up, in transit, delivered) of shipments handled by a third-party service; a shipment entered by hand does not fire it, and Shopify then points to "Order fulfilled" (VÉRIFIÉ, help.shopify.com "Fulfillment event created", opened on 28/11/2026; re-verify on 2027-05-28).
- The "delivered" status only comes back for carriers that transmit it (ESTIMÉ, Judge.me help and Shopify community threads, 28/11/2026). Parcel from China with a number relayed by a local carrier: often missing or late (operator HYPOTHÈSE).
- Shopify Messaging marketing automation starts by default from "order shipped"; "order delivered" does not appear for some merchants (ESTIMÉ, Shopify community thread; official list of triggers not found, INCONNU).
- **Rule**: before setting up A4 or A5, the owner looks at 3 real orders. If at least 2 out of 3 show "Delivered" in the order timeline, trigger on delivery; otherwise, fallback: shipping trigger, delay = worst delivery time displayed on the page (in hours, business days converted) + the flow's delay. The fallback is written in the JSON (`_repli`).

## 2. Table of flow, tool, trigger, fallback
| Flow | Native tool (free at starting volume) | Trigger | Fallback |
|---|---|---|---|
| A1 confirmation | Customer notifications (Settings > Notifications) | order paid | none: native template rewritten |
| A1b shipping | Customer notifications, "shipping confirmation" | tracking number entered | never a fixed delay after payment: without tracking, no e-mail |
| A1d refund issued | Customer notifications, refund template (name to read in Settings > Notifications) | refund made | ready template sent by the owner on the day of the refund |
| Self-serve returns | Shopify customer accounts: the customer requests a return or cancellation from their order, the store accepts or refuses, adds an exchange, instructions and a label; eligibility, deadline and return fee rules are adjustable (VÉRIFIÉ, help.shopify.com "Self-serve returns", read on 28/11/2026; activation path and required customer accounts: to read in the admin) | customer request | site withdrawal function (ecom-page-produit); the deadline set is never shorter than the legal deadline |
| High-risk order | Shopify Flow: order created, condition "high risk" of the fraud analysis, put the fulfilment on hold and add the tag « à revoir » (Shopify says Flow can automate the handling of risky orders, VÉRIFIÉ, "Fraud analysis" help; exact template ESTIMÉ) | order paid | manual review of each flagged order before sending it to the supplier; never automatic cancellation |
| A2 still on its way | Shopify Flow: shipping, wait 7 days, condition "not delivered", send the e-mail | shipping | Flow cannot send this text to the customer: list of orders shipped 7 days ago pulled every Monday and Thursday, e-mail prepared by the agent, sent by the owner |
| A3 abandoned checkout | Shopify Messaging, "abandoned checkout" automation | checkout started, not finished, marketing box ticked | none |
| A4 post-purchase, A5 review | Shopify Messaging (A4); review app on the free plan (A5) | delivery | shipping + worst displayed delivery time (§1) |
| A6 welcome (formerly B1) | Shopify Messaging, "welcome" automation | list sign-up through an unticked box | none |
| B2 abandoned cart | Shopify Messaging, "abandoned cart" automation | add to cart by an identified contact who accepted cookies | none: anonymous visitor or cookies refused = no follow-up |
| B3 cross-sell | Shopify Messaging, automation after first purchase | order paid (delay = estimated delivery + 10 days) | none |
| B4 post-purchase form | question on the thank-you page (ecom-page-produit writes it), or Shopify Forms | order paid | A4 e-mail that asks the three questions (including "for whom"), answer read by the owner and recorded in the customer metafield `pour_qui` |
| Sign-up pop-up | Shopify Forms, unticked marketing box | visit | none |
| C1 to C4 | Shopify Messaging, campaign or segment | segment of the day | export of the segment, sent as a campaign |
Each row: ESTIMÉ (names of the automations and screens to read in Marketing > Automations and in the Shopify Flow app; the interface changes).

## 2 bis. Branded tracking page and real delivery times
- A tracking app gives a tracking page under the store's name and a table of preparation and transit time per order, which shows whether the agent or supplier ships fast enough (ESTIMÉ, training video on Shopify apps read on 28/11/2026). Useful from phase A if the free plan is enough; installation and terms = owner approval.
- **Refused**: the mode that hides the steps or origin of the parcel "to avoid complaints" (practice advised by the same source). Announced delivery times must be real and the origin is not hidden from a customer who asks for it (exact qualification as misleading omission: legal HYPOTHÈSE); branded tracking that shows the real steps is accepted.
- **Measurement**: every Monday, median and worst time (90th percentile) of two durations, payment to first scan and first scan to delivery, on the orders delivered that week (`mesure-suivi.md` §4). The worst measured time, not the supplier's, sets the delay of A2, the fallback of A4 and A5, and the order cut-off date of holiday campaigns.

## 3. Reviews: an app is necessary
- The free Shopify Product Reviews app was withdrawn (delisted in 2023, widgets cut in 2024; ESTIMÉ, Shopify community threads and publisher documentation, diverging dates, 28/11/2026).
- Default choice: a review app with a free plan, Judge.me or equivalent (free plan announced without limit on reviews or orders, ESTIMÉ, claimed by the publisher and a third-party comparison, 28/11/2026). Before installing: read the pricing page and the terms of the day, check that it allows the same request to all buyers and the publication of negative reviews (`ecom-page-produit/references/legal-fr.md`). Installing an app and accepting its terms = owner's action, with their written approval.
- Extra selection criterion: can the app pass product reviews on to Google (stars in Shopping)? The Merchant Center playbook read on 28/11/2026 announces a case where stars raise the click-through rate from 2 to 5% (ESTIMÉ, a single claimed case, unverifiable). The feed and stars belong to ecom-google; here only the compatibility is noted, read on the app's listing.
- Refused: an app that filters reviews by rating before publication, or that sends happy customers to the public platform and others to a private form (process of an app praised by the operator guide read on 28/11/2026), import of another seller's reviews (`expert-ecom/references/pratiques-refusees.md` §1).

## 4. Frequent setup mistakes
- Shipping e-mail scheduled "48 h after payment": it announces a parcel that has not left, and the customer checks empty tracking.
- Delay counted twice (trigger "delivery + 5 days" and a 5-day wait in the tool): the script flags it (`_plus_`, `_jour_` in the name).
- Two tools that follow up the same cart during a migration (`outils-retention.md` §3).
- PayPal activated without the customer service message or the tracking sent (`sav-retours-litiges.md` §6): two settings to put in place on the day of activation, not after the first dispute.
- Flow activated without a test send: each flow is tested once on an address of the owner (link, price, unsubscribe) before activation.
