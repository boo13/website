---
title: Website Improvements and Career Strategy - Plan
type: feat
date: 2026-09-05
product_contract_source: ce-plan-bootstrap
execution: code
review_state: accepted_by_independent_judge
review_revision: r2
review_revision_date: 2026-09-05
review_date: 2026-09-05
review_record: ../research/2026-09-05-website-plan-judge-review.md#round-2--accept
---

# Website Improvements and Career Strategy - Plan

Revision r2 was [accepted by the independent Judge in Round 2](../research/2026-09-05-website-plan-judge-review.md#round-2--accept) on 2026-09-05 as a planning artifact with explicit phase gates.

This is a full implementation plan with mixed phase readiness. It is **not globally ready for autonomous implementation**: G1–G3 must resolve before the strategic units proceed. Review must cover the whole plan, including every implementation and verification unit. U1 is the first self-contained implementation batch once Randy requests implementation. This task authorizes research and planning only.

## Goal Capsule

- **Objective:** Visitors understand what Randy does now, find relevant evidence of his work, and contact him easily; Randy can keep the site accurate without a fragile publishing process.
- **Means:** Correct current facts first, repair demonstrated usability problems, improve existing publishing tools, then reshape the site around an approved career direction.
- **Authority:** Randy's current statements establish his current role. Approved career claims and project permissions govern public copy. `AGENTS.md` governs repository work. `DESIGN.md` governs the homepage and project pages; utility pages consume shared tokens but are not fully governed by it. Current source and dated live observations outrank old audit claims.
- **Execution profile:** Small, independently reviewable units on the working development flow. No framework migration, CMS purchase, infrastructure cutover, external send, or production upload is authorized by this document.
- **Stop conditions:** Stop only the affected unit when a claim lacks approval, an asset lacks publication rights, a design change contradicts `DESIGN.md`, a destructive operation lacks authorization, or a release check fails. Those conditions do not hold the current-title correction hostage.
- **Tail ownership:** The implementing agent owns verification and a concrete release proposal. Randy owns career, rights, and publishing decisions. The manager owns Judge feedback routing; the plan writer owns plan revisions. The independent Judge accepts or rejects the document, not production deployment.

---

## Product Contract

### Summary

Update the site's factual presentation around Head of Video at Every. Improve the demonstrated motion/navigation problems and the safety of owner publishing workflows. Develop a career-led information architecture only after Randy chooses the audience, intended opportunities, and usable evidence.

### Problem Frame

The current homepage describes nonfiction development and production, while Randy now leads video at Every. upNEXT News is present in the repository, but it is not featured and its role/date/ownership wording differs across the résumé, project data, and case study. The site therefore does not yet explain the transition from premium nonfiction production through upNEXT to the current role. The official [Every team page](https://every.to/team) corroborates the current role; the user is the authority for this update.

The site already has a distinctive cinematic design, a useful archive of 38 projects, a data-driven gallery, project scaffolds, media optimization, encryption, CI, and production monitoring. Replacing those foundations would create work before proving a need. The immediate problem is accuracy and specific friction. The larger problem is deciding which parts of Randy's career the website should make easiest to understand.

### Actors and key flows

| ID | Actor | Need |
|---|---|---|
| A1 | New professional visitor | Understand current role and relevance without traversing a long animation |
| A2 | Collaborator, peer, or commissioning/leadership contact | Assess Randy's contribution and reach the right contact route |
| A3 | Visitor seeking a known legacy credit | Find an older project without losing the career story |
| A4 | Keyboard, touch, reduced-motion, or assistive-technology visitor | Reach the same public content and controls |
| A5 | Randy, assisted by an agent | Correct, add, reorder, preview, publish, and recover content safely |

- F1. **Understand and assess:** Arrive at home or a shared project URL → read current identity → choose relevant work → understand Randy's role and evidence → return or contact. Covers R1–R4, R11.
- F2. **Browse the archive:** Arrive at `#work` or choose archive → see a useful initial set → expand or narrow → open a credit → return with context preserved. Covers R3, R4.
- F3. **Update public content:** Approved copy/assets → edit the owning source → validate → preview affected routes and interaction states → review a diff → authorized release → verify the public result. Covers R7–R9, R11.
- F4. **Prepare media:** Source asset → non-writing preparation preview → encode/derive locally → inspect outputs → authorize upload → verify both formats/URLs → change content references. Covers R5, R6, R8.
- F5. **Update a gated collection:** Authorized private source → validate locally → encrypt → verify a synthetic production-mode flow → authorize release → confirm intended shell/ciphertext freshness without logging private contents. Covers R6, R8, R9.
- F6. **Recover:** Failed preview or release → retain source and prior revision → identify the failed stage → repair or revert the scoped change → reverify. Covers R8, R9.

### Requirements

**Career accuracy and strategy**

- R1. State that Randy is Head of Video at Every across current-identity surfaces; do not invent start dates, upNEXT titles, metrics, ownership, job-search intent, or AI expertise.
- R2. Compare credible career-positioning alternatives and require an explicit audience/outcome decision before a structural redesign.
- R3. Preserve useful legacy work and direct project URLs while making current, relevant evidence easier to find.
- R11. Give each public fact a defined owner and distinguish Randy's contribution from a project's general description.

**Visitor experience**

- R4. Make public identity, selected work, archive, media controls, and contact usable by keyboard, touch, and reduced-motion visitors; changed states must remain visible and understandable.
- R5. Improve measured delivery and interaction costs without removing the cinematic identity by assumption; record a baseline before claiming performance gains.

**Operational quality**

- R6. Address demonstrated publication/privacy risks and document the limits of client-side portfolio encryption; do not describe untested hypotheses as exploits.
- R7. Put maintained application, build, script, and worker code under appropriate validation and CI without a broad rewrite.
- R8. Make common owner tasks discoverable, repeatable, and recoverable using existing data/files/commands before introducing a CMS.
- R9. Release only a verified, authorized scope with a known prior version and a practical rollback path.
- R10. Trace each planned change to dated evidence or an explicitly labeled proposal, and reconcile prior plans rather than duplicating already completed work.

### Acceptance examples

- AE1. **Covers R1 / F1.** Given no further career answers, an implementation of U1 can publish “Head of Video at Every” and a factual prior upNEXT mention, with no fabricated employment dates or job-search copy.
- AE2. **Covers R4 / F1.** Given reduced motion and a desktop viewport, a visitor can read the identity and visit every selected project through visible controls without relying on a pinned horizontal animation.
- AE3. **Covers R4 / F2.** Given keyboard focus moving to the final gallery card, the link and its identifying title are visible; activating it opens the intended project and returning preserves a useful position.
- AE4. **Covers R8 / F3.** Given an aliased project ID, scaffold/validation identify the canonical route and refuse an existing target without creating a second directory.
- AE5. **Covers R8 / F4.** Given a media dry run with existing output files, no upload or deletion occurs; the proposed outputs and external actions are listed for review.
- AE6. **Covers R6 / F5.** Given an invalid synthetic encrypted payload or wrong password, the gate shows an actionable error without disclosing a password, decrypted content, or a telemetry assertion of successful authentication.
- AE7. **Covers R9 / F6.** Given a failed release smoke check, the previous site revision can be restored without a force push or automatic asset cleanup.

### Scope boundaries

This plan includes career copy, metadata, content architecture, accessibility, performance measurement and targeted optimization, privacy/security hygiene, maintainable code boundaries, owner publishing tools, documentation, and release verification.

Deferred to follow-up work: a hosting-origin migration, a CMS/editor, extensive archive artwork production, new photography or reels, analytics product adoption, and any writing/newsletter program. Each needs a demonstrated need and separate scope. Existing personal routes remain available while their prominence is decided. No private collection contents, credentials, or employer-confidential material belong in these artifacts.

Outside this task: production edits or deployment; buying services; contacting employers/clients; submissions to forms; modifying real worker data; opening gated content; deleting original media, old plans, branches, or worktrees. Any future cleanup must identify exact affected items and obtain the relevant authorization.

---

## Planning Contract

### Baseline and evidence

Research date: 2026-09-05. Local checkout: `dev` at `e915dbc`. The checkout was not synchronized or changed. Source facts and live observations are separately labeled in the linked annexes. No build, lint, test suite, dependency audit, field Core Web Vitals study, penetration test, or local preview was run during planning.

| Evidence | Purpose |
|---|---|
| [Skill selection and review contract](../research/2026-09-05-website-improvement-skill-selection.md) | Manager's requested research/Judge process and chosen skills |
| [Career, design and UX research](../research/2026-09-05-career-design-ux-research.md) | Current copy, official role evidence, dated public-browser observations, IA alternatives |
| [Technical research](../research/2026-09-05-technical-research.md) | Runtime/media, security/privacy, host, dependency, CI and learnings evidence |
| [Owner workflow research](../research/2026-09-05-owner-workflow-research.md) | O01–O09: actual authoring seams, safe tooling, proposed timed tasks |

Severity indicates response priority, not vulnerability severity: P1 is a current high-impact user/owner problem, P2 is meaningful hardening or friction, P3 is a lower-priority opportunity. Design preferences and strategic bets are labeled proposals. Confidence is independent of priority.

### Key technical decisions

- KTD1. **Retain Vite, vanilla JavaScript, GSAP, and static deployment for this plan.** The repository has working section boundaries, data injection and scaffolds. No evidence justifies replatforming to correct facts, repair accessibility, or improve owner tasks. This implements R7–R9.
- KTD2. **Preserve current URL contracts.** `gallerySlug || id` must resolve consistently in data validation, gallery generation and scaffolds. New navigation can use stable anchors; existing root `.html` routes and project URLs stay valid. This implements R3, R8.
- KTD3. **Keep public structured data and private portfolio sources separate.** Build validation uses public records and synthetic private fixtures. Real `portfolio-data/` stays local/ignored. Shared profile fields can be generated after U18, while custom case-study narrative remains hand-authored. This implements R6, R8, R11.
- KTD4. **Use existing animation patterns with accessible static states.** Scope GSAP setup with `gsap.context()`, use ScrollTrigger with ScrollSmoother, and make reduced-motion layouts independently usable. Preserve the August player/footer fixes. This implements R4.
- KTD5. **Measure a specific journey before changing its performance mechanism.** U6 defines the baseline and proposed budgets; U5/U7 select work from observed cost. Already-present `preload="none"`, image lazy loading, and coarse-pointer behavior are not missing features. This implements R5.
- KTD6. **Place security controls at the serving boundary that actually exists.** Cloudflare is the edge; GitHub Pages remains the observed origin. A Pages `_headers` file alone is not a valid fix for the current host. Keep infrastructure migration separate. This implements R6, R9.
- KTD7. **Make preparation safe and publication explicit.** Asset tools retain originals by default and support a non-writing dry run; publication consumes reviewed outputs. Human and agent use the same files, validator and commands. This implements R8, R9.
- KTD8. **Prefer focused fixtures and behavioral checks.** Content/asset/scaffold code gets synthetic Node tests; visual copy changes get rendered verification rather than implementation-mirroring unit tests. Use the repository-required `playwright-cli` for browser evidence. This implements R4, R7–R9.

### Assumptions and decision gates

All targets and strategic choices below are proposals until accepted. The current factual title is not an assumption.

| Gate | Question / decision | Proposed default if unanswered | Blocking scope | Decision owner and record |
|---|---|---|---|---|
| G1 | Who should the site serve first, and which future conversations should it enable? | Broad video/media leadership, anchored by current Every role; no implication that Randy is job hunting | U17 must resolve before U19–U22 structural/copy publication | Randy; approved one-page strategy brief |
| G2 | What exact upNEXT role(s), dates, contributions and ownership claims are accurate? What is Every's start date, if a chronology needs it? | U1 uses current Every title and only a prior upNEXT mention; keep existing historical fields pending reconciliation | U2 historical corrections; chronological Every experience row; contribution claims in U21 | Randy; claims ledger with approved wording |
| G3 | Which Every/upNEXT examples, embeds, stills, credits and results may be public? | Link to the public Every team page; do not invent a case study or expose private materials | U21 assets/results; homepage selection containing new work | Randy; project publication checklist |
| G4 | May homepage hierarchy/motion change beyond current DESIGN.md? | Preserve current design for U1; prepare a precise DESIGN.md change proposal with U17 | U19's new hierarchy and any conflicting visual/motion rule | Randy; approved design delta |
| G5 | Are password-in-URL links currently distributed and relied on? | Make password entry the supported path, with a neutral compatibility message for legacy URLs | U9 rollout wording/timing only | Randy; transition note; never record a password |
| G6 | Telemetry policy/design gate: which events, fields, limits, expiry and failure behavior are justified? | **Disable visit and unlock telemetry** until the complete contract below is approved; site and gate remain usable | All retained-event U10 implementation/activation and its U16/U23 consumers; disabled-mode work may proceed | Randy approves purpose/privacy; operator confirms mechanisms; `worker/telemetry-policy.md` |
| G7 | Are Cloudflare response-header rules available on the current account? | Keep existing host and produce a reviewable edge-rule proposal; no migration fallback by stealth | U11 external configuration only | Operator/Randy; rule export and rollback record |
| G8 | Does Randy still want newsletter/personal-project links as primary calls to action? | Retain their routes; prioritize a neutral contact action in the strategic proposal | U19/U22 CTA prominence only | Randy; strategy brief |
| G9 | Are the proposed owner task times achievable after the first tool improvements? | Measure first; do not buy/build a CMS | Any later editor/CMS decision | Randy + implementer; timed protocol results |
| G10 | Future portfolio passphrase policy and reissue decision | Preserve existing ciphertext and manual-entry behavior; no assumption that current passwords are weak | U9/U13 changes to password acceptance or encryption publication; other gate reliability fixes may proceed | Randy; approved generation/minimum-entropy enforcement and reissue section in `docs/content/portfolio-policy.md` |

Failure to answer G1–G4 does not block U1, U3's static-state repair, U4's focus-only navigation repair, U6 baseline, or owner tool preparation. Always-visible pointer/touch navigation is U19/G4 work. Gate resolution is not implicit in Judge acceptance.

**G6 completion contract:** Before either endpoint may retain events, the operator prepares one row per endpoint in `worker/telemetry-policy.md`, and Randy approves it. Each row must name accepted fields/types, maximum request bytes and per-field lengths, explicitly omitted sensitive fields, validation responses, limiter key/window/threshold and consistency scope, deduplication key/window, binding/limiter/storage failure responses, notification frequency/ceiling, and who can access records. It must give three separate expiry contracts: visit rows, unlock records, and deduplication entries. Each names concrete duration, storage mechanism and failure monitoring. D1 visit-row expiry must name an implemented cleanup mechanism, its schedule, batch bound and predicate restricted to newly enabled policy-version records; a prose age limit is insufficient. Historical rows are excluded unless separately authorized. The document must state the real storage/notification ceiling and any remaining cost exposure: an eventually consistent per-location limiter is not a hard global cap. It also supplies boundary fixtures with exact expected outcomes and an activation/rollback checklist. Missing any field keeps G6 closed. U16 tests and U23 activation checks consume this approved contract rather than inventing policy. The default-disabled contract in U10 is fully specified and does not wait for G6.

**G10 completion contract:** Randy chooses whether new encrypted collections use a generated random password or generated-word passphrase, records the generator/entropy target, enforceable length/format requirements and safe delivery instructions, and decides whether existing links should be reissued. The implementer must define exact valid/invalid fixture expectations before changing encryption acceptance. No policy may claim offline guesses are rate-limited by the client. Until approved, preserve prior ciphertext and do not publish newly generated credential material under an unstated policy; U1 and unrelated source-preservation/URL-reliability fixes remain independent.

### Career alternatives and recommended direction

| Alternative | Primary audience and message | Evidence needed | Benefits | Costs / risk | Recommendation |
|---|---|---|---|---|---|
| A. Premium nonfiction executive producer | Networks, streamers, production companies; established long-form authority | Existing project credits, trailers and approved responsibilities | Strong existing evidence and low content effort | Understates current Every role and upNEXT's relevance | Preserve as archive/depth, not default lead |
| B. Video and media leader | Peers, collaborators, media/product/editorial leaders; current responsibility plus creative and operational judgment | Every role, approved current examples, upNEXT contribution narrative, selected nonfiction proof | Connects career stages without claiming a new specialty | Needs concise contribution-based case studies and audience choice | **Provisional recommendation** for G1 |
| C. AI/media practitioner and public thinker | People seeking experiments, process writing, tools and AI-native production ideas | Repeated public work, documented methods, Randy's stated interest and publication cadence | Could fit a future direction if supported | Every's identity alone does not prove Randy's expertise or desired personal brand; ongoing editorial burden | Defer unless Randy explicitly chooses and supplies proof |

The recommended narrative is **current leadership → recent bridge → selected career depth**. It avoids turning Every into an unapproved portfolio case study. The homepage can initially anchor on the role alone, then grow its proof when G3 clears. upNEXT explains a shift toward contemporary media formats only to the extent the approved case study demonstrates it.

Proposed strategic success signals for G1 approval: in a five-person moderated review of representative visitors, at least four can identify Randy's current role/employer after 10 seconds, identify a relevant project and his contribution within 60 seconds, and find contact within two actions. These are design targets, not measured conversion claims. Recruit people representing the selected audience after G1; avoid using only colleagues already familiar with his career.

### Proposed information architecture and content model

After G1/G4 approval, retain the homepage as a concise professional overview. Proposed primary navigation is **Work / About / Contact**, with an always-available compact mobile equivalent. Work links to the selected-work section; About links to an independently readable current-role/biography region; Contact uses the existing contact route. Archive and résumé remain explicit secondary links. Labels are a proposal, not an authorized design change.

| Surface | Required content | Proposed limit and behavior | Owning source |
|---|---|---|---|
| Homepage identity | Name; current title/employer; one neutral purpose sentence; work/contact paths | Current role readable without completing a long scroll sequence | U1 root HTML, later U18 shared profile fields |
| Current work | Approved Every role statement and public link; selected example only after rights/content gate | No empty “coming soon” case-study card and no fabricated outcome | Shared profile + approved project record |
| Selected work | Current/recent relevance and a small amount of legacy depth; project title; role; one-line context | Provisional 4–6 entries, chosen by relevance rather than the older automatic 6–8 target | `public/data/Projects.json` |
| About | Career connective story, working approach and present context | About 100–180 words as a draft budget; readable in normal flow and reduced motion | Shared short bio; editorial body stays explicit |
| Case study | Project context; Randy's responsibility; 2–3 consequential decisions; approved evidence; collaborators/credits; outcome or learning; contact/back path | 300–700 words is a draft budget, not padding requirement; 3–5 curated credits per DESIGN.md | Project HTML + contracted shared metadata/data fields |
| Archive | Complete legacy credits; useful title/year/platform/role; links to detail where available | Initial curated slice of 8 proposed; explicit expand/collapse with count; no project deletion | `Projects.json` + credits renderer |
| Résumé | Current role statement; approved chronology and responsibilities; printable contact details | Avoid an invented Every start date; print checked separately from site motion | `resume.html`, later selected profile fields |
| Contact | Neutral reason to contact; accessible form, success/error behavior; direct email fallback | No implication of freelance availability or job seeking unless chosen | `contact.html` + current handler |
| Personal/experimental routes | Existing medialog, playlists, legacy case study and experiments | Preserve working public URLs; prominence reviewed by G8, build exposure reviewed by U8 | Existing entrypoints |

Project content must distinguish the current `description` short summary (what the project is) from editorial contribution prose (what Randy did). The bounded schema and ownership rules below are the contract for U12/U13/U18/U21. Optional future contribution/evidence/category data fields remain deferred; do not silently add a second `summary` field. Media accessibility is recorded in the separate register, not hidden private notes in public JSON.

### System design and sequencing

```mermaid
flowchart TD
  Facts[Approved career facts] --> Public[Public profile and project data]
  Public --> Validate[Content validation]
  Editorial[Hand-authored case-study bodies] --> Validate
  Media[Prepared asset manifest] --> Validate
  Validate --> Build[Vite page generation]
  Build --> Preview[Rendered and behavioral verification]
  Preview --> Approval[Concrete publishing authorization]
  Approval --> Deploy[GitHub Pages origin through Cloudflare]
  Deploy --> Smoke[Public smoke checks and monitoring]
  Private[Local private portfolio source] --> Encrypt[Validation and encryption]
  Encrypt --> Build
```

```mermaid
flowchart TD
  Start[Planning accepted] --> Current[U1 current-role correction]
  Start --> Baseline[U6 measured baseline]
  Start --> Repairs[U3 U4 confirmed usability repairs]
  Start --> Tools[U8-U16 bounded reliability and owner tools]
  Start --> Strategy[U17 audience and strategy decision]
  Strategy --> Claims{G2 G3 claims and rights clear?}
  Claims -->|Yes| Stories[U21 approved work stories]
  Claims -->|No| RoleOnly[Keep factual role and public link]
  Strategy --> Design{G4 design delta approved?}
  Design -->|Yes| Structure[U19 U20 U22 information architecture]
  Design -->|No| Existing[Retain current structure]
  Current --> Release[U23 scoped release checks]
  Repairs --> Release
  Stories --> Release
  Structure --> Release
```

The diagrams show dependency classes. Unit dependencies below are authoritative. U23 is a reusable release contract, not a requirement to finish every unit before releasing U1.

---

## Implementation Units

Effort ranges are active engineer/editor hours with repository familiarity, excluding owner decision time, new footage/copy production, encoding/upload waits, CI queues, and vendor access delays. They are planning estimates, not commitments. Each strategic unit may be declined at its gate. No sum of the ranges is a project deadline.

| U-ID | Unit | Primary files | Depends on |
|---|---|---|---|
| U1 | Current-role factual patch | `index.html`, `resume.html`, `contact.html`, `README.md` | None |
| U2 | Reconcile career claims | `public/data/Projects.json`, `projects/upnext-news/index.html`, `resume.html` | G2 |
| U3 | Repair reduced-motion states | `hero-aperture-dual.css`, `index.css`, section modules | Confirmed state inventory |
| U4 | Focus-only navigation and gallery reveal | `gallery.js`, `nav.js`, homepage CSS/HTML | U3; always-visible navigation excluded |
| U5 | Designed hero fallback and loading | `index.html`, `preloader.js`, hero section | U6; G4 if design changes |
| U6 | Performance and usability baseline | `docs/verification/`, existing monitoring config | None |
| U7 | Targeted media delivery | Media references, optimizers, R2 manifest | U6, U14 for new uploads |
| U8 | Public artifact/build hygiene | `public/`, `vite.config.js`, build validator | Scoped publication decision |
| U9 | Password URL and gate privacy | `portfolio-gate.js`, owner docs | G5; G10 for encryption policy |
| U10 | Disabled telemetry; gated retention design | `worker/`, telemetry utilities/docs | Disabled mode independent; retained events require G6 |
| U11 | Host-aware response headers | Deployment docs, Cloudflare rule proposal | G7 |
| U12 | Public content contract/validator | `build/`, `scripts/`, `Projects.json` | None |
| U13 | Reliable scaffolds | `scaffold-project.mjs`, `scaffold-portfolio.mjs` | U12 |
| U14 | Safe media preparation/publishing | `justfile`, media scripts | None |
| U15 | Owner guide and task validation | `docs/content/README.md`, README/AGENTS | U12–U14 |
| U16 | Maintained-code CI/runtime | CI workflows, ESLint, package metadata | U12–U14 tests available |
| U17 | Career strategy decision brief | `docs/strategy/`, proposed DESIGN delta | G1/G8 conversation |
| U18 | Shared profile/metadata | Public profile data, build injector, root pages | U1, U12 |
| U19 | Career-led homepage hierarchy | `index.html`, relevant section/CSS modules | U17, U18, G4 |
| U20 | Useful archive interaction | `credits.js`, index CSS/data | U17, U12 |
| U21 | Approved current/recent case studies | Every/upNEXT project pages/data | U2, U13, U17, G3 |
| U22 | Contact and supporting-route coherence | `contact.html`, `resume.html`, nav/footer | U17, U19 |
| U23 | Release, rollback and plan reconciliation | `justfile`, deploy/monitor docs/config | Per released unit |
| U24 | Persistent decorative-motion control | Homepage motion modules and CSS | U3, approved control design |

### U1. Publish the current-role factual patch

**Goal / trace:** Correct current identity now. R1, R11; F1; AE1. Source: `index.html:6-9,172,251-259,298-301`, `resume.html:20,31-36`, `contact.html:9`, README opening, and official Every team page. Priority P1, high confidence. Estimated effort 2–4 hours including rendered/print checks. **Dependencies:** none. Ready to implement when requested.

**Files:** `index.html`, `resume.html`, `contact.html`, `README.md`. Existing historical project credits and gated collection descriptions are not current-job claims and are not mass-replaced.

**Exact safe copy:**

| Surface | Replacement |
|---|---|
| Home title and accessible H1 | “Randy Counsman — Head of Video at Every” |
| Home visible subtitle and both matching `data-text` values | “Head of Video at Every” |
| Home description | “Randy Counsman is Head of Video at Every. His work spans nonfiction television, streaming, news, and social video.” |
| Home About heading | “Video leadership and production” |
| Home About paragraph and résumé summary | “Randy Counsman is Head of Video at Every. He previously worked at upNEXT News. His earlier work spans nonfiction television and streaming.” |
| Résumé top role label | “Head of Video at Every” |
| Résumé first experience row | Role “Head of Video”; organization “Every”; date label “Current”. Link Every to its public team page. No invented start date or accomplishment bullets. |
| Contact description | “Contact Randy Counsman, Head of Video at Every.” |
| README opening identity sentence | “Portfolio site for Randy Counsman, Head of Video at Every.” |

**Approach / pattern:** Edit existing text and metadata in place. Keep homepage glitch layers synchronized. Use one role subtitle in the hero, the distinct About heading above, and concise body copy; do not add a third adjacent title badge. Preserve historical experience rows pending U2. Do not retune animation/layout unless the shorter copy causes a demonstrated defect; report any required design delta under G4.

**Test expectation:** No unit tests for text replacement. Verify rendered home/title/H1/subtitle/About, source metadata, résumé screen/print, contact metadata, and README wording. At 390px and 1440px, after fonts and entrance settle, copy must fit without clipping. Reduced-motion defects unrelated to this patch remain recorded separately rather than blocking the factual change. Scan changed current-identity surfaces for old wording; do not treat historical job titles as failures.

**Release / rollback:** Implementer reviews the exact diff and the above surfaces, then requests only the concrete U1 publishing action. Revert this content-only diff if needed; no data or assets require migration.

### U2. Reconcile Every and upNEXT career claims

**Goal / trace:** Establish approved chronology and contribution wording. R1, R11; F1. Evidence: differing résumé, JSON and upNEXT case-study claims identified in career research. Priority P1 for accuracy, pending owner facts. Effort 2–4 hours after answers. **Dependencies:** G2; no dependency from U1 to this unit.

**Files:** `resume.html`, `public/data/Projects.json`, `projects/upnext-news/index.html`, new `docs/content/career-claims.md` containing only publication-safe approved claims and unresolved labels.

**Approach:** Build a field-by-field ledger for employer/project, role, start/end, relationship, ownership wording, evidence URL or owner confirmation, and approved public wording. Resolve whether the current upNEXT labels refer to distinct responsibilities or conflict. Replace the safe Every “Current” date label with a start-date range only when confirmed. Do not convert a project credit into an employment title. Do not replace existing numbers with guessed metrics.

**Checks:** Approved facts match across résumé chronology, project role, metadata, and case-study prose. Unknown dates do not render placeholder years. Historical work remains attributed to its historical employer/project. All public references are reviewed by Randy; the résumé print view retains legible chronology. No automated test is warranted for the factual decision; U12 later checks required structural fields.

**Release / rollback:** Randy approves the ledger before publishing affected claims. Revert only the claim changes; keep the decision evidence in the review record.

### U3. Make reduced-motion content independently usable

**Goal / trace:** Repair demonstrated reduced-motion desktop browse and identity states. R4; F1/F2; AE2. Priority P1; live/source evidence high for the recorded states, keyboard fallback not yet fully established. Effort 4–8 hours. **Dependencies:** capture current states as characterization before editing; no G1 requirement.

**Files:** `index.html`, `src/sections/hero-aperture-dual.js`, `src/sections/gallery.js`, `src/components/preloader.js`, `src/styles/hero-aperture-dual.css`, `src/styles/index.css`, and `docs/verification/motion-and-navigation.md` as the behavioral test record.

**Approach:** Give reduced motion a normal-flow readable identity/About state and a vertical gallery at desktop as well as compact widths. Skip decorative preloader/hero waits in that preference. Preserve useful names, links and project order. Match `DESIGN.md`'s existing reduced-motion contract; submit a design delta only if a different static composition is proposed.

**Scenarios:**

1. At 1440×900 with reduced motion, fresh load and ordinary vertical scrolling reveal all four current cards with titles; horizontal wheel is unnecessary.
2. At 390×844 with reduced motion, name/current role, About, gallery and contact remain visible and no decorative media/animation blocks them.
3. Tab/Shift+Tab reach every link visibly, then Enter opens the correct route. Browser Back retains a useful location.
4. Toggling the preference and resizing across 1024/1025 does not leave stale hidden styles or duplicate animation instances.
5. Default-motion desktop/mobile retain the intended cinematic behavior and the already-fixed footer interactions.

**Verification / release:** `playwright-cli` evidence must record preference, scroll positions, visibility and computed state before settled screenshots. This repairs an existing requirement rather than selecting the future career layout. Roll back the scoped motion changes if default or static paths regress.

### U4. Repair focus navigation without changing pointer timing

**Goal / trace:** Make selected-work navigation and orientation work beyond pointer hover. R3, R4; F1/F2; AE3. C04/C08. Priority P2 for reproduced clipped focus; other cases are test candidates. Effort 5–9 hours. **Dependencies:** U3 static layout contract.

**Files:** `src/sections/gallery.js`, `src/sections/nav.js`, `build/inject-gallery.js`, `index.html`, `src/styles/index.css`, `docs/verification/motion-and-navigation.md`.

**Approach:** When a card link gains keyboard focus, reveal the card/title through the existing gallery-to-scroll mapping. Recompute gallery dimensions on refresh rather than retaining an initial width. Preserve `scrollToCard` and return restoration. Make a first-in-order “Skip to selected work” link visually hidden when unfocused and visible on keyboard focus; activating it reveals and focuses the selected-work heading/region. If Tab reaches an existing nav link while its parent is visually concealed, reveal that navigation for the duration of focus within it. On focus leaving, return to the scroll-determined visibility state. Use native links/buttons and visible focus. Only change lightbox resumption if an actual configured card reproduces T03.

**Input-specific boundary:** Normal-motion pointer and touch browsing keep the existing hero-progress navigation reveal and existing responsive visibility rules; no new always-visible bar/button is added. Keyboard gets the focused skip link, focus-within nav reveal and focused-card positioning above. Reduced-motion gets U3's independently visible static routes and content. Always-visible pointer/touch navigation, new labels and changed first-screen hierarchy belong only to U19 after G4 approval.

**Scenarios:** First Tab shows the skip link; Enter lands visibly at selected work. Focus within concealed nav reveals it, and focus leaving restores its normal scroll state. First through last card receive visible focus at 1440 and 1280px; Enter opens the correct destination; Back/Close restores the selected card. Resize within desktop and across 1024/1025, then repeat. Pointer/touch-only normal-motion runs show unchanged nav timing; at 320/390px, the existing touch paths remain usable without hover. Tab/Shift+Tab never enters concealed content. A 200% zoom/320 CSS-pixel reflow pass preserves name, links and controls. A lightbox-enabled fixture resumes the correct visible preview after close, without resuming hidden media.

**Verification / release:** Record focused element, card/title rectangles, viewport and actual activation, not just DOM presence. Meet WCAG 2.2 focus/keyboard/reflow expectations cited in the verification contract. Preserve August player/footer fixes. Revert the navigation change independently if restoration regresses.

### U5. Make hero loading resilient and bounded

**Goal / trace:** Keep a meaningful identity and image fallback when decorative media/fonts are slow or unavailable. R4, R5; F1. T01/T02. Priority P1, source-confirmed mechanism; savings unmeasured. Effort 4–8 hours plus any approved still creation. **Dependencies:** U6; G4 for changes to documented entrance timing.

**Files:** `index.html`, `src/main.js`, `src/components/preloader.js`, `src/sections/hero-aperture-dual.js`, affected homepage CSS, approved hero poster assets, `docs/verification/performance-baseline.md`.

**Approach:** Provide real still posters. Make critical text/navigation readiness independent of the secondary decorative video. Use U6's measured readiness milestones to bound or shorten the exit; preserve a fail-open path and return-from-project suppression. Do not swap in a 1×1 poster or claim a poster alone fixes text delay. Any new still needs a named source and permission.

**Scenarios:** Normal cold/warm load; blocked media host; delayed video; failed font; unsupported video source; reduced motion; project Back and Close return. Each must expose useful text/contact and a designed fallback. A late `loadeddata` must not replay the entrance or conceal content. A viewport resize during loading must not leave the overlay blocking interaction.

**Media evidence:** U5 owns a register entry for every new/replaced hero poster or clip under the Media accessibility contract. Randy approves rights and whether a clip conveys unique meaning; the implementer supplies and verifies required access. A meaningful clip does not become decorative merely because autoplay is muted. Missing required access defers that asset or records an explicit exception, never an accessibility pass.

**Verification / release:** Compare readable-identity time and actual request ordering against U6 conditions, with screenshots after measured state settles. U1 remains independently releasable. Roll back initialization/timing and poster references together if the hero or return path fails.

### U6. Establish the performance and task baseline

**Goal / trace:** Replace guessed speed/UX claims with repeatable evidence. R5, R10; F1/F3. T01–T03 and owner timing protocol. Priority P1 for measurement, no current pass/fail claim. Effort 3–6 hours. **Dependencies:** none.

**Files:** new `docs/verification/README.md`, `docs/verification/performance-baseline.md`, `docs/verification/owner-task-baseline.md`; reuse `.github/lighthouserc.json`, `.github/workflows/site-monitor.yml`, and `scripts/capture-visual-audit.js` without installing a new analytics product.

**Approach:** Record deployed revision, browser/version, route, viewport, cache/motion state, network/CPU profile and timestamp. Collect three cold and three warm loads for home, one video project, upNEXT, contact and résumé in representative desktop/mobile profiles. Report median and range. Separate first readable identity, first frame, LCP, transfer bytes and long tasks. Field CrUX/Search Console data is optional if accessible and sufficiently sampled; otherwise mark unavailable.

**Scenarios / verification:** The same conditions reproduce a baseline before and after U5/U7. Actual interactions provide input-delay evidence; Lighthouse TBT is not relabeled INP. Existing scores are reported with their scope. Owner task timings use synthetic content and active time excluding waiting. No real upload, deletion or form send occurs just to measure workflow.

**Exit:** Ratify the proposed budgets in the verification contract or record a justified adjustment. Store artifacts outside `public/`. A missing field sample cannot block the copy patch. No deployment needed for a measurement document.

### U7. Optimize the media work that measurements identify

**Goal / trace:** Reduce unnecessary transfer/decode while preserving useful video. R5; F1/F4. T02/T03. Priority P2 pending U6 measurements. Effort 4–10 hours, excluding encode/upload. **Dependencies:** U6; U14 before new publish operations; approved media sources.

**Files:** selected `index.html` media references, `src/sections/hero-aperture-dual.js`, `src/sections/gallery.js`, existing optimizer parameters, `docs/Video.md`, a versioned publication manifest. No wholesale animation rewrite.

**Approach:** Choose only measured bottlenecks: smaller mobile rendition, deferred secondary media, pause hidden/offscreen decorative playback, or cache policy. Preserve WebM+MP4 and matching `crossorigin`. Use versioned object keys before long cache TTLs. A HEAD `DYNAMIC` response is evidence to inspect cache configuration, not proof of all browser cache behavior. Preserve audio unless Randy authorizes removing it.

**Scenarios:** Browser requests intended rendition and MP4 fallback where needed; video remains seekable by byte range; moving offscreen or hiding the tab pauses decorative decoding; returning resumes only intended playback. Save-data policy, if implemented after support inspection, keeps readable fallback and explicit play. Failed rendition falls back without hiding content.

**Media evidence:** U7 updates classification/rights/caption-or-alternative sources in the media register for each changed asset/version. Re-encoding must preserve caption timing or trigger re-timing verification; trimming/reordering is not an implicit optimization. The implementer verifies required captions/description/alternatives in the actual player and Randy resolves rights. Missing access blocks the changed asset, not U1.

**Verification / release:** Compare actual transferred bytes, play state, traces and visual quality to U6. Check Chromium and Safari. Reject an optimization that reduces bytes but damages legibility or playback. Randy authorizes named new asset uploads/cache changes. Roll back references and cache rules; retain old objects during the rollback window.

### U8. Keep diagnostics out of published output

**Goal / trace:** Prevent known browser artifacts and unintended development files from being published. R6, R9; F3. T08. Priority P1 for confirmed public artifacts; P2 for experimental-route decisions. Effort 2–5 hours. **Dependencies:** owner approval of exact artifact retirement/moves and any route removal.

**Files:** `vite.config.js`, new `scripts/validate-public-output.mjs`, `tests/public-output.test.mjs`, `.gitignore`, specific tracked public `.playwright-cli` paths identified by T08, documentation of retained build inputs.

**Approach:** Inventory intended public routes/assets. Fail publication when diagnostics, secrets, local fixtures or known temporary directories enter output. Place future browser artifacts outside `public/`. Propose the exact existing artifact cleanup separately; a new ignore rule does not remove tracked files. Keep experiment sources, and preserve public experiment URLs unless Randy chooses retirement or redirects.

**Scenarios:** A synthetic `.playwright-cli` file in public input/output causes a path-only failure with no contents printed; valid portfolio ciphertext passes; private source/fixtures are absent. Every retained HTML input resolves. Retired paths follow the approved 404/redirect decision after deployment.

**Verification / release:** Inspect the built manifest and sample the previously served artifact URL after authorized publication. Do not claim secrets were exposed: contents were not inspected. Rollback must not intentionally republish sensitive artifacts; if the new gate fails incorrectly, fix its scope before release.

### U9. Stop password-in-URL handling and clarify gate limits

**Goal / trace:** Reduce credential leakage and make privacy promises accurate. R6, R8; F5; AE6. T04/T05. Priority P1. Effort 5–9 hours. **Dependencies:** G5 and content classification; no access to real private data needed for fixtures.

**Files:** `src/sections/portfolio-gate.js`, `scripts/encrypt-portfolio.mjs`, `tests/portfolio-gate.test.mjs`, `tests/portfolio-encryption.test.mjs`, README owner guidance.

**Approach:** Make manual password entry the default supported path. Stop generating/consuming `?p=` and `?password=` credentials, remove these parameters from the displayed URL, and show neutral guidance to enter the password. If G5 confirms password-bearing convenience links are essential, specify a fragment migration separately before implementation; do not silently choose two credential protocols. Guard development-only payload acceptance and handle unavailable session storage. Document that public ciphertext is offline-guessable and public media URLs do not become authenticated through the gate. Password/encryption acceptance changes require G10's concrete policy and fixtures; no current password-strength claim is made.

**Scenarios:** Synthetic correct/wrong password, corrupted ciphertext, unavailable storage, missing payload, production rejection of dev payload, ordinary section hashes and unrelated query parameters. First navigation in the supported flow contains no credential. Legacy query URLs receive guidance; stripping cannot undo their already-sent request. No test logs or notifications contain credentials/decrypted content.

**Verification / release:** Randy approves link-transition timing and sensitivity classification. Confidential content requires a separate server-authorization design covering media, origins/cache/revocation; it is not solved by this unit. Rollback preserves the no-query-credential policy rather than restoring a known leak.

### U10. Disable telemetry until a complete retained-event contract exists

**Goal / trace:** Stop optional data collection from requiring invented privacy or cost policy. R6, R7; T06. Priority P1. Effort 2–4 hours for disabled mode and policy inventory; enabled-mode effort must be estimated after G6. **Dependencies:** disabled mode is ready to specify now; any retained-event implementation and activation require completed G6 and operator configuration evidence.

**Files:** `worker/shared/utils.js`, `worker/homepage-visit/src/index.js`, `worker/portfolio-unlock/src/index.js`, current browser telemetry callers, relevant wrangler configs, `tests/worker-telemetry.test.mjs`, `worker/README.md`, new `worker/telemetry-policy.md`.

**Disabled-mode contract:** Browser builds do not dispatch homepage-visit or unlock-notice events. Both Worker handlers default to disabled when their enable flag is absent or false. A disabled POST returns 204 without reading/parsing its body, accessing D1/KV/limiter bindings, scheduling work, or sending notifications. OPTIONS retains only the necessary CORS preflight response; other methods return 405. Do not log request payload, IP, referrer or credentials. The gate's decrypt/storage flow and every public page remain functional. This prevents application storage/notification work; it does not claim zero platform ingress cost.

The proposed flags are `VITE_TELEMETRY_ENABLED` for browser builds and `TELEMETRY_ENABLED` for each Worker. Only the exact string `true` is an enable request. Before G6 is completed and its enabled implementation exists, a `true` value must fail deployment validation; it cannot reactivate the old retained-event path. The prepared default configuration sets both false.

**Enabled-mode boundary:** G6 is a hard preimplementation dependency for retained events, including parsing/limits/expiry and notification behavior. Only an approved per-endpoint policy can enable the relevant flag. Treat unlock notices as unverified client assertions. Preserve parameterized SQL and secret isolation. No test or release may describe eventual local rate limiting as a global budget guarantee.

**Scenarios:** With enable flags absent/false and all bindings missing, valid, malformed, null, oversized or repeated POST fixtures return 204 and make zero body-read/storage/notification calls. Browser fixtures make zero event requests while normal navigation and synthetic unlock still work. OPTIONS/method behavior matches the disabled contract. Enabled-mode tests are blocked until G6 supplies exact size/rate/dedup/expiry expectations for visit rows, unlock records and dedup entries separately.

**Verification / release:** Operator verifies client/server flags and bindings separately from source tests; Randy authorizes the exact worker deployment/activation. Disabling is the safe fallback if the policy, binding or mechanism is unavailable. U16/U23 may validate/deploy disabled mode without enabling events. Rollback keeps telemetry disabled while repaired; never automatically restore unbounded writes or delete historical rows.

### U11. Add response headers at the real host

**Goal / trace:** Improve browser defense in depth on the current Cloudflare/GitHub Pages topology. R6, R9; T07. Priority P2, observed on sampled responses. Effort 3–7 hours plus account access. **Dependencies:** G7; a verified resource-origin inventory.

**Files:** `docs/deployment/README.md`, proposed/exported Cloudflare response-header rule configuration, `docs/verification/headers.md`; repository code only if CSP inventory requires eliminating a specific unsafe dependency.

**Approach:** Define `nosniff`, a referrer policy and appropriate framing policy first. Inventory Adobe/other fonts, Formspree, media, embeds, inline scripts/styles and worker requests before report-only CSP. Enforce CSP only after affected routes pass. HSTS includeSubDomains/preload requires explicit hostname inventory; do not assume it. Avoid an ineffective Pages `_headers` file or an origin migration dependency.

**Scenarios / verification:** Compare headers on home, project, résumé, contact, gate shell, assets, 404s, apex/www and worker responses. Exercise fonts, video, third-party embeds, initialization and a locally stubbed form response under the candidate policy. Report-only violations are classified before enforcement, with no collection endpoint that exposes sensitive URLs by default.

**Release / rollback:** Operator prepares exact edge-rule diff and prior configuration; Randy authorizes activation. Revert the rule if legitimate content is blocked. A missing account capability defers this unit and does not change hosting automatically.

### U12. Validate the existing public content contract

**Goal / trace:** Catch content errors before they become broken pages. R7, R8, R11; F3; AE4. O01/O02, T11. Priority P1 for publishing reliability. Effort 5–9 hours. **Dependencies:** none.

**Files:** new `scripts/validate-content.mjs`, a small reusable validator in `build/`, `tests/content-validation.test.mjs`, `tests/gallery-generation.test.mjs`, `build/inject-gallery.js`, `public/data/Projects.json`, `package.json`, `docs/content/README.md`.

**Approach:** Implement the Bounded public content contract and Field and metadata ownership contract verbatim at their rule level. Expose separate scaffold/build modes with the specified destination-existence difference; validation never writes/strips data. Escape every rendered attribute after normalization rather than rejecting ordinary quote/Unicode text. Errors identify project ID and field without dumping private input. Preserve valid year ranges, nullable legacy fields, free-text roles/platforms and deterministic order ties.

**Scenarios:** Current data passes or yields individually adjudicated real errors. Synthetic malformed shape, duplicate ID/slug, missing detail route, nonexistent image, invalid order, unsafe URL and quote/Unicode text produce the contract's precise outcomes. Preserve `2022–2023`, multi-person/Unicode names, null legacy URLs and a text-only archive record. Scaffold mode accepts its declared missing aliased output; strict build rejects that same missing route. Run the shared end-to-end image-only/metadata-drift fixture in the contract. No validator performs uploads or fetches private material. URL health checks are optional release checks, not mandatory network dependencies.

**Verification / release:** Build and scaffold paths use the same contract. Tests prove failure before a publish artifact is approved. This is a modest shared validation seam, not a schema-driven page factory or CMS. Revert validator integration independently if it rejects legitimate historical data until that rule is corrected.

### U13. Make scaffolds canonical and collision-safe

**Goal / trace:** Create the expected page without overwriting owner work. R8, R11; F3/F5; AE4. O02/O03/O06. Priority P2. Effort 4–7 hours. **Dependencies:** U12.

**Files:** `scripts/scaffold-project.mjs`, `scripts/scaffold-portfolio.mjs`, `scripts/encrypt-portfolio.mjs`, `tests/scaffolds.test.mjs`, `tests/portfolio-encryption.test.mjs`, owner guide; existing case-study style/entry files only if the specified image-only template needs a scoped adjustment.

**Approach:** Use U12 scaffold mode and the exact image-only/video destination rules in the content contract; no implicit JSON edits. Check every planned output before writing any file, including existing local portfolio data and `.env.example` changes. Support a non-writing output preview and refuse collisions. Stage multi-file outputs before promotion; preserve source and last-good ciphertext if finalization fails. The image-only state uses the existing editorial image-hero pattern with no dead player controls. Video scaffolds must support the approved caption/alternative assets in the media-accessibility register. Preserve customized existing pages; regeneration is not the default. Private-shaped validation uses synthetic examples, and password-policy acceptance changes wait for G10.

**Scenarios:** Plain and aliased IDs create correct paths; existing page or private source causes zero writes; unsafe slug fails; no-video project gets a supported useful page; invalid payload fails before ciphertext output; second run is safe. Generated player includes native seeking and existing responsive control structure. Inject a second-write/finalization failure: no apparently complete scaffold or truncated replacement ciphertext remains, and the source/last-good output are intact.

**Media evidence:** A video scaffold consumes an approved media-register entry and exposes the required synchronized captions through an operable caption control or verified provider player. Image-only scaffolds use the image alternative rule and omit all player controls. U13's fixture must include one narrated captioned clip, one meaningful silent-video alternative and the static image-only case; a summary alone cannot satisfy the narrated fixture.

**Verification / release:** Run in a temporary directory using fixture data only. Review generated HTML and its build resolution. No real portfolio/password is required. Revert script changes if current legitimate creation paths break; never delete a collided owner file to make a test pass.

### U14. Make media preparation non-destructive and publish-aware

**Goal / trace:** Prevent unexpected upload, stale replacement output and source loss. R5, R8, R9; F4/F6; AE5. O04/O05, T10. Priority P1. Effort 6–10 hours. **Dependencies:** none; U12 may consume its manifest later.

**Files:** `justfile`, `scripts/optimize-videos.sh`, `scripts/optimize-portfolio-images.mjs`, a small publish wrapper if needed, `tests/media-workflow.test.mjs`, `docs/Video.md`, owner guide.

**Approach:** Preserve original masters by default, preferably outside `public/`. Make dry-run cover the complete prepare/publish workflow. Preflight required commands, input, both outputs and destination keys before external writes. Detect source replacement by a documented freshness/content fingerprint contract; write new derivatives to temporary files and promote only after both validate. Publish uses reviewed output paths, not independently reconstructed ambiguous names. The manifest records per-object intended key/fingerprint, attempted/verified state and ambiguous results. Report partial remote success and a verification-first safe resume action if one upload fails or times out. Deletion is a separately named, explicitly authorized cleanup; no automatic production cleanup.

**Scenarios:** First encode, exact rerun, changed source under same basename, stale/empty derivative, one conversion failure, either output missing, spaces/Unicode filename, dry-run with existing outputs, and second upload failure/timeout. Stubbed upload commands prove zero calls in dry-run or failed preflight. All failures retain originals and known-good derivatives. Successful replacement changes the output fingerprint. Partial/ambiguous upload does not update content references or remove the previous version; retry checks the manifest and remote state before repeating a write.

**Media evidence:** The preparation manifest links to the media-accessibility register entry and preserves required caption/alternative sidecars with versioned outputs. U14 validates that declared files exist; it does not certify their semantic quality. The implementing media unit owns rendered synchronization/alternative verification and Randy owns rights. A missing required sidecar prevents marking that asset publish-ready.

**Verification / release:** Fixtures use temp files and stubbed ImageMagick/ffmpeg/uploader commands as appropriate, plus one real synthetic encode for integration once implemented. No real media upload is a test prerequisite. Owner approves any later named output upload. Roll back wrapper changes independently; never recover by deleting source masters.

### U15. Give Randy one complete publishing guide

**Goal / trace:** Make common content work discoverable and measurable. R8, R9, R11; F3–F6. O01–O09. Priority P2. Effort 3–6 hours plus Randy's timed exercise. **Dependencies:** U12–U14.

**Files:** `docs/content/README.md`, `README.md`, `AGENTS.md` project-specific content instructions, `docs/Video.md`, `docs/verification/owner-task-baseline.md`. Do not edit generated global rules.

**Approach:** Document which source owns each field and where generated versus editorial content lives. Cover current-role update, add/correct/reorder/unfeature project, add a no-video case, replace media, update/encrypt a collection, preview, publish and recover. Show exact existing/revised Just entrypoints with prerequisites, expected outputs, error meanings and safe retries. Explain local-only plaintext/masters and secure local backup. State when a changed portfolio is cached in session storage and how to test freshness without exposing content.

**Scenarios / verification:** Randy and an agent unfamiliar with the changes each perform the owner task matrix in the verification contract using synthetic data. Record active time, errors and undocumented help. Reorder/unfeature requires no hand-edit to gallery HTML. A partial failure has a documented repair path that preserves the source. Correcting shared identity requires one owning source after U18. The guide must explain the current deployment topology accurately.

**Exit / rollback:** Meet or explicitly revise task targets with evidence. Revisit an editor/CMS only after repeated measured friction; do not build one because a guide exists. No publication required for documentation review.

### U16. Put maintained code behind useful CI checks

**Goal / trace:** Catch meaningful regressions in the code that publishes and serves content. R7, R9; T09, O07. Priority P1 before substantial tool/worker changes, not a prerequisite to U1. Effort 4–8 hours. **Dependencies:** U12–U14 introduce their focused tests; worker/gate tests join when implemented.

**Files:** `package.json`, `package-lock.json` only if required, `eslint.config.js`, `.github/workflows/ci.yml`, `.github/workflows/deploy.yml`, shared runtime declaration such as `.nvmrc`, `tests/`, contribution docs.

**Approach:** Choose a currently supported patched LTS compatible with installed Vite after checking official release requirements. Make development/CI/deploy read the same declaration. Extend lint to maintained build/scripts/workers using appropriate globals; promote undefined-name errors after addressing real existing findings. Add pull-request checks and require the actual deploy candidate to pass the same validations. Use Node's built-in test runner for pure/fixture code where sufficient; preserve `playwright-cli` for browser work. Fresh dependency advisory review occurs here; no current vulnerability count is asserted.

**Scenarios:** Valid public-content change passes; invalid project route and deliberate Worker parse fixture fail; undefined maintained-code reference fails; all retained routes build on the chosen runtime. Deploy cannot proceed using checks for a different revision. Source-only formatting noise and vendored skill scripts are outside the lint expansion.

**Verification / release:** Inspect one passing and one intentionally failing fixture run, then remove the intentional fault. CI status is tied to the exact candidate revision. Do not bypass hooks or introduce unreviewed major dependencies. Roll back runtime/CI changes together if compatibility fails; no production deployment is required to prove fixture checks.

### U17. Decide the career strategy with real content

**Goal / trace:** Choose the site's purpose before redesigning its structure. R2, R3, R11; F1/F2. C05/C10/C11. Priority P1 strategic, owner decision required. Effort 4–7 editorial/design hours plus decision time. **Dependencies:** G1/G8 conversation; research and U2's available approved facts.

**Files:** new `docs/strategy/2026-09-05-career-website-brief.md`, proposed `DESIGN.md` delta in that brief. Create `STRATEGY.md` only after Randy has actually approved its core choices; do not turn this proposal into an invented strategy source.

**Approach:** Evaluate alternatives using the same existing content. Record primary/secondary audience, desired next action, excluded claims/services, useful legacy proof, chosen current-work anchor, evidence gaps and maintenance capacity. Prepare two low-fidelity static first-screen/section-order proposals: current craft portfolio with clearer role, and recommended leadership overview. Include motion-off states. Compare clarity and available evidence, not decorative polish. Choose a minimal launch set of real content; a role-only Every anchor is valid.

**Acceptance:** Randy selects a direction and CTA intent. The brief identifies one sentence of positioning, a page/section map, 4–6 candidate works with selection rationale, one case-study pilot, and specific DESIGN changes requiring G4. The proposed five-person review evaluates a structural redesign, not the factual patch. If reviewers or approved proof are unavailable, record that limitation and choose U1 plus the existing portfolio as a valid near-term endpoint; defer U19–U22 or have Randy explicitly approve a different bounded evaluation before a redesign release. Do not report the unrun comprehension check as passed.

**Release / rollback:** This unit produces a decision artifact, not a public launch. Reopening strategy changes only dependent units; it does not invalidate completed factual/tool repairs.

### U18. Centralize shared identity and metadata at build time

**Goal / trace:** Make one approved current-role edit propagate safely. R1, R7, R8, R11; F3. C07, O01, T11. Priority P2. Effort 5–8 hours. **Dependencies:** U1, U12.

**Files:** new `public/data/Profile.json` containing only public display fields, small `build/inject-profile.js`, `build/content-regions.json`, `vite.config.js`, enumerated identity/project templates, `scripts/scaffold-project.mjs`, `tests/profile-metadata.test.mjs`, owner guide.

**Approach:** Adopt the exact Profile fields, route/region inventory, marker-failure rules and ownership/override map in the content contract. Review existing metadata differences before adoption; encode only approved deliberate overrides in `metaTitle`/`metaDescription`. Render escaped HTML and metadata at build time; critical identity never depends on a client fetch. Existing editorial prose/curated credits stay byte-identical. Preserve `noindex` on gated shells and choose one approved share image. Decide the legacy Wyatt canonical relationship without deleting routes. Change README to a stable site-purpose description so it does not become a second manually maintained current-role source.

**Scenarios:** One profile edit updates every manifest-listed field and both glitch strings; special characters remain safe; absent optional start date renders `Current`. The contract's image-only/metadata-drift fixture proves source-driven metadata replacement, explicit override behavior and byte-identical custom prose/credits. Missing/duplicate/malformed/overlapping markers fail before output. Gated pages stay excluded from public sitemap/social indexing. Route queries/hashes do not corrupt canonical URLs. All metadata exists in built HTML without script execution.

**Verification / release:** Compare all contracted fields against the profile source and inspect a representative share preview. Search engines may rewrite titles/snippets; verify emitted metadata, not ranking. Keep editorial case-study bodies intact. Roll back injector and template markers together if generation fails.

### U19. Build the approved homepage hierarchy

**Goal / trace:** Make current identity and relevant work clear without losing the site's character. R2–R5, R11; F1. C05/C08/C09. Priority P2, strategic proposal. Effort 8–14 hours after approved design/content. **Dependencies:** U17, U18, G4; U3/U4 contracts remain mandatory.

**Files:** `index.html`, `src/sections/hero-aperture-dual.js`, `src/sections/nav.js`, relevant gallery/header modules, `src/styles/index.css`, `src/styles/hero-aperture-dual.css`, `DESIGN.md`, `docs/verification/homepage-hierarchy.md`.

**Approach:** Implement the approved order and labels with current-role text and useful Work/About/Contact paths available early. Make About independently readable rather than relying on one progress point. Selected-work count follows approved content, not old quotas. Use existing grid/type/colors and all-left-aligned text. Resolve the documented current centered CTA/case-study intro conflicts in the approved touched styles. Add logical headings and landmarks. Do not add a new page merely to fill navigation.

**Scenarios:** Ten-second role comprehension; 60-second evidence/contribution discovery; contact within two actions. Desktop/mobile/touch, keyboard, reduced motion, delayed fonts/media, direct anchor arrival and Back/Close all work. No duplicate headings from visual clone layers are exposed to assistive technology. Dynamic scroll positions refresh after layout changes.

**Verification / release:** Compare against the approved static compositions and DESIGN delta, after animation settles. Record accepted visual changes and accessibility/performance results. Keep prior public URLs. Revert the homepage unit separately if the new hierarchy fails the agreed tasks; no legacy content deletion is needed.

### U20. Give the archive a clear, accessible browsing contract

**Goal / trace:** Preserve depth while reducing an undifferentiated 38-row first view. R3, R4; F2. C10 and current archive source. Priority P2 proposal. Effort 5–8 hours. **Dependencies:** U17 selected/archival distinction, U12.

**Files:** `src/sections/credits.js`, `src/styles/index.css`, `index.html`, `public/data/Projects.json` only if a curated flag/order is approved, `tests/archive-selection.test.mjs`, `docs/verification/archive.md`.

**Approach:** Implement a visible archive heading, initial curated slice and explicit “View all 38 credits”/collapse control using actual counts. Initial count of 8 is provisional until U17. Preserve all records and native accordion semantics. Add a real detail-page link for records with validated destinations; upNEXT promotion waits for U2's claims approval **and G3's approval of the existing public assets being promoted**, but does not require the richer U21 story. A public route alone is not rights evidence. Do not manufacture links for records without pages. A filter/search UI is deferred until observed tasks need it.

**Scenarios:** Counts and initial order are deterministic; expand reveals all records; collapse does not strand focus in hidden content; an opened row outside the initial slice is closed or retained visibly according to the documented choice. Direct project links work and Back is useful. Empty/small fixture archives show no redundant toggle. Reduced motion changes state instantly; normal motion refreshes ScrollTrigger after height changes. Screen readers receive clear expanded state and associated panel labels.

**Verification / release:** Automated tests cover selection/count logic; browser tests cover focus, height and actual upNEXT access. A title correction should not alter stable IDs/routes. Roll back interaction code/data flags without losing archive records.

### U21. Publish one contribution-led contemporary case study

**Goal / trace:** Demonstrate current/recent work through attributable decisions and evidence. R1–R3, R11; F1. C02/C10. Priority P2, content-gated. Effort 6–12 editorial/build hours per pilot, excluding new assets. **Dependencies:** U2, U13, U17, G3.

**Files:** first pilot `projects/upnext-news/index.html` and its public record; a new `projects/every-video/index.html` only if Randy approves that slug and supplies a publishable Every case; relevant project styles only for a new approved pattern; `docs/content/case-study-briefs.md` with public-safe draft/approval state.

**Approach:** Complete one upNEXT brief using the specified context/mandate/decisions/artifacts/outcome/credits model. Remove or qualify unsupported authorship/metrics only through the approved claims ledger. Every begins as an honest role/public-link anchor; a case study is conditional on real approved material. The existing `/portfolio/every/` is a separate gated targeted portfolio and must not be decrypted, relabeled, copied or treated as rights evidence. Retain premium nonfiction examples as context rather than implying they were Every work.

**Scenarios / verification:** A 60-second scan reveals project, Randy's role and at least one evidenced decision. Each new/materially changed asset has a complete media-register entry and passes its content-type-specific access checks, including synchronized captions for meaningful-audio clips. Randy approves rights/attribution under G3; the implementer verifies rendered access. Missing access defers that asset or records an explicit owner-accepted exception, never a pass. No metric lacks period/baseline/attribution. The page works without video and with reduced motion. Every card exists only when its public destination is complete; no “coming soon” false link. Review mobile/keyboard/share metadata and incoming archive/gallery links.

**Release / rollback:** Randy approves factual copy, assets, attribution and public destination before publish. A case may use qualitative outcomes. Revert the case/feature record if approval or media fails; keep existing upNEXT URL and archival credit valid.

### U22. Align contact, resume and supporting routes

**Goal / trace:** Make the next action coherent with the chosen career direction while retaining native form submission. R2–R4, R11; F1. C07/C08/C11. Priority P2. Effort 6–9 hours including the bounded pending/return repair below; no AJAX integration is included. **Dependencies:** U17, U19, approved G2 chronology where changed.

**Files:** `contact.html`, `src/main-contact.js`, `resume.html`, `src/main-resume.js`, relevant utility styles, project footer links, homepage nav/footer, `docs/verification/contact-and-resume.md`.

**Approach:** Use an approved neutral CTA and one intentional contact destination across public work pages. Preserve the current native same-tab POST to Formspree and browser validation; do not intercept the first valid submit for fetch/AJAX. Formspree owns the success/error/CAPTCHA navigation. Default success is the provider thank-you page; a custom return/thank-you URL is not assumed and requires verified account capability/configuration before a separate change. Preserve direct email and a copyable address. Give résumé a real top-level heading and readable print structure. Personal routes remain available; newsletter prominence follows G8. Utility pages retain shared tokens/global left alignment without expanded DESIGN governance.

**Native submission state contract:**

| State / trigger | Local behavior | Outcome / recovery |
|---|---|---|
| Editing; invalid required input | Browser validation prevents navigation; submit stays enabled | Focus/error behavior follows native validity; no request |
| First valid submit | Allow native POST; disable submit, set busy state and announce “Sending”; preserve field values | Additional submit events while pending are canceled; never clear fields before navigation |
| Provider navigation succeeds/rejects/challenges | Original page is left; do not claim in-page success/error handling | Provider owns outcome UI. Submission acceptance is not proof of mailbox delivery |
| Back/return, including bfcache `pageshow` | Restore enabled button, label, busy/status state; do not change existing field values | URL prefills apply only to empty fields on initialization; browser-restored edits win |
| Navigation canceled or network response lost | Delivery is unknown; no automatic resend or automatic success claim | If original page remains pending, a non-submitting “Return to editing” action clears UI state only and warns that the prior message may already have been sent |
| Explicit retry | User reviews/edits, then explicitly submits again | Explain possible duplicate delivery after ambiguity; no background retry |

Field retention is best effort from the current DOM/browser history. Do not promise preservation after reload, tab closure or eviction, and do not add PII draft storage. Cross-origin provider rejection cannot be inspected by the original native page. Retain the current form field/provider identifiers unless separately verified; no unsupported `_next` redirect parameter is introduced. These boundaries follow [Formspree native form guidance](https://help.formspree.io/articles/building-your-form/building-an-html-form), [thank-you redirect settings](https://help.formspree.io/articles/form-and-project-settings/thank-you-redirect/), and [pageshow behavior](https://developer.mozilla.org/en-US/docs/Web/API/Window/pageshow_event), checked 2026-09-05.

**Scenarios:** Mock/intercept all POSTs: native invalid field causes zero requests; valid submit navigates once; duplicate pending submit is canceled; controlled provider success/error/challenge navigates away; Back/pageshow resets the button while preserving edited fields; an ambiguous failed/canceled navigation never resends and “Return to editing” performs zero network action. Reload/tab-close retention is recorded as unsupported. Résumé screen/print has no clipped roles/contact details; all contact links reach the approved route. No fixture sends real mail.

**Verification / release:** Verify native browser behavior against controlled intercepted navigation, not fictitious AJAX response states. Real dashboard settings, acceptance and mailbox delivery remain unverified until Randy authorizes a controlled live submission. No test changes Formspree settings. Revert the pending/return enhancement independently if needed; retain native/direct-email paths and never recover by automatic resend.

### U23. Make releases, rollback and documentation trustworthy

**Goal / trace:** Publish only a verified scope and leave a recoverable system. R9, R10; F3/F6; AE7. O08/O09, T08/T09. Priority P1 as a release contract; tooling changes estimated 4–8 hours. **Dependencies:** only units included in a particular release.

**Files:** `justfile`, `.github/workflows/deploy.yml`, `scripts/capture-visual-audit.js`, relevant monitor config, `docs/deployment/README.md`, `docs/verification/README.md`, `docs/OPEN-WORK.md` and explicit pointers in superseded plans only after approval.

**Approach:** Preserve dev as integration source and stop treating direct worktree→gh-pages shipping plus forced branch cleanup as the default. Separate cleanup from deployment. Create a manifest of candidate revision, affected routes/assets, passed checks, prior revision and rollback steps. Make the visual audit base/route-aware with readiness failures surfaced. Reuse monitoring for meaningful regression alerts; reconcile daily schedule/“Weekly” naming and notification purpose before changing behavior. Historical deletion/force-push text never becomes current authorization.

**Scenarios:** Throwaway repository/fake remote exercises successful release, merge failure, push failure, repeat attempt and rollback; no branch/source cleanup is automatic. Browser audit times out visibly when readiness never occurs. Deployed smoke results correspond to the candidate revision and changed routes. Monitoring failure points to a reproducible check, not a vague score.

**Release / rollback:** Apply the verification contract below to every release, including the small U1 patch. Randy authorizes the concrete production action after the diff/build/evidence is ready. Restore the prior artifact/revision through an ordinary revert/redeploy path; retain media versions until verification and rollback window finish. Record residual gaps explicitly. Do not hold a content-only patch for unrelated hardening work.

### U24. Provide a persistent decorative-motion control

**Goal / trace:** Let visitors pause automatic decorative movement without changing OS settings. R4; F1. C06 and WAI Pause, Stop, Hide. Priority P2. Effort 4–7 hours. **Dependencies:** U3; approve control placement/state wording under G4.

**Files:** `index.html`, homepage motion modules including hero/marquee, relevant CSS, `src/styles/project.css` only if the shared control scope includes project ticker, `DESIGN.md`, `docs/verification/motion-and-navigation.md`.

**Approach:** Inventory automatic movement first. Define the control's stated scope—homepage decorative video and looping marquees—and use a native, labeled pause/resume button. Keep user-initiated project playback independent. Persist the chosen paused state for the page/session so scroll, focus and media readiness cannot silently restart it. Reduced motion starts static. Avoid hiding meaningful text to stop motion.

**Scenarios:** Keyboard/touch activate pause; all in-scope loops stop; moving focus, scrolling away/back, hiding/showing tab and late video readiness do not restart them. Resume restores only intended visible motion. Accessible name/state reflects the action. Failed storage falls back to page-memory state. Contrast is checked across light/dark frames; control remains visible at narrow widths and zoom.

**Verification / release:** Observe video time and animated transforms at multiple timepoints before/after the action. OS preference alone is not proof of a persistent control. Record any out-of-scope loop needing its own later control. Roll back the UI only with a static safe fallback if the motion-control contract fails.

---

## Verification Contract

### What was verified during planning

Read current source and relevant histories/solutions; inventoried 38 public project records and four featured records; inspected public home desktop/mobile states, normal keyboard gallery focus, reduced-motion wheel behavior, upNEXT images/intro, résumé/contact markup, and one locked portfolio shell. Passive HEAD observations checked selected host/media/artifact responses. Browser evidence B01–B08 and source findings C01–C11/T01–T11/O01–O09 are in the annexes.

No local build/lint/tests, actual form delivery, worker writes, real private unlock, physical-device test, Safari/Firefox pass, full accessibility audit, measured field speed, or current advisory audit occurred. The browser used Chromium viewport emulation. Source correspondence does not prove production was exactly `e915dbc`. The plan makes no whole-site conformance or security certification claim.

### Required checks during implementation

| Check | Applicability and exact proof | Owner |
|---|---|---|
| Existing `npm run lint` and `npm run build` | Every code/content release; capture actual results, not historical results. U16 broadens the lint boundary. | Implementer |
| Proposed `npm run test:unit` using Node's test runner | U12–U16/U18/U20 and worker/gate behavior units; run named synthetic fixtures under `tests/`. No test runner exists currently; U16 wires it. | Implementer |
| Public-output validation | Retained HTML pages, expected encrypted artifacts and referenced assets present; diagnostics/private sources/fixtures absent. U8 adds the check. | Implementer |
| `playwright-cli` interactions | Every changed UI path, with actual keyboard/pointer activation and recorded state. No MCP Playwright or `npx playwright` substitute. | Implementer |
| Browser support | Chromium desktop plus Safari/WebKit and Firefox on changed core interactions; physical iPhone/touch Safari for media/layout before a major visual release. If unavailable, record a release decision, not a fictional pass. | Implementer + Randy for device access |
| Public post-deploy smoke | Changed route/content, primary nav, representative project media, contact path, gate shell, metadata and previous artifact URL where relevant. Use the exact published revision. | Implementer after authorized publish |
| Source-to-live difference | Name local/candidate revision and deployed artifact; distinguish live-only issues from code changes. | Implementer |
| External action review | Concrete upload keys, worker/header rule diff, deployment revision or controlled form test ready before approval. No real emails/notifications from test fixtures. | Randy authorizes; implementer executes |

Browser evidence must wait on actual readiness: fonts state, overlay absence, expected created DOM, and opacity/transform stability at multiple timepoints. A fixed sleep alone is insufficient. Record failures to reach readiness instead of accepting a screenshot. Compare against approved reference content/design, not the implementer's expectation. Keep temporary captures outside public and remove only those created for the test unless Randy asks to retain them.

### Route and state matrix

| Route family | Minimum states when affected |
|---|---|
| `/` | Fresh load, return from project, slow/failed fonts or decorative media, normal/reduced motion, keyboard through last card, archive expand/collapse, pause/resume, contact/footer reveal |
| Four video projects | `wyatt-earp`, `sitting-bull`, `pope`, `men-who-built-america`; metadata-first race, native seek with arrows/Home/End, sound, credits/back, narrow/landscape layout, failed source, return to gallery |
| `/projects/upnext-news/` | Scrolled image loading and readable body, contribution/credits, left alignment, reduced motion, next/contact/back paths, approved metadata |
| `/resume.html` | Heading/landmarks, Every Current row, historic dates unchanged until approved, 200% text, screen and print |
| `/contact.html` | Native validation, single native POST with mocked provider navigation, duplicate prevention, Back/pageshow reset, best-effort field retention, ambiguous navigation with no automatic resend, explicit retry/direct email |
| Gated shells | Locked public shell/noindex only for general release; synthetic production fixture for wrong password/ciphertext/storage/dev-payload tests; never use confidential data in shared diagnostics |
| Other retained build routes | Build/output/link smoke for `aiplaylists.html`, `medialog.html`, `case-study-wyatt.html`, sandbox/experiments and any new pages; detailed interactions only when changed |

Use 390×844, 768×1024, 1024×768, 1025×768 and 1440×900 for layout breakpoints. Include 320 CSS pixels/reflow and 812×375 landscape on affected controls. Test the same route at normal and reduced motion set before navigation; preference change during the session is separate. WCAG 2.2 criteria guide keyboard, visible/unobscured focus, reflow, labels/states and target size; no conformance claim is inferred from Lighthouse scores. [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [WAI Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html), [WAI Pause, Stop, Hide](https://www.w3.org/WAI/WCAG21/Understanding/pause-stop-hide.html).

### Media accessibility contract

The changed-media target is the relevant WCAG 2.2 AA criteria below; it is not a whole-site conformance claim. A summary or transcript does **not** replace synchronized captions for ordinary audiovisual material with meaningful audio.

| Asset classification | Required access / distinct checks | Evidence that must be recorded |
|---|---|---|
| Prerecorded audiovisual clip with meaningful speech/sound | Synchronized captions convey speech, speaker identity where needed and meaningful sounds. Caption control/player is keyboard operable. Evaluate audio description separately below | Caption source/language/version, rights, actual synchronization and control check |
| Prerecorded meaningful video-only/silent sequence | Equivalent time-based text alternative describing the meaningful visual sequence, or an audio track conveying equivalent information under SC 1.2.1 | Alternative location/source and a content-equivalence review; a vague summary is insufficient |
| Prerecorded audio-only content, if introduced | Equivalent text alternative under SC 1.2.1 | Transcript/alternative source and completeness review |
| Video explicitly offered only as an alternative to existing text | The narrow SC 1.2.2 exception applies only when clearly labeled as a media alternative and it adds no information beyond that text; otherwise captions remain required | Link to the complete original text, visible labeling and documented no-additional-information review |
| Purely decorative loop/montage | May omit informational captions/alternative only when removing it loses no unique meaning; still meet motion/pause and fallback rules | Stated decorative rationale, confirmation the text/content independently carries the meaning, and appropriate assistive-technology treatment |
| New/changed still image or poster | Meaningful images need an appropriate text alternative; truly decorative images use decorative treatment | Alt text or decorative rationale plus rights/source |

**Audio description is a separate evaluation:** For meaningful prerecorded audiovisual video, assess SC 1.2.5 at AA. When important visual information is not already conveyed by the original audio, provide audio description; captions or an unrelated transcript do not satisfy this need. Record whether the original audio already conveys the necessary visual information and the evaluator's basis. Do not treat the captions text-alternative exception as an automatic exemption from this separate analysis. See [W3C prerecorded captions](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html), [audio-only/video-only alternatives](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-and-video-only-prerecorded.html), and [prerecorded audio description](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-prerecorded.html), checked 2026-09-05.

U5/U7/U13/U14/U21 own the asset records they introduce or materially change in `docs/content/media-accessibility-register.md`. Each entry identifies public asset/version, classification/rationale, caption/alternative/audio-description source or evaluated exemption, rights approver, implementation owner, verification evidence and release disposition. Randy approves rights and factual classification; the implementer wires and tests access in the actual player. Missing required access defers the asset or requires a named owner-accepted release exception with a remediation owner/date; it never counts as an accessibility pass. Existing-media backlog does not block U1 or a control-only repair that adds no media. An image-only or role-only page is a valid fallback while an asset is deferred.

### Performance budgets: standards, proposals and measurements

| Metric | Current evidence | Proposed acceptance |
|---|---|---|
| Field LCP / INP / CLS | Not measured; traffic sufficiency unknown | p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 separately for mobile/desktop when field data exists |
| Readable name/current role and usable primary route | Mobile subtitle hidden at ~3.2s and visible by ~6.2s in one qualitative observation; not a benchmark | ≤2.5s on the ratified mobile lab profile after U5; no artificial hold over 300ms once critical text is ready, subject to G4 |
| Hero media cost | Two HEAD object lengths total 8,394,690 bytes; not browser transfer totals | Establish actual transfer/request/decode budget in U6; select a smaller rendition only with visual and playback proof |
| Initial JavaScript and non-video transfer | Unmeasured for this revision | No unapproved >10% regression relative to same-condition median; investigate by resource rather than a score alone |
| Decorative video lifecycle | Both hero media sources present; normal offscreen pause not established | No decorative autoplay fetch in reduced motion after its repair; offscreen/hidden decorative playback pauses within 1s after U7 |
| Interaction visibility | Last normal-motion keyboard card clipped; later reduced-motion cards omitted from wheel browse path | Every focused link/title visible and activatable; all static cards appear by vertical scrolling |

The field thresholds come from [Google's Web Vitals guidance](https://web.dev/articles/vitals). Other numbers are site-specific proposed budgets, ratified after U6. They are not current results or promised percentage improvements. Do not block U1 on missing field samples. Lab mobile profile starts with 390×844, 4× CPU slowdown and a documented slow-4G profile; record tool/version and actual parameters so repetitions match. Desktop baseline uses 1440×900 with its recorded network/CPU settings. Report three cold/three warm medians and ranges per selected route, not a cherry-picked score. Use interaction measurements rather than relabeling Lighthouse TBT as INP.

### Owner task acceptance

Start with approved copy and prepared fixture media where specified. Finish when a valid preview and reviewable diff exist. Measure active operator time separately from encode/upload/build/CI waits. A zero-surprise condition applies to every task: no unexpected deletion, upload, external send or overwrite.

| Task | Proposed active-time target | Success evidence |
|---|---|---|
| Change current role/bio | ≤10 minutes | All contracted current-identity fields agree; no historical credit overwritten |
| Reorder/unfeature work | ≤5 minutes | Data-only change; correct desktop/mobile order/count; old URL preserved |
| Add public project with prepared assets | ≤20 minutes | Validated canonical route, useful no-video support, preview and metadata; no undocumented step |
| Prepare and stage media references | ≤15 minutes | Current derivatives and manifest; sources retained; upload still explicit |
| Update synthetic gated collection | ≤15 minutes | Valid encrypted fixture; last-good output retained on failure; no tracked plaintext/password |
| Rehearse release recovery | ≤15 minutes | Previous revision restored in a fixture/rehearsal; no force push or automatic cleanup |

Run each with Randy and a fresh agent using the guide. One failure becomes a specific friction fix. Two unsuccessful rounds after U12–U15 trigger a bounded editor/CMS comparison against the existing workflow; they do not automatically authorize a new product or subscription.

### Bounded public content contract

U12 implements this contract; U13 and U18 consume it. Existing data was inventoried read-only: 38 records, with ten valid image-free historical credits. Validation never rewrites records or strips unknown fields. Draft/scaffold validation and strict publish validation are distinct modes as defined below.

| Field(s) on a project | Required/type and accepted values | Consumer / validation rule |
|---|---|---|
| `id` | Required nonempty lowercase ASCII letters/digits separated by single hyphens | Unique stable ID; reject slashes, dot segments, whitespace and traversal |
| `title`, `platform`, `role`, `description` | Required nonempty strings | Preserve Unicode and punctuation; platform/role are not enums. Values such as `I.D.`, `A&E`, `social`, slash-combined roles and `Co-Executive Producer` remain valid |
| `year` | Required display string: four-digit year or two four-digit years separated by an en dash; trim exterior whitespace only | Preserve valid `2022–2023`, `2012–2014` and other current ranges; never coerce to a number. Future `Current` employment status belongs in Profile, not project-year inference |
| `videoStandard`, `videoVertical`, `poster`, `vimeoLink`, `imdbLink`, `preview` | Optional nullable strings; current data contains these keys with nulls | Preserve null as absent. Image-free archival records remain valid. HTTP(S) external links may retain current HTTP only with a migration warning; new external media/link values require HTTPS |
| `networkLogo`, `networkLogoAlt` | Optional strings | Logo requires a local/external asset reference and useful alt text; absent logo imposes no requirement |
| `featured`, `detailPage` | Optional booleans, absent=false | Strict build checks destinations/assets only when the relevant surface requires them |
| `gallerySlug` | Optional nonempty slug with the same syntax as `id` | Canonical route slug is **`gallerySlug || id`**; canonical slugs are unique across records, including gallery identities |
| `galleryOrder` | Optional finite number | Existing fallback is 99; equal values sort by stable ID lexically. Do not require a contiguous sequence |
| `hoverVideo`, `hoverVideoFallback`, `lightboxVideo` | Optional nullable media-path strings | Hover source requires a compatible MP4 fallback for a newly changed record. Existing exceptions are reported for resolution, not silently rewritten |
| `credits` | Optional array of objects: nonempty `role` string, `names` nonempty string array or legacy nonempty string, optional `highlight` boolean | Preserve current multi-person/Unicode names. Legacy string may normalize only in generated output, not by rewriting source. Do not overwrite existing editorial credits |
| `metaTitle`, `metaDescription` | New optional nonempty strings used only as explicit project metadata overrides | Owner-approved exceptions; absent means generated title/description rules below. Never infer overrides from stale HTML |
| Other keys | Unknown public fields preserved; validator warns with field name only | No arbitrary new field affects rendering until added to this contract. Future editorial schemas need a deliberate update |

Relative image/media references must remain within their declared public/CDN namespace after normalization. Reject traversal, control characters, `javascript:`, `data:` and other unsupported schemes. Text/URL values are escaped for their output context; quote/Unicode text is not rejected merely to avoid escaping. `preview` takes precedence over `poster`. `lightboxVideo` takes precedence over `videoStandard` for a video scaffold. Existing actual values are validated before introducing a stricter extension; any legitimate out-of-contract historical format requires an explicit contract amendment, never silent data loss.

**Destination rules:** A featured card requires a usable image (`preview` or `poster`) and an actual native destination: a validated detail page when `detailPage=true`, otherwise a valid `lightboxVideo`. A detail page takes precedence over lightbox media when both are present. A nonfeatured record may be a text-only credit with no destination. No empty clickable card or dead control may pass strict build validation.

**Creation versus build:** `scaffold` mode validates the whole record/slug and requires proposed destination files to be absent. It permits the selected new detail route to be missing because that path is the declared output; unrelated published references still validate normally. It rejects any collision before writes. `build` mode permits no such exception: every declared `detailPage` route and every local referenced asset must exist in the candidate output/source mapping, and every featured destination must be usable. A draft-only unfeatured record with `detailPage=false` may remain a plain archive record. The scaffold command must report the required data change after successful creation if it does not set `detailPage` itself; this plan chooses **no implicit JSON edits by scaffold**.

**Image-only scaffold:** If there is no `lightboxVideo`/`videoStandard` and there is a valid image, generate a static project hero with the image, meaningful title, Close/back link and normal-flow content/credits. Do not generate a video element, play/sound/seek/time controls, “back to video”, autoplay markup, or empty media sources. The footer action is “Back to top”. An archive record with neither image nor video is valid data but cannot create a detail scaffold in this unit; fail with a field-level request for a hero image or media source before writing. Meaningful silent video is still video and follows the media-accessibility contract, not the image-only shortcut.

### Field and metadata ownership

| Exact fact/field | Canonical owner | Generated surfaces after adoption | Permitted override / protected region |
|---|---|---|---|
| Person `name` | `Profile.json` required nonempty string | Explicit home name regions, contact wordmark, résumé name and identity metadata | No ad-hoc page override; decorative clones included only in their named region |
| `currentRole`, `organization`, `organizationUrl`, `currentStatus` | Profile required strings; URL absolute HTTPS; status fixed `Current` until a confirmed start date exists | Home subtitle with both glitch attributes, current-role metadata, résumé role/organization/current row | Historical résumé and project credits are never substituted |
| `shortBio` | Profile required approved string | Marked home About paragraph and résumé summary | Longer editorial biographies stay outside markers |
| `startDate` | Profile optional ISO year-month or year explicitly confirmed by Randy | Résumé current-role date display only | Absent renders `Current`; no date inferred from project records |
| `siteUrl`, `shareImage`, `shareImageAlt` | Profile required absolute site URL and approved public image/alt strings at metadata adoption | Home/contact/résumé canonical and share tags | No gated material; URLs derive from fixed route map, not browser query/hash |
| Project `title` | Projects JSON | Gallery title, archive title, initial scaffold title and default metadata title | Existing custom hero display titles remain editorial; not replaced during metadata refresh |
| Project `role`, `year`, `platform` | Projects JSON, factual meaning approved in U2 | Gallery lightbox description, archive labels and initial scaffold | Existing curated detail credits/date labels are editorial snapshots; validator reports drift for approval instead of overwriting them |
| Project `description` | Projects JSON short summary | Archive description, initial scaffold summary, default project metadata description | Existing long-form body/contribution text remains editorial. A marked short-summary region may be generated only when explicitly adopted |
| Project contribution/decisions/outcomes | Project HTML and approved editorial brief | No automatic generation in this scope | Always protected; no invented `contribution` data sync |
| Project metadata | Default title is project title + Randy name; default description is JSON description | Named `project-meta` region in each adopted project page | Explicit `metaTitle`/`metaDescription` fields only; canonical URL always canonical slug and image always approved preview/poster with absolute site URL |
| Curated project credits (`credits` array) | JSON is initial-scaffold input; existing HTML credits are editorial | New scaffold only | Existing curated HTML is byte-preserved during profile/metadata updates; drift becomes an owner review warning |
| Rights, private sources and source masters | Owner-approved local/editorial records; ignored private-data/master locations | Only approved public fields or ciphertext enter output | Never copied into profile/public diagnostics; retain last-good outputs on failure |

**Marker boundary:** U18 adds an explicit per-route region manifest in `build/content-regions.json`. Named paired comment regions use the identifier forms `PROFILE:START:<region>` / `PROFILE:END:<region>` and `PROJECT:START:<region>` / `PROJECT:END:<region>`. These identify whole owned elements/blocks; comments are never inserted inside attributes. Required adoption inventory is: home `identity-meta`, `accessible-name`, `fixed-name`, `hero-name`, `hero-role`, `about-bio`; résumé `identity-meta`, `name`, `role`, `summary`, `current-experience`; contact `identity-meta`, `wordmark`; each adopted project `project-meta`. The `hero-name` block includes its decorative name attributes; `hero-role` includes visible subtitle and both matching glitch `data-text` values. Fonts, critical styles, hero media, historical experience, long-form project bodies and curated credits stay outside these boundaries. README stays a documented manual identity consumer, checked for drift rather than generated by the HTML plugin. `resume2.html`, gated shells and unadopted experiments are excluded from implicit generation.

Every manifest-required region must have exactly one correctly ordered start/end pair, with matching name and no overlap/nesting. Missing, duplicate, reversed or malformed required markers fail the dev transform/build with route/region names; they never silently return unchanged HTML. Unexpected reserved-prefix markers fail too. The entire input validates before any generated file is written. Metadata drift inside an owned region is replaced by its canonical source; drift outside it is a warning requiring owner resolution, not broad search-and-replace. Before first adoption, U18 lists current differences and obtains approval for any deliberate override or correction. Adding OG tags is explicit work inside `identity-meta`/`project-meta`, not an assumption that they already exist.

**Required end-to-end fixture:** Start with a new aliased, image-only project and distinctive custom prose/curated credits. Scaffold mode permits its missing output, creates the static page without player controls, and leaves JSON unchanged. After the declared `detailPage` data update, strict build resolves the alias. Change Profile identity and JSON project description while putting stale text in the owned metadata region: all owned outputs update, and custom prose/credits outside regions remain byte-identical. Remove, duplicate and misorder a required marker in separate fixtures: each fails before any output replacement. An explicit metadata override remains effective and is not copied into the editorial body. This resolves FG4/J04 without hidden synchronization of arbitrary prose.

### Release gates and rollout

| Release | Allowed scope | Gate / approver | Rollback |
|---|---|---|---|
| A: current facts | U1 only; optional U2 only if already approved | Exact copy diff, changed-route rendered/metadata/print checks, lint/build; Randy authorizes publish | Revert content diff and redeploy prior revision |
| B: confirmed usability | U3 static repair; U4 focus-only skip/nav/card reveal; U24 when design approved | Characterization/post-change interaction matrix; normal-motion pointer/touch reveal timing unchanged. Any always-visible navigation waits for U19/G4 | Revert scoped motion/navigation code with readable static fallback |
| C: publishing/reliability | Small batches of U8–U16/U18; U10 disabled mode unless G6 is complete | Synthetic failure tests, no real external test effects, output/CI proof; G6 policy plus separate activation approval for retained telemetry; separate authorization for artifact retirement, worker/header changes or uploads | Prior scripts/config/ciphertext retained; telemetry stays disabled on failure |
| D: performance | U5/U7 after baseline | Before/after measurements + visual/media quality, approved design and named assets | Prior references/versions/cache config retained |
| E: career structure | U19–U22 after U17/G1–G4 | Approved strategy/content/design, five-person comprehension evidence or explicitly approved bounded replacement evaluation, full changed-journey checks and media-register disposition | Restore earlier structure/content; retain stable routes |

The first implementation request should name **U1 only**. U6 measurement can run independently as the next investigation, and U3 is the next demonstrated visitor repair. U14 is the first owner-tool safety improvement. This sequencing keeps accuracy moving while bigger decisions mature. Each release records exact revision, affected routes, actual results and outstanding limitations; unrelated open P1s are not silently made release blockers for a content-only patch.

---

## Prior Work Reconciliation and Traceability

### Existing plans

| Existing document/item | Current evidence | Disposition in this plan |
|---|---|---|
| `docs/OPEN-WORK.md` June summary | Stale Three.js and DESIGN pin-drift claims; tokens and other work have evolved | U23 refreshes only after source reconciliation; not the current truth by default |
| `docs/index-html-revised-plan.md` | Four featured/38 archive records still true; old 6–8 target and embedded About decision predate career change; pin is now documented 230% | Reselect IA in U17; U19/U20 cover remaining hierarchy/archive needs. Do not repeat solved pin-document change |
| `docs/plans/2026-06-15-mobile.md` | Shared tokens/grid and route-aware audit now exist; timing/wrapper weaknesses remain | Preserve existing token work; U23 fixes remaining readiness/base behavior only |
| `docs/plans/2026-07-30-site-review-plan.md` | Mixed valid leads/false positives/historical destructive instructions; file pre-existed untracked | Preserve untouched. Revalidated items map to T04–T09; no imported force-push/deletion authority |
| `docs/plans/2026-08-30-objective-ui-ux-fixes.md` | Native seeking, metadata-race, control layout and footer fixes implemented; recorded proof was local Chromium | Regression coverage in U3/U4/U23; no duplicate implementation |
| `docs/archive/plans/2026-04-05-Index-Rebuild.md` | Three.js absent; hover preload safeguards exist; performance still needs measurements | No dependency-removal/lazy-loading busywork. U5–U7 target measured costs |
| April Cloudflare origin migration plan | Current source and sampled headers still indicate GitHub Pages behind Cloudflare | Defer migration; U11 can use current edge rules; reconsider only on demonstrated workflow/operational need |
| `docs/poster-todo.md` | Individual missing-artwork list not revalidated end to end | Do not create all old title cards by default. Approve assets only for selected work, then validate existence |
| Other old experimental plans | Not exhaustive execution audits | Retain as context; do not mark complete or delete without a separate review |

### Evidence to requirement to unit to proof

| Spectrum | Current finding / proposal | Requirement | Units | Completion proof |
|---|---|---|---|---|
| Career/content | C01/C02 Every missing, upNEXT claims differ | R1, R11 | U1/U2/U18/U21 | Approved copy ledger + generated/rendered field equality |
| Design | C05/C09 hierarchy tradeoff and documented conflicts | R2–R4 | U17/U19/U22 | Approved content/design reference + comprehension task + settled screenshots |
| UI/UX | C03/C04/C08 browse/focus/semantics | R3, R4 | U3/U4/U20 | Actual vertical/key navigation, visible controls/title, state/count checks |
| Accessibility/motion | C06 automatic motion control and media accessibility inventory | R4 | U3/U24, changed media units | Persistent pause proof, static content parity, scoped captions/transcript review |
| Speed | T01–T03 loading/media/resize candidates | R5 | U5/U6/U7 | Same-condition baseline/after metrics and playback correctness |
| Security/privacy | T04–T08 query credentials, gate boundary, telemetry, headers, public artifacts | R6 | U8–U11/U16 | Synthetic failure tests + host/output/config checks; no invented breach claims |
| Code quality | T09/T11, O01/O02/O07 shared contracts and CI gaps | R7 | U12/U13/U16/U18 | Valid/invalid fixtures, meaningful lint failures, exact-candidate CI |
| Owner usability | O01–O09, T10, flow gaps FG2–FG4 | R8, R11 | U12–U15/U18/U23 | Timed tasks, safe retry/partial failure, one-source edit proof |
| Release/maintainability | O08/O09 and stale plans | R9, R10 | U23 | Revision manifest, readiness checks, rehearsal rollback, current docs |

### Material risks and mitigations

- **Unknown career direction:** structural units wait for G1; U1 and objective repairs proceed separately.
- **Unsupported claims or rights:** the ledger and G2/G3 own public claims; no facts are inferred from a portfolio slug or existing unverified metrics.
- **Source/live drift:** recapture the relevant baseline at implementation start and identify the deployed revision before accepting a fix.
- **Motion regressions:** preserve normal/static contracts, return restoration and August fixes; characterize before editing and compare actual states.
- **Media partial failure:** versioned keys and per-object manifest prevent reference promotion before both expected assets verify; retain old media and source masters.
- **Private-data leakage:** synthetic fixtures, path-only diagnostic failures, public-output validation, and separate private-source storage.
- **Scope expansion:** 24 units are options in phased batches, not a mandate for one release. CMS/hosting migration/editorial publishing programs require their own demonstrated need and approval.
- **False precision:** effort/time/performance targets are labeled proposals, baseline observations are dated, and unavailable cross-browser/field evidence remains explicit.

---

## Definition of Done

For **this planning deliverable**, the independent Judge has reviewed the complete document and annexes, returned specific objections, and accepted the revised plan with no unresolved blocking defects in scope, evidence, dependencies or verification. Remaining career/content decisions are named gates with defaults and affected units; they are not disguised as research failures or completed decisions. The manager reports the accepted version and the immediately actionable first batch. No production change is part of planning completion.

For **a later implementation batch**, every selected U-ID has its required owner decisions, focused tests/behavioral proof, passing applicable lint/build/output checks, and a reviewable diff. Any abandoned code/assets from attempts are removed from that diff without deleting unrelated user work. The release proposal identifies the exact external action and rollback. After authorization, the public result is verified and the release record states actual coverage and residual risks.

For **the broader redesign**, G1–G4 are resolved, current facts agree, selected cases have approved contribution evidence, legacy routes remain useful, changed primary journeys pass keyboard/mobile/reduced-motion/media checks, and Randy completes the owner tasks within the ratified targets. A later optional CMS, hosting migration or writing program is not necessary to declare an approved narrower scope complete.

---

## Revision Disposition

Revision **r2**, 2026-09-05, responds to the [round-one independent Judge review](../research/2026-09-05-website-plan-judge-review.md). The independent Judge [accepted these revisions in Round 2](../research/2026-09-05-website-plan-judge-review.md#round-2--accept) on 2026-09-05 with no unresolved blocking defects. Stable R/U/G IDs are preserved; G10 is newly assigned for the unresolved passphrase policy.

| Judge item | Change in r2 | Recheck location |
|---|---|---|
| J01 | Made telemetry explicitly disabled by default with fully specified disabled responses/no-side-effect tests. Retained implementation and activation require a completed per-endpoint policy/design artifact with separate visit/unlock/dedup expiry mechanisms and boundary fixtures | G6, U10, U16/U23 consumers, release C |
| J02 | Replaced interchangeable captions/text wording with content-type-specific access requirements and separate audio-description evaluation. Assigned asset classification/rights/implementation/evidence/release disposition to every changed-media unit | Media accessibility contract; U5/U7/U13/U14/U21 |
| J03 | Restricted immediate navigation to focus-visible skip navigation, focus-within existing-nav reveal and card visibility repair. Preserved unfocused normal-motion pointer/touch timing; persistent navigation stays design-gated | Gate exemption, U4, U19/G4, release B |
| J04 | Added actual supported field/types and historical formats, scaffold/build validation modes, canonical slug rule, static image-only scaffold, field-level ownership/metadata overrides, exact marker inventory and fail-closed marker validation | Bounded public content contract; Field and metadata ownership; U12/U13/U18 shared fixture |
| J05 | Retained native Formspree POST and provider-owned outcomes. Specified pending/duplicate, Back/pageshow, best-effort input retention, canceled/ambiguous navigation and explicit retry without automatic resends | U22 native state table, official sources, contact route verification |

Additional clarifications: G10 now blocks undefined encryption/passphrase policy changes while preserving existing ciphertext; local upNEXT promotion requires G3 as well as approved claims; unavailable five-person reviews may lead to the factual-refresh endpoint or a separately approved bounded evaluation, never a fictitious pass. No production files, tests, external messages or deployment were performed for this revision.
