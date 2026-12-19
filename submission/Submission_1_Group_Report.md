# Designing a Controllable, Contradiction-Resistant LLM Skill for Jubensha-Style Mystery Game Generation

---

## Q1. Design Philosophy

Our Skill (`jubensha-generator`) turns a general-purpose LLM (≤70B parameters) into a reusable generator of tabletop-ready **Jubensha-style mystery games for 4–6 players plus 1 independent non-player DM**. Every package pairs **one fixed, deducible central truth** with **mutually exclusive multiple endings** shaped by player accusations and decisions. Using plain-text Markdown exclusively—zero scripts, APIs, plugins, external databases, or vendor-specific features—it frames Jubensha creation as constrained multi-document synthesis.

Five principles guide the design:

1. **Strict Autoregressive Canon-First Conditioning**: Because autoregressive LLMs condition later tokens strictly on earlier tokens, drafting prose before canonical facts invites ghost NPCs, headcount drift, and unexplained anomalies. Our Skill therefore outputs **Part 1 (DM Canonical Story Blueprint & Gate, Sections 1.0–1.8)** first, locking ground truth before writing player-facing prose.
2. **Structural Theme Integration**: The three `theme_items` cannot act as decoration. Part 1.1 binds **at least two theme items** directly into core structures (mechanism, timeline, alibi grid, motive, or solution) and gives the third an irreplaceable deductive or narrative role.
3. **Intentional Deception vs. Accidental Contradiction**: Every character lie or mistaken belief is pair-logged in Part 1.5 and Part 4 with its motive/cause and exposure clue, separating designed deception from accidental bugs.
4. **Zero-Duplication Length Budgeting**: To avoid 16K-token truncation and skipped tables on ≤70B models, we enforce a **4,500–6,800 word budget**: Part 1 cells stay ≤18 words, Part 3 Host Guide schedules cite clues strictly by ID (`C-01`, `C-02`), and Part 6 proof chains cite IDs rather than copying clue prose.
5. **Model-Agnostic Reusability**: The Skill directory contains only `SKILL.md`, `references/`, and `assets/`, with zero hard-coded story material from our assessment theme.

Before drafting Parts 2–6, Part 1 locks nine artifacts: quotas plus headcount/isolation/comms/forensics limits (1.0); theme map and immutable Central Truth Card (1.1); monotonic Master Timeline with pair-locked two-party agreements (1.2); Time × Character Location Matrix with NPC locks (1.3); Character Core-Loop Matrix (1.4); Non-Self Forbidden-Keyword & Deception Ledger (1.5); Clues & Red Herrings Registry (1.6); Mutually Exclusive Ending Truth Table (1.7); and a Pre-Writing Gate (1.8). Unlike a one-shot prompt (*"Write a mystery game for five players"*), which conflates planning with prose, produces filler roles, leaks secrets, and skips auditing, our Skill functions as a verifiable compiler from an 8-field contract to a seven-part game.

---

## Q2. What Makes It Fun?

Playable Jubensha games thrive on **social deduction, epistemic tension, and player agency**, not prose alone. To engineer engagement across *any* valid input, our Skill embeds seven repeatable mechanisms inside `references/game-design-guidelines.md` and `assets/`:

1. **Multi-Suspect Web & Zero Filler Roles**: Guidelines mandate ≥3 plausible suspects (4–5 players) or ≥4 (6 players). Part 1.4's **`Irreplaceable Contribution`** column requires every player (`P1`–`PN`) to hold a unique sighting, timeline anchor, or physical fact impacting the central mystery or suspect alibis—eliminating padding roles.
2. **Asymmetric Information & Active Inquiry**: Part 1.5 separates *Known Objective Facts* from *Non-Self Forbidden Keywords*, while the **Section-7 Interaction-Hook Guard** gives every booklet 2–3 concrete reasons to question, confront, or ally with named teammates using only facts known at start—driving conversation and clue trading.
3. **Hidden Secrets & Colliding Objectives**: Every player holds a personal secret (theft, protocol breach, blackmail, hidden alliance) plus **Primary and Secondary Objectives** that collide across the table, giving even innocent players strong reasons to conceal and bluff.
4. **Staged Information Reframing**: Round schedules (2–4 rounds scaled to `expected_playing_time`) require Round 2+ to introduce at least one foreshadowed **reframing clue** that overturns Round 1 assumptions.
5. **Fair Lies & Compatible Red Herrings**: Deliberate lies and misunderstandings pair with exposure clues (`C-XX`), rewarding cross-examination; red herrings remain 100% compatible with the true timeline in Part 1.6 and Part 6.4.
6. **Tabletop Social Mechanics**: Part 3.2 equips the DM with stall-prevention prompts, timed private-chat tokens, voluntary clue sharing, anonymous notes, and closing cross-examination.
7. **Dual-Axis Endgame Choice**: While central truth stays fixed, **Vote A (Accusation)** × **Vote B (Moral/Strategic Decision)** map to ≥3 mutually exclusive endings plus a three-step DM resolution supporting single winners, co-winners, partial wins, and a no-winner outcome.

---

## Q3. Game Concept and Theme Design

**Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many**

This concept defines what we designed our Final Input to request *before* generation—not a post-hoc summary of the LLM's output.

- **Proposed Title**: *The Seventh Shift*
- **Setting**: The night-shift ward of a remote, snowed-in mountain valley sanatorium completely cut off from the outside world by a winter blizzard, operating under strict late-night protocols, failed external lines, and limited emergency lighting.
- **Genre**: Pseudo-supernatural rules-horror psychological mystery (`pseudo_supernatural`), pairing eerie late-night institutional superstition with 100% mundane, fair-play deduction.
- **Central Premise**: On a blizzard-locked night governed by a posted **Duty Rota**, a sudden crisis strikes the isolated ward. Emergency headcounts and logs repeatedly indicate **One Person Too Many** inside a sealed wing with no outside entry, while an **Unknown Number** introduces chilling midnight contact tied to hidden movements and institutional secrets. Trapped until dawn, five suspects must expose the true culprit and choose whether to reveal the truth or bury it.
- **Tone**: Oppressive, eerie psychological horror and suspense infused with late-night rules-horror atmosphere and rigorous deduction.
- **Intended Player Experience**: Players begin in claustrophobic dread over uncanny headcount anomalies and cryptic calls, then systematically strip away the supernatural veneer by auditing shift swaps, comparing timelines, and tracing physical evidence—culminating in a tense moral vote between exposure and cover-up.
- **Intended Role of the Three Theme Items**:
  1. **Duty Rota (Core Structural — Timeline & Alibi Skeleton)**: Establishes who belongs where during each shift; an unauthorized or hidden swap fractures alibis and creates both opportunity and misdirection.
  2. **Unknown Number (Core Structural — Catalyst, Motive & Clue Mechanism)**: Drives surveillance paranoia and serves as a traceable mundane link exposing motive or covert coordination.
  3. **One Person Too Many (Core Structural — Central Anomaly & Deductive Payoff)**: Anchors the impossible count inside a locked ward whose rational explanation unlocks the central truth.
- **What Makes It Distinctive**: It marries East Asian late-night "rules-horror" dread with classic closed-circle fair-play deduction, forcing every uncanny detail to pay off physically under `pseudo_supernatural` rules.
- **Why All Three Theme Items Belong Together**: They form a unified **Order → Anomaly → Surveillance** loop: *Duty Rota* defines closed-ward order; *One Person Too Many* violates that order; and *Unknown Number* acts as the unseen voice exploiting the breach to turn colleagues against one another.

---

## Q4. Generation Workflow

Our Skill runs a **strict 7-stage sequential workflow** in one complete pass so every dependent prose block conditions directly on locked canonical facts:

```text
[Structured User Input: 4 Required + 4 Optional Fields]
                         │
                         ▼
Stage 1: Input Validation & Parameter Binding (Part 1.0)
  • Validate fields, apply defaults, lock N players + M named NPCs,
    quotas, tone rules, isolation/comms/on-site forensics baseline
                         │
                         ▼
Stage 2: Theme Mapping & Central Truth Lock (Part 1.1)
  • Bind ≥2 structural themes + 1 irreplaceable theme
  • Lock single truth, culprit, target, motive, mechanism, exact window,
    monotonic causality & subject–object accuracy
                         │
                         ▼
Stage 3: 6-Table Canonical Story Blueprint (Parts 1.2–1.7)
  • 1.2 Master Timeline (pair-locked shift swaps / agreements)
  • 1.3 Time × Character Location Matrix + NPC Status Lock
  • 1.4 Character Matrix (Core-Loop Binding column, ≥3 suspects)
  • 1.5 Non-Self Forbidden-Keyword & Deception Ledger
  • 1.6 Clues & Red Herrings Registry (zero culprit-only decisive clues)
  • 1.7 Mutually Exclusive & Exhaustive Ending Truth Table
                         │
                         ▼
Stage 4: Pre-Writing Blueprint Gate (Part 1.8)
  • Verify headcount math, causality, physics, non-self keywords,
    solvability, themes & endings BEFORE drafting narrative prose
                         │
                         ▼
Stage 5: Dependent Playable Package Generation (Parts 2–6)
  • Part 2 Overview (200–300w) → Part 3 Host Guide (ID-only clues,
    locked 3.3.1–3.3.4) → Part 4 Character Booklets P1–PN →
    Part 5 Clues C-01.. → Part 6 Final Solution (ID-cited Proof Chain
    + 1-to-1 Opening Anomaly & Red-Herring Resolution Table)
                         │
                         ▼
Stage 6: Adversarial 4-Step Audit & 15-Item Checklist (Parts 7.1–7.2)
  • Execute Scans A–D hunting Top 5 LLM traps → score CHK-01–CHK-15
                         │
                         ▼
Stage 7: Authoritative SSOT Repair Patch (Part 7.3)
  • All PASS → confirm clean; any FAIL → apply 5-level SSOT hierarchy
    & emit Authoritative Revision Patch (Final Effective Override)
```

**Stage Dependencies and Why Order Matters**:
- **Stages 1–2 → Stage 3**: Stage 1 converts user parameters into binding numeric and physical limits (e.g., dead landline cutoff, no lab forensics, tone constraints), while Stage 2 locks one unambiguous truth so Stage 3's six tables cannot branch into competing solutions.
- **Stage 3 → Stage 4 → Stage 5**: In v1, writing the Overview and Host Guide *before* the Blueprint caused ghost NPCs and headcount collisions. Moving Part 1 to the start—guarded by Stage 4's Pre-Writing Gate—forces Parts 2–6 to inherit exact names, timestamps, swap directions, forbidden keywords, clue IDs, and ending triggers directly from locked context.
- **Stage 5 → Stages 6–7**: Auditing concrete drafted prose in Stage 6 enables evidence-quoted Scans A–D to feed deterministic overrides into Stage 7.

---

## Q5. How Do You Maintain Consistency?

Instead of vague instructions (*"check that everything is consistent"*), our Skill enforces a **Dual-Gate Single Source of Truth (SSOT) Procedure** covering all twelve core consistency dimensions:

1. **Canonical Story Facts**: Parts 1.0–1.7 act as the immutable SSOT ledger. Part 1.0 locks exact on-site headcount arithmetic (`N living players + M named on-site NPCs with status = Total`) and entity names (`CHK-01`).
2. **Central Truth, Motive, and Mechanism**: Part 1.1 locks a single truth, culprit, victim/target, motive, and mechanism, enforcing **subject–object accuracy** and **infrastructure/on-site observability rules** (zero post-blackout mains devices, zero mid-storm coroner/rescue arrivals, zero impossible instant DNA/toxicology reports inside isolated sites; `CHK-01`, `CHK-03`).
3. **Timeline Management**: Part 1.2 enforces **Strict Monotonic Causality** (every trigger or motive call strictly precedes its effect) and **Two-Party Agreement Pair-Locks** specifying exact slot direction (`Old → New`) and awareness (`Both agreed` vs. `Unilateral alteration`), checked in Scan B and `CHK-02`.
4. **Character Locations**: Part 1.3 builds a **Time × Character Location Matrix** enforcing one location per character per timestamp, plausible travel times, explicit co-location/channel conditions for contacts, and an **NPC Locations & Status Lock** (`CHK-04`).
5. **Character Relationships**: Part 1.4 locks public/hidden relationships, titles, and physical access permissions consistently across all modules (`CHK-05`).
6. **Character Knowledge**: Part 1.5 records each character's *Known Objective Facts (at Game Start)* grounded directly in Matrix 1.3 sightings and contacts.
7. **Information Boundaries**: Part 1.5 assigns 2–3 **Forbidden Keywords** per player under a **Non-Self Hygiene Rule** (forbidding self-secrets, weapons, or co-conspirators; listing only facts held by others or future clues). A **Section-7 Interaction-Hook Guard** bars booklets from prompting uninformed players to investigate unshared secrets; Scan A checks all seven booklet sections against these bounds (`CHK-06`).
8. **Clue Ownership**: Part 1.6 tracks clue IDs, rounds, access, and reliability, enforcing the **No-Culprit-Only-Evidence Solvability Floor**—zero decisive clues may be `culprit-private only` (verified in Scan C, `CHK-08`).
9. **Deliberate Lies**: Intentional lies and reasonable misunderstandings are pair-logged in Part 1.5 and Part 4 Subsection 5 with motive/cause and exposure clue IDs, separating designed deception from accidental bugs (`CHK-07`).
10. **Red Herrings**: Part 1.6 requires a *Timeline Compatibility* column for every misleading clue, cross-verified 1-to-1 in Part 6.4 (`CHK-11`).
11. **Final-Solution Checking**: Part 6.3 mandates a numbered **Proof Chain** citing explicit player-accessible `C-XX` or `Pi Booklet` IDs (zero solution-only premises, `CHK-10`). Scan C verifies 1-to-1 payoff of every opening anomaly (`CHK-09`), and Scan D checks Host Guide `3.3.1`–`3.3.4` completeness and boolean ending exclusivity (`CHK-13`).
12. **Cross-Checking Character Booklets**: Scan B cross-checks all booklets against Matrix 1.3, against each other on mutual sightings and two-party swaps, and against Part 5 physical attributes and Part 6 claims (`CHK-12`, `CHK-14`).

**Contradiction Detection and Repair (Stages 6–7)**: To counter LLM "rubber-stamp bias," Stage 6 requires executing four concrete scans (Scans A–D) hunting five empirical failure traps *before* filling `CHK-01`–`CHK-15`, explicitly rewarding honest `FAIL` flags. When any `FAIL` arises, Stage 7 applies a **5-Level SSOT Priority Hierarchy**:

> **Level 1** (User Input Contract) > **Level 2** (Part 1.1 Central Truth) > **Level 3** (Parts 1.2–1.7 Blueprint) > **Level 4** (Parts 2, 3, 6 Overview/Host Guide/Solution) > **Level 5** (Parts 4–5 Booklets/Clues).

Lower levels always yield to higher levels (higher tables change only to resolve Level 1 violations or deadlocks, cascading downstream). Stage 7 emits an **`Authoritative Revision Patch (Final Effective Override)`** containing conflict location, root cause, drop-in replacement text, and re-verification to `PASS`.

---

## Q6. Evaluation and Failure Analysis

We executed a four-version iterative engineering cycle (**v1 → v2 → v3 → v4**) across **20 full game runs**, **4 diverse valid inputs** (holding Theme Set 15 constant while varying player count, setting, tone, difficulty, worldview, playing time, and special requirements), and **3 general-purpose LLMs** (`qwen4-35b-a3b` 35B-A3B MoE, `qwen3.8-27b` 27B Dense, and cross-vendor `deepseek-flash` non-thinking; `max_tokens=16000`):

- **Test 1 (Baseline / Final Input)**: 5p snowed-in mountain sanatorium, rules-horror psychological suspense, `medium`, `pseudo_supernatural`, `90-120 min`, secret shift swap + expose/cover-up endings.
- **Test 2 (Unseen-Input Simulation)**: 4p fog-stalled overnight ferry, cold realistic noir, `hard`, `realistic`, `60-90 min`, **no graphic murder/bloodshed** (confidential theft/hiding).
- **Test 3 (6-Player Dark-Comedy Stress Test)**: 6p blacked-out university dorm/study hall, **absurd dark comedy**, `medium`, `realistic`, `120-180 min`, hidden alliance + comedic lie-misunderstanding chain.
- **Test 4 (Rule-Bound Supernatural Stress Test)**: 5p polar-night Arctic weather station, icy sci-fi horror, `hard`, `supernatural`, `90-120 min`, anomalous phenomenon must be 100% clue-deducible.

Every output was forensically scored line-by-line against Section 11 criteria **B1–B6** (30 marks: Theme `/5`, Constraints & Completeness `/5`, Logical Consistency `/7`, Solvability & Fairness `/5`, Playability `/5`, Narrative `/3`) and Section 12's 15 observable checks.

### Quantitative Progression (`v1 → v2 → v3 → v4`)

| Test Input & Model | v1 (ZH) | v2 (ZH) | v3 (EN) | **v4 (EN Final)** | v4 Status / Tokens |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Test 1** (`qwen4-35b-a3b`, 5p Sanatorium) | 17.5 *(cut)* | 24.0 | 25.0 | **27.5 / 30** | `stop` / 13,648 |
| **Test 1** (`qwen3.8-27b`, 5p Sanatorium) | 17.5 *(skip)* | 21.5 | 22.0 | **26.5 / 30** | `stop` / 10,900 |
| **Test 1** (`deepseek-flash`, 5p Sanatorium) | — | — | 22.5 | **25.0 / 30** | `stop` / 13,769 |
| **Test 2** (`qwen4-35b-a3b`, 4p Ferry/No-Murder) | 19.5 *(cut)* | 26.0 | 25.5 | **28.5 / 30** | `stop` / 12,983 |
| **Test 3** (`qwen3.8-27b`, 6p Dorm/Dark Comedy) | 17.5 | 24.0 | 21.5 | **24.5 / 30** | `stop` / 10,267 |
| **Test 4** (`qwen4-35b-a3b`, 5p Arctic/Supernatural) | — | — | 25.5 *(cut)* | **28.0 / 30** | `stop` / 15,162 |
| **Core 4-Pair Avg** *(qwen4 T1/T2 + qwen3.8 T1/T3)* | **18.0** | **23.9 (+5.9)** | **23.5** | **26.8 (+8.8)** | **4/4 `stop`** |
| **All 6 English Runs Avg** *(3 Models × 4 Inputs)* | — | — | **23.7** *(1 cut)* | **26.7 (+3.0)** | **6/6 `stop` (0% cut)** |

### Key Failure Case Analyses

#### Failure Case 1 (v1 → v2): Truncation, Canon Drift, Culprit-Only Evidence & Filler Roles
1. **Input**: Tests 1 & 2 (`qwen4-35b-a3b`); Tests 1 & 3 (`qwen3.8-27b`).
2. **What went wrong**: Both `qwen4` runs truncated at 16,000 tokens (`length`), cutting off Solution and Audit; writing Overview first caused a ghost NPC ("Lin Wantang") in Test 1 and a "6 crew vs. 4 names" clash in Test 2. On `qwen3.8`, Test 1 skipped blueprint tables, locked decisive clue `C-09` to culprit-private only, and rubber-stamped `15/15 PASS` despite severe leaks; Test 3 turned P1 into a lost-pet filler role.
3. **Why it happened**: Prose-before-tables inverted autoregressive conditioning; repeating clue text blew 16K tokens; unanchored self-checks invited rubber-stamping.
4. **What changed (v2)**: Enforced **Canon-First** ordering (Part 1 first, zero table skipping), **Zero-Duplication Budgeting** (ID-only citations), **Core-Loop Binding**, **No-Culprit-Only-Evidence**, **Adversarial 4-Step Scans**, and **Mutually Exclusive Ending Tables**.
5. **Did it improve?**: Truncation fell **50% → 0%**; skipped tables, filler roles, culprit-only clues, and overlapping endings dropped to zero; 4-pair average jumped **+5.9 (`18.0 → 23.9/30`)**.

#### Failure Case 2 (v2 → v3): Attribute Self-Exclusion & Closed-Environment Physics Slips
1. **Input**: Test 1 (`qwen4-35b-a3b`, `qwen3.8-27b`) and Test 3 (`qwen3.8-27b`).
2. **What went wrong**: `v2-test1-qwen4` swapped killer/victim once, cited *"the coroner says"* mid-blizzard, skipped Step 1 ending prose in 3.3, and gave `C-08` a size-43 footprint contradicting the culprit; `v2-test1-qwen3.8` kept a mains lamp lit post-blackout and brought police mid-storm; `v2-test3-qwen3.8` called P1 `"Student V"`.
3. **Why it happened**: Scan B ignored Part 5 attributes and Part 6 timelines; Scan C lacked isolation/energy rules; 3.3 lacked numbered anchors.
4. **What changed (v3 EN)**: Expanded Scan B to cross-check Part 5/6 attributes and entity/subject–object locks; added isolation/energy/headcount checks to Scan C; locked `3.3.1`–`3.3.4`.
5. **Did it improve?**: All 6/6 English v3 runs emitted complete `3.3.1`–`3.3.4` blocks with zero mid-storm police or stray aliases (`qwen4` T1 rose to `25.0/30`), while revealing deeper cross-vendor traps.

#### Failure Case 3 (v3 → v4): Reverse Causality, Dead-Comms/DNA Slips, Tone Drift & Section-7 Leaks
1. **Input**: Test 1 (all 3 models) and Test 3 (`qwen3.8-27b`).
2. **What went wrong**: `deepseek-flash` reversed causality (`02:14` call triggering `01:40` murder); `qwen4` T1 declared the landline dead at `19:00` yet had P3 place a 9-minute ward-phone call at `23:05`, flipped P3/P4 swap directions, and leaked Clara's name in P5's Section 7 hooks; `qwen3.8` T1 put self-secrets in Forbidden Keywords and wrote Ending C with `OR Vote B = Any` (boolean overlap); `qwen3.8` T3 drifted from dark comedy into a $50K murder with `"DNA matches Gable"` inside a blacked-out dorm.
3. **Why it happened**: High-level rules did not explicitly ban reverse timestamps, unavailable forensics, self-secret keywords, premature Section-7 prompts, `OR` ending syntax, or default murder tropes.
4. **What changed (v4)**: Added **Strict Monotonic Causality**, **On-Site Observability (No Instant Forensics)**, **Non-Self Forbidden-Keyword Hygiene**, **Section-7 Interaction-Hook Guard**, **Two-Party Agreement Pair-Locks**, **Tone Fidelity**, and **Ending Boolean Syntax Lock** (`Incorrect/Tie regardless of Vote B`).
5. **Did it improve?**: Every model improved cleanly: `deepseek-flash` fixed causality (`22.5 → 25.0/30`); `qwen4` T1 eliminated dead-line calls, swap flips, and Section-7 leaks (`25.0 → 27.5/30`, selected verbatim for Submission 3); `qwen3.8` T1 rose `22.0 → 26.5/30`; `qwen4` T2 reached **`28.5/30`** on the hard no-murder unseen simulation; and `qwen3.8` T3 produced a genuine zero-murder glue-trap dark comedy (`21.5 → 24.5/30`).

#### Failure Case 4 (v3 → v4): 16K Spillover on Hard Supernatural Prompt
1. **Input**: Test 4 (5p Arctic station, `hard`, `supernatural`) on `qwen4-35b-a3b`.
2. **What went wrong**: `v3-en-test4-qwen4` hit `finish_reason=length` at 16,000 tokens (9,592 words), truncating the last 20 lines of Part 7.
3. **Why it happened**: English output (~1.6 tokens/word) under v3's `5,500–8,500` word budget lacked headroom on complex `hard/supernatural` prompts.
4. **What changed (v4)**: Tightened target budget to **4,500–6,800 words** and banned echoing template helper notes.
5. **Did it improve?**: Yes—`v4-en-test4-qwen4` finished cleanly (`stop`, 15,162 tokens) with a fully deducible electromagnetic "Echo" mystery scoring **`28.0/30`**, cutting v4 truncation to **0/6 (0%)**.

**Residual Limitations**: Single-pass ≤70B runs still occasionally miss minor 15-minute timestamp or arithmetic slips (e.g., `21:15` vs. `21:30` swap time in `v4-en-test1-qwen4`), yet major structural, fairness, physics, and playability defects are overwhelmingly eliminated across all three models.

---

## Q7. Skill Usage Guide

Any user or evaluator can run our Skill standalone using only the submitted directory and any general-purpose instruction-following LLM (~70B parameters or fewer).

### 1. Skill Directory Structure

```text
jubensha-skill/
├── SKILL.md
├── references/
│   ├── game-design-guidelines.md
│   └── consistency-checklist.md
└── assets/
    ├── canon-blueprint-template.md
    └── game-output-template.md
```

- **`SKILL.md`**: Master specification covering role, 8-field input contract, 7-stage sequential workflow, and length/quality redlines.
- **`references/game-design-guidelines.md`**: Parameter-to-quota mappings, tone fidelity, physical/supernatural baselines, theme rules, playability guardrails, and mutually exclusive endings.
- **`references/consistency-checklist.md`**: Adversarial Scans A–D, 15-item checklist (`CHK-01`–`CHK-15`), and 5-level SSOT repair patch protocol.
- **`assets/canon-blueprint-template.md`**: Mandatory Part 1 schema (`1.0`–`1.8`).
- **`assets/game-output-template.md`**: Mandatory Parts 2–7 playable package and audit schema.

### 2. Input Contract

#### Required Fields

| Field | Accepted Values / Type | Missing / Invalid Behaviour |
| :--- | :--- | :--- |
| `theme_items` | Exactly 3 non-empty items (comma-separated or list) | Refuses generation; requests 3 theme items |
| `number_of_players` | Integer: `4`, `5`, or `6` (excludes independent DM) | Refuses generation; states only 4–6 players supported |
| `setting` | Short free text describing location & constraints | Refuses generation; requests a setting |
| `tone` | Free text describing mood and genre tone | Refuses generation; requests a tone |

#### Optional Fields

| Field | Accepted Values / Type | Default Behaviour |
| :--- | :--- | :--- |
| `difficulty` | `easy` / `medium` / `hard` | Defaults to `medium` |
| `supernatural_mode` | `realistic` / `pseudo_supernatural` / `supernatural` | Defaults to `pseudo_supernatural` |
| `expected_playing_time` | `60-90 min` / `90-120 min` / `120-180 min` | Defaults to `90-120 min` |
| `special_requirements` | Free text (custom bans, motifs, alliances, endings) | Defaults to `none` |

### 3. Complete Example Input

```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 4
setting: The crew and duty deck of an overnight cross-sea ferry stalled in dense fog and unable to dock
tone: Cold, restrained, hard-boiled realistic noir suspense
difficulty: hard
supernatural_mode: realistic
expected_playing_time: 60-90 min
special_requirements: No graphic murder or bloodshed; the central incident must involve the theft of a critical confidential item or the deliberate disappearance/hiding of a key figure.
```

### 4. How to Run the Skill Correctly

1. **Load All Five Files**: Pass the plain-text contents of `SKILL.md`, both `references/*.md`, and both `assets/*.md` into the LLM's system prompt (or initial context), instructing it to execute all 7 stages and output Parts 1–7 in a single uninterrupted response.
2. **Provide Structured Input**: Submit a valid 8-field input (like Section 3 above) as the user message.
3. **Recommended Parameters**: Use `max_tokens ≥ 16000` (giving headroom above the typical 10K–15K token completion on 5–6 player scenarios) and `temperature ≈ 0.6–0.7`. No scripts, APIs, plugins, web tools, or vendor-specific features are required; verified in standard non-thinking mode across `qwen4-35b-a3b`, `qwen3.8-27b`, and `deepseek-flash`.

### 5. Expected Output Structure

The Skill outputs one structured Markdown package in strict order:
- **Part 1 [DM Only]**: Canonical Story Blueprint & Pre-Writing Gate (`1.0`–`1.8`).
- **Part 2 [Public]**: Game Overview (premise, central incident, cast list, theme items).
- **Part 3 [DM Only]**: Host Guide (opening read-aloud, ID-only round schedule, tabletop rules, locked `3.3.1`–`3.3.4` accusation/ending/objective/winner protocol).
- **Part 4 [Private per Player]**: `N` Character Booklets (`P1`–`PN`, 7 subsections each).
- **Part 5 [DM / By Round]**: Sequential Clue and Evidence Cards (`C-01`.. with content, availability/access, deductive function, and reliability status).
- **Part 6 [DM Only]**: Final Solution (central truth, causal sequence, ID-cited proof chain, 1-to-1 anomaly & red-herring table, structural theme closure).
- **Part 7 [DM Only]**: Adversarial Scans A–D (`7.1`), 15-Item Checklist (`7.2`), and SSOT Repair Patch (`7.3`).

### 6. Unsupported Inputs, Conflict Priority & Known Limitations

- **Unsupported Inputs**: Player counts `< 4` or `> 6`; fewer or more than 3 `theme_items`; non-text deliverables (images/audio/code); copyrighted IP or live external data; or open-ended RPGs without a fixed central truth.
- **Conflict Resolution**: When `special_requirements` conflicts with a hard structural field (`number_of_players`, `supernatural_mode`, `theme_items`), the structural field wins and the compromise is explicitly documented in Part 1.0.
- **Known Limitations**: (1) Platforms capping output below 12,000 tokens may truncate Part 7 on 6-player or `hard/supernatural` prompts; (2) single-pass self-audits on smaller ≤30B models can occasionally overlook minor 15-minute timestamp or arithmetic slips without an external second-pass verifier; and (3) before running a live tabletop session, the DM should split Part 4 into individual player handouts and withhold DM-only Parts 1, 3, 6, and 7.
