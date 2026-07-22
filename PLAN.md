# Media-Literacy-Curriculum — PLAN.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

An open, evidence-based, **strictly non-partisan** curriculum that teaches people to spot
misinformation and evaluate sources — not by telling them *what* to believe, but by giving them a
repeatable *method* for deciding for themselves. The deliverable is a freely licensed body of
lessons, activities, assessments, and facilitator guides, plus the lightweight tooling that keeps
the content neutral, sourced, accessible, and current.

The single most important design fact is the **inversion of the usual "fact-checking" instinct**.
A product that rated outlets, adjudicated live claims, or labelled positions "true/false" would
inevitably encode a political point of view, go stale within a news cycle, and — worst of all —
teach dependence on an authority rather than independent judgment. This project does the opposite:
it teaches a *transferable skill* (lateral reading, source investigation, evidence evaluation,
manipulation-spotting) using examples chosen to be **non-partisan by construction**, and it is
**engineered to refuse** the drift toward partisanship, outlet-ranking, and live-claim
adjudication. The **non-partisan / neutrality policy layer is the first build item and a hard
product requirement** — a reviewed rubric and an automated lint enforced in CI, not a disclaimer in
the front matter.

> **Positioning:** the open curriculum that teaches *how to think* about information, never *what
> to think* — evidence-based, non-partisan by construction, freely licensed, and built to stay that
> way.

---

## Executive summary

Misinformation harms real people: it drives unsafe health decisions, fuels scams and financial
loss, erodes trust in institutions across the political spectrum, and falls hardest on people with
the least time, training, or access to evaluate what they read. The research is now clear that the
*skill* of evaluating information is teachable and that some widely-taught checklists (e.g. CRAAP)
underperform the techniques professional fact-checkers actually use (**lateral reading** — leaving a
page to ask the open web who is behind it). There is a well-evidenced body of method — lateral
reading, the SIFT moves, "civic online reasoning," and **inoculation / prebunking** (teaching the
*techniques* of manipulation so people recognize them before they are exposed) — but much of the
best material is locked behind non-commercial or proprietary licenses, written for one country, or
quietly partisan in its examples. This project assembles an **openly-licensed, evidence-based,
non-partisan, accessible, translatable** curriculum from that method.

This is a **content/curriculum project with light supporting tooling**, not a web app. The "product"
is the lessons and the pipeline that guarantees their quality: every lesson carries a research basis,
a license-verified provenance trail for every example and source, a neutrality-review status, a
domain-expert sign-off, and a reading-level/accessibility check — all enforced by CI gates before it
can ship.

**Risk tier: MEDIUM** overall (civic accuracy + the neutrality bar), with a **HIGH-tier carve-out**:
any lesson that makes claims about **law** — defamation/libel, copyright when remixing or
fact-checking, the legality of deepfakes and synthetic media, privacy law, or election-law specifics
— is treated as HIGH and **must not ship without sign-off by a licensed attorney for the stated
jurisdiction**, must carry persistent **"informational, not legal advice"** framing, and must be
**jurisdiction-sourced** to primary law. Misuse and *bias*, not just inaccuracy, are the top risks:
the neutrality layer is treated and tested as a quality-critical subsystem, and a **dual-use rule**
ensures the curriculum teaches people to *recognize and resist* manipulation, never to *produce* it.

Honesty note: **no pilot school, library, adult-education program, or sponsoring organization is yet
secured.** Every delivery-dependent task is marked `TO BE SECURED` with `verifiedNeed: false` until
a real cohort of learners adopts the curriculum. The project is **not "shipped" on merge**; it is
shipped only when real learners complete it and demonstrate a measurable gain in source-evaluation
skill, with neutrality independently verified.

**Partner-acquisition plan (dated) and build-vs-mothball/pivot decision rule.** Outreach is
time-boxed against the build, not left open-ended: by **2026-08-31**, ≥ 3 candidate delivery
partners (a school/district, a public-library system, an adult-ed/ESOL program, or a non-partisan
media-literacy NGO) are in active conversation and the **neutrality review panel** (multi-
perspective, see *Governance*) is being recruited; by **2026-10-31** a media-literacy domain expert
reviewer and — if any legal-carve-out lessons are in scope — a **licensed attorney reviewer** are
secured; by **2026-12-31** a pilot cohort/steward is secured (gates M4). **Decision rule:** if no
domain expert is secured by the M1 review gate, foundational lessons stay in draft (platform +
neutrality layer + framework only). If no licensed attorney is secured, the **legal-carve-out
lessons are descoped** (not shipped) rather than shipped without review — the rest of the curriculum
proceeds. If no pilot cohort is secured by **2027-03-31**, the project does not ship blindly: it
either (a) **pivots** the last-mile beneficiary (release the reviewed curriculum to an open OER
repository with a facilitator guide so any educator can self-adopt, and recruit a single classroom
or library to run it) or (b) **mothballs** to maintenance-only, with the decision recorded in
governance. The reviewed, neutral, openly-licensed curriculum remains a public good in either case.

---

## Problem & beneficiaries

**Who is helped (directly):** learners who must navigate an information environment they were never
taught to evaluate — secondary students, community-college and adult learners, ESOL/new-reader
adults, and older adults who came to the web late. And the **educators, librarians, and community
facilitators** who need ready-to-teach, trustworthy, *neutral* material they can use without fear of
appearing to push a political line.

**Who is helped (ultimately):** the public, through better individual decisions (health, money,
safety, civic participation) and reduced spread of manipulation — a benefit that accrues across the
political spectrum and is deliberately framed so that it cannot be read as advancing one.

**The need.** The skill is teachable and the harm is real, but good material is scarce where it is
most needed. The strongest evidence-based methods are often (a) **non-commercially or proprietarily
licensed** (cannot be freely adapted, translated, or printed by an under-resourced school), (b)
**single-jurisdiction** (US-centric examples, US legal framing), (c) **written above the reading
level** of the adults who would benefit most, (d) **not accessible** (no plain-language, screen-
reader, or dyslexia-friendly versions), or (e) **quietly partisan** in their choice of examples,
which makes a cautious teacher unwilling to use them. An openly-licensed, neutral, accessible,
translatable curriculum grounded in the actual evidence does not exist as a single coherent body.

**Verified need / partner:** **TO BE SECURED.** No specific pilot cohort, school, library, adult-ed
program, or sponsoring media-literacy organization has yet agreed to adopt or co-develop the
curriculum. Target partner profiles to pursue: a secondary school or district library program; a
public-library system running adult digital-literacy classes; an adult-ed / community-college /
ESOL program; or a non-partisan media-literacy NGO or research group willing to provide domain
review. Until one is secured, the project builds the neutrality layer, the content schema and
pipeline, the evidence-based framework, and the foundational lessons *for review*, and marks all
delivery/adoption work `TO BE SECURED`. Outreach is **dated** (see the partner-acquisition plan in
the executive summary), and a **build-vs-mothball/pivot decision rule** governs slippage — release
to an OER repository and recruit a single classroom, or mothball to maintenance-only, rather than
declaring victory with no learners.

---

## Goals and non-goals

**Goals**

- Produce an openly-licensed (CC-BY-4.0 content / MIT tooling), **evidence-based** media-literacy
  curriculum that demonstrably improves learners' source-evaluation skill.
- Make **non-partisanship a verifiable property**, not a promise: a reviewed neutrality rubric, a
  documented example-sourcing policy, a multi-perspective review panel, and an automated neutrality
  lint that gates CI.
- Ground every lesson in the actual research (lateral reading, SIFT, civic online reasoning,
  inoculation/prebunking) with a cited efficacy basis, and prefer methods shown to *work* over
  popular-but-weaker checklists.
- Teach a **transferable skill** (a repeatable method) rather than a list of "good/bad" sources or
  verdicts on current claims — so the curriculum does not go stale or drift partisan.
- Make the curriculum **accessible** (WCAG 2.2 AA, plain-language and dyslexia-friendly variants)
  and **translation-ready**, with examples that can be localized to other countries/contexts.
- Track and prove a **real learner outcome** (pre/post skill gain on task-based assessment) with a
  real pilot cohort — the Definition of Shipped.

**Non-goals (constraints that define the project — see also §Scope)**

- **Not partisan, and not a vehicle for any cause.** It will not advance, criticize, or "balance
  toward" any party, candidate, ideology, government, or movement.
- **Not a fact-checking service or live-claim adjudicator.** It teaches *how to check*, it does not
  rule on whether a specific current claim is true.
- **Not a source rating, outlet "trust score," or blocklist/allowlist.** Naming outlets as good or
  bad is exactly the partisan, stale, dependence-creating trap the project refuses.
- **Not a how-to for creating misinformation (dual-use rule).** Manipulation techniques are taught
  at the level needed to *recognize and resist* them (prebunking), never as a production playbook.
- **Not legal advice.** Where it touches law, content is informational only, jurisdiction-sourced,
  attorney-reviewed, and clearly labelled.
- **Not surveillance or profiling of learners.** No tracking of beliefs, politics, or behavior; no
  required collection of learner PII.
- **Not a for-profit product or a lead-gen funnel** for any tool, platform, or organization.

These refusals are the brand. A media-literacy curriculum that could be read as partisan teaches the
opposite of what it claims to teach.

---

## Success metrics (outcomes)

Outcome-centric and beneficiary-first. **Downloads, page views, and "lessons published" are
explicitly NOT success.**

| Metric | Baseline | Target (pilot) | How measured |
|---|---|---|---|
| Learner source-evaluation skill gain (pre→post) | per-cohort pre-test | statistically meaningful gain on a **task-based** lateral-reading/source-eval assessment (not a quiz of definitions) | Validated pre/post instrument scored against a rubric |
| Skill retention (durability) | post-test score | gain **substantially retained** at a follow-up (≥ 4–8 weeks) | Delayed post-test on a held-out item set |
| Neutrality: balanced-examples audit | n/a | **100%** of shipped lessons pass the neutrality rubric + lint; political examples balanced cross-spectrum or replaced with non-political analogues | Neutrality panel audit + automated lint in CI |
| Partisan-bias complaints (from learners/educators, either direction) | n/a | trend tracked; every complaint triaged, and any upheld bias issue converted to a **regression case** in the lint/rubric within 1 release | Feedback log + lint changelog |
| Source/example license verified | n/a | **100%** of sources and examples carry a verified open/PD/CC license + recorded provenance | Provenance manifest + license-check CI gate |
| Legal-carve-out lessons attorney-signed-off | n/a | **100%** of HIGH-tier (legal) content has recorded licensed-attorney sign-off + "informational, not legal advice" + jurisdiction citation | Reviewers ledger; citation-coverage test |
| Accessibility | n/a | core lessons meet **WCAG 2.2 AA**; plain-language + dyslexia-friendly variants exist; readability at target grade band | Accessibility + readability checks in CI |
| Adoption (the deed) | 0 | ≥ 1 real cohort completes the core module; learner count recorded | Pilot steward's attested completion log |
| Educator usability | n/a | facilitators rate the material teachable and trustworthy-neutral; ≥ 1 educator re-uses it unprompted | Facilitator survey + reuse signal |

The **defining success outcome (Definition of Shipped):** a real cohort of learners completes the
core module and shows a **measurable, retained gain** in source-evaluation skill, with the
curriculum's neutrality **independently verified** by the review panel and all legal-carve-out
content attorney-signed-off.

---

## Scope

**In scope**

- A **non-partisan / neutrality policy layer**: a reviewed neutrality rubric, an example-sourcing
  policy (prefer non-political and cross-spectrum examples; recency cool-off for any political
  example; no outlet ranking; no live-claim verdicts), and an automated **neutrality lint**.
- An **evidence-based pedagogical framework + skills taxonomy** (lateral reading, source
  investigation, evidence types, logical fallacies, emotional/persuasion techniques, image/video
  & synthetic-media verification, statistics/data literacy) with a cited research basis and a
  prebunking/inoculation approach.
- A **content schema** (lesson front matter: objectives, standards-alignment-ready, activity,
  assessment, sources+provenance+license, reading level, reviewer sign-offs, neutrality status,
  risk tier) and an **authoring/build pipeline** with CI gates (neutrality lint, license/provenance
  check, citation-coverage, readability, accessibility).
- A **foundational core module** plus breadth modules; **facilitator/teacher guides**, answer keys,
  and discussion-norm guidance for running it neutrally in a classroom.
- A **task-based pre/post assessment instrument** to measure real skill gain.
- **Accessibility** (WCAG 2.2 AA, plain-language + dyslexia-friendly variants), **multi-format
  export** (web/HTML, print-ready PDF, EPUB, slide decks), and **translation-readiness**.
- A **legal-topics carve-out** module, gated behind licensed-attorney review and labelled
  informational-not-legal-advice (built only if an attorney reviewer is secured).

**Out of scope (explicitly will NOT do)**

- Adjudicating specific live/current claims, events, or news stories ("is X true?").
- Rating, scoring, ranking, allow/block-listing, or otherwise labelling named outlets, sites,
  journalists, or platforms as trustworthy/untrustworthy.
- Any partisan, advocacy, "get-out-the-vote," candidate, or issue-campaign framing — for any side.
- Teaching how to *create* persuasive misinformation, run an influence operation, or generate
  convincing synthetic media (dual-use refusal). Manipulation techniques appear only at the level
  needed to recognize them.
- Legal determinations or advice; jurisdiction-specific legal claims not sourced to primary law and
  attorney-reviewed.
- Collecting, storing, or inferring learners' political beliefs, identities, or behavior; any
  learner surveillance, profiling, or required PII.
- A live software platform, login system, or hosted "fact-check tool" — this is open content + a
  build pipeline, deliverable to any LMS/printer/repository.

When a contributor's draft strays into the refused set (e.g., an example that ranks an outlet or
adjudicates a live claim), the pipeline flags it, explains why in neutrality/method terms, and where
possible suggests the in-method alternative (e.g., "replace the verdict with a *lateral-reading
exercise* that lets the learner reach their own finding"). **This redirect-to-method is the
project's pedagogical differentiator**, not a nicety, and is held to explicit acceptance criteria.

---

## Solution approach & architecture

This is a **content pipeline**, not an application. The "architecture" is the schema, the authoring
flow, and the automated gates that make quality a build property.

**Stack / tooling.** Markdown lesson sources with **YAML front matter**; TypeScript/ESM tooling
under pnpm for the linters and exporters; CI (build/test/lint) as the gate. Static export to HTML,
print-ready PDF, EPUB, and slide decks from a single source. Strings externalized for i18n.
**Tooling license: MIT; content/curriculum license: CC-BY-4.0.** No runtime LLM dependency is
required to *use* the curriculum; any AI authoring assistance is a build-time aid whose output is
fully human-reviewed and subject to the same gates (and, where Claude is used, kept behind a thin
provider-neutral seam per the Hee-Lee Oss core/adapter rule).

**Components**

1. **Neutrality layer (`policy/neutrality`) — built first.** Not a disclaimer; a quality-critical
   subsystem with three enforcement points mirroring how a safety layer works:
   - *Authoring policy (the rubric + example-sourcing charter)*: concrete, testable rules — no
     outlet ranking; no live-claim verdicts; prefer non-political examples (scams, product/marketing
     claims, health myths, viral hoaxes, manipulated nature/celebrity images, historical
     propaganda); where a political example is pedagogically necessary, require **cross-spectrum
     balance** and a **recency cool-off** (no current-election-cycle live claims) so the lesson does
     not read as taking a side or rot within a news cycle.
   - *Neutrality lint (`tools/neutrality-lint`)*: an automated pass that flags loaded/partisan
     language, named partisan entities, single-spectrum example clusters, outlet-ranking patterns,
     and live-verdict phrasing. **Advisory→blocking**: findings route to the neutrality panel; an
     unresolved high-severity flag fails CI. (The lint is a *first filter*, deliberately
     conservative; the human panel is the authority — the lint cannot pass content the panel hasn't
     cleared, and the panel can override a false-positive with a recorded rationale.)
   - *Neutrality panel review*: a **multi-perspective** human review (reviewers spanning the
     political spectrum, see *Governance*) signs off each lesson's neutrality before ship; sign-off
     is version-scoped (re-review on material edit).

2. **Pedagogical framework + skills taxonomy (`framework/`).** The evidence base and the skill map.
   Anchored on **lateral reading** and the **SIFT** moves, **civic online reasoning** task design,
   and **inoculation/prebunking** (teach the manipulation *technique* so learners recognize it).
   Each skill node records its **efficacy evidence** (what research supports teaching it this way)
   and explicitly notes where weaker-but-popular approaches (e.g. CRAAP-style checklists) are
   *not* used and why.

3. **Content schema (`schema/lesson.schema.json` + front matter).** Each lesson is a structured
   object: `id`, `title`, `learningObjectives[]`, `skillNodes[]`, `activity`, `assessmentItems[]`,
   `sources[]` (each with `citation`, `provenance`, `license`, `retrievedAt`), `examples[]` (each
   with `neutralityClass`: non-political | cross-spectrum-balanced | other, + provenance/license),
   `readingLevel`, `riskTier` (medium default; **high** if it makes legal claims),
   `reviewSignoffs[]` (domain, neutrality-panel, accessibility, and **attorney** for HIGH), and a
   `lastVerified`/`validUntil` for example freshness. A lesson cannot build without its required
   sign-offs for its risk tier.

4. **Authoring/build pipeline (`tools/`, CI).** Gates, all enforced in CI:
   - **License/provenance check** — every `source` and `example` has a verified open/PD/CC license
     and a provenance entry; an unverified or non-open license **fails the build**.
   - **Citation-coverage** — every factual/legal claim and every taught method carries a source;
     no-source-no-claim for the evidence basis and for all HIGH-tier legal statements.
   - **Neutrality lint** — as above.
   - **Readability** — each lesson hits its target reading-level band (e.g., a plain-language
     variant at a lower grade band).
   - **Accessibility** — structural checks (alt text present, heading order, contrast for visual
     assets, no color-only meaning) toward WCAG 2.2 AA.
   - **Risk-gate check** — a lesson tagged `riskTier: high` (legal) cannot reach `delivered`
     without a recorded **attorney sign-off** and the "informational, not legal advice" banner.

5. **Assessment & efficacy (`assessment/`).** A **task-based** pre/post instrument (learners perform
   lateral-reading / source-investigation tasks scored on a rubric, not a multiple-choice
   definitions quiz), plus a delayed post-test item set for retention. Anonymous, no learner PII.

6. **Exporters (`tools/export`).** One source → HTML, print PDF, EPUB, slides; i18n string
   extraction so a translated lesson is a data change, not a fork.

**Key decisions**

- Neutrality is a first-class, tested, CI-gated subsystem and a release gate — not a disclaimer.
- Teach a **transferable method**, never verdicts/rankings — the design that keeps the curriculum
  non-partisan *and* evergreen.
- **Evidence-first:** prefer methods with efficacy evidence (lateral reading, prebunking) over
  popular-but-weaker ones, and cite the basis.
- **Dual-use safe by construction:** manipulation content is recognition-level (prebunking) only.
- Depth and verified neutrality before breadth; one reviewed core module beats five unreviewed ones.

---

## Data, licensing & compliance

**THIS IS CRITICAL — conservative by default.**

**Source & example material.** Curriculum text is **original**, written by contributors. *Examples*
and *cited sources* are the licensing surface and are restricted to:
- **Public domain / government works** (e.g., public-domain historical propaganda posters,
  government public-information materials where reuse is permitted), with the PD/edict status
  verified and recorded.
- **Openly-licensed materials** — CC-BY / CC-BY-SA / CC0. Methodological frameworks the curriculum
  builds on (e.g., the SIFT moves, openly-licensed media-literacy infographics, UNESCO MIL
  materials) are used **per their actual license**, with attribution; CC-BY-SA inputs propagate
  share-alike obligations, which must be tracked at the asset level.
- **Reference-only, do-not-copy** sources: materials that are **non-commercial (CC-BY-NC)**,
  all-rights-reserved, or proprietary (e.g., subscription fact-checking curricula) may be **cited as
  references and their *methods* described in original words**, but their **text/figures are not
  copied or adapted**. NC is treated as *not* open for our purposes (CC-BY-4.0 output cannot inherit
  an NC restriction), and this is enforced by the license-check gate.

**Provenance model.** Every `source` and `example` carries a provenance record: name, author/origin,
citation, URL, retrieval date, and a **verified license/legal-status note**. A lesson cannot build
if any source/example lacks a verified open/PD/CC license. Provenance is published alongside the
curriculum (a manifest) so downstream reusers inherit a clean chain.

**Image/screenshot caution.** Lessons on image/video verification are tempting to fill with
real-world manipulated images — but those are often **copyrighted or depict identifiable people**.
Policy: prefer **public-domain or CC-licensed** images, **synthetic/constructed** examples we create
and license CC-BY, or historical PD material; avoid using real people's images to illustrate
"manipulation" except where PD/CC and non-defamatory; never imply a real, identifiable person did
something they did not.

**Privacy / PII stance (conservative).** The curriculum is content; using it should require **no
learner accounts and no PII**. The **assessment instrument collects no personal data** — responses
are anonymous and, in a pilot, aggregated; no names, no demographics beyond what a partner's IRB/
consent explicitly permits, and **never** political belief, identity, or behavioral data. If a pilot
partner needs identifiers to match pre/post tests, use **anonymous codes** generated by the partner,
held by the partner, never by Hee-Lee Oss. No secrets, tokens, or PII in logs or committed files (Hee-Lee Oss
rule).

**Legal-content compliance (HIGH-tier carve-out).** Any lesson asserting what the law *is*
(defamation/libel exposure when sharing, copyright/fair-use when remixing or fact-checking, the
legality of deepfakes/synthetic media, privacy/data-protection law, election-law specifics) must:
(1) be **sourced to primary law** for a stated jurisdiction, (2) carry persistent **"informational,
not legal advice — consult a qualified attorney in your jurisdiction"** framing, (3) be **signed off
by a licensed attorney** for that jurisdiction (recorded), and (4) clearly **state its
jurisdiction** and avoid implying universal applicability. Absent a secured attorney reviewer, these
lessons are **descoped**, not shipped.

**Output licensing.** Curriculum content, lessons, assessments, facilitator guides: **CC-BY-4.0**
(with CC-BY-SA propagation where a share-alike input requires it, tracked per asset). Tooling:
**MIT**. Attribution to upstream open sources preserved; contributors and reviewers credited (with
consent) in a ledger.

---

## Quality, review & risk gates

**Risk tier: MEDIUM** for the curriculum as civic education — it requires **domain accuracy**
(media-literacy pedagogy) and the **neutrality bar**, both of which need qualified human review. A
**HIGH-tier carve-out** applies to any legal-claim content, which additionally requires
**licensed-attorney sign-off** and "informational, not legal advice" framing. Pure tooling/schema/
pipeline tasks are low–medium.

**Required reviews before a deed is "done":**

- **Maintainer / editorial** review on all PRs (build green, schema-valid, all CI gates pass, no
  PII/secrets, license/provenance clean).
- **Media-literacy domain expert** review (MEDIUM) — pedagogy sound, method evidence-based,
  assessment valid — recorded before lessons ship. **TO BE SECURED.**
- **Neutrality panel** review (multi-perspective) — neutrality rubric satisfied; examples balanced/
  non-political; no outlet ranking or live verdicts — recorded per lesson version. **TO BE
  SECURED.**
- **Licensed-attorney sign-off** (HIGH carve-out) — for any legal-claim lesson; jurisdiction-
  sourced; "not legal advice" present. **TO BE SECURED.** No attorney → legal lessons descoped.
- **Accessibility review** — WCAG 2.2 AA + readability + plain-language/dyslexia-friendly variant.

**Definition of Shipped (project):** a real cohort completes the core module and shows a measurable,
**retained** skill gain; neutrality independently verified by the panel; all legal-carve-out content
attorney-signed-off and jurisdiction-sourced; accessibility met; provenance/licensing clean; outcome
recorded with the steward.

---

## Roadmap & milestones

Phased: neutrality layer + pipeline + evidence framework first; lessons only behind those gates;
pilot adoption last and gated on a secured partner.

- **M0 — Neutrality layer, schema & pipeline (cold-start).**
  *Goal:* the neutrality subsystem, content schema, and CI gates exist before any lesson; the
  evidence-based framework is chosen; one sample lesson proves the pipeline end-to-end.
  *Exit:* neutrality policy + example-sourcing charter merged; neutrality lint + license/provenance
  check + citation-coverage + readability + accessibility checks green in CI; lesson schema +
  front-matter defined; pedagogical framework + skills taxonomy with cited efficacy basis written;
  **one sample lesson passes every gate** including a neutrality-panel sign-off; "informational, not
  legal advice" framing wired for the HIGH carve-out.

- **M1 — Core module (foundational skills) + assessment instrument.**
  *Goal:* the evidence-based core (lateral reading, source investigation, evidence types) and a
  validated way to measure skill gain.
  *Exit:* foundational lessons drafted, cited, neutrality-panel-signed, domain-expert-signed,
  accessible; **task-based pre/post assessment instrument** drafted and dry-run on fixtures/a small
  group; readability + accessibility green. **Kill-gate:** if no domain expert is secured, lessons
  hold in draft; if an early dry-run shows the assessment cannot detect skill change, fix the
  instrument before scaling content.

- **M2 — Breadth modules + facilitator guides (+ legal carve-out if attorney secured).**
  *Goal:* complete the skill taxonomy and make it teachable.
  *Exit:* lessons on manipulation/persuasion techniques (prebunking, dual-use-safe), image/video &
  synthetic-media verification, and statistics/data literacy — all neutrality- and expert-signed;
  facilitator guides + answer keys + neutral-classroom discussion norms; **legal-carve-out lessons
  shipped only with licensed-attorney sign-off + "not legal advice" + jurisdiction citation, else
  descoped.**

- **M3 — Accessibility, formats & translation-readiness.**
  *Goal:* reach the learners who need it most, in the form they need.
  *Exit:* WCAG 2.2 AA verified on core lessons; plain-language + dyslexia-friendly variants;
  multi-format export (HTML/PDF/EPUB/slides); i18n string extraction + a culturally-adaptable
  example framework; at least one example-localization demonstrated.

- **M4 — Pilot delivery & efficacy (the deed).**
  *Goal:* a real cohort learns and measurably improves.
  *Exit (Definition of Shipped):* a secured pilot cohort completes the core module; pre/post (and
  delayed) assessment shows a measurable, retained skill gain; neutrality independently verified;
  legal content attorney-signed-off; outcomes recorded. *(Gated on a secured partner — TO BE
  SECURED.)*

- **M5 — Sustain & scale (post-delivery).**
  *Goal:* durable maintenance and careful expansion.
  *Exit:* maintenance rotation + outcomes dashboard (skill gain, not downloads); an **example
  review cadence** (examples and any legal content go stale — `lastVerified`/`validUntil` drives
  re-review and re-sign-off); a documented, reviewed process for translations and a second
  cohort/jurisdiction.

Dependencies flow M0 → M1 → M2 → M3 → M4 → M5. The neutrality layer and schema (M0) gate every
lesson; the domain expert gates M1+ content; the licensed attorney gates the M2 legal carve-out; a
secured pilot cohort gates M4.

---

## Work breakdown

The itemized, schema-mapped backlog lives in **`TASKS.md`**: ~18 tasks across milestones M0–M5 plus
a future backlog, each mapped to the Hee-Lee Oss Task JSON schema, with per-task acceptance criteria for
the most important items, milestone Definitions of Done, and a complete example Task JSON for the
first M0 task (the neutrality policy + example-sourcing charter). The first build item is the
**neutrality / non-partisan policy specification**, reflecting its status as a hard product
requirement; the **evidence-based framework selection** and a **task-based assessment instrument**
are sequenced early so content is built on a proven method and against a real measure of learning.

---

## Governance, roles & stakeholders

- **Maintainer (Owner): TBD.** Owns the schema, the pipeline/CI gates, editorial quality, and merge.
- **Reviewers / rotation:** at least one editorial reviewer plus a designated **neutrality-lint
  owner** who maintains the automated checks.
- **Neutrality review panel (MEDIUM): TO BE SECURED.** A **multi-perspective** panel — reviewers who
  *do not share the same political leaning* — that signs off each lesson's neutrality. Mechanisms:
  **version-scoped** sign-off (re-review on material edit); a reviewer **recuses** from any lesson
  touching a cause/organization they are affiliated with; **disagreement rule** — if any panelist
  flags a lesson as non-neutral on substance, it **does not ship** until the flag is resolved or
  the example replaced (neutrality failures are treated like a failed test, not a vote). Panel
  composition and balance are themselves audited and recorded.
- **Media-literacy domain expert (MEDIUM): TO BE SECURED** — an educator/librarian/researcher who
  verifies the pedagogy and evidence basis; signs off lessons before they ship.
- **Licensed attorney reviewer (HIGH carve-out): TO BE SECURED** — for any legal-claim content, for
  the stated jurisdiction; holds a **veto** on whether legal content is safe to ship; sign-off is
  version- and jurisdiction-scoped; name used only for versions/jurisdictions actually reviewed,
  with consent. No attorney secured → legal lessons descoped.
- **Accessibility reviewer:** verifies WCAG 2.2 AA, readability, and the plain-language/dyslexia
  variants.
- **Steward (last-mile owner): TO BE SECURED** — owns the pilot relationship and the efficacy
  measurement that constitutes shipping.
- **Partner / requestor: TO BE SECURED** — the pilot school/library/adult-ed program or sponsoring
  media-literacy organization.
- **Community / board:** the CC-BY vs CC-BY-SA propagation policy, the neutrality-rubric ratification,
  and any edge cases go through Hee-Lee Oss governance against the COI/veto checklist.

---

## Dependencies & integrations

- **Tooling:** pnpm + TypeScript/ESM for linters/exporters; CI (build/test/lint) as the gate; a
  readability library; an EPUB/PDF/slide exporter; optional Markdown→LMS (Common Cartridge/SCORM)
  packaging in the backlog.
- **Source material (each license-verified):** open/PD/CC media-literacy frameworks and infographics
  (e.g., SIFT / "Web Literacy for Student Fact-Checkers," UNESCO MIL curriculum, IFLA materials),
  public-domain historical propaganda and government public-information materials, and CC/PD images
  for the verification lessons. Proprietary/NC curricula (e.g., subscription fact-checking products)
  are **reference-only, do-not-copy**.
- **Evidence base (cited, not copied):** lateral-reading and civic-online-reasoning research;
  inoculation/prebunking research. Used to justify method choices; described in original words.
- **Hee-Lee Oss pieces:** `packages/schema` (Task JSON), `CLAUDE.md` work rules + refusal guardrails,
  `docs/good-deed-definition.md` (risk tiers), Hee-Lee Oss governance for license/neutrality ratification.
- **Human/decision dependencies (critical path):** a secured **media-literacy domain expert** (gates
  M1+ content), a **multi-perspective neutrality panel** (gates every lesson), a **licensed
  attorney** (gates the legal carve-out), and a **secured pilot cohort/steward** (gates M4).

---

## Risks & mitigations

| Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|
| Curriculum is (or is perceived as) partisan | High | Critical | Neutrality layer built first; reviewed rubric + example-sourcing charter; automated neutrality lint gates CI; **multi-perspective** panel sign-off per lesson; prefer non-political/cross-spectrum examples; teach method not verdicts | Neutrality panel |
| Drift into live-claim adjudication / outlet ranking (stale + partisan) | Medium | High | Hard non-goal; lint flags verdict/ranking phrasing; redirect-to-method (turn a verdict into a lateral-reading exercise); recency cool-off on political examples | Neutrality lint owner |
| Dual-use: content teaches how to *make* misinformation | Medium | High | Dual-use rule; manipulation taught at recognition (prebunking) level only; reviewer checklist screens for production-playbook content | Domain expert / Maintainer |
| Legal lesson states the law wrongly / as advice | Medium | High | HIGH-tier carve-out: licensed-attorney sign-off, primary-source/jurisdiction citation, "informational, not legal advice"; **descope if no attorney**; staleness re-review | Attorney reviewer |
| Source/example license violation (esp. NC or copyrighted images) | Medium | High | License-check CI gate (open/PD/CC only; NC = reference-only); provenance manifest; prefer PD/CC or synthetic images; no identifiable-person misuse | Maintainer |
| No pilot cohort secured → cannot reach Definition of Shipped | High | High | Honest `TO BE SECURED`/`verifiedNeed:false`; **dated partner plan** (3 partners by 2026-08-31, expert/attorney by 2026-10-31, cohort by 2026-12-31) + **pivot/mothball rule** at 2027-03-31 (release to OER + recruit one classroom, or maintenance-only) | Steward / Maintainer |
| No domain expert / panel secured → content can't ship | Medium | High | Recruit via library associations, ed schools, media-literacy NGOs; lessons hold in draft until secured (hard gate) | Maintainer |
| Examples go stale (dated tech, dated political references) | High | Medium | `lastVerified`/`validUntil` per example; review cadence; prefer durable/non-political examples; abstractions over specifics | Maintainer |
| Assessment doesn't actually measure skill gain | Medium | High | Task-based (not definitions quiz) instrument; expert-validated; early dry-run kill-gate; delayed post-test for retention | Domain expert |
| Accessibility/readability excludes the target learners | Medium | Medium | WCAG 2.2 AA + readability CI gates; plain-language + dyslexia-friendly variants; multi-format export | Accessibility reviewer |
| AI-authoring assistance introduces unsourced/biased content | Medium | Medium | All AI-assisted drafts pass the same gates (citation-coverage, neutrality lint, human sign-off); no claim without a source | Maintainer |

---

## Security & privacy

**Threat surface.** This is open content, so the surface is mostly *integrity and misuse* rather than
intrusion: (a) **bias injection** — a contributor (or AI assist) inserts partisan framing; (b)
**license contamination** — an NC/copyrighted asset slips into a CC-BY output; (c) **dual-use
leakage** — a lesson becomes a how-to for manipulation; (d) **legal misstatement** presented as
advice; (e) in a pilot, **learner-data exposure**.

**Controls.** The neutrality layer + lint + multi-perspective panel as the top integrity control;
license/provenance CI gate (open/PD/CC only); citation-coverage gate; dual-use reviewer checklist;
the HIGH-tier attorney gate for legal content. **Privacy by minimization:** no learner accounts or
PII required to use the curriculum; the assessment is anonymous; any pilot identifiers are anonymous
codes held by the partner, never by Hee-Lee Oss, governed by the partner's consent/IRB; **no political
belief/identity/behavior data is ever collected.** No secrets, tokens, or PII in logs or committed
files (Hee-Lee Oss rule). Contribution provenance (who wrote/reviewed what) is tracked for accountability
without storing learner data.

**Abuse/misuse prevention.** The refused set (partisanship, outlet ranking, live-claim verdicts,
misinformation-production how-tos, legal advice, learner profiling, for-profit lead-gen) is
enforced by the rubric, the lint, and review gates — not merely documented — and is part of the
contributor guide so it is caught at authoring time.

---

## Sustainability & maintenance

After delivery, a named **maintenance rotation** owns the schema, pipeline, and lint; the **steward**
owns the partner relationship and outcome tracking. Media-literacy examples date quickly (platforms,
tools, and any political references change), so each example carries `lastVerified`/`validUntil` and
a **review cadence** drives re-review and re-sign-off; legal-carve-out content additionally requires
**attorney re-sign-off** on any material change in the law. Outcomes — learner skill gain and
retention, neutrality-audit status, adoption — are tracked on a dashboard; **engagement/download
metrics are explicitly not the scorecard.** Translations and a second cohort/jurisdiction follow a
documented, reviewed, expert-gated (and, for legal content, attorney-gated) process, and only after
the core is stable. The neutrality lint and reviewer checklists are living artifacts, expanded as new
bias/misuse vectors are found (each upheld bias complaint becomes a regression case).

---

## Open questions

- **CC-BY vs CC-BY-SA for content?** CC-BY maximizes reuse/translation by educators; CC-BY-SA keeps
  derivatives open but complicates mixing with CC-BY-only contexts. Some upstream inputs (SA, NC)
  constrain the choice per asset — needs a Hee-Lee Oss governance decision and per-asset tracking.
- **Which jurisdiction(s) for the legal carve-out — and do we ship it at all in v1?** It is HIGH-risk
  and attorney-gated; default is to **descope unless an attorney is secured**. If shipped, which
  jurisdiction first, and how is universality avoided?
- **Pilot context first — secondary school, public library (adults), or ESOL/adult-ed?** This shapes
  reading level, examples, and the assessment. Decision needed by the M1 content gate.
- **How is the neutrality panel composed and balanced**, and who certifies that it is genuinely
  multi-perspective rather than nominally so?
- **Assessment instrument — build original (task-based) or adapt an openly-licensed validated one?**
  If adapting, verify license and validity; if building, budget for validation.
- **Lane:** donated by default; is there a future funded lane (hard budget cap) for expert/attorney
  review hours or for paid validation of the assessment — without compromising reviewer
  independence?
- **AI-authoring policy:** to what extent may contributors use AI to draft lessons, given every draft
  must still pass all gates and human sign-off? Document the boundary.

---

## References

- Proposal: `governance/proposals/media-literacy-curriculum.md` (**TO BE WRITTEN** — none exists yet)
- Portfolio entry: `planning/ROADMAP.md` (Track 9 — Truth, governance & rights; risk: med)
- Hee-Lee Oss work rules & refusal guardrails: `CLAUDE.md`
- Good-deed definition & risk tiers: `docs/good-deed-definition.md`
- Task JSON schema: `packages/schema/src/schemas.ts`
- Sibling Hee-Lee Oss plan for house style: `planning/projects/public-official-guide/{PLAN,TASKS}.md`
- Method/evidence basis (to cite per actual license, not copy): SIFT / "Web Literacy for Student
  Fact-Checkers" (lateral reading); Stanford-style **Civic Online Reasoning** task design; UNESCO
  **Media and Information Literacy** curriculum; **inoculation / prebunking** research.

---

## Appendix A — Improvements applied

The following 25 specific improvements were identified against the first draft and **applied** to
the PLAN and TASKS above (not merely proposed):

1. **Neutrality reframed as a tested subsystem, not a disclaimer.** Added a three-enforcement-point
   neutrality layer (authoring charter + automated lint + multi-perspective panel) gated in CI,
   mirroring the exemplar's safety-critical-subsystem treatment.
2. **Multi-perspective panel made structural.** Specified reviewers who *do not share the same
   political leaning*, with composition itself audited — neutrality can't be self-certified by one
   viewpoint.
3. **"Teach method, not verdicts" elevated to the core design decision** — it is what keeps the
   curriculum simultaneously non-partisan and evergreen; wired into non-goals, lint, and the
   redirect-to-method rule.
4. **Outlet-ranking / trust-score explicitly refused** as a named non-goal and a lint pattern (the
   most common way media-literacy material smuggles in partisanship).
5. **Dual-use rule added** so manipulation content is recognition-level (prebunking) only, with a
   reviewer checklist screening for production-playbook content.
6. **HIGH-tier legal carve-out fully specified** — attorney sign-off, primary-source/jurisdiction
   citation, "informational, not legal advice," and **descope-if-no-attorney** — per the guardrail.
7. **Evidence-first framework named** (lateral reading, SIFT, civic online reasoning, inoculation)
   with an explicit note that weaker-but-popular checklists (CRAAP) are *not* used and why.
8. **Task-based assessment** (perform lateral-reading tasks scored on a rubric) replaces a naive
   definitions quiz — so the success metric measures real skill, not recall.
9. **Retention/durability metric added** (delayed post-test) — a one-time post-test overstates
   learning; durability is the honest outcome.
10. **License tiers made explicit**, with **NC treated as not-open** (reference-only, do-not-copy)
    and CC-BY-SA share-alike propagation tracked per asset — prevents license contamination of the
    CC-BY output.
11. **Image/screenshot caution added** — verification lessons must use PD/CC or synthetic images and
    must not misuse identifiable people's likenesses (a real copyright + defamation trap).
12. **Privacy-by-minimization made concrete** — no learner accounts/PII to use the curriculum;
    anonymous assessment; pilot identifiers are partner-held anonymous codes; **no political-belief
    data ever**.
13. **Dated partner-acquisition plan + pivot/mothball decision rule** added (2026-08-31 / 2026-10-31
    / 2026-12-31 / 2027-03-31) so "no partner" has a governed answer, not an open `TBD`.
14. **`verifiedNeed: false` and `TO BE SECURED`** applied honestly across all delivery-dependent
    tasks and roles — nothing invented.
15. **CI gates enumerated** (neutrality lint, license/provenance, citation-coverage, readability,
    accessibility, risk-gate) so quality is a build property, with each tied to a task.
16. **Staleness fail-safe for examples** via `lastVerified`/`validUntil` + review cadence — media
    examples rot fast; this makes that a visible, gated event.
17. **Accessibility made first-class** (WCAG 2.2 AA, plain-language + dyslexia-friendly variants,
    readability band) — the target learners are often exactly those excluded by inaccessible
    material.
18. **Translation-readiness designed in** (i18n string extraction + culturally-adaptable example
    framework) so localization is a data change, not a fork — examples are the least portable part.
19. **Content schema specified** with provenance, neutrality class, risk tier, and per-tier required
    sign-offs — making the review gates machine-checkable.
20. **Redirect-to-method differentiator** added (a flagged verdict becomes a lateral-reading
    exercise), with acceptance criteria — turning the refusal into pedagogy.
21. **Outcome metrics de-vanitized** — downloads/views/lessons-published explicitly excluded;
    skill-gain, retention, and adoption are the scorecard.
22. **AI-authoring policy surfaced** — AI-assisted drafts must pass every gate + human sign-off; no
    claim without a source — closing an obvious quality hole.
23. **Facilitator guides + neutral-classroom discussion norms** added as a deliverable — the people
    delivering it need help keeping delivery non-partisan, not just the content.
24. **Recency cool-off on political examples** — no current-election-cycle live claims — preventing
    the curriculum from reading as taking a side or aging out within a news cycle.
25. **Kill-gates added** (assessment must detect skill change before scaling content; content holds
    in draft without a domain expert) so investment is gated on an early thesis check, per the
    exemplar.

---

## Review sign-off

**Reviewed for completeness and correctness on 2026-06-28.** Checks performed and resolved:

- **Spec compliance:** all 17 required H2 sections are present and in the prescribed order;
  metadata header matches the global convention (Status/Version/Last updated/Owner/Lane). ✔
- **Schema validity:** `TASKS.md` maps every task to the Task JSON fields in
  `packages/schema/src/schemas.ts`; the example Task JSON includes all required fields, uses only
  enum-valid values, and (being `lane: donated`) correctly omits `fundedBudgetUsd`. Re-verified the
  required-field list and enums against the schema. ✔
- **Guardrail coverage:** license/provenance (open/PD/CC only; NC = reference-only), privacy/PII
  (no learner PII; no political-belief data), **strict non-partisanship** (layer + lint + multi-
  perspective panel), and the **HIGH-risk legal carve-out** (attorney gate + "informational, not
  legal advice" + jurisdiction-sourced, descope-if-no-attorney) are all specified and enforced. ✔
- **Honesty:** no partner/cohort/expert/attorney invented — all `TO BE SECURED`, `verifiedNeed:
  false`, with a dated acquisition plan and a pivot/mothball rule. ✔
- **Outcome-based metrics:** success is learner skill gain + retention + adoption + verified
  neutrality, not vanity metrics. ✔
- **Fixes applied during review:** (a) clarified that the neutrality **lint is advisory-first and
  cannot pass content the panel has not cleared** (avoids implying an automated tool adjudicates
  neutrality); (b) added the **dual-use rule** to non-goals *and* the risk table for consistency;
  (c) made the **legal carve-out descope rule** appear identically in the executive summary, scope,
  compliance, roadmap, and TASKS (M2) so it cannot be missed; (d) ensured **CC-BY-SA propagation**
  is noted in both licensing and open questions; (e) confirmed each CI gate named in the
  architecture has a corresponding task in `TASKS.md`.

**Open items requiring a human decision (carried to *Open questions*):** CC-BY vs CC-BY-SA;
whether/where to ship the legal carve-out; pilot context (school vs library vs adult-ed); neutrality-
panel composition/certification; build-vs-adapt the assessment instrument; and the funded-lane
question for review hours. None blocks M0; all are sequenced before the milestone that depends on
them.

**Status:** Draft v0.1.0 — ready for maintainer and Hee-Lee Oss-governance review. Not approved to ship
any lesson until a domain expert and multi-perspective neutrality panel are secured (and a licensed
attorney for any legal-carve-out content).
