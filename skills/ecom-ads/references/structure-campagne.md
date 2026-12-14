# Real measurement, attribution, UTM and small budget (0.16.0, 2026-11-28)

The skill PROPOSES; installing, creating the campaign, setting the budget and launching remain the owner's actions, guided step by step. **The structure (ABO, CBO, Advantage+ sales, scale), the batch, the cut and keep rules are in `media-buying.md`, which is authoritative.** This file keeps the small budget, measurement, attribution, UTMs and retargeting. Platform rules read on 2026-11-28, to re-check on 2027-05-28 (register: `expert-ecom/references/regles-datees.md`).

## 1. On a small budget (under a few hundred euros)
| Choice | Rule | Status |
|---|---|---|
| "Trouver" test structure | one ad per ad set, same total budget for each, end date set (`media-buying.md` §3 and §3 bis), or Meta's creative testing tool which splits a similar spend inside a single ad set (`media-buying.md` §4 bis); a campaign that lets Meta allocate freely no longer compares concepts on equal budget: say so | ESTIMÉ (common practice); tool: VÉRIFIÉ (secondary source) |
| Optimisation event | order written before the test: `media-buying.md` §2 (Purchase, Initiate checkout only if Purchase does not spend within 48 h, never Traffic) | reference |
| Meta learning phase | about 50 events in the week following the last significant edit; otherwise "learning limited", the ad runs with less data | VÉRIFIÉ (secondary source: recap citing Meta help, 28/11/2026) |
| Consequence | with €150 and the central CPA of a new store (about €108 excl. tax, click-to-page loss included, `plan_test.py`), about 1 purchase: a campaign optimised on purchase will not exit learning | ESTIMÉ (calculation) |
| What restarts learning | targeting, creative, event, bid, adding an ad, a pause of 7 days or more; budget depending on the size of the change, **no percentage threshold published** by Meta (`media-buying.md` §1 point 5) | VÉRIFIÉ (secondary source, same recap) |
| Attribution window | 7-day click + 1-day view, written at the top of the tracking; never compare two ads tracked with different windows; 7 and 28 days after view no longer exist in the API since 12/01/2026 | VÉRIFIÉ (developers.facebook.com, read on 28/11/2026); TikTok: 7-day click, 1-day view by default, VÉRIFIÉ (secondary source) |
| Budget increases | `scaling.md` §2, only on the scale campaign | reference |
| TikTok | minimum budgets (`media-buying.md` §8); Spark Ads = boosting an existing organic video, from the brand account or from a creator with their authorisation code | VÉRIFIÉ (newsroom.tiktok.com 14/01/2026 for the principle); authorisation code: ESTIMÉ, to re-read |

## 2. Ready-to-paste measurement kit (before any launch)
1. **Shopify "Facebook & Instagram" app** at Enhanced or Maximum level, domain verified, pixels loaded after consent (VÉRIFIÉ help.shopify.com, read on 28/11/2026). **Conversions API and banner refusal**: check that the app respects refusal server-side (no event sent for a visitor who refused; HYPOTHÈSE to check on help.shopify.com and cnil.fr, date noted here); otherwise stay at Standard level. Reason: going through a server does not exempt from consent when the use is advertising (ESTIMÉ, third-party legal guides in search results of 28/11/2026; CNIL cookie recommendation not re-read on this point). Shopify TikTok app: sharing level and events API INCONNU, to read in TikTok Events Manager.
2. **Meta URL parameters**, to paste in the "URL parameters" field of each ad (and not in the link itself):
   `utm_source=facebook&utm_medium=paid&utm_campaign={{campaign.name}}&utm_term={{adset.name}}&utm_content={{ad.name}}`
   The dynamic parameters {{campaign.name}}, {{adset.name}}, {{ad.name}} and {{placement}} exist; they take the name at the time of the FIRST publication: renaming a live ad leaves the old name in the UTMs. So name just before publishing, never after. VÉRIFIÉ (secondary source: jonloomer.com and Meta developer documentation "URL tags", search results of 28/11/2026).
3. **TikTok equivalent**: `utm_source=tiktok&utm_medium=paid&utm_campaign=__CAMPAIGN_NAME__&utm_term=__AID_NAME__&utm_content=__CID_NAME__` (campaign, ad group, ad macros). ESTIMÉ (a single third-party table, trueroas.com, 28/11/2026): check the macro list in the manager before the first link.
4. **Five events to see** in Events Manager after a real test order: view content, add to cart, initiate checkout, add payment info, purchase (with amount and currency). A missing event: do not launch.
5. **Deduplication**: the pixel event and the Conversions API event must carry the same name and the same event ID, otherwise the purchase counts twice and the displayed ROAS lies. Note the column that says whether the event is deduplicated, for purchase. VÉRIFIÉ (secondary source: Meta documentation "Handling duplicate pixel and Conversions API events", search result of 28/11/2026).
6. **Event match quality** (Event Match Quality, score out of 10 in the dataset overview): note it for purchase and write it in the tracking. Benchmark published by Meta: aim for 6 or more, VÉRIFIÉ (secondary source: Meta page "Verifying your setup", search result of 28/11/2026). Below: check that the app shares email and phone (sharing level), no paid tool.
7. **Browser check**: Meta Pixel Helper extension on the product page and thank-you page (free; installing it = owner's action).
8. **Shopify report to open every Monday**: sales by UTM source (campaign and content), to reconcile with each ad's name.
9. **Meta product catalogue** synced by the app: useful only for retargeting catalogue ads, so after the §4 threshold.
The "measurement" gate of SKILL §2 bis passes when points 1, 2, 4, 5 and 6 are written with their date and value.

## 3. Deciding on real sales
- **Both bases are wrong, in opposite directions.** Meta counts the 1-day view and fills in with modelled conversions (purchases without consent estimated by the platform): its figure often exceeds Shopify's. UTMs read in Shopify are last-click: they see neither view without click, nor purchase made on another device, nor return via direct search: they mostly undercount video TOFUs, which the skill protects (`media-buying.md` §6). ESTIMÉ (behaviour described by concordant third-party sources, Meta help not opened; size to be measured on the account).
- **Account judge: the MER** (total Shopify revenue / total ad spend incl. tax), compared with break-even MER, every week. It depends on no attribution.
- **Per ad**: both bases side by side in `SUIVI-PUBS.md` (Meta purchases 7-day click + 1-day view; Shopify orders by UTM). A BOFU or offer static is judged rather on Shopify (it harvests the last click); a TOFU on its role signals and on Meta, never cut on the UTM base alone.
- **Post-purchase question** "Comment nous avez-vous connus ?" (choices: TikTok, Instagram, Facebook, bouche-à-oreille, recherche, autre) on the thank-you page: post-purchase survey app from the Shopify App Store, with a free tier (price to read on the listing before installing, HYPOTHÈSE until then; no paid tier without consent); installation = owner's action. It gives a third, declarative base, which sees views without clicks. Benchmark: 30 answers before drawing a share from it (HYPOTHÈSE).
- Meta's incremental attribution columns (`media-buying.md` §1 point 8): one more directional reading, noted beside the two bases, never a judge alone.
- Write the gap between Meta and Shopify after the test order and after the first 5 sales.
- Campaigns on the same pixel feed each other: the buyer that a cold video convinced may end up clicking an offer static elsewhere in the account, which takes credit for the sale (ESTIMÉ, announced by a practitioner). Hence: judge the account (MER, Shopify orders) before the creative.
- European option of less personalised ads since January 2026 (Meta commitment under the DMA, VÉRIFIÉ (secondary source: digital-markets-act.ec.europa.eu, 08/12/2025, search result)): effect on CPMs and measurement INCONNU; one more reason to decide on Shopify.

## 4. Retargeting
- **No retargeting below about 1,000 visitors over 14 days** (caution HYPOTHÈSE: below that, the audience is too small to deliver at a healthy cost). The retargeting line of the cap is then €0, and the money stays in the test. `plan_test.py` alerts it (expected visits = total clicks).
- Above: visitors and add-to-carts of the last 3 to 14 days; N4-N5 creative (proof, OFFRE.md offer, guarantee), never the same as the cold ad; frequency monitored every week (a small audience tires fast: if frequency rises and CTR falls, new creative). ESTIMÉ.

## 5. After the first winner
Retargeting opened if §4 allows, "Apprendre" test on the winner (one variable only), increase on the scale campaign (`scaling.md`), wear check 7 days vs 30 (`usure-innovation.md`).
