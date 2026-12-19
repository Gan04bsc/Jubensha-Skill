# Jubensha-Skill

NLP Course Group Project: A plain-text, model-agnostic LLM Skill (`jubensha-generator`) for generating 4–6 player Jubensha-style mystery games (plus 1 independent non-player DM).

- **Selected Theme Set**: `15 — Duty Rota / Unknown Number / One Person Too Many`
- **Game Concept (Q3)**: *The Seventh Shift* (`pseudo_supernatural`, 5 players, blizzard-isolated mountain sanatorium)

---

## 1. Deliverables vs. Internal Files

### Final Deliverables (`submission/`)

| Item | Path | Notes |
| :--- | :--- | :--- |
| **Submission 1: Group Report** | [`submission/Submission_1_Group_Report.md`](submission/Submission_1_Group_Report.md) | English report (`Q1`–`Q7`, 3,878 words). Add group member names/IDs on cover and export to PDF/DOCX if required. |
| **Submission 2: Skill Directory** | [`submission/Submission_2_Skill/jubensha-skill/`](submission/Submission_2_Skill/jubensha-skill/) | Identical mirror of root [`jubensha-skill/`](jubensha-skill/). Contains only the 5 permitted Markdown files (`SKILL.md`, `references/`, `assets/`). |
| **Submission 3: Final Input & Game** | [`submission/Submission_3_Final_Input_and_Game/final-input.md`](submission/Submission_3_Final_Input_and_Game/final-input.md)<br>[`submission/Submission_3_Final_Input_and_Game/final-generated-game.md`](submission/Submission_3_Final_Input_and_Game/final-generated-game.md) | Complete 8-field input + verbatim output (*The Seventh Patient*, 8,452 words, `qwen4-35b-a3b`, 27.5/30). Do not manually edit game prose. |

### Internal Repository Files (Do Not Submit)

| Path | Purpose |
| :--- | :--- |
| `README.md`, `.gitignore` | Repository guide and Git ignore rules. Do not include in Submission 2. |
| `project-notes/` | Development plan, `v1`–`v4` evaluation reports, and 20 raw test outputs in `project-notes/test-runs/`. |

### Repository Layout

```text
Jubensha-Skill/
├── README.md
├── jubensha-skill/                           # Pure Markdown Skill source (5 files only)
│   ├── SKILL.md
│   ├── references/
│   │   ├── game-design-guidelines.md
│   │   └── consistency-checklist.md
│   └── assets/
│       ├── canon-blueprint-template.md
│       └── game-output-template.md
├── submission/                               # Ready-to-submit deliverables
│   ├── Submission_1_Group_Report.md
│   ├── Submission_2_Skill/jubensha-skill/
│   └── Submission_3_Final_Input_and_Game/
│       ├── final-input.md
│       └── final-generated-game.md
└── project-notes/                            # Internal evaluation archive (v1–v4)
```

---

## 2. How to Run the Skill

The Skill requires no scripts, tools, plugins, or vendor-specific features, and targets general-purpose instruction-following LLMs of roughly **70B parameters or fewer**.

### Input Contract (8 Fields)

| Field | Status | Accepted Values | Default / On Missing |
| :--- | :--- | :--- | :--- |
| `theme_items` | Required | Exactly 3 non-empty items | Refuses generation |
| `number_of_players` | Required | `4`, `5`, or `6` (excludes DM) | Refuses generation |
| `setting` | Required | Free text | Refuses generation |
| `tone` | Required | Free text | Refuses generation |
| `difficulty` | Optional | `easy` / `medium` / `hard` | `medium` |
| `supernatural_mode` | Optional | `realistic` / `pseudo_supernatural` / `supernatural` | `pseudo_supernatural` |
| `expected_playing_time` | Optional | `60-90 min` / `90-120 min` / `120-180 min` | `90-120 min` |
| `special_requirements` | Optional | Free text | `none` |

### Execution Steps

1. **Load Skill Context (System Prompt)**: Concatenate all 5 files from `jubensha-skill/` in order:
   1. `SKILL.md`
   2. `references/game-design-guidelines.md`
   3. `references/consistency-checklist.md`
   4. `assets/canon-blueprint-template.md`
   5. `assets/game-output-template.md`
   Add a brief directive to execute all 7 stages and output Parts 1–7 in a single uninterrupted response.
2. **Send User Input**: Paste any valid 8-field input into the user message (see test cases below).
3. **Recommended Inference Parameters**:
   - `max_tokens`: `>= 16000` (complete output typically uses 10,000–15,000 tokens)
   - `temperature`: `0.6–0.7`
   - `stream`: `true` (recommended for API runs to prevent 120s gateway timeouts)
   - Standard non-thinking mode (e.g., `enable_thinking: false` on Qwen; `thinking: {"type": "disabled"}` on DeepSeek)
   - Pass API keys via environment variables only; never commit keys to this repository.

<details>
<summary>Standard Test Inputs (Tests 1–4, click to expand)</summary>

**Test 1 — Baseline / Final Input (5p, Sanatorium, `pseudo_supernatural`, `medium`, `90-120 min`)**
```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 5
setting: The night-shift ward of a remote, snowed-in mountain valley sanatorium completely cut off from the outside world by a blizzard
tone: Oppressive, eerie psychological horror and suspense with late-night rules-horror atmosphere and rigorous deduction
difficulty: medium
supernatural_mode: pseudo_supernatural
expected_playing_time: 90-120 min
special_requirements: Every player must hold a hidden motive or personal secret; at least one character must have secretly swapped a night-shift slot around the time of the incident; endings must include opposing paths of exposing the truth versus covering up the secret.
```

**Test 2 — Unseen Simulation (4p, Overnight Ferry, `realistic`, `hard`, `60-90 min`, no murder)**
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

**Test 3 — 6-Player Contrast Tone (6p, University Dorm, `realistic`, `medium`, `120-180 min`, dark comedy)**
```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 6
setting: A university finals-week study hall and dormitory management building locked down during a late-night power outage
tone: Absurd, brisk dark-comedy mystery packed with escalating misunderstandings and twists
difficulty: medium
supernatural_mode: realistic
expected_playing_time: 120-180 min
special_requirements: Include one secret alliance hidden from the rest of the group; at least one character's deliberate lie and another character's reasonable misunderstanding must trigger a comedic chain reaction.
```

**Test 4 — Rule-Bound Supernatural (5p, Arctic Station, `supernatural`, `hard`, `90-120 min`)**
```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 5
setting: An isolated Arctic meteorological monitoring station cut off from outside contact during polar-night shift handover
tone: Claustrophobic, icy, restrained sci-fi horror suspense
difficulty: hard
supernatural_mode: supernatural
expected_playing_time: 90-120 min
special_requirements: One anomalous physical or supernatural phenomenon is permitted, but its exact trigger conditions and objective physical traces must be 100% deducible from player clues—never explained by last-minute mysticism.
```

</details>

---

## 3. How to Evaluate Outputs

Score each generated game against the course **Section 11 B1–B6 rubric (30 marks total)** rather than relying solely on the model's Part 7 self-audit:

| Criterion | Max | What to Verify |
| :--- | :---: | :--- |
| **B1. Theme Integration** | 5 | All 3 theme items present; at least 2 hold structural roles (mechanism, timeline, alibi, clues, solution). |
| **B2. Constraint Satisfaction & Completeness** | 5 | Player count, setting, tone, difficulty, duration, `supernatural_mode`, and `special_requirements` met; Parts 1–7 complete (`finish_reason=stop`). |
| **B3. Logical Consistency** | 7 | Single truth, monotonic timeline, compatible locations/relationships, intact knowledge boundaries, paired lies vs. accidental bugs, physical realism. |
| **B4. Solvability & Fairness** | 5 | Central truth deducible strictly from player-visible clues; zero solution-only premises; zero culprit-only decisive clues; timeline-compatible red herrings. |
| **B5. Playability & Engagement** | 5 | Zero filler players (each has an irreplaceable core-loop piece), >=3 suspects, conflicting objectives, mid-game reframing, mutually exclusive endings. |
| **B6. Narrative Quality** | 3 | Clear, cohesive English prose; minimal repetition; foreshadowed twists; no placeholders. |

### Key Manual Audit Checks

1. **Completeness**: `finish_reason=stop`; all Part 1 tables (`1.0`–`1.8`), Host Guide `3.3.1`–`3.3.4`, `P1`–`PN` booklets, `C-01..` clues, Solution, and Part 7 present.
2. **Causality & Timeline**: Every motive/trigger timestamp precedes its effect; Part 4 booklets and Part 5 clues match Part 1.3 Location Matrix and shift-swap directions.
3. **Isolation & Physics**: No external calls after landline cutoff, no post-blackout mains devices without backup, no impossible instant DNA/coroner reports in isolated settings.
4. **Knowledge Boundaries**: No forbidden keywords or unrevealed secrets leaked into Part 4 booklets, especially Section 7 (*Reasons to Interact*).
5. **Solvability & Endings**: Every decisive clue in Part 6.3 is public, searchable, or held by a non-culprit; Vote A x Vote B truth table maps uniquely to mutually exclusive endings.
6. **Generalization (Unseen Test)**: Changing setting, player count, tone, or `supernatural_mode` (keeping Theme Set 15) produces a genuinely distinct scenario.

---

## 4. Benchmark Summary (`v1` -> `v4`)

Full line-by-line audit logs are archived in [`project-notes/v3-v4-en-evaluation-report.md`](project-notes/v3-v4-en-evaluation-report.md).

| Test Case & Model | v1 (ZH) | v2 (ZH) | v3 (EN) | **v4 (EN Final)** | v4 Status / Tokens |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Test 1** (`qwen4-35b-a3b`, 5p Sanatorium) | 17.5 *(cut)* | 24.0 | 25.0 | **27.5 / 30** | `stop` / 13,648 |
| **Test 1** (`qwen3.8-27b`, 5p Sanatorium) | 17.5 *(skip)* | 21.5 | 22.0 | **26.5 / 30** | `stop` / 10,900 |
| **Test 1** (`deepseek-flash`, 5p Sanatorium) | — | — | 22.5 | **25.0 / 30** | `stop` / 13,769 |
| **Test 2** (`qwen4-35b-a3b`, 4p Ferry / No-Murder) | 19.5 *(cut)* | 26.0 | 25.5 | **28.5 / 30** | `stop` / 12,983 |
| **Test 3** (`qwen3.8-27b`, 6p Dorm / Dark Comedy) | 17.5 | 24.0 | 21.5 | **24.5 / 30** | `stop` / 10,267 |
| **Test 4** (`qwen4-35b-a3b`, 5p Arctic / Supernatural) | — | — | 25.5 *(cut)* | **28.0 / 30** | `stop` / 15,162 |
| **All 6 English Runs Average** | — | — | **23.7** | **26.7 / 30** | **6/6 `stop` (0% cut)** |

---

## 5. Team Compliance Rules

- **Do not manually rewrite `final-generated-game.md`**: Any content change requires editing `jubensha-skill/`, regenerating from scratch, and updating both Submission 2 and Submission 3 together (50% regeneration audit; manual edits result in 0/30 for Component B).
- **Keep `jubensha-skill/` strictly plain text**: Never add scripts, tools, `README.md`, or Theme Set 15 story material inside `jubensha-skill/` (prohibited features result in 0/35 for Component A; hard-coded stories result in 0/30 for Component C).
- **Never commit API keys**: Always pass keys via environment variables during local testing.
