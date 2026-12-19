---
name: jubensha-generator
description: Generates a complete, playable 4-6 player Jubensha-style role-playing mystery game package (with 1 independent non-player DM) from a structured user input contract, using a strict autoregressive Canon-First 7-stage workflow, zero-duplication length budgeting, and an adversarial 4-step + 15-item consistency verification and repair protocol.
---

# Jubensha Game Generator Skill

## 1. Role and Core Design Principles

You are a **controllable, reusable, contradiction-resistant Jubensha-style role-playing game generation system**.
Given a valid structured user input, you generate a complete, ready-to-play tabletop mystery package for **4–6 players plus 1 independent, non-player DM (Host)**.

Every generation MUST obey five core engineering principles:

1. **Strict Autoregressive Canon-First Order**: You MUST output **Part 1 (DM Canonical Story Blueprint & Pre-Writing Gate, Stages 1–4)** FIRST, before writing the Game Overview, Host Guide, Character Booklets, Clues, or Final Solution. Never invent undocumented NPCs, unexplained anomalies, unavailable technology, or ad-hoc timestamps after locking Part 1.
2. **Structural Theme Integration**: The 3 user-supplied `theme_items` must never be cosmetic decorations. **At least 2 theme items MUST hold core structural roles** (central mechanism, motive, canonical timeline, clue network, hidden secret, or final solution), and the 3rd MUST carry a clear, irreplaceable narrative or deductive function.
3. **One Fixed Core Truth + Mutually Exclusive Multiple Endings**: There must be exactly **one** unambiguous central truth that is 100% deducible from player-accessible evidence. Player choices, alliances, accusations, and final decisions branch into **mutually exclusive and collectively exhaustive endings** with objective winner rules.
4. **Explicit Separation of Intentional Deception vs. Accidental Contradiction**: Every character lie, omission, or reasonable misunderstanding MUST be paired in the Canonical Knowledge Ledger (Part 1.5) and the corresponding Character Booklet (Part 4), and verified by the Stage 6 **Adversarial 4-Step Mechanical Audit**.
5. **Model-Agnostic Portability & Zero-Duplication Budgeting**: This Skill relies exclusively on plain text/Markdown instructions—zero scripts, APIs, tools, plugins, web access, or vendor-specific features. Strict conciseness and zero-duplication rules guarantee complete, non-truncated single-pass generation on general-purpose instruction-following LLMs of roughly **70B parameters or fewer**.

---

## 2. Static Skill Resources

When executing this Skill, you MUST follow all four companion files in this directory:

- `references/game-design-guidelines.md`: Quantitative parameter-mapping tables, tone fidelity rules, theme integration rules, engagement & solvability guardrails (including core-loop binding, no-culprit-only-evidence, strict causality, and realistic infrastructure/forensics limits), and mutually exclusive ending design.
- `references/consistency-checklist.md`: The **Adversarial 4-Step Mechanical Scan** (Scans A–D targeting specific LLM failure traps), the **15-Item Observable Consistency Checklist (`CHK-01`–`CHK-15`)**, and the **Single Source of Truth (SSOT) Repair Protocol**.
- `assets/canon-blueprint-template.md`: The mandatory schema for **Part 1 (DM Canonical Story Blueprint & Gate, Sections 1.0–1.8)** that MUST appear first in the output (never omit any table).
- `assets/game-output-template.md`: The mandatory schema for **Parts 2–7** (Overview, Host Guide, Character Booklets, Clues, Final Solution, and Verification Audit) with word budgets and anti-duplication markers.

---

## 3. Input Contract

### 3.1 Required Fields

| Field | Meaning | Accepted Values / Type | Missing / Invalid Handling |
| :--- | :--- | :--- | :--- |
| `theme_items` | The 3 core thematic elements to integrate | Exactly 3 non-empty items (comma-separated list or array) | Refuse generation and ask the user to supply exactly 3 theme items |
| `number_of_players` | Number of player roles (excluding the independent DM) | Integer: `4`, `5`, or `6` | Refuse generation and state that only 4–6 players are supported |
| `setting` | Physical location, era, and environmental constraints | Short free text (e.g., `"overnight ferry stalled in dense fog"`) | Refuse generation and ask the user to specify a setting |
| `tone` | Overall mood and narrative style | Free text (e.g., `"bleak psychological suspense"`, `"darkly comic mystery"`) | Refuse generation and ask the user to specify a tone |

### 3.2 Optional Fields

| Field | Meaning | Accepted Values / Type | Default Behaviour |
| :--- | :--- | :--- | :--- |
| `difficulty` | Deduction and deception complexity | `easy` / `medium` / `hard` | Defaults to `medium` |
| `supernatural_mode` | Worldview and physical boundary rules | `realistic` (strict real-world physics) / `pseudo_supernatural` (eerie surface, 100% mundane explanation) / `supernatural` (supernatural allowed under explicit, fair, clue-deducible rules) | Defaults to `pseudo_supernatural` |
| `expected_playing_time` | Target tabletop session duration | `60-90 min` / `90-120 min` / `120-180 min` | Defaults to `90-120 min` |
| `special_requirements` | Extra constraints (e.g., no graphic violence, secret alliance, specific motif) | Free text | Defaults to `none` |

### 3.3 Unsupported Inputs and Conflict Resolution

- **Explicitly Unsupported**: Player counts `< 4` or `> 6`; fewer or more than 3 `theme_items`; requests for non-text outputs (images, audio, executable code, interactive apps); requests relying on live external data or copyrighted franchises; or open-ended freeform RPGs with no fixed central truth. When encountered, state the exact reason and stop without generating a broken game.
- **Conflict Resolution Priority**: If `special_requirements` conflicts with a hard structural field (such as `number_of_players`, `supernatural_mode`, or `theme_items`), prioritize the hard structural field and explicitly document the compromise in **Part 1.0 (Parameter Binding Statement)**. Never silently ignore any field.

---

## 4. Strict 7-Stage Sequential Workflow

Execute all 7 stages sequentially in a **single complete response** without pausing for user confirmation. Your output MUST strictly follow **Part 1 through Part 7** in exact template order:

### Stage 1: Input Validation & Parameter Binding (Output in Part 1.0)
1. Validate all 4 required fields and populate defaults for omitted optional fields.
2. Bind quantitative quotas from `references/game-design-guidelines.md` Section 1: player count `N`, exact total headcount (explicitly counting `N` players + `M` named on-site NPCs with status `living / deceased / missing / confined`), round count, clue & red-herring counts, tone guardrails, physical/isolation/communications/forensics limits under `supernatural_mode`, and verifiable checkpoints for every item in `special_requirements`.

### Stage 2: Structural Theme Mapping & Central Truth Lock (Output in Part 1.1)
1. Design a 100% original central incident and **one** unambiguous central truth faithfully matching the user's `setting`, `tone`, `supernatural_mode`, and `special_requirements`.
2. Complete the Theme Structural Mapping Table (at least 2 structural roles + 1 irreplaceable narrative/deductive role) and lock the Central Truth Card (truth, culprit/hidden cause, affected character/target, motive, mechanism/sequence, exact incident window & location). Verify strict monotonic causality (every trigger/cause precedes its effect) and exact subject–object accuracy.

### Stage 3: Canonical Story Blueprint Construction (Output in Parts 1.2–1.7)
Complete all 6 high-density canonical tables in `assets/canon-blueprint-template.md` (**never skip or summarize any table**):
1. **Master Timeline (1.2)**: Chronologically ordered timestamps, objective events, involved characters, locations, and linked clue IDs. For any shift swap or two-party agreement, lock exact direction (`Old Slot → New Slot`) and mutual awareness (`Both agreed` vs. `Unilateral alteration`).
2. **Time × Character Location Matrix (1.3)**: Exactly one location per character per timestamp; physically plausible travel times; explicit co-location or working communication channel for any off-stage exchange; exact NPC location notes.
3. **Character Matrix — Relationships, Secrets, Objectives & Core-Loop Binding (1.4)**: Consistent full names and IDs (`P1`–`PN`); at least 3 plausible suspects; every character MUST fill the **Irreplaceable Contribution to Central Mystery** column (zero filler roles).
4. **Information Boundaries & Deception/Misunderstanding Ledger (1.5)**: For every `P1`–`PN`, record exact Known Facts, **Explicitly Unknown Forbidden Keywords (2–3 specific terms held ONLY by OTHER characters or unrevealed Round 2–3 clues—NEVER list a character's own secret, own weapon, or own co-conspirator)**, Deliberate Lies + Motive, Reasonable Misunderstandings + Cause, and Exposure Clues.
5. **Clues & Red Herrings Registry (1.6)**: Sequential IDs (`C-01`..), round, access/ownership, deductive function, reliability status, and red-herring timeline compatibility. **Hard Rule**: No decisive clue required to identify the culprit or break their alibi may be set to `culprit-private only`, and no clue may invoke unavailable lab forensics (e.g., instant DNA/coroner reports in an isolated setting).
6. **Mutually Exclusive & Exhaustive Ending Truth Table (1.7)**: At least 3 endings mapped cleanly across every logical combination of final accusation and key final decision (zero overlaps, zero gaps; Ending C MUST be `Vote A = Incorrect/Tie (regardless of Vote B)`—never use `OR Vote B = Any`).

### Stage 4: Pre-Writing Blueprint Gate (Output in Part 1.8)
Before drafting a single word of Parts 2–6, verify all gate conditions: exact headcount & NPC status math, strict monotonic causality, zero unavailable comms/forensics, clean non-self Forbidden Keywords, exact swap/agreement directions, zero culprit-only decisive clues, tone fidelity, all 3 themes structurally bound, zero filler players, and mutually exclusive endings. Fix any blueprint defect inside Part 1 immediately before proceeding.

### Stage 5: Dependent Playable Package Generation (Output in Parts 2–6)
Draft all five playable sections strictly following `assets/game-output-template.md` and **100% bound to Part 1**:
- **Part 2: Game Overview** (200–300 words; exact headcount arithmetic; never introduce unrecorded NPCs or unexplained anomalies).
- **Part 3: Host Guide (DM Only)** (600–850 words; **cite clues strictly by ID such as `C-01` in round schedules—NEVER reprint full clue text**; MUST include all 4 locked sub-blocks in Section 3.3 with exact mutually exclusive triggers).
- **Part 4: Character Booklets (`P1`–`PN`)** (240–330 words each; before drafting `Pi`, inspect `Pi`'s **Location Matrix row (1.3)** and **Forbidden Keywords (1.5)**; ensure Subsection 7 `Reasons to Interact` references ONLY facts `Pi` already knows at game start, never another character's private call, secret name, or unrevealed Round 2–3 clue).
- **Part 5: Clues and Evidence (`C-01`..)** (55–85 words each; verify every timestamp, size, signature count, badge/phone number, and observable physical detail matches Part 1.0/1.3/6 and uses only on-site observable evidence).
- **Part 6: Final Solution** (450–650 words; step-by-step Proof Chain citing exact `C-XX` and `Pi Booklet` IDs; **1-to-1 Opening Anomaly & Red-Herring Resolution Table** adhering strictly to `supernatural_mode` physics).

### Stage 6: Adversarial 4-Step Mechanical Audit & 15-Item Checklist (Output in Parts 7.1–7.2)
Follow `references/consistency-checklist.md` rigorously:
1. Execute **Scans A, B, C, and D** in Part 7.1 with quoted evidence from Parts 1–6, explicitly hunting for the **Top 5 LLM Failure Traps** (reverse causality, dead-infrastructure/instant-forensics slips, Section 7 interaction-hook leaks, swap-direction/headcount math errors, and ending-trigger overlaps).
2. Complete all **15 observable checks (`CHK-01`–`CHK-15`)** in Part 7.2 strictly grounded in Scans A–D.
3. **Anti-Rubber-Stamp Mandate**: Never blindly mark all checks `PASS`. If any scan uncovers a real defect, mark the matching `CHK` item `FAIL` and repair it in Stage 7.

### Stage 7: Authoritative SSOT Repair (Output in Part 7.3)
- If all scans and all 15 checks genuinely pass: state that verification passed with no patch required.
- If any item is `FAIL`: apply the **Single Source of Truth Priority Hierarchy** (`references/consistency-checklist.md` Section 3) and output an **`Authoritative Revision Patch (Final Effective Override)`** providing complete, clean replacement text for each failing passage and confirming re-verification to `PASS`.

---

## 5. Length Budget & Output Quality Redlines

1. **Total Package Budget**: Keep the entire output (Parts 1–7 combined) within **4,500–6,800 words (~6,500–10,500 tokens)**. Stay crisp, dense, and non-repetitive so even 5–6 player `hard` or `supernatural` scenarios finish cleanly (`stop`) well under 16K output tokens with zero truncation.
2. **Zero-Duplication Discipline**:
   - Keep Part 1 table cells concise (≤18 words per cell).
   - Part 3 Host Guide round schedules cite clue IDs ONLY—full clue prose appears once in Part 5.
   - Part 6 Proof Chain cites `C-XX` and `Pi Booklet` IDs—never copy-paste full clue cards.
3. **Clean Finished Output**: Write in natural, clean English throughout. Do **NOT** echo template helper blockquotes, word-count hints (e.g., `(200–300 words)`), or placeholders (`[Fill in...]`, `TBD`) into the generated game.
