# Competitive & Improvement Analysis — `media-literacy-curriculum`

> Scope: open, evidence-based, strictly non-partisan media/digital-literacy curriculum (spotting
> misinformation, evaluating sources, understanding algorithms & AI content) for schools and
> community settings. Civic guardrails: non-partisan, evidence-based pedagogy, sourced,
> age-appropriate, open-licensed. Analysis grounded against PLAN.md v0.1.0 and TASKS.md (M0–M5).
> All competitor claims cited to primary/secondary web sources (URLs inline).

---

## 1. Correctness & completeness review of PLAN.md

The plan is unusually strong and internally consistent. It correctly identifies the field's core
empirical result and builds on it rather than around it. Section-by-section findings:

**Evidence-based methods — CORRECT and current.** The plan anchors on lateral reading + SIFT, Civic
Online Reasoning (COR) task design, and inoculation/prebunking, and explicitly *rejects* CRAAP-style
checklists. This matches the research consensus. Wineburg & McGrew showed professional fact-checkers
"read laterally" (leave the page) while students/academics read vertically and were slower and less
accurate ([Stanford GSE](https://ed.stanford.edu/news/it-doesn-t-take-long-learn-how-spot-misinformation-online-stanford-study-finds);
[HKS Misinfo Review, college course](https://misinforeview.hks.harvard.edu/article/lateral-reading-college-students-learn-to-critically-evaluate-internet-sources-in-an-online-course/)).
A 2022 SHEG field experiment (n=271 treatment) found significant growth in judging digital-content
credibility ([COR across the curriculum, ERIC](https://files.eric.ed.gov/fulltext/EJ1405276.pdf)).
CRAAP is now widely criticized as analog-era and inferior to lateral reading
([Rethinking CRAAP](https://www.researchgate.net/publication/337792843_Rethinking_CRAAP_Getting_students_thinking_like_fact-checkers_in_evaluating_web_sources);
[Dismantling the Evaluation Framework, Lead Pipe](https://www.inthelibrarywiththeleadpipe.org/2021/dismantling-evaluation/)).
The plan's "prefer methods shown to work; document why weaker ones are excluded" is exactly right.

**Prebunking/inoculation — CORRECT, but one nuance to add.** The plan cites inoculation correctly;
the evidence base (Bad News game; Roozenbeek & van der Linden; Jigsaw 2-minute video prebunks on
YouTube) is robust across cultures
([Nature HSSC](https://www.nature.com/articles/s41599-019-0279-9);
[Traberg/Roozenbeek/van der Linden review](https://journals.sagepub.com/doi/full/10.1177/00027162221087936);
[HKS cross-cultural](https://misinforeview.hks.harvard.edu/article/global-vaccination-badnews/)).
**Gap to flag:** inoculation studies also show *decay* — protection wanes without "booster"
exposure. The plan's retention/delayed-post-test metric is the right instrument, but the framework
should explicitly design *boosters/spaced reinforcement*, not just measure decay after the fact.

**Non-partisan example selection — STRONGEST design choice, mostly complete.** Treating neutrality as
a tested, CI-gated subsystem (rubric + automated lint + multi-perspective panel) rather than a
disclaimer is the plan's signature move and is correct: media-literacy material most often smuggles
in partisanship through *example selection* and *outlet ranking*, both of which the plan refuses as
named non-goals. Two correctness caveats: (a) an **automated "neutrality lint" risks false
confidence** — keyword/entity detection cannot catch framing, selection bias, or asymmetric example
difficulty; the plan already says the lint is "advisory-first, panel is authority," which is the
right guardrail, but the acceptance criteria should state the lint must **never be cited as evidence
of neutrality**, only as a triage filter. (b) "Cross-spectrum balance" is itself a contestable,
US-centric frame (implies a one-dimensional left/right axis); the rubric should prefer
**non-political analogues by default** and treat "balanced political pair" as the fallback, which the
plan mostly does — make that ordering explicit and globally framed.

**Age-appropriateness — UNDER-SPECIFIED.** The plan defers the pilot context (secondary school vs.
public-library adults vs. ESOL) to an open question, which is honest, but the *same* readability and
example bands cannot serve a 7th grader and an ESOL adult. Recommend committing to **one primary
learner band for v1** (the assessment instrument, examples, and reading level all depend on it) and
treating the others as M3 localization variants, rather than authoring "neutral to audience."

**Assessment of efficacy — CORRECT and a differentiator.** Task-based (perform a lateral-reading
task, scored on a rubric) rather than a definitions quiz is exactly the SHEG/COR methodology and the
right call; the "kill-gate: if the instrument can't detect skill change, fix it before scaling" is
excellent. Add: pre-register the rubric and, ideally, **validate against an existing open COR
assessment** to anchor construct validity (see §8).

**Currency re: genAI/deepfakes — PARTIALLY ADDRESSED, needs elevation.** The plan includes a synthetic
-media lesson (M2, task 010) at "recognition level," which is correct given that detection-by-eye is
unreliable. But genAI is the field's fastest-moving frontier and the plan treats it as one breadth
lesson. 2025 sources show this is the single biggest curriculum gap industry-wide — most K-12
material predates generative AI, "research consistently shows a gap between confidence and actual
ability to spot deepfakes," and provenance/"trust instinct vs. evidence" is the teachable pivot
([K-12 Dive](https://www.k12dive.com/news/how-spot-deepfakes-AI-schools-media-literacy/707438/);
[UNESCO, Deepfakes and the crisis of knowing, Oct 2025](https://www.unesco.org/en/articles/deepfakes-and-crisis-knowing)).
Recommend the genAI/provenance thread run **through the whole curriculum** (C2PA/content
credentials, "verify provenance not pixels," AI-text/image tells are unreliable so fall back to
lateral reading) rather than being siloed. This is also the strongest currency-based differentiator
(see §4).

**Avoiding political bias — robust.** Recency cool-off on political examples, no current-election
live claims, redirect-to-method (a "verdict" request becomes a lateral-reading exercise), dual-use
rule (manipulation taught at recognition level only), and refusal of outlet trust-scores are all
present and well-reasoned. The "no outlet ranking" stance is well-judged: outlet rankings are the
most common partisanship vector and they go stale fast.

**Educator review & governance — present and honest.** Domain expert + multi-perspective neutrality
panel + accessibility reviewer + attorney carve-out for legal claims, all marked `TO BE SECURED`
with `verifiedNeed:false`, a dated partner-acquisition plan, and a pivot/mothball decision rule. This
is the right posture. **Completeness gaps:** (1) no explicit **pedagogical-effectiveness pilot of the
neutrality panel itself** — who certifies the panel is genuinely multi-perspective and not nominally
so (the plan asks this as an open question but provides no mechanism); (2) **facilitator training**
is a deliverable (guides + discussion norms) but there's no plan to *observe* whether facilitators
actually deliver it neutrally — neutrality of content ≠ neutrality of delivery; (3) standards
alignment (e.g., US state media-literacy mandates like Illinois/California, AASL/ISTE, or
NAMLE/UNESCO competencies) is "alignment-ready" in the schema but not a worked deliverable, which
will matter a great deal for school adoption.

**Net:** PLAN is correct on the science and exemplary on neutrality-as-subsystem. The two most
important correctness findings are (i) the **non-partisan automated-lint must be explicitly demoted
to a triage filter that can never certify neutrality** (over-trusting it would itself be a quality
failure), and (ii) **genAI/provenance currency should be a cross-cutting thread, not one M2 lesson**,
because that is where the entire field is under-served right now.

---

## 2. Competitive landscape

| Competitor | What it is | Strengths | Weaknesses (vs. this project) | License |
|---|---|---|---|---|
| **Stanford History Education Group / Civic Online Reasoning** (now Digital Inquiry Group) | The research origin of lateral reading + the COR lessons/assessments | Gold-standard evidence base; free; classroom-tested; the *method* this plan builds on | US-centric examples; **not openly licensed for adaptation** (papers CC BY-NC-ND; lessons mixed/non-derivative); not translation-ready; light on genAI | Mixed; research CC BY-NC-ND, lessons "free" but largely non-remix |
| **News Literacy Project — Checkology** | Leading US platform; interactive lessons grades 5–12 | Polished, gamified, teacher dashboard/gradebook, covers algorithms & conspiratorial thinking; nonpartisan brand; all 50 states | **Proprietary platform** requiring accounts/registration; not open-licensed/printable/forkable; US-only; no offline/print/ESOL adaptation; platform lock-in | Proprietary (free-to-use, closed) |
| **Mike Caulfield — SIFT** | The "Stop, Investigate, Find better coverage, Trace" moves | Simple, memorable, widely adopted in libraries; openly shareable; the practical packaging of lateral reading | A *method/heuristic*, not a full curriculum with lessons, assessment, accessibility, or facilitator guides | Openly available (Hapgood blog) |
| **MediaWise (Poynter)** | Teen Fact-Checking Network; Google-funded | Engaging short-video format; reaches underserved teens; uses SHEG's 3 questions | Google.org-funded (independence optics); video-first not curriculum; not a structured open course | Free, not a forkable curriculum |
| **First Draft → Information Futures Lab** | Pioneer of prebunking/verification training | Authoritative prebunking/verification playbooks | **Shut down June 2022**; resources archived (Internet Archive) — now *static*, an opportunity to preserve/extend | Resources "kept public," archived |
| **Google Jigsaw — Prebunking** | 2-min inoculation video ads (with Roozenbeek/van der Linden) | Strong cross-cultural efficacy evidence; scalable | Single-technique microdoses, not a curriculum; corporate provenance | Mixed/free |
| **UNESCO Media & Information Literacy (MIL)** | Model MIL curriculum for educators/learners (2nd ed.) | **Genuinely open (CC)**; global/multilingual; 2nd ed. adds AI, digital citizenship | Policy/teacher-training framework, not classroom-ready age-banded lessons; high reading level; not a graded course with assessment | Open (Creative Commons) |
| **Common Sense Media — Digital Citizenship** | 140+ K-12 lessons; very widely used | Free, research-backed, classroom-tested, professional production | **CC license with NO remixing/derivatives** → can't legally adapt/translate/print-modify; digital-citizenship breadth dilutes misinfo depth | CC, no-derivatives |
| **Newseum (defunct) / EAVI** | Newseum ED media-literacy (now archived); EAVI (EU) infographics/maps | Useful artifacts (e.g., "beyond fake news" types) | Newseum defunct; EAVI EU-centric, fragmentary, not a course | Mixed |
| **Google Be Internet Awesome / Interland** | Game for ages 7–12 on safety + some media literacy | Engaging, free, large reach | **Conflict of interest** (the platform company teaching about algorithms/credibility); safety-skewed, light on lateral reading; young children only | Free, closed |

Key cross-cutting finding: **almost every strong evidence-based product is either closed/non-remix
(SHEG, Checkology, Common Sense) or open-but-not-classroom-ready (UNESCO MIL, SIFT).** No single body
is simultaneously *evidence-based + openly adaptable (CC-BY) + non-partisan-by-construction +
genAI-current + accessible/translatable + with a validated task-based assessment.* That is the seam.

Sources: SHEG/COR ([cor.inquirygroup.org](https://cor.inquirygroup.org/),
[OER Commons COR collection](https://oercommons.org/curated-collections/1277)); Checkology
([get.checkology.org](https://get.checkology.org/)); SIFT
([Hapgood](https://hapgood.us/2019/06/19/sift-the-four-moves/)); MediaWise
([Google blog](https://blog.google/outreach-initiatives/google-news-initiative/teen-fact-checkers-fighting-misinformation/),
[NAMLE](https://namle.org/partner-spotlight-mediawise-more-than-just-fact-checking/)); First Draft
([Wikipedia](https://en.wikipedia.org/wiki/First_Draft_News),
[Wardle update](https://firstdraftnews.org/first-draft-update-june2022/)); UNESCO MIL
([curriculum e-platform](https://www.unesco.org/mil4teachers/en/curriculum)); Common Sense
([Digital Citizenship](https://www.commonsense.org/education/digital-citizenship)); Be Internet
Awesome ([blog](https://blog.google/technology/families/be-internet-awesome-media-literacy/),
[Interland critique](https://medium.com/@yiweiwan/game-critique-interland-be-internet-awesome-f9d851e584a0)).

---

## 3. Gaps we can fill

1. **Open license that actually permits adaptation/translation/print.** The two most-used products
   (Common Sense; much of SHEG/COR) are *no-derivatives* or non-commercial; a CC-BY-4.0 body that an
   under-resourced school can legally translate, re-level, and print is genuinely absent.
2. **Non-partisan *by construction and verifiably so*.** Competitors assert nonpartisanship as brand;
   none ships a reviewed rubric + multi-perspective panel + provenance manifest that lets a cautious
   teacher *prove* neutrality to a skeptical parent/board.
3. **genAI/deepfake currency as a through-line.** Most material predates generative AI; the field's
   acknowledged 2025 gap. A provenance-first ("verify the source, not the pixels"; content
   credentials) thread woven through every module is unoccupied territory.
4. **Validated, task-based, openly-licensed assessment.** Checkology's analytics are closed; COR's
   assessments are not freely remixable. An open pre/post + delayed-retention instrument that anyone
   can run and report against is a public good in itself.
5. **Accessibility & reading-level variants.** WCAG 2.2 AA + plain-language + dyslexia-friendly +
   ESOL bands are largely missing across competitors — and the target learners are exactly those
   excluded by inaccessible material.
6. **Multi-jurisdiction / non-US framing.** SHEG, Checkology, MediaWise, Common Sense, Be Internet
   Awesome are US-centric. A localizable example framework (examples as a data layer, not a fork)
   serves the global majority UNESCO reaches in principle but not in classroom-ready form.
7. **Prebunking *plus* a full course.** Bad News/Jigsaw prove inoculation but ship as games/ads, not
   as a sequenced curriculum with facilitator guides and assessment; integrating prebunking *into* a
   lateral-reading course is novel.
8. **Method-not-verdicts that won't rot.** Everyone fights the news cycle; a transferable-skill
   design that is engineered to *stay* evergreen and neutral is a structural gap.
9. **Preserving/extending orphaned resources.** First Draft's prebunking corpus is archived/static —
   an openly-licensed successor that carries forward the method (described in original words) fills a
   real vacuum.

---

## 4. Differentiators to win

- **Neutrality as a tested, CI-gated subsystem with a multi-perspective panel and a published
  provenance manifest** — "prove it, don't promise it." No competitor offers verifiable
  non-partisanship; this is the single strongest differentiator and the one a school board buys.
- **Truly open (CC-BY-4.0) + translatable + printable + accessible** — legally adaptable where the
  market leaders are no-derivatives or platform-locked.
- **genAI/provenance woven through the whole curriculum** (content credentials, "verify provenance
  not pixels"), current to the 2025–26 frontier where existing material is stale.
- **Evidence-first with the receipts** — every skill node carries cited efficacy and an explicit "why
  not CRAAP," so an educator can defend the pedagogy.
- **Method-not-verdicts → simultaneously evergreen and non-partisan**, with the redirect-to-method
  rule (a "is X true?" request becomes a lateral-reading exercise) as concrete pedagogy.
- **Validated task-based assessment + delayed retention** as an open instrument others can adopt.
- **Facilitator neutrality support** (discussion norms for handling a politicized classroom moment) —
  competitors equip the content, not the teacher's delivery.

---

## 5. Claude API leverage

**Where Claude helps (build-time authoring aid; all output passes the same CI gates + human
sign-off; kept behind a provider-neutral seam per Hee-Lee Oss core/adapter rule):**

1. **Draft lesson scaffolds from the evidence base** — given a skill node (e.g., "Investigate the
   source") and its cited research, generate a first-draft lesson (objective, worked example,
   activity, discussion prompts) in the house structure for human editing.
2. **Generate *non-political* example sets and analogues** — produce scam/marketing-claim/health-myth
   /viral-hoax exercises and, on request, propose cross-spectrum-balanced political pairs for the
   panel to vet — reducing the temptation to reach for partisan examples.
3. **Age-level / reading-level adaptation** — re-level one canonical lesson into secondary, adult,
   plain-language, dyslexia-friendly, and ESOL variants at target readability bands; draft i18n
   string extraction and a localized-example skeleton.
4. **Author task-based assessment items + rubrics** — generate lateral-reading task prompts, scoring
   rubrics, and held-out delayed-post-test items aligned to the same skill nodes (human-validated).
5. **Power the neutrality-lint triage** — classify loaded/partisan language, single-spectrum example
   clusters, outlet-ranking patterns, and live-verdict phrasing, *as advisory flags routed to the
   panel* (never as a pass).
6. **Prebunking microcontent** — draft recognition-level "manipulation technique" explainers
   (fearmongering, false dilemma, decontextualized image) without any production playbook.
7. **Accessibility & provenance assists** — draft alt text, check heading order, and pre-fill
   provenance/citation stubs for human license verification.

**Where Claude must NOT decide (hard human-authority boundaries):**

- **Non-partisan framing and example neutrality** — the *final* neutrality judgment is the
  multi-perspective human panel's; Claude triages, it never certifies. An LLM has latent political
  priors and cannot self-attest neutrality.
- **What counts as evidence-based** — method selection stays anchored to cited human research;
  Claude may summarize the evidence, not adjudicate which pedagogy is "proven."
- **No fabricated examples, sources, citations, or efficacy claims** — every Claude-drafted source,
  statistic, or "study shows" must be human-verified against the real source; citation-coverage gate
  blocks unsourced claims (the plan's existing rule — enforce it hard on AI drafts).
- **No legal determinations** — HIGH-tier legal content is attorney-only; Claude must not state what
  the law is.
- **No live-claim verdicts or outlet rankings** — even if asked; redirect to method.
- **No learner profiling / political-belief inference** — Claude is never pointed at learner data.

---

## 6. Ten concrete optimizations

1. **Demote the neutrality lint to "triage only" in the acceptance criteria** — add an explicit rule
   that lint output may never be cited as evidence of neutrality; only the panel certifies. Add a
   *false-negative* test set (known-biased examples the lint should flag) to keep it honest.
2. **Make genAI/provenance a cross-cutting thread, not one M2 lesson** — add a "provenance & synthetic
   media" strand to every module (content credentials/C2PA, "verify source not pixels," why
   detection-by-eye fails), reflecting the field's biggest 2025 gap.
3. **Add spaced "booster" prebunking** — design brief reinforcement at +2/+6 weeks to counter
   documented inoculation decay, and measure it with the existing delayed-post-test.
4. **Commit to one primary learner band for v1** — pick (e.g.) secondary OR adult/ESOL now; let the
   other bands be M3 variants. The assessment and reading level can't serve both at once.
5. **Ship a standards-alignment crosswalk as a worked deliverable** — map lessons to NAMLE/UNESCO MIL
   competencies, ISTE/AASL, and at least one US state mandate (Illinois/California) to unlock school
   adoption; "alignment-ready" schema field is not enough.
6. **Anchor assessment validity to an existing open instrument** — pre-register the rubric and, where
   license permits, correlate against a public COR task to establish construct validity rather than
   building blind.
7. **Add a delivery-neutrality observation protocol** — a lightweight facilitator self-checklist +
   optional peer observation, since neutral content can still be delivered partisanly.
8. **Certify the panel's multi-perspectiveness explicitly** — define how panel balance is established
   and *attested* (e.g., independent ideological self-placement on file, rotation, recusal log),
   closing the plan's own open question with a mechanism.
9. **Pre-build a non-political example library as a reusable asset** — a license-verified bank of
   scam/marketing/health-myth/historical-PD-propaganda examples that lessons draw from, so authors
   aren't tempted toward partisan or copyrighted material under deadline.
10. **Adopt content credentials / provenance for the curriculum's *own* media** — sign/standardize
    provenance on every image and synthetic example, modeling the verification behavior the
    curriculum teaches (dogfood the method).

---

## 7. Parallel & perpendicular spin-offs

**Parallel (same engine, adjacent beneficiary/domain):**

- **`fact-check-toolkit`** — shares the SIFT/lateral-reading core and the non-political example bank;
  the curriculum's "redirect-to-method" exercises are the toolkit's interactive drills. Natural
  two-way reuse.
- **`oncology-data-literacy` / health-misinfo** — the statistics/data-literacy and "evaluate the
  source" modules retarget directly to evaluating health claims and studies; high-stakes, so it
  borrows the curriculum's risk-tier/expert-gate machinery.
- **`civics-exam-prep`** — civic online reasoning overlaps civics knowledge; the assessment-item
  generator and reading-level adaptation reuse cleanly; strict non-partisan rubric is a shared
  asset.
- **`know-your-rights`** — reuses the **HIGH-tier legal carve-out pattern** wholesale (attorney
  sign-off, jurisdiction-sourcing, "informational not legal advice," descope-if-no-attorney). The
  curriculum's legal module is effectively a pilot of that governance pattern.

**Perpendicular (new reusable infrastructure the project naturally produces):**

- **A reusable `literacy-curriculum-engine`** — the schema (lessons with provenance/neutrality
  class/risk tier/sign-offs) + CI gates (license/provenance, citation-coverage, readability, WCAG,
  neutrality lint, risk-gate) + multi-format exporters (HTML/PDF/EPUB/slides) + i18n is a
  *domain-agnostic* pipeline for *any* evidence-based, sourced, reviewed open curriculum (health,
  rights, civics, financial literacy). This is the highest-leverage spin-off.
- **An MCP server** exposing the engine's capabilities to any agent: `validate-lesson` (run the
  gates), `check-provenance/license`, `neutrality-triage` (advisory flags), `readability-score`,
  `generate-assessment-items`, `localize-example`, and `export-format`. Lets other Hee-Lee Oss projects
  (and external educators' agents) author against the same quality bar without re-implementing it —
  and keeps Claude's role as build-time tool, not decider, behind a clean interface.
- **An open, validated source-evaluation assessment** as a standalone instrument others cite/adopt.
- **A non-political, license-verified example/provenance corpus** reusable across all of the above.

---

## 8. Open questions

1. **Primary learner band for v1?** Secondary vs. adult/ESOL drives reading level, examples, and the
   assessment — the plan leaves this open but the instrument can't be built audience-neutral.
2. **CC-BY vs CC-BY-SA**, given some upstream inputs (SHEG NC/ND, UNESCO CC, SIFT) constrain mixing
   per asset — needs a per-asset propagation policy and a Hee-Lee Oss governance decision.
3. **Does v1 ship the legal carve-out at all**, and if so which jurisdiction first — default is
   descope-unless-attorney; confirm.
4. **How is the neutrality panel's multi-perspectiveness certified** (not merely asserted), and who
   audits it over time?
5. **Build vs. adapt the assessment** — adapt an openly-licensed validated COR instrument (verify
   license + validity) or build original (budget for validation)?
6. **How are genAI examples kept current** without becoming a treadmill — abstractions (provenance,
   "tells are unreliable → fall back to lateral reading") over specific tool screenshots that rot?
7. **AI-authoring policy boundary** — how much Claude drafting is allowed given every draft must pass
   all gates + human sign-off; document the line and label AI-assisted drafts in provenance.
8. **Standards alignment depth** — which frameworks/mandates to target first for adoption leverage?
9. **Funded lane for review hours?** Expert/attorney/validation time is the scarce resource; is there
   a hard-budget-capped funded lane that doesn't compromise reviewer independence?

---

### Sources (consolidated)

- Stanford GSE, "It doesn't take long to learn to spot misinformation" — https://ed.stanford.edu/news/it-doesn-t-take-long-learn-how-spot-misinformation-online-stanford-study-finds
- COR field experiment (ERIC EJ1405276) — https://files.eric.ed.gov/fulltext/EJ1405276.pdf
- Lateral reading college course (HKS Misinfo Review) — https://misinforeview.hks.harvard.edu/article/lateral-reading-college-students-learn-to-critically-evaluate-internet-sources-in-an-online-course/
- Lateral reading civics course (PMC8012470) — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8012470/
- SIFT / Four Moves (Hapgood) — https://hapgood.us/2019/06/19/sift-the-four-moves/
- Rethinking CRAAP — https://www.researchgate.net/publication/337792843_Rethinking_CRAAP_Getting_students_thinking_like_fact-checkers_in_evaluating_web_sources
- Dismantling the Evaluation Framework (Lead Pipe) — https://www.inthelibrarywiththeleadpipe.org/2021/dismantling-evaluation/
- Bad News inoculation (Nature HSSC) — https://www.nature.com/articles/s41599-019-0279-9
- Inoculation review (Traberg/Roozenbeek/van der Linden) — https://journals.sagepub.com/doi/full/10.1177/00027162221087936
- Cross-cultural prebunking (HKS) — https://misinforeview.hks.harvard.edu/article/global-vaccination-badnews/
- News Literacy Project Checkology — https://get.checkology.org/
- Civic Online Reasoning (Digital Inquiry Group) — https://cor.inquirygroup.org/
- COR collection on OER Commons — https://oercommons.org/curated-collections/1277
- MediaWise (Google blog) — https://blog.google/outreach-initiatives/google-news-initiative/teen-fact-checkers-fighting-misinformation/
- First Draft shutdown (Wikipedia) — https://en.wikipedia.org/wiki/First_Draft_News
- First Draft Wardle update — https://firstdraftnews.org/first-draft-update-june2022/
- UNESCO MIL curriculum — https://www.unesco.org/mil4teachers/en/curriculum
- Common Sense Digital Citizenship — https://www.commonsense.org/education/digital-citizenship
- Be Internet Awesome (Google blog) — https://blog.google/technology/families/be-internet-awesome-media-literacy/
- Interland critique (Medium) — https://medium.com/@yiweiwan/game-critique-interland-be-internet-awesome-f9d851e584a0
- Deepfakes / media literacy gap (K-12 Dive) — https://www.k12dive.com/news/how-spot-deepfakes-AI-schools-media-literacy/707438/
- UNESCO, Deepfakes and the crisis of knowing (Oct 2025) — https://www.unesco.org/en/articles/deepfakes-and-crisis-knowing
