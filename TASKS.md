# Media-Literacy-Curriculum — TASKS.md

> Status: Draft · Version: 0.1.0 · Last updated: 2026-06-28 · Owner: TBD (maintainer) · Lane: donated

Backlog for **Media-Literacy-Curriculum** (slug: `media-literacy-curriculum`), an open,
evidence-based, **strictly non-partisan** curriculum that teaches people to spot misinformation and
evaluate sources by learning a **transferable method** (lateral reading, source investigation,
evidence evaluation, prebunking) — never by ranking outlets or adjudicating live claims. See
`PLAN.md` for full context.

The **neutrality / non-partisan policy layer is the first build item** and a hard product
requirement. This is a **MEDIUM risk-tier** project (civic accuracy + the neutrality bar) with a
**HIGH-tier carve-out**: any lesson making **legal** claims requires **licensed-attorney sign-off**,
**"informational, not legal advice"** framing, and **jurisdiction-sourced** primary law — or it is
**descoped**. No pilot cohort, domain expert, neutrality panel, or attorney is yet secured, so
delivery-dependent tasks carry `requestor: TO BE SECURED` and `verifiedNeed: false`.

## How these tasks map to Hee-Lee Oss

Each task below becomes a Hee-Lee Oss **Task JSON** validated against
`packages/schema/src/schemas.ts`. Field mapping:

- **id** — stable slug `media-literacy-curriculum-<area>-NNN`.
- **title** — the task title in the milestone table.
- **project** — `media-literacy-curriculum`.
- **type** — one of `code | research | writing | data | design-spec | maintenance`.
- **lane** — `donated` (default; no funded tasks planned. Any `funded` task must add
  `fundedBudgetUsd` with a hard cap).
- **priority** — `high | medium | low`.
- **domain** — array, e.g. `["civic","media-literacy","education","misinformation"]`.
- **riskTier** — `low | medium | high`. Lessons making civic/pedagogical claims are `medium`; any
  lesson stating **the law** is `high` (attorney-gated); pure tooling/schema is `low`.
- **urgent** — boolean (no urgent tasks at cold-start).
- **deliverable** — `pr | dataset | document | translation`.
- **tokenEstimate** — `small | medium | large` (maps to the Size column).
- **status** — `open | in-progress | review | delivered | done` (all start `open`).
- **context / objective / acceptanceCriteria[] / resources[] / output** — per task.
- **requestor** — partner/steward/expert; `TO BE SECURED` where unknown.
- **verifiedNeed** — `true` only once a specific partner/need is confirmed; currently `false`
  everywhere (no pilot/expert/panel/attorney secured).
- **outputLicense** — content/curriculum/docs: **CC-BY-4.0** (CC-BY-SA where a share-alike input
  requires it, tracked per asset); tooling/code: **MIT**.

Size legend: small ≈ tokenEstimate `small`, med ≈ `medium`, large ≈ `large`.
Reviewers: **Maintainer** (editorial/build); **Domain expert** (media-literacy pedagogy, MEDIUM,
TO BE SECURED); **Neutrality panel** (multi-perspective, TO BE SECURED); **Attorney** (HIGH legal
carve-out, TO BE SECURED); **Accessibility reviewer**.

---

## Milestone M0 — Neutrality layer, schema & pipeline (cold-start)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| media-literacy-curriculum-neutrality-001 | Non-partisan / neutrality policy + example-sourcing charter (rubric + refused-set) | design-spec | medium | medium | document | — | Neutrality panel + Maintainer |
| media-literacy-curriculum-framework-002 | Evidence-based pedagogical framework + skills taxonomy (lateral reading/SIFT/COR/prebunking) with cited efficacy basis | research | medium | medium | document | — | Domain expert + Maintainer |
| media-literacy-curriculum-schema-003 | Lesson content schema + YAML front matter (sources/provenance/license, neutrality class, risk tier, sign-offs) | design-spec | small | low | pr | 001 | Maintainer |
| media-literacy-curriculum-pipeline-004 | Authoring/build pipeline + CI gates (neutrality lint, license/provenance, citation-coverage, readability, accessibility, risk-gate) | code | large | medium | pr | 001, 003 | Maintainer |
| media-literacy-curriculum-sample-005 | One sample lesson end-to-end through every gate (proves the pipeline) | writing | small | medium | document | 002, 003, 004 | Neutrality panel + Domain expert |

**Acceptance criteria — key tasks**

- **media-literacy-curriculum-neutrality-001** (neutrality policy + example-sourcing charter)
  - Enumerates the refused set in concrete, testable terms: partisan/advocacy framing for any side;
    **outlet/journalist/platform ranking, trust-scores, allow/block-lists**; **live-claim verdicts**
    ("is X true?"); **misinformation-production how-tos** (dual-use); learner political-belief
    profiling; for-profit lead-gen.
  - Defines the **example-sourcing policy**: prefer non-political examples (scams, marketing claims,
    health myths, viral hoaxes, manipulated nature/celebrity images, historical PD propaganda);
    where a political example is pedagogically necessary, require **cross-spectrum balance** and a
    **recency cool-off** (no current-election-cycle live claims).
  - Defines the **neutrality rubric** the panel applies, the **redirect-to-method** rule (a verdict
    becomes a lateral-reading exercise), and the **multi-perspective panel** sign-off requirement.
  - Specifies the "teach method, not verdicts" principle and the **dual-use rule** (manipulation
    taught at recognition/prebunking level only).
  - Reviewed and signed off by the multi-perspective neutrality panel (recorded in the ledger).

- **media-literacy-curriculum-framework-002** (evidence-based framework + taxonomy)
  - Anchors the curriculum on **lateral reading + SIFT**, **civic online reasoning** task design, and
    **inoculation/prebunking**; each skill node records its **efficacy evidence** (cited, not copied).
  - Explicitly documents where weaker-but-popular approaches (e.g. CRAAP-style checklists) are **not
    used** and why.
  - Produces the skill taxonomy that lessons map to; every cited basis carries a license-verified
    provenance entry.
  - Domain-expert sign-off recorded.

- **media-literacy-curriculum-pipeline-004** (pipeline + CI gates)
  - CI **fails** on: any source/example without a verified open/PD/CC license (NC = reference-only,
    treated as non-open); any factual/legal claim or taught method without a citation; an unresolved
    high-severity neutrality-lint flag; a lesson below its target readability band; missing alt
    text/heading order/contrast (WCAG checks); a `riskTier: high` lesson lacking attorney sign-off.
  - Neutrality lint is **advisory-first**: it flags, routes to the panel, and **cannot pass content
    the panel has not cleared**; the panel can override a false-positive with a recorded rationale.
  - Exporters produce HTML + print PDF + EPUB from one source (slides may follow); i18n strings
    extractable.

- **media-literacy-curriculum-sample-005** (end-to-end sample lesson)
  - One complete lesson passes **every** gate and carries neutrality-panel + domain-expert sign-off;
    all examples are non-political or cross-spectrum-balanced with verified open/PD/CC provenance.
  - Demonstrates the redirect-to-method pattern and the "informational, not legal advice" banner
    plumbing (even though the sample is non-legal).

**M0 Definition of Done:** neutrality policy + example-sourcing charter (panel-reviewed) merged; the
evidence-based framework + skills taxonomy (expert-reviewed) written; lesson schema + front matter
defined; the build pipeline with all CI gates green; **one sample lesson passes every gate with
panel + expert sign-off**; "informational, not legal advice" framing wired for the HIGH carve-out.

---

## Milestone M1 — Core module (foundational skills) + assessment instrument

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| media-literacy-curriculum-assessment-006 | Task-based pre/post (+ delayed) source-evaluation assessment instrument | design-spec | medium | medium | document | 002 | Domain expert + Maintainer |
| media-literacy-curriculum-lesson-007 | Lesson: lateral reading & investigating the source | writing | medium | medium | document | 005 | Neutrality panel + Domain expert |
| media-literacy-curriculum-lesson-008 | Lesson: evaluating sources & types of evidence | writing | medium | medium | document | 005 | Neutrality panel + Domain expert |
| media-literacy-curriculum-lesson-009 | Lesson: logical fallacies & emotional/persuasion techniques (prebunking) | writing | medium | medium | document | 005 | Neutrality panel + Domain expert |

**Acceptance criteria — key tasks**

- **media-literacy-curriculum-assessment-006** (assessment instrument)
  - **Task-based**: learners perform lateral-reading / source-investigation tasks scored against a
    rubric — **not** a multiple-choice definitions quiz.
  - Includes a **delayed post-test** item set (held-out items) to measure retention at ≥ 4–8 weeks.
  - Collects **no learner PII or political-belief data**; any pre/post matching uses partner-held
    anonymous codes.
  - Dry-run on fixtures/a small group shows it can **detect a change in skill** (kill-gate); domain-
    expert sign-off recorded.

- **media-literacy-curriculum-lesson-007** (lateral reading)
  - Teaches leaving the page to ask the open web who is behind a source (lateral reading / SIFT
    "Investigate the source"); grounded in the cited efficacy basis from task 002.
  - All examples non-political or cross-spectrum-balanced; every source/example license-verified with
    provenance; passes neutrality lint + panel sign-off.
  - Includes an activity scored by the same rubric family as the assessment.

- **media-literacy-curriculum-lesson-009** (fallacies & manipulation, prebunking)
  - Manipulation/persuasion techniques taught at **recognition level only** (prebunking/inoculation);
    contains **no production playbook** (dual-use rule), confirmed by the reviewer checklist.
  - Examples non-political/balanced with verified provenance; panel + expert sign-off recorded.

**M1 Definition of Done:** foundational lessons (lateral reading, source/evidence evaluation,
fallacies/manipulation) drafted, cited, neutrality-panel- and domain-expert-signed, accessible and
within readability band; the **task-based pre/post + delayed assessment instrument** drafted,
dry-run, and shown to detect skill change (kill-gate passed). If no domain expert is secured, lessons
**hold in draft**.

---

## Milestone M2 — Breadth modules + facilitator guides (+ legal carve-out if attorney secured)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| media-literacy-curriculum-lesson-010 | Lesson: image/video verification & AI-generated/synthetic-media awareness | writing | medium | medium | document | 005 | Neutrality panel + Domain expert |
| media-literacy-curriculum-lesson-011 | Lesson: statistics & data literacy (misleading charts/numbers) | writing | medium | medium | document | 005 | Neutrality panel + Domain expert |
| media-literacy-curriculum-legal-012 | Legal-topics carve-out lessons (defamation/copyright-in-remix/deepfake legality), jurisdiction-sourced | writing | medium | high | document | 005, attorney secured | Attorney + Domain expert + Neutrality panel |
| media-literacy-curriculum-facilitator-013 | Facilitator/teacher guides, answer keys, neutral-classroom discussion norms | writing | medium | medium | document | 007, 008, 009 | Domain expert + Neutrality panel |

**Acceptance criteria — key tasks**

- **media-literacy-curriculum-lesson-010** (image/video & synthetic-media verification)
  - Teaches reverse-image search, provenance/metadata, and awareness of AI-generated media at a
    **recognition** level (not how to *create* convincing fakes — dual-use rule).
  - Uses **PD/CC or synthetic** images only; **no misuse of identifiable people's likenesses**;
    every asset license-verified; passes the license + neutrality gates.

- **media-literacy-curriculum-legal-012** (legal carve-out — HIGH tier)
  - Each legal claim is **sourced to primary law** for a **stated jurisdiction**; carries persistent
    **"informational, not legal advice — consult a qualified attorney in your jurisdiction"**.
  - **Licensed-attorney sign-off recorded** (version- and jurisdiction-scoped) before ship; avoids
    implying universal applicability.
  - **Descope rule:** if no attorney reviewer is secured, this task is **not shipped** (the rest of
    the curriculum proceeds without it).

- **media-literacy-curriculum-facilitator-013** (facilitator guides)
  - Provides answer keys, timing, and **discussion-norm guidance for running the material
    non-partisanly** (how to handle a political example or a learner's politicized question without
    taking a side).
  - Passes neutrality panel review (the guide itself must be neutral).

**M2 Definition of Done:** breadth lessons (image/video & synthetic media, statistics/data literacy)
shipped with panel + expert sign-off, verified provenance, and dual-use-safe framing; facilitator
guides + answer keys + neutral-classroom norms shipped; **legal-carve-out lessons shipped only with
licensed-attorney sign-off + "not legal advice" + jurisdiction citation, otherwise formally
descoped** and recorded.

---

## Milestone M3 — Accessibility, formats & translation-readiness

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| media-literacy-curriculum-a11y-014 | Accessibility pass (WCAG 2.2 AA) + plain-language & dyslexia-friendly variants + multi-format export | code | medium | medium | pr | 007, 008, 009, 010, 011 | Accessibility reviewer + Maintainer |
| media-literacy-curriculum-i18n-015 | i18n string extraction + culturally-adaptable example framework + one localization demo | code | medium | medium | pr | 014 | Maintainer + Domain expert |

**Acceptance criteria — key tasks**

- **media-literacy-curriculum-a11y-014** (accessibility + formats)
  - Core lessons meet **WCAG 2.2 AA**; a **plain-language** and a **dyslexia-friendly** variant exist
    and hit the target readability band; multi-format export (HTML/PDF/EPUB/slides) verified.
  - Accessibility checks pass in CI; accessibility-reviewer sign-off recorded.

- **media-literacy-curriculum-i18n-015** (translation-readiness)
  - All learner-facing strings externalized; a **culturally-adaptable example framework** lets a
    translator swap region-specific examples without forking the lesson; one localization demonstrated
    end-to-end (with its own neutrality + license re-check for the localized examples).

**M3 Definition of Done:** core curriculum is WCAG 2.2 AA, available in plain-language and
dyslexia-friendly variants and in multiple formats, with i18n extraction and a demonstrated,
neutrality-re-checked localization path.

---

## Milestone M4 — Pilot delivery & efficacy (the deed)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| media-literacy-curriculum-pilot-016 | Secure pilot cohort/steward + independent neutrality audit + sign-offs of shipped content | research | medium | medium | document | 013, 014 | Steward + Neutrality panel + Domain expert |
| media-literacy-curriculum-efficacy-017 | Pilot delivery + pre/post (+ delayed) efficacy measurement (the closed loop) | data | medium | medium | dataset | 006, 016 | Steward + Domain expert |

**Acceptance criteria — key tasks**

- **media-literacy-curriculum-pilot-016** (secure pilot + audits)
  - A real cohort (school/library/adult-ed/NGO) is secured; steward assigned; `verifiedNeed` flips to
    `true`.
  - **Independent neutrality audit** by the multi-perspective panel; all shipped content has recorded
    domain-expert sign-off (and attorney sign-off for any legal content); provenance/licensing clean.
  - Driven by the **dated partner plan** (≥ 3 partners in conversation by 2026-08-31; expert/attorney
    by 2026-10-31; cohort by 2026-12-31). If no cohort by **~2027-03-31**, apply the **pivot/mothball
    rule** (release the reviewed curriculum to an OER repository + recruit a single classroom, or
    mothball to maintenance-only) — recorded in governance — rather than declaring success with no
    learners.

- **media-literacy-curriculum-efficacy-017** (efficacy measurement — the deed)
  - The cohort completes the core module; **pre/post (and delayed) assessment** shows a measurable,
    **retained** skill gain, scored on the rubric; results aggregated with **no learner PII**.
  - Neutrality independently verified; outcome recorded with the steward (the Definition of Shipped).

**M4 Definition of Done:** project-level **Definition of Shipped** met — a real cohort completes the
core module and shows a measurable, retained source-evaluation skill gain, neutrality independently
verified, legal content attorney-signed-off, outcome recorded. *(Gated on a secured partner — TO BE
SECURED.)*

---

## Milestone M5 — Sustain & scale (post-delivery)

| ID | Title | Type | Size | Risk | Deliverable | Depends on | Reviewer |
|---|---|---|---|---|---|---|---|
| media-literacy-curriculum-ops-018 | Maintenance rotation + outcomes dashboard + example review cadence (staleness) + expansion process | maintenance | medium | medium | document | 017 | Maintainer + Steward |

**Acceptance criteria — media-literacy-curriculum-ops-018**
- Named **maintenance rotation** owns schema/pipeline/lint; **steward** owns outcomes.
- **Example review cadence** driven by `lastVerified`/`validUntil`: stale examples are flagged and
  re-reviewed; legal content requires **attorney re-sign-off** on any material change in the law.
- Outcomes **dashboard tracks skill gain, retention, neutrality-audit status, and adoption — not
  downloads/views**.
- Documented, reviewed (and, for legal content, attorney-gated) process for **translations** and a
  **second cohort/jurisdiction**.

**M5 Definition of Done:** project sustainably maintained, outcomes tracked (not vanity metrics), a
rotation owning it, an enforced example/legal review cadence, and a gated expansion/translation
process.

---

## Backlog / future

| ID | Title | Type | Size | Risk | Deliverable | Notes |
|---|---|---|---|---|---|---|
| media-literacy-curriculum-i18n-019 | Full community translations of the core module | writing | large | medium | translation | Per-language neutrality + license re-check; CC-BY |
| media-literacy-curriculum-lms-020 | LMS packaging (Common Cartridge / SCORM) export | code | medium | low | pr | Easier classroom adoption; tooling MIT |
| media-literacy-curriculum-trainer-021 | Train-the-trainer / facilitator workshop kit | writing | medium | medium | document | Helps educators run it neutrally at scale |
| media-literacy-curriculum-microcred-022 | Optional learner micro-credential / certificate of completion | design-spec | small | low | document | No PII beyond partner-held; outcome-based |
| media-literacy-curriculum-legal-023 | Additional jurisdiction(s) for the legal carve-out | writing | large | high | document | Only with attorney for that jurisdiction; "not legal advice" |
| media-literacy-curriculum-adult-024 | Adult/ESOL low-literacy adaptation of the core module | writing | medium | medium | document | Plain-language; new-reader examples; expert-reviewed |

---

## Generated task index

The following `tasks/*.json` files were generated from this backlog on 2026-06-29 by the Hee-Lee Oss
task-decomposition agent. All 24 files are schema-valid (validated against `packages/schema`).
Seed task (001) was pre-existing; tasks 002–024 were generated.

| File | Title | Type | Priority | Risk | Deliverable |
|---|---|---|---|---|---|
| [media-literacy-curriculum-neutrality-001.json](tasks/media-literacy-curriculum-neutrality-001.json) | Non-partisan / neutrality policy + example-sourcing charter | design-spec | high | medium | document |
| [media-literacy-curriculum-framework-002.json](tasks/media-literacy-curriculum-framework-002.json) | Evidence-based pedagogical framework + skills taxonomy | research | high | medium | document |
| [media-literacy-curriculum-schema-003.json](tasks/media-literacy-curriculum-schema-003.json) | Lesson content schema + YAML front matter | design-spec | high | low | pr |
| [media-literacy-curriculum-pipeline-004.json](tasks/media-literacy-curriculum-pipeline-004.json) | Authoring/build pipeline + CI gates | code | high | medium | pr |
| [media-literacy-curriculum-sample-005.json](tasks/media-literacy-curriculum-sample-005.json) | One sample lesson end-to-end through every gate | writing | high | medium | document |
| [media-literacy-curriculum-assessment-006.json](tasks/media-literacy-curriculum-assessment-006.json) | Task-based pre/post (+ delayed) source-evaluation assessment instrument | design-spec | high | medium | document |
| [media-literacy-curriculum-lesson-007.json](tasks/media-literacy-curriculum-lesson-007.json) | Lesson: lateral reading & investigating the source | writing | high | medium | document |
| [media-literacy-curriculum-lesson-008.json](tasks/media-literacy-curriculum-lesson-008.json) | Lesson: evaluating sources & types of evidence | writing | high | medium | document |
| [media-literacy-curriculum-lesson-009.json](tasks/media-literacy-curriculum-lesson-009.json) | Lesson: logical fallacies & emotional/persuasion techniques (prebunking) | writing | high | medium | document |
| [media-literacy-curriculum-lesson-010.json](tasks/media-literacy-curriculum-lesson-010.json) | Lesson: image/video verification & AI-generated/synthetic-media awareness | writing | medium | medium | document |
| [media-literacy-curriculum-lesson-011.json](tasks/media-literacy-curriculum-lesson-011.json) | Lesson: statistics & data literacy (misleading charts/numbers) | writing | medium | medium | document |
| [media-literacy-curriculum-legal-012.json](tasks/media-literacy-curriculum-legal-012.json) | Legal-topics carve-out lessons (defamation/copyright-in-remix/deepfake legality) | writing | medium | high | document |
| [media-literacy-curriculum-facilitator-013.json](tasks/media-literacy-curriculum-facilitator-013.json) | Facilitator/teacher guides, answer keys, neutral-classroom discussion norms | writing | medium | medium | document |
| [media-literacy-curriculum-a11y-014.json](tasks/media-literacy-curriculum-a11y-014.json) | Accessibility pass (WCAG 2.2 AA) + plain-language & dyslexia-friendly variants + multi-format export | code | medium | medium | pr |
| [media-literacy-curriculum-i18n-015.json](tasks/media-literacy-curriculum-i18n-015.json) | i18n string extraction + culturally-adaptable example framework + one localization demo | code | medium | medium | pr |
| [media-literacy-curriculum-pilot-016.json](tasks/media-literacy-curriculum-pilot-016.json) | Secure pilot cohort/steward + independent neutrality audit + sign-offs | research | medium | medium | document |
| [media-literacy-curriculum-efficacy-017.json](tasks/media-literacy-curriculum-efficacy-017.json) | Pilot delivery + pre/post (+ delayed) efficacy measurement | data | medium | medium | dataset |
| [media-literacy-curriculum-ops-018.json](tasks/media-literacy-curriculum-ops-018.json) | Maintenance rotation + outcomes dashboard + example review cadence + expansion process | maintenance | low | medium | document |
| [media-literacy-curriculum-i18n-019.json](tasks/media-literacy-curriculum-i18n-019.json) | Full community translations of the core module | writing | low | medium | translation |
| [media-literacy-curriculum-lms-020.json](tasks/media-literacy-curriculum-lms-020.json) | LMS packaging (Common Cartridge / SCORM) export | code | low | low | pr |
| [media-literacy-curriculum-trainer-021.json](tasks/media-literacy-curriculum-trainer-021.json) | Train-the-trainer / facilitator workshop kit | writing | low | medium | document |
| [media-literacy-curriculum-microcred-022.json](tasks/media-literacy-curriculum-microcred-022.json) | Optional learner micro-credential / certificate of completion | design-spec | low | low | document |
| [media-literacy-curriculum-legal-023.json](tasks/media-literacy-curriculum-legal-023.json) | Additional jurisdiction(s) for the legal carve-out | writing | low | high | document |
| [media-literacy-curriculum-adult-024.json](tasks/media-literacy-curriculum-adult-024.json) | Adult/ESOL low-literacy adaptation of the core module | writing | low | medium | document |

Fan-out dimensions: none (one JSON per backlog row; no explicit fan-out dimensions enumerated in TASKS.md).

---

## Example task JSON

Complete, schema-valid Task JSON for the first M0 task
(`media-literacy-curriculum-neutrality-001`):

```json
{
  "id": "media-literacy-curriculum-neutrality-001",
  "title": "Non-partisan / neutrality policy + example-sourcing charter (rubric + refused-set)",
  "project": "media-literacy-curriculum",
  "type": "design-spec",
  "lane": "donated",
  "priority": "high",
  "domain": ["civic", "media-literacy", "education", "misinformation", "ethics"],
  "riskTier": "medium",
  "urgent": false,
  "deliverable": "document",
  "tokenEstimate": "medium",
  "status": "open",
  "context": "Media-Literacy-Curriculum is an open, evidence-based curriculum that teaches people to spot misinformation and evaluate sources by learning a transferable METHOD (lateral reading, source investigation, evidence evaluation, prebunking) - never by ranking outlets or adjudicating live claims. A media-literacy curriculum that could be read as partisan teaches the opposite of what it claims, so non-partisanship is the project's top risk and the neutrality policy layer is a hard product requirement built FIRST - a reviewed rubric and an automated lint enforced in CI, not a disclaimer. This is the cold-start task that specifies that layer before any lesson is written. No pilot cohort, domain expert, multi-perspective neutrality panel, or licensed attorney (for the legal carve-out) is yet secured.",
  "objective": "Write the authoritative non-partisan / neutrality policy and example-sourcing charter that every lesson must satisfy and be tested against: the concrete refused-use set, the example-sourcing policy (prefer non-political / cross-spectrum-balanced examples with a recency cool-off), the 'teach method, not verdicts' principle, the dual-use rule, the neutrality rubric the multi-perspective panel applies, the redirect-to-method behavior, and the 'informational, not legal advice' gate for the HIGH-tier legal carve-out.",
  "acceptanceCriteria": [
    "Enumerates the refused set in concrete, testable terms: partisan/advocacy framing for any side; outlet/journalist/platform ranking, trust-scores, or allow/block-lists; live-claim verdicts ('is X true?'); misinformation-production how-tos (dual-use); learner political-belief profiling; and for-profit lead-gen",
    "Defines the example-sourcing policy: prefer non-political examples (scams, marketing claims, health myths, viral hoaxes, manipulated nature/celebrity images, historical public-domain propaganda); where a political example is pedagogically necessary, require cross-spectrum balance and a recency cool-off (no current-election-cycle live claims)",
    "States the 'teach a transferable method, not verdicts or rankings' principle and the dual-use rule (manipulation techniques taught at recognition/prebunking level only, never as a production playbook)",
    "Defines the neutrality rubric the multi-perspective panel applies per lesson, version-scoped sign-off, reviewer recusal, and the disagreement rule (a substantive non-neutrality flag blocks ship until resolved)",
    "Defines the redirect-to-method behavior (a flagged verdict/ranking is rewritten as a lateral-reading exercise) and the inputs to the automated neutrality lint (loaded language, named partisan entities, single-spectrum example clusters, ranking and live-verdict phrasing)",
    "Mandates the persistent 'informational, not legal advice' labeling and the licensed-attorney sign-off gate for any legal-claim (HIGH-tier) lesson, including the descope-if-no-attorney rule",
    "Reviewed and signed off by the multi-perspective neutrality panel (recorded in the reviewers ledger)"
  ],
  "resources": [
    "planning/projects/media-literacy-curriculum/PLAN.md",
    "CLAUDE.md",
    "docs/good-deed-definition.md",
    "packages/schema/src/schemas.ts",
    "planning/ROADMAP.md",
    "planning/projects/public-official-guide/PLAN.md"
  ],
  "output": "A reviewed neutrality policy + example-sourcing charter document defining the refused-use set, example-sourcing policy, teach-method-not-verdicts and dual-use principles, the neutrality rubric and panel process, the redirect-to-method behavior and lint inputs, and the legal-carve-out review/labeling gates - the contract that the lesson schema (media-literacy-curriculum-schema-003), the pipeline/neutrality lint (media-literacy-curriculum-pipeline-004), and every lesson must implement and be verified against.",
  "requestor": "TO BE SECURED",
  "verifiedNeed": false,
  "outputLicense": "CC-BY-4.0"
}
```
