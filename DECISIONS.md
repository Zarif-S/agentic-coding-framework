# Decisions - Agentic Coding Framework

Architectural decision records for the framework itself: why it is designed the way it is. This is not the template; the copy users take into their projects is [templates/DECISIONS.md](templates/DECISIONS.md), which also defines the entry format used here.

Append-only. If a decision changes, add a new ADR and mark the old one `Superseded by ADR-NNN`.

---

## Decisions

### ADR-001: One append-only DECISIONS.md holds all decision rationale

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: "Why" could be written in four places (ROADMAP, PROJECT_PLAN, root and concept CLAUDE.md), so in practice it was written nowhere. DECISIONS.md was linked from CLAUDE.md but had never been created.

**Options considered**:
- **Keep decision sections in each doc**: rationale sits next to what it explains / four homes means no home, and rewritten plans lose their "why"
- **One DECISIONS.md, others link to ADR IDs**: one place to look and to write / readers follow a link

**Decision**: One append-only DECISIONS.md. ROADMAP's decision section, PROJECT_PLAN's Why fields and concept docs link to ADRs. Concept "Implementation Notes" became "Gotchas". `/decision` writes entries; `/plan-feature` prompts for them.

**Consequences**: Rationale survives plan rewrites. Relies on people running `/decision` at the moment of choice; `/check-done` flags a missing ADR as a backstop.

### ADR-002: Keep LESSONS_LEARNED.md as a template file that feeds Conventions

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: LESSONS_LEARNED.md was referenced but missing. Either create it or remove the references.

**Options considered**:
- **Remove the references**: one fewer file / repeated agent mistakes have nowhere to be recorded
- **Create a template**: mistakes get logged / another file to maintain

**Decision**: Create it. Every entry ends with "what we do now", and lessons about agent behaviour are promoted to a rule in CLAUDE.md Conventions.

**Consequences**: Gives Conventions a source. Only useful if lessons actually get promoted; otherwise it becomes a log nobody reads.

### ADR-003: Remove navigation scaffolding written for weaker models

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: Breadcrumbs, ASCII navigation tables, a structure tree in root CLAUDE.md and a "2–5KB context budget" were written for models that couldn't search a repo well.

**Options considered**:
- **Keep them**: familiar to existing users / they drift out of date and cost context every session
- **Strip them and update the commands that generated them**: less to maintain / agents must find files themselves

**Decision**: Strip them. Root CLAUDE.md keeps a short Key Docs list and a Concepts list. `/doc-health` and `/concept-spec` no longer require or generate breadcrumbs. The guiding principle became "Document what code can't say".

**Consequences**: Smaller, more accurate root CLAUDE.md. Revisit if agents start failing to find docs.

### ADR-004: Convention-enforcing code ships as documented snippets, not a package

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: To show how to enforce conventions in code, an `examples/conventions/` folder was built with `plotting.py`, `config.py`, `demo.py` and tests, then reviewed.

**Options considered**:
- **`examples/conventions/` package with tests**: runnable / `demo.py` faked ML training and confused more than it showed, `plotting.py` only fits matplotlib, the hand-rolled config validator duplicated pydantic, and a template doesn't need its own tests
- **Snippets in `docs/ADVANCED_FEATURES.md` section 7**: short, adaptable, no code to maintain / not importable

**Decision**: Snippets in section 7 (pydantic config, matplotlib `save_figure`). The snippets were run once before being documented.

**Consequences**: Users copy and adapt rather than import. Snippets can rot without tests; re-run them when edited (repo Definition of Done).

### ADR-005: Hooks are documented opt-in examples, not shipped in settings.json

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: A Stop hook (Definition of Done reminder) and a notebook-literals hook enforce conventions the agent keeps skipping.

**Options considered**:
- **Active `.claude/settings.json`**: works immediately / copying `.claude/` into a project would switch hooks on without anyone deciding to
- **Documented examples in `docs/ADVANCED_FEATURES.md` section 8**: an explicit choice per project / one more setup step

**Decision**: Documented, opt-in. No `settings.json` in the repo.

**Consequences**: Users who want them copy two scripts and a settings block. The hook input fields should be checked against current Claude Code docs before enabling.

### ADR-006: /doc-health does not check for rationale outside DECISIONS.md

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: ADR-001 implies a check that flags "why" text written outside DECISIONS.md.

**Options considered**:
- **Add the check**: enforces ADR-001 / it needs fuzzy pattern matching and would produce false positives
- **Drop it**: no noise / relies on `/plan-feature` and `/check-done` prompts instead

**Decision**: Dropped. `/doc-health` checks ADR and lesson format and leftover placeholders only.

**Consequences**: Rationale can still leak into other docs unnoticed. Revisit if that happens often.

### ADR-007: Template files live in templates/, separate from the framework's own docs

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: The repo's root CLAUDE.md was the template, so every session working on the framework loaded placeholder text as instructions, and the framework had nowhere to keep its own decisions.

**Options considered**:
- **Keep templates at the root**: simplest copy commands / framework sessions load placeholders; framework ADRs would ship into every project
- **Move templates to `templates/`; real CLAUDE.md and DECISIONS.md at the root**: clean separation / copy paths change for existing users

**Decision**: Move them. Users copy with `cp -r templates/. your-project/`. `.claude/` stays at the root because the commands are useful when working on the framework too.

**Consequences**: Framework sessions get real instructions. Links from templates to framework docs must use full GitHub URLs. Anyone following the old per-file `cp` commands needs the new path.

### ADR-008: Non-ML Conventions examples live in GETTING_STARTED.md, not the template

**Date**: 2026-10-01 · **Status**: Accepted

**Context**: The template's Conventions examples are data-science specific. RAG/LLM and web projects need their own starting points.

**Options considered**:
- **Add all project types to `templates/CLAUDE.md`**: everything in one place / that file loads into every session, and users would have to delete most of it
- **Separate example blocks in `GETTING_STARTED.md`, linked from the template**: template stays short / one extra click

**Decision**: Example blocks for RAG/LLM and web apps in `GETTING_STARTED.md` ("Conventions examples by project type"), linked by URL from `templates/CLAUDE.md`.

**Consequences**: The template keeps one example set. Add further project types to GETTING_STARTED.md, not the template.

### ADR-009: ADRs get an "In one line" field; the minimum stays at two options

**Date**: 2026-11-23 · **Status**: Accepted

**Context**: In two projects that used the framework, walkthroughs and explanations for reviewers had to be pieced together from ADR Context and Options after the fact. One project added an "In one line" field and a three-option minimum to its own `/decision`.

**Options considered**:
- **Keep the format as is**: no change for users / the plain-language answer is still reconstructed later
- **Add "In one line", minimum two options**: the answer is written when the choice is made, at one line per ADR / doesn't push people past the obvious pair
- **Add "In one line", minimum three options**: forces a wider search / when only two options are real, people invent a third, which makes the record less honest

**Decision**: Add the "In one line" field to `templates/DECISIONS.md` and `/decision`. Keep the minimum at two options; the rules and `/decision` frame options as showing the trade-off, with extremes plus a middle option as a hint for dials.

**Consequences**: Every ADR costs one more line. Existing ADRs in copied projects don't have the field; that's fine, it applies from the next entry. Revisit if ADRs routinely list only the obvious pair.

**In one line**: Each ADR now ends with the sentence you'd say out loud; we didn't force three options because padded options make the record less honest.

### ADR-010: Concepts and synchronizations become optional; the default is a "The system" section

**Date**: 2026-11-23 · **Status**: Accepted

**Context**: Three projects used the framework. Two never wrote a concept spec or a SYNC entry. The third wrote 11 concept files (about 1,400 lines) and 7 SYNC entries for a straight pipeline, and never built the coordinator. The useful content in both was the invariants; the State and Actions tables restated function signatures and went stale. A ten-line pipeline sketch with hard rules in the root CLAUDE.md did the same job in another project. Concept design (Meng & Jackson) targets apps whose modules react to each other's events; most framework users build pipelines.

**Options considered**:
- **Keep concepts and syncs as the default setup step**: one consistent method / unused or over-built in all three projects, and syncs duplicate a pipeline's order
- **Remove them entirely**: simplest / loses a sound method for event-driven projects and per-module rules that load only where needed
- **Make them optional; default to "The system" in root CLAUDE.md**: the common case gets a short sketch and must-not-break rules; module docs and syncs stay for when they pay / two paths to explain

**Decision**: Root `templates/CLAUDE.md` gets an optional "The system" section (flow sketch plus must-not-break rules). Concept specs become slim module `CLAUDE.md` files (purpose, must-not-break rules, gotchas, common tasks) written with `/module-doc`, which replaces `/concept-spec`. `SYNCHRONIZATIONS.md` leaves `templates/` and lives in `examples/` for event-driven projects; `/sync-flow` stays.

**Consequences**: Less to write and maintain by default, and module rules cost nothing outside their folder. Projects copied earlier still have `SYNCHRONIZATIONS.md` and concept-style files; they keep working, and `/doc-health` flags long module docs. Users who relied on `/concept-spec` must use `/module-doc`. Revisit if event-driven projects become the common case.

**In one line**: Most projects are pipelines, so the default is a short system sketch with the rules that must not break; module docs and synchronizations are there when a project grows into them.

### ADR-011: /teach tests understanding of AI-written code by Bloom level, and explains in text by default

**Date**: 2026-12-18 · **Status**: Accepted

**Context**: `/teach` assumed the learner writes code: its coding challenges set 5 to 90 minute tasks and reviewed the user's solution. A user who has the agent write their code had no exercise that fitted. Its default of building HTML explainers for new knowledge also contradicted a user-level rule to explain in text and ask before making a page.

**Options considered**:
- **Keep hand-written coding challenges**: tests production directly / doesn't fit users who don't write code by hand, so the exercises go unused
- **Pseudocode-only exercises**: matches how such users work / never touches the real code, where translation errors (a missing detach, an off-by-one mask) live
- **Exercises by Bloom level on the agent's code, with "create" meaning pseudocode and must-not-break rules from memory**: tests reading and judging code as well as recall / the user still has to read some code

**Decision**: The third option. Time-based tiers become Bloom levels. Code exercises are explain a line, predict a change, find a planted bug, and write pseudocode from memory; propositions-table and check-the-AI exercises are added. New material is taught Socratically, explained in text by default, and an HTML page is made only after asking. Sessions open with a stated goal and close by recording what is still unclear.

**Consequences**: The command no longer assumes how the user writes code; it asks once and records the answer in `MISSION.md`. Users who want hand-written challenges must ask for them. Fewer HTML pages are produced unprompted. Revisit if users report that pseudocode recall doesn't carry over to spotting bugs in real code.

**In one line**: The learner may not write the code, so exercises test whether they can read, judge and reconstruct it; text comes first and pages only when asked.

### ADR-012: A glossary entry counts as evidence for spaced review

**Date**: 2026-12-18 · **Status**: Accepted

**Context**: The `/teach` format files contradicted each other. Every glossary term had to enter `REVIEW-SCHEDULE.md`, the schedule admitted only concepts evidenced by a learning record, and learning records had to not duplicate glossary terms. A term the user understood straight away had no valid route into review.

**Options considered**:
- **Make the LR column optional**: smallest edit / rows without an LR carry no record of why they were admitted
- **Require a learning record for every glossary term**: one evidence source / duplicates the glossary, which the learning-record rules forbid
- **Rename the column to Evidence: an LR, or a one-line note of how the user showed understanding**: every row says why it is there, nothing is duplicated / one more thing to write per row

**Decision**: The third option. The glossary's admission rule now says what counts as understanding (a correct explanation in the user's own words, or correct use in an exercise), and the term and its review row are added at the same moment.

**Consequences**: Workspaces created earlier have an `LR` column; their entries remain valid as Evidence. A poor recall on a concept with no learning record now creates one. Revisit if one-line evidence notes turn out too vague to judge recall against.

**In one line**: Admitting a term to the glossary already requires proof of understanding, so that proof goes in the review row instead of a duplicate learning record.

### ADR-013: /co-review asks for the user's read before showing the agent's

**Date**: 2026-12-18 · **Status**: Accepted

**Context**: Users who have the agent write their code still need to review it, both to catch errors and to keep understanding what they ship. `/code-review` has the agent review alone, so the user only approves. A review where the user takes part needs an order: who looks first.

**Options considered**:
- **Agent's findings first, user discusses them**: quickest, and the user sees everything the agent found / the user anchors on the agent's view, so the review becomes agreeing with it
- **User's read first, then pseudocode, checks and risk list, agent's own concerns last**: the user's own model is tested, and a gap between their expectation and the pseudocode shows a misunderstanding or a bug / one more exchange per review
- **User reviews alone, agent only prepares material**: the user's view is fully independent / loses the agent's coverage of bugs the user doesn't spot

**Decision**: The second option. The agent prepares pseudocode, behavioural checks and a risk list in three tiers (high, medium, low, by the failure each line could cause and its impact, not capped by count), and asks what the user expects before showing any of it. Its own concerns come last, each with a concrete failure.

**Consequences**: Reviews take one more turn and need the user present; `/code-review` remains for when they don't. The user never reads the full diff, so bugs outside the risk list rely on the checks. Revisit if bugs keep turning up in lines that weren't on the risk list.

**In one line**: The user says what they expect before seeing the agent's view, so the review tests their understanding rather than their agreement; we'd change it if the risk list keeps missing the lines where bugs are.

### ADR-014: /co-review runs after /polish, not before

**Date**: 2026-12-18 · **Status**: Accepted

**Context**: Each milestone runs `/check-done`, `/polish` and `/walkthrough`. `/co-review` needs a place in that sequence. A first draft of agent-written code is often hard to follow, which makes it slow to review.

**Options considered**:
- **Before `/polish`**: review fixes land before the readability pass, so nothing is polished twice / the user reviews the least readable version of the code
- **After `/polish`**: the user reviews the readable, final version, and `/polish` has already checked that behaviour didn't change / fixes from the review come after the polish, so each fix is its own commit

**Decision**: After `/polish`. The order is build, `/check-done`, `/polish`, `/co-review`, `/walkthrough`.

**Consequences**: Review time goes into the code as it will stay. Fixes requested in review are refinements: their own commit, with the behavioural checks rerun but no second `/check-done` or `/polish`; a fix that changes the pseudocode gets a fresh `/co-review`. Revisit if reviews regularly ask for large changes, since a second polish would then be needed.

**In one line**: The user reviews the readable version, because a first draft is hard to review; we'd move it earlier if reviews kept forcing large rewrites.

### ADR-015: Each must-not-break rule is paired with the check that proves it (under review)

**Date**: 2026-12-18 · **Status**: Under review

**Context**: `/co-review` runs "behavioural checks", but nothing said where they live, so each review would have to find or rebuild them. A must-not-break rule with no check relies on someone noticing a silent failure.

**Options considered**:
- **Checks found per review**: nothing to maintain / inconsistent between reviews, and uncovered rules stay invisible
- **Each rule in CLAUDE.md paired with its check**: one place to look, and a rule without a check shows as a gap / CLAUDE.md loads every session, so it grows by a line or two per rule
- **Checks live in code (tests or assertions); CLAUDE.md names the rule and where its check is**: scales to large projects / small one-file projects have no test suite to put them in

**Decision**: The second option for now: the template's "The system" section pairs each rule with a check, and `/co-review` starts from those pairs. Marked under review because the best long-term form may differ between small and large projects.

**Consequences**: Reviews run the same checks from one place, and rules without checks are flagged. CLAUDE.md gets longer as rules accumulate. Decide after the first projects use it (the rl-from-scratch M3 is the first): keep it, switch to the third option, or choose by project size.

**In one line**: For now every rule that must not break sits next to the check that proves it; we're watching whether that stays manageable in larger projects, where the checks may belong in code.
