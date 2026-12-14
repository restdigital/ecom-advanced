# Ad accounts, Business Manager, blocks (0.16.0, 2026-11-28)

Load when the topic is an ad account, Business Manager, a rejected ad, or a blocked or disabled account. Any account creation, any payment method, any review request is an owner action (forbidden for the agent). Meta help pages on accounts: not opened on 28/11/2026; the points below are good practices (HYPOTHÈSE) or benchmarks (ESTIMÉ). Re-check on 2027-05-28.

## 1. Set up the account properly (before the first ad)
1. A single Business Manager, under the real name of the business (company name and SIRET read in the project's `administratif/`, never assumed).
2. Administrator: the owner's real, long-standing personal profile, one profile only, complete, used without VPN (location inconsistencies are cited as a cause of blocking: ESTIMÉ, operator guide). Two-factor authentication through an authenticator app rather than SMS; to switch, ADD the app first, remove SMS afterwards (in the other order, you can lock yourself out); backup codes generated and stored away from the phone (ESTIMÉ, guide and third-party help pages agree, 28/11/2026; Meta help page not opened).
3. A second trusted administrator, a real person who agrees, so that access is never lost; the guide advises two besides yourself (3 in total), each with their own two-factor authentication. Admin profile blocked: open the support ticket from another admin. Choosing the admins and adding them = owner actions.
4. Store domain verified in Business Manager; business information complete (company name, address, website, phone); business verification done when Meta asks for it.
5. Payment method in the business's name, funded: repeated payment failures are cited as a cause of blocking (ESTIMÉ, blogs and forums). The guide wants several payment methods in service (3 or 4) and an online bank as the main one (ESTIMÉ, author's opinion): operator benchmark only; choosing a bank, adding a card or a payment account = owner actions (forbidden for the agent), never the agent's.
6. **Time zone and currency decided BEFORE creating the ad account**: time zone = that of the country of sale, currency = that of the bank that pays. They cannot be changed afterwards; the only way out is a new ad account in the same Business Manager (ESTIMÉ (operator guide and third-party blogs agree, search results of 28/11/2026; no Meta page found that says so); to check in the settings at creation time). The country comes from the last market decision written in DECISIONS.md; as long as it is missing, this choice waits: say so in the plan.
7. Gradual spend ramp-up: a new account has a daily limit that rises on its own with spend (ESTIMÉ, stated by a practitioner). Write it into the plan's calendar.
8. Brand Facebook page and Instagram account linked, page filled in (description, photo, banner, website link) with a few real brand posts (3 to 4 according to the guide) before the first ad; "warming them up" with a campaign is not necessary (ESTIMÉ, stated by a practitioner). The guide's "warm-up" campaign with a cute photo and a request for likes is refused (engagement bait, `expert-ecom/references/pratiques-refusees.md` §4).
9. Facebook page reviews: turning them off "to avoid bad ratings" is allowed but refused as a reflex; you answer the reviews (HYPOTHÈSE: turning them off removes more trust than it protects). Owner's decision.
10. Admin travelling abroad: one guide advises giving notice before logging in from another country (HYPOTHÈSE, no Meta source).

## 2. Rejected ad, restricted account: order of actions
1. Read the exact reason in "Account Quality" and note it in the project's `erreurs.md`.
2. Switch off what is burning (the ad or campaign concerned), never the whole site.
3. Find the cause in the ad AND the landing page (promise, health, personal attribute, before/after, music, false delivery time): `conformite-pub.md`.
4. Fix at the source; republish a corrected version, never the same ad or the same post ID.
5. Request a review (owner action) only if the ad was compliant; appeal deadline: read it on the notification (contradictory sources, INCONNU).
6. Ad account disabled: keep the store, the customer emails and the supplier; official appeal; never a new account to get around it.
Crisis plan (operator rule): payment provider blocked = reduce ads and keep the other payment methods; cash run dry = cut all ads immediately.

## 3. What we refuse (single list: `expert-ecom/references/pratiques-refusees.md` §4)
- Paying an "insider" to get an ad approved or to avoid a ban: against Meta's terms, and it is an expense (forbidden for the agent).
- Buying accounts, running accounts in relatives' names, building an "invincible setup" of several backup Business Managers: borrowed identity, loss of all recourse.
- New account, new company or new payment provider after a block.
- Republishing a rejected ad unchanged; rewording the same promise to get past review.
- Proxies, remote server, "anti-detect" browser to hold several identities ("invincible set-up"): circumvention of integrity checks.
- **Ad account rented from an agency**: a legitimate option for CAPACITY only (personal account capped or blocked although compliant), never to run ads that the personal account has had rejected (health, before / after): getting around a policy remains a violation, whatever the account. Fees and contract: owner's agreement (money, forbidden for the agent).
Write "refused: <line from pratiques-refusees.md>" and the honest version.

## 4. What really protects revenue
- Consented customer emails and SMS (ecom-retention): that is the revenue that survives a blocked account.
- A second owned traffic source (brand organic, Google Merchant Center: ecom-google), not a second ad account.
- An ad and a page that say the same thing (product, price, delivery time = worst observed time).
- Simple claims: the big rejection risk comes from medical elements (white coat, "recommended by doctors"), not from a party product (ESTIMÉ, stated by a practitioner).
