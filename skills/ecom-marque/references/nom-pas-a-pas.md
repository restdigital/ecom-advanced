Version 0.7.0, 2026-11-29. The EXECUTABLE naming method: 9 steps in order, each with its action, its exit gate and the file where it is written, then the availability table by region. It complements (without repeating) `nom-de-marque.md` (criteria and traps) and `verification-depot.md` (protocol for near matches, tools, costs). Durations are operator HYPOTHÈSES. Example names: FICTIONAL, not verified. Load for « trouve un nom de marque », « ce nom est libre ? », and at steps 2 to 4 of the SKILL.

## 1. The 9 steps
| # | Action | Exit gate | Written in | Duration |
|---|---|---|---|---|
| 1 | Set the brief: product (customer's word), target and tone (target study sections 2 and 6, `ton-de-marque.md`), markets sold AND planned within 2 years, languages, launch channel | 5-line brief; missing market = ask the owner, never "France" | MARQUE.md §0 | 15 min |
| 2 | Fix the source words: 5 to 10 words of use, gesture, emotion, sound (never the word that describes the category, it is banned) | dated list | draft of MARQUE.md §2 | 15 min |
| 3 | Produce 40 to 60 candidates with the 8 processes of §2 | at least 40, otherwise continue (`nom-de-marque.md` §4) | same | 40 min |
| 4 | Flash filter: `python scripts/controle_marque.py --nom <liste>` (criteria 1 to 3), then criteria 4 to 8 by hand (`nom-de-marque.md` §2) | 5 to 8 survivors, each drop with its reason in one line | same | 20 min |
| 5 | Score the survivors with the grid of §3 | the 3 to 5 best scores | same | 10 min |
| 6 | Availability test by region (§4), from most to least deadly: trademarks, real use, domain, social networks. A search that sends the project name outside = owner's agreement first (forbidden to the agent) | per candidate: "free", "reserve" (advice of counsel) or "rejected", each step dated | MARQUE.md §3 | 1 to 2 h |
| 7 | 5-person test (`nom-de-marque.md` §5): the owner runs it, the agent prepares the sheet | 4 out of 5 spell it right, no awkward word cited twice | MARQUE.md §2 | 30 min |
| 8 | Reserve on the day of the choice: handles, .com and market extension (agreement per expense, owner's action) | « à réserver, accord demandé le <date> » or reserved | MARQUE.md §11 | 15 min |
| 9 | Decide: the chosen one + 2 reserves, the reason for each drop, the cost of a name change if the name is already live | one-sentence verdict at the top of MARQUE.md | MARQUE.md verdict | 10 min |
Total ~3 h 30 for a new name. The veteran's trap: getting attached before step 6. A name does not exist before its 5 verification stages.

## 2. The 8 creation processes (with a FICTIONAL example each)
1. **Glue two roots**: "pli" + "ixo" gives "Plixo" (foldable bottle). Trap: the result evokes the product too closely if both roots are descriptive.
2. **Cut a word**: "lumière" becomes "Lumo". Trap: the cut can give a vulgar word in another language.
3. **Change a letter**: "brume" into "bruma". Trap: one letter's difference from a known brand = probable confusion, not protection (`nom-de-marque.md` §6).
4. **Borrow a short word from a neighbouring language**: "verda" (green). Trap: an awkward meaning for a native speaker; have it reread (`marches.md` §3).
5. **Onomatopoeia or sound of use**: "Mouno" for an animal. Trap: a sound that can be spelled two ways.
6. **Truncated verb of a gesture**: "Offri" for offrir. Trap: too close to a descriptive word (cannot be registered).
7. **Invented proper name** (plausible first name): "Alba", "Tavea". Trap: common, therefore often already registered; longer verification.
8. **Arbitrary word** (real word unrelated to the product): "Atlas" for candles. Trap: needs more advertising to create the link (`nom-de-marque.md` §3).
Mix at least 4 processes; a list made with a single process gives names that resemble each other and all fall together to the same conflict.

## 3. Scoring grid (0, 1 or 2 per row, 20 points; elimination first, scores after)
| Criterion | 2 | 1 | 0 |
|---|---|---|---|
| Ear: only one way to spell it | 5 people out of 5 | 4 out of 5 | 3 or fewer |
| Length and syllables | 4 to 8 letters, 1 to 3 syllables | 9 letters or 4 syllables | more |
| Meaning in the market's languages | neutral or positive everywhere | one doubt to have reread | awkward meaning (eliminatory) |
| Distinctiveness (`nom-de-marque.md` §3) | invented or arbitrary | suggestive | descriptive (eliminatory) |
| Range (2nd and 3rd product) | covers the whole niche | one reservation | locks into one product |
| Domain and handles | .com and handle free | a variant free | none free (eliminatory if .com is used in the niche) |
| Distance from a known brand in the category | no resemblance | distant resemblance | close (eliminatory) |
| Pronunciation on video | clear | one hesitation | confused |
| Logo possible at 32 px | short readable wordmark | long but readable | unreadable |
| Fit with the tone of MARQUE.md §7 | obvious | neutral | contradictory |
Keep the 3 to 5 best; two candidates less than 2 points apart: the 5-person test decides. A score is never a verification: a 20 out of 20 can fall at step 6.

## 4. Availability by region (the test of step 6)
Reading order: the registries of the markets where the shop sells now, then those of the 2 years. For each row: the near-match query protocol (`verification-depot.md` §1 bis: identical, root with wildcard, 3 phonetic variants, translation), the dated screenshot, the number and owner of the marks kept, read on the official registry, never on a mirror.
| Region | Where to search | Particularity of the test | Eliminates | After agreement? |
|---|---|---|---|---|
| France | INPI database, company directory | first to file; INPI does not check prior rights at filing | identical or close mark for similar products; earlier company or trading name | yes if the name is the project's |
| European Union | EUIPO eSearch plus, TMview; TMclass for the class | an EU mark is valid in all states; an opposition in a single country is enough to block it | same, and national mark of a neighbouring country | yes |
| United Kingdom | British office trademark search (UKIPO); Companies House for companies | separate from the EU since Brexit | close British mark; company with the same name | yes |
| United States | Trademark Search and TSDR (USPTO); state registry of the LLC | no mark is "free" just because it is unregistered: rights arise from use; also search Amazon, Etsy, Google | close mark in force or pending; real use without filing; US counsel mandatory for a foreign applicant (`marque-us.md`) | yes |
| Canada | CIPO trademark database; provincial name registry | reread French AND English | close mark; meaning in Quebec French | yes |
| Australia, New Zealand | IP Australia trademark search, IPONZ database | first to file | same | yes |
| Switzerland | IGE registry | outside the EU: an EU filing does not cover it | same | yes |
| Gulf, Latin America, Asia | national offices; WIPO global database (Global Brand Database) for a first sort | transliteration (Arabic, Chinese): meaning and sound to be reread by a native speaker; in China others file before the owner (trademark squatting, `marches.md` §2) | INCONNU for most: say "not covered", never conclude | yes |
| Everywhere | domain (.com + market extension) via a registrar, ICANN Lookup; TikTok, Instagram, Facebook, YouTube, Pinterest handles, one by one by hand | a handle tool is not a trademark check | .com used in the niche; handle taken on the launch's main network | no for consultation, yes for reservation |
Writing rule: each row of the table becomes a dated row of MARQUE.md §3 (tool, query, date, result, who). « Pas fait » stays « pas fait ». "Free" is a forbidden word without the dated steps (« aucune marque proche trouvée par requête X du <date> » is the only statement allowed).

## 5. Candidate sheet (to fill for each name kept)
| Field | Content |
|---|---|
| Name, process, product word in front | |
| Criteria 1 to 8 (script + hand) | |
| Score out of 20 (§3) | |
| Close marks by region (number, owner, class, reading date) | |
| Real use (Google, Amazon, Etsy, TikTok Shop) | |
| Domain and handles: status on <date> | |
| 5-person test: date, result, associated words | |
| Cost of a name change if already live (domain, handles, descriptor, pixel) | |
| Verdict: kept, verified reserve, rejected + reason | |

## 6. Textbook case (FICTIONAL, 5 lines)
Shop of slow-feeder bowls for dogs, US and UK sales. Source words: manger, lent, grain, patte, tour. 52 candidates via 6 processes. Flash filter: "Mouno" passes, "GamelleLente" falls (descriptive, 12 letters), "Tour-Pat" falls (hyphen), "Pawz" passes the script but falls by hand (ear spelling, two ways). 5 survivors scored; 3 verified in the United States (Trademark Search then TSDR, agreement requested), the United Kingdom (UKIPO search) and on .com; 1 rejected for a close mark in class 31. Chosen: the best-scored one that passes the 3 regions and the 5-person test; the other two remain as verified reserves.
