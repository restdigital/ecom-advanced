# Starting a study (§ 0 of SKILL.md, in detail)

> Contents — Read through this list, then read the relevant range (offset/limit). Lines · heading.
> - 26-31 · 0. Where to write, which paths, who proofreads (settle before…
> - 33-41 · 1. Choose the mode, write it at the top with its budget…
> - 43-48 · 2. Reuse what exists first
> - 50-60 · 2 bis. Update an existing study ("mets à… [if: update]
> - 62-68 · 3. Carry over the results of ads already tested
> - 70-83 · 4. Owner's decisions (all of them, not only…
> - 85-87 · 5. Current sales page (the owner's own or the…
> - 89-99 · 6. Viability
> - 101-116 · 7. Market outside France [if: outside France]
> - 118-125 · 8. When to redo the study (new dated study,…
> - 127-132 · 9. Content of section 0 ("At the top"), in this…

Version: 0.17.0 (history: CHANGELOG.md). Load at every new study, before collection: mode, proofreading, ads already tested, outside France, when to redo.
In short:
1. First settle where to write, which scripts, who proofreads (§ 0, configuration line).
2. EXPRESS or COMPLET mode according to the decision to take (§ 1); update without overwriting anything (§ 2 bis).
3. All existing material and all the owner's decisions read in full (§ 2, § 4); ad results carried over (§ 3).
4. Viability at the top, including regulated categories (§ 6); one country = one study (§ 7).
5. When to redo the study, additions log (§ 8); exact content of section 0 (§ 9).

## 0. Where to write, which paths, who proofreads (settle before anything)
**Installation configuration** (only line specific to an installation; elsewhere, the skill says *the project*, *the proofreader*, *the proofreader's mailbox*): project = the project folder; proofreader = another agent or a person who did not do the study. Another installation: replace these four values (`<A_REMPLIR>`), nothing else.
- **Store folder**: the one named by the project's STATE.md (title and touched files); it is the project's `boutique-*` folder that contains `strategie/`. A single `boutique-*` folder: that is it. Several, or no `strategie/`: ask the direct boss before writing, never guess. The study goes in `<store folder>/strategie/`.
- **Scripts**: called by their full path, from any folder: `python "$HOME/.claude/skills/ecom-etude-cible/scripts/compter.py" <étude> <avis-bruts>` (same form for `verifier_verbatims.py`; `$HOME` works in bash and PowerShell). Both files passed as arguments by their full path too.
  - Copy check, before the first call: `--version` on each script returns the SKILL.md version (`0.17.0`). Script absent, error, or another version: run those in `<source du skill>/scripts/` and write at the top *scripts de la source, copie installée périmée*; notify the pack maintainer, who redoes the copy. A study checked by a script of another version is never said to be checked.
- **Proofreader**: a quality-control agent who did not do the study. Called by a message `STATUT : nouveau` in the proofreader's mailbox: subject, full paths of the study and review file, what they must do (`--version` then both scripts, reread 5 coding lines against the original review, check the list of groups). Outside this installation: any agent or person who did not do the study. While awaiting their return, the study carries *relecture demandée le <date>, non faite*.

## 1. Choose the mode, write it at the top with its time budget
Decision rule: the mode is chosen by what the study must allow you to decide, not by the wish to know everything.
- **EXPRESS** if one of these conditions is true: first test of a product (no ad ever launched), dated window less than 3 weeks away (Christmas, season, event), or written request from the owner.
  - Sections returned: 0, 3, 5, 6, 7, 12 (3 FROID angles and 2 PAGE angles at most) and 13. The other titles stay in place with *non faites, à faire avant le passage à l'échelle*.
  - Volume: 30 whole reliable reviews minimum (not 100 targeted); counting rules, the BLOQUANT flaw, both scripts and the hard rules of § 4 remain whole. Nothing is lightened on proof: we cut sections, never the check.
  - Time: about 3 h (skill threshold, not validated on sales: 1 h collection, 1 h coding and counting, 1 h writing and checking). An agent exceeding 5 h stops, returns what is ready and writes why.
  - Grid: the reduced version of `grille-diagnostic.md` (list at the top of that file).
- **COMPLET** in all other cases, and mandatory before scaling (scaling a winning angle), on a stage 3 or higher market, or after a failed first test you want to understand. All sections, whole grid. Time: about 1 to 2 days (skill threshold, not validated on sales). An EXPRESS study is completed into COMPLET: new dated study that reuses the previous one (§ 2).
- Beginner's mistake: spending a week of research on a 25 € impulse product while the Christmas window closes. Research serves the decision; a lost window cannot be recovered.

## 2. Reuse what exists first
List to read: every file in `strategie/` (study, product sheet, offer, brand, ad plans and diagnostics, research, avatar, angles, beliefs), plus the competitor and ad records in the store folder (`CONCURRENTS*`, `inspiration-pubs/`, `references-conversion/`, validated page copy). Each is read in full, or said to be partial at the top with the lines read.
- Reviews they cite are filed in the review file; we ENRICH: what is missing, what changes, with proof. No existing file is overwritten: the new study has its own date.
- A count from a previous study that cannot be found line by line in the review file is not reused: we restart from the recountable N (`compter.py`) and say so.
- A file not read in full: its reviews are not filed and the study does not say "nothing new" about it.
- A review file copied from an older collection or another agent: say so at the top (the script proves fidelity to the file, not to the original page) and reread 5 random lines at the source if still accessible.

## 2 bis. Update an existing study ("mets à jour l'étude")
Case: the skill has changed, the additions log is to be merged, a small batch of reviews arrives, or the owner has taken decisions since. It is not a third mode: the study keeps the original's mode (EXPRESS or COMPLET) and writes it `<mode>, mise à jour de ETUDE-CIBLE-<date>.md`. Decision rule: an update returns a study that the current version of the skill would accept, without losing anything from the old one.
1. **Files**: new study dated today; the old one stays intact, never retitled or modified. Without collection: count the latest review file under its name. With a new batch: new dated file that takes over all lines of the old one (same ids) then adds the new ones, and says so at the top.
2. **Numbering**: headings with the number and name of § 3 of SKILL.md. If the old study had another numbering, section 0 gives the mapping in one line (*ancienne 13 = section 16*).
3. **Recount everything the scripts can count**, on today's file: counts of scenes and words, negatives, BLOQUANT groups and ratios, confidence, angle ranking. A changed result is written in the table of differences.
4. **Old counts without a source line** (taken from a research, a table, a hand-made study): never in a section, never the basis of a ranking, ratio or angle. Cited once only, in section 0, in the table of differences, as `13 sur 28 (ancien, non recomptable)`. If a fact no longer has a recountable count, the section says *non recomptable, à recollecter* and re-collection goes into the 3 final gaps.
5. **Table of differences** in section 0: `section | avant (<date>) | maintenant | cause`. Cause = new data, skill rule (version) or owner's decision (date). It is the first thing read by the agent who knows the old study.
6. **Sections without new data**: taken over as they are if their counts are recountable, with *reprise du <date>, recomptée*; otherwise *reprise du <date>, non revue*, without figures.
7. **What the current version requires and the old one did not have** (examples: image 0 and 3 hooks per FROID angle, role, status and targeted offer of each angle, search words, objection families, written BLOQUANT groups): done in the update. Hooks remain PROPOSITIONS (unless the owner says otherwise). What cannot be done without data: written in the 3 final gaps, with the act that unblocks it.
8. **Owner's decisions taken since the old study**: read in full and applied (§ 4) before writing any objection answer or angle.
Error seen (test case of 28/11/2026): taking over sections of the old study with their counts "for the record" and a cautionary label; the next agent reads the figure, not the caution.

## 3. Carry over the results of ads already tested
The market judges an angle; reviews only ground it.
- Read the latest `strategie/DIAGNOSTIC-PUBS-AAAA-MM-JJ.md` (ecom-ads) and `SUIVI-PUBS.md` if it exists; cite their date. None: *aucun angle testé*, written at the top.
- For each angle already tested, carry into section 12 its market status with the date, the deciding metric and the source file: **GAGNANT** (winner in the sense of ecom-ads, with its metric: hook rate, link CTR, CPA against maximum CPA) or **MORT** (cut according to the cutting rules written before the test). Thresholds are those of ecom-ads, never reinvented here.
- A MORT angle does not return to the FROID ranking, unless the cause of death is elsewhere (page, offer, failed creative) and the diagnosis writes it: it then returns À TESTER, with that reason.
- An ad cut early (first day, on cost per click or without sales, on a small budget) often condemns a hook or a creative, not the angle: the study marks MORT only the angle that the ecom-ads diagnosis declares dead as an angle (several creatives, several hooks). Otherwise: *créa coupée le <date>, angle non jugé* (expert HYPOTHÈSE).
- A GAGNANT angle goes ahead of every FONDÉ angle in the FROID ranking; new proposals serve to iterate or double it, not replace it.

## 4. Owner's decisions (all of them, not only avatar and hooks)
Decision rule: a written decision of the owner overrides the skill's rule (common rule 3); a study that contradicts it sends page and ads in the wrong direction.
- Read IN FULL DECISIONS.md, retours.md and STATE.md of the project and the store. In an update: at least everything dated since the old study, and the most recent line on each subject.
- Section 0: table *décisions lues*: `date | décision (en italique) | sections de l'étude touchées | effet`. No decision touched: *aucune décision ne change l'étude*, written.
- What a decision most often changes:
  - what we assert (e.g. assert nothing about a performance, remove a FAQ question): answers of section 5, proof, angles and hooks of section 12. A contrary answer is removed; the line says *retiré : décision du <date>*;
  - the market or target (country, audience): sections 0, 2 and 7;
  - visuals (generated photos, illustration photos): viability signal in section 0 and visual-compliance proof of the BLOQUANT;
  - the offer and delivery times: sections 13 and 15, always read in OFFRE.md.
- A decision that hits a prohibition or a legal rule does not apply: its cost is written in section 0 and it is submitted to the owner.
- **Avatar and hooks** (words "avatar", "hook"; the most recent is authoritative, cited with its date):
  - if the owner writes them: no written avatar or hook; section 2 becomes "Matière pour l'avatar" (same headings as a table of counted verbatims) and section 12 gives angles without hooks;
  - if proposing is allowed, or without instruction: avatar, angles, image 0 and hooks come out as PROPOSITIONS, the owner decides.
- Error seen (test case of 28/11/2026): looking only for the words "avatar" and "hook", and keeping in section 5 an answer about warmth that the owner had removed the day before.

## 5. Current sales page (the owner's own or competitor no. 1's)
- Read it and note in 10 lines its promise, offer, proof, what it does not say. Page not yet online: read the theme preview if accessible, otherwise the latest validated copy and DECISIONS.md, saying which and their date.
- If it is the owner's: compare it with the owner's decisions (DECISIONS.md, OFFRE.md) and list every contradiction (guarantee, date, price, badge). The agent reports it to the owner and the store agent; it changes nothing.

## 6. Viability
- Look for a dated decision on this product (decision-business (optional skill, if installed: decision-business (not published)), DECISIONS.md, FICHE-PRODUIT); without one, say so at the top.
- During collection, write at the top any signal that can kill the business: real face, character or brand printed without rights; compliance (regulated category, GPSR: `expert-ecom/references/legal-vente-fr.md`); repeated quality flaw; saturation; dependence on a single supplier; identical generic product at the leader (its gap is then fixable only by changing supplier or model, `collecte.md` § 1); all page visuals generated (no photo of the real product: a visual compliance flaw then cannot be lifted).
- **Regulated categories** (viability signal, never an angle):
  - cosmetic sold in the EU (cream, care, makeup, self-tanner): a responsible person established in the EU, designated in writing when the manufacturer is outside the EU (Regulation (EC) no. 1223/2009, art. 4); a safety assessment and report before placing on the market (art. 10); an information file kept 10 years (art. 11); an electronic notification before placing on the market (art. 13); no claim of a function the product does not have (art. 20).
    - VÉRIFIÉ: EUR-Lex, text of the regulation read on 28/11/2026 (consolidated version not reread), re-verify on 2027-05-28.
    - A seller reselling under their own brand becomes themselves the responsible person (art. 4).
    - "Supplier certificates are enough" is false: the top line writes these obligations and who fulfils them.
  - Food supplement, health, slimming: a nutrition or health claim is allowed only if the EU has authorised it, and promising how many kilos are lost or in how much time is excluded (Regulation (EC) no. 1924/2006, art. 12: ESTIMÉ, text not opened here); a claimed therapeutic effect makes the product a medical device or a medicine: out of scope without expert opinion. Ad accounts blocked more often in these niches (ESTIMÉ, practitioners' opinion): never get around a block.
  - In reviews, a health scene ("it cures", "I lost") is coded and counted; it never becomes an angle or an objection answer.
- The study does not calculate margin: ecom-offre and decision-business.

## 7. Market outside France
Rule: one country = one study, collected in its language; the figures of `objections-confiance-fr.md` never hold outside France; never translate a French study.
- Ready files: `objections-confiance-gb.md` (United Kingdom), `objections-confiance-de.md` (Germany, Austria), `objections-confiance-us.md` (United States). Other country: produce `references/objections-confiance-<pays>.md` (e.g. `-se`, `-no`, `-fi`) on the template of `sources-avis-par-pays.md` § 5; in EXPRESS, if time is short, 5 dated lines in section 0 (payment, delivery time, returns, seller identity, taxes on arrival), labelled, and the country file proposed for the next study.
- Two countries, one language (Germany and Austria, France and French-speaking Belgium, United States and English-speaking Canada): ONE study as long as reviews come from the same sources; the second country in one HYPOTHÈSE line in section 0 ("same objections presumed, to confirm with 10 reviews from the country"). Two studies as soon as sources, prices or objections diverge, or a law of the country changes the answer (returns, payment, notices).
- To search and date country by country (starting names, ESTIMÉ until the page is opened):
  - reassuring payment methods: instalments (Klarna), national mobile payment (Swish in Sweden, Vipps MobilePay in Norway and Finland);
  - review and price comparison platforms where the buyer checks (Trustpilot; Prisjakt, PriceRunner);
  - accepted delivery time and expectations on returns; language of page and customer service; country duties and VAT (expert-ecom, `marche-pays.md`).
- A practitioner's starting benchmarks for other countries (ESTIMÉ, announced by a training course, 2025-2026; leads to verify, never facts for the country file):
  - Germany: PayPal and pay-by-invoice expected, free returns expected, serious tone. The course's figure ("more than 70% of purchases by PayPal") cannot be found: the EHI study gives PayPal at 28.5% and invoice at 25.8% of 2024 online revenue (VÉRIFIÉ (secondary source: mobiflip.de, EHI study "Online-Payment 2025", read on 28/11/2026)). Write the verified figure, never the course's.
  - Netherlands: iDEAL; Belgium: Bancontact; Finland: Paytrail and instalments; Czech Republic and Italy: cash on delivery still used (with refusals on delivery in Italy); Spain: price and cart more sensitive; United Kingdom: customs and VAT separate from the EU; United States: long guarantee expected, frequent chargebacks.
  - Ad cost by country (a practitioner's benchmark, 2025, ESTIMÉ): Spain and Italy cheaper than France; small markets (Czech Republic, Finland) very cheap but quickly capped; Germany, United Kingdom and United States more expensive, higher carts. This benchmark serves country choice (expert-ecom), not the study.
  - English ad distributed in several countries (practice cited by a practitioner, ESTIMÉ): the study is then done on English reviews from the targeted countries, country written in each source; never a translated French study.
  - Cultural proximity (France, Spain, Italy): an angle winning in one country is a hypothesis of test ORDER in the neighbouring country, never proof; the country's study remains due (EXPRESS allowed), in its language.
  - The country choice itself is not made here: it goes through expert-ecom (`marche-pays.md`) and the owner's written decision.
- The market decision remains a written decision of the owner (`marche-pays.md` § 4): as of 28/11/2026, last written = France; Sweden, Norway or Finland are a lead mentioned by the owner (retours.md), not a decision.

## 8. When to redo the study (new dated study, the old one kept)
Triggers, the first reached suffices: 10 answers to the post-purchase form; 30 reviews specific to the store; new country; main angle declared fatigued by ecom-ads; 60 days since the last study (skill threshold, not validated on sales).
Between two studies: a class C objection recurring under OUR ads (same family, 3 comments or more: skill threshold, not validated on sales) goes into section 5 of the current study, marked *ajout du <date>*, and is proposed to ecom-ads as a comment-reply video (type 32 of `ecom-ads/references/hooks.md`).
**Additions log** (appendix of the current study, after coding; a practitioner's idea: the target document is never finished, ESTIMÉ):
- What goes in, as it comes: new reviews (positive and negative), customer service messages, form and survey answers, new objections or frustrations under our ads. Each entry: date, source, id in a dated review file (new `avis-bruts-AAAA-MM-JJ.md`, never an old one rewritten), category, one line on what it changes or *rien*. No verbatim between « » in the log: the text stays in its review file, the id is enough (both scripts read only the study's review file, and `compter.py` would take a table line with a verbatim for a coding line).
- What does not go in: a count. The `n/N` of sections only move at the new study (recount by `compter.py`); the log only says *à recompter*.
- Who reads it: ecom-ads before each new creative batch, ecom-page-produit before a page touch-up; the agent adding an entry announces it to the agent concerned.
- Thresholds: when the log reaches a trigger above (10 form answers, 30 own reviews...), the study is redone and the log is merged into it.

## 9. Content of section 0 ("At the top"), in this order
1. Product, market, skill version (`ecom-etude-cible 0.17.0`) and script versions (`--version`), mode and its reason; update: from which file, mapping of old numbers, table of differences (§ 2 bis).
2. Counted review file (exact name) and N, reviews displayed per site (number, rating, date, *négatifs tous collectés : oui/non*), sources and dates, base status (*BASE SUFFISANTE* or *BASE FAIBLE*, `codage.md` § 1), biases.
3. Table *décisions lues* (§ 4); instruction on avatar and hooks; latest DIAGNOSTIC-PUBS (§ 3); competitor no. 1 dated (`analyse-concurrents.md` § 1).
4. BLOQUANT groups written BEFORE coding (measure, entry rule), then the three-figure line of each group and its verdict (`codage.md` § 3 and § 3 bis), the exact measure and who does it.
5. Product name gap (section 6), viability (§ 6), current page in 10 lines and its contradictions (§ 5), dated window and cost of a block, proofreading requested (§ 0), acts expected from the owner.
