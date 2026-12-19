# Adversarial 4-Step Audit, 15-Item Checklist & SSOT Repair Protocol

This reference governs **Stage 6 (Adversarial Consistency Audit)** and **Stage 7 (Authoritative SSOT Repair)** in `SKILL.md`.

> **Anti-Rubber-Stamp Warning**: General-purpose LLMs exhibit a strong "rubber-stamp bias"—marking every self-check `PASS` without checking the actual prose. To neutralize this bias, you MUST execute **all 4 concrete mechanical scans (Scans A–D)** BEFORE filling the 15-item table, actively hunting for the **Top 5 LLM Failure Traps** below. Whenever any scan detects a real flaw, you MUST mark the corresponding `CHK` item `FAIL` and output an Authoritative Revision Patch in Part 7.3. Catching and patching a genuine error is strictly superior to falsely claiming 15/15 `PASS`.

---

## 1. Stage 6 Pre-Audit: Adversarial 4-Step Mechanical Scans (Part 7.1)

Complete all four scans with explicit quotes/IDs from Parts 1–6 before filling Part 7.2:

### Scan A: Forbidden-Keyword Hygiene & Interaction-Hook Leakage Scan (Targets `CHK-06`)
1. **Forbidden-Keyword Hygiene Check**: Verify that NO character's Part 1.5 Forbidden Keywords column accidentally lists that character's OWN secret, crime, weapon, medical condition, or co-conspirator.
2. **Full-Booklet & Section-7 Leak Scan**: For each player (`P1`–`PN`), scan ALL 7 subsections of their Part 4 booklet—**especially Subsection 7 (`Reasons to Interact`)**—against their Forbidden Keywords AND against other players' unshared private facts (e.g., another player's secret phone call, an undisclosed victim name, or an unrevealed Round 2–3 clue).
- If any booklet leaks a forbidden term or tells an uninformed player to investigate a secret they do not yet know at game start, mark **`FAIL` (`CHK-06`)** immediately.

### Scan B: Cross-Document Timeline, Causal-Order, Swap-Direction & Attribute Lock (Targets `CHK-01`, `CHK-02`, `CHK-04`, `CHK-05`, `CHK-12`, `CHK-14`)
Perform **all four** mechanical cross-checks:
1. **Monotonic Causality Check**: Verify every cause/motive trigger precedes its effect in timestamp order (e.g., no 02:14 call triggering a 01:40 crime; no note dated "yesterday" describing an event from "today").
2. **Part 4 Booklets vs. Part 1.3 Matrix & Two-Party Agreement Lock**: Verify timestamps, locations, travel feasibility, mutual sightings, and NPC locations (e.g., a missing NPC cannot be brought into the Common Room in P5's booklet yet remain missing in Round 3). For any shift swap or agreement, verify BOTH booklets and the rota clue agree on exact slot direction (`Old → New`) and mutual awareness (no booklet saying `"I agreed"` in Section 2 and `"I was unaware"` in Section 3).
3. **Part 5 Clues & Part 6 Solution vs. Part 1.3 & Physical Attributes**: Verify every clue timestamp, count (e.g., "only one signature" vs. "second signature handwriting"), size, badge/phone number, and cabinet-access rule matches Part 1.3 and supports—never accidentally excludes—the culprit or suspect in Part 6.
4. **Global Entity-Name & Subject–Object Lock**: Verify all player names/IDs (`P1`–`PN`) and NPC names match identically across Parts 1.1, 1.4, 2, 3.3, 4, 5, and 6 (zero swapped culprit/victim statements, zero stray placeholder aliases).
- Any discrepancy MUST be marked **`FAIL`** on the corresponding `CHK` item.

### Scan C: Opening-Anomaly Payoff, Evidence Accessibility & Physical/Infrastructure Reality Check (Targets `CHK-01`, `CHK-03`, `CHK-08`, `CHK-09`, `CHK-10`)
Perform **all three** mechanical checks:
1. **Opening Anomaly Payoff**: List EVERY eerie or unexplained detail introduced in Part 2 and Part 3.1 (headcount anomaly, locked doors, power loss, odd calls/sounds, footprints, missing items) and confirm 1-to-1 explanation in Part 6.4 under `supernatural_mode`.
2. **Non-Culprit Evidence Accessibility**: List every decisive clue ID cited in Part 6.3 (Proof Chain), confirm it exists in Part 5 with identical ownership, and confirm **ZERO decisive clues are restricted to `culprit-private only`**.
3. **Headcount Arithmetic, Dead-Infrastructure & No-Instant-Forensics Check**:
   - **Headcount math**: Verify `N players + M named on-site NPCs = Total` matches exact living/deceased/missing counts in Parts 1.0, 2, 3.1, and 5 (and no off-site/ashore NPC speaks on a local intercom).
   - **Power & comms**: If Part 1.0 declares landlines/phones dead or power cut at time `T`, verify ZERO Character Booklets describe placing a phone call or using mains-only devices after `T` without an explicit functioning backup locked in Part 1.0.
   - **On-site observability**: In an isolated site with no forensics lab, verify ZERO clues claim impossible instant `"DNA match"`, `"toxicology lab"`, `"police coroner"`, or mid-game rescue arrivals.

### Scan D: Ending Boolean Exclusivity, Tone Fidelity & Host Guide 3.3 Completeness (Targets `CHK-13`, `CHK-15`)
- **Boolean Exclusivity**: Enumerate all 4 combinations of **Vote A (Correct / Incorrect or Tie)** × **Vote B (Option A / Option B)** and confirm each maps uniquely to **exactly 1 ending** (confirm Ending C uses `Incorrect/Tie (regardless of Vote B)`, NEVER `OR Vote B = Any`).
- **Host Guide 3.3 Completeness**: Confirm `3.3.1` Procedure, `3.3.2` Step 1 full Ending narratives, `3.3.3` Step 2 Objective Verification Table, and `3.3.4` Step 3 Winner Determination Rules are ALL present.
- **Tone & Cleanliness**: Confirm the central incident and prose match the user's requested `tone`, and zero template helper blockquotes or placeholders leaked into the text.

---

## 2. 15-Item Observable Consistency Checklist (Part 7.2)

Score all 15 items strictly from the evidence uncovered in Scans A–D (**if Scans A–D found ANY flaw, mark the matching `CHK` item `FAIL`**):

| ID | Check Item | Observable Pass Criterion |
| :---: | :--- | :--- |
| **CHK-01** | **Single Central Truth, Headcount & Entity Lock** | Exactly one central truth; exact headcount arithmetic (`N players + M on-site NPCs`) and entity names/statuses match across Parts 1–6 (zero ghost NPCs, zero swapped culprit/victim statements). |
| **CHK-02** | **Incident Timing & Monotonic Causality** | Central incident window matches everywhere, and every cause/trigger strictly precedes its effect chronologically. |
| **CHK-03** | **Method, Sequence & Infrastructure/Physics Realism** | Mechanism, causal sequence, power/dead-phone limits, isolation, on-site observability (no impossible DNA/coroner), and `supernatural_mode` boundaries hold globally. |
| **CHK-04** | **Location, Contact & NPC Status Compatibility** | Scan B passes: zero teleportation, zero simultaneous dual locations, feasible travel, valid contact channels, and consistent NPC locations/status. |
| **CHK-05** | **Relationship & Identity Consistency** | Public/hidden relationships, roles, access permissions, and names (`P1`–`PN`, NPCs) are consistent and plausible everywhere. |
| **CHK-06** | **Knowledge Boundaries & Interaction-Hook Integrity** | Scan A passes: clean non-self Forbidden Keywords, zero forbidden leaks, and zero premature secrets in Section 7 Interaction Hooks. |
| **CHK-07** | **Intentional Lies vs. Accidental Contradictions** | Every factual discrepancy in a booklet is explicitly paired as a deliberate lie or reasonable misunderstanding in Part 1.5 and Part 4. |
| **CHK-08** | **Essential Evidence Accessibility** | Scan C passes: all decisive evidence is available to players, and zero decisive clues are `culprit-private only`. |
| **CHK-09** | **Major Clues & Opening Anomalies Explained** | Scan C passes: every opening anomaly from Parts 2–3 and every core clue from Part 5 is resolved in Part 6. |
| **CHK-10** | **Zero Solution-Only Dependencies** | Every step in Part 6.3 (Proof Chain) explicitly cites player-visible `C-XX` clues or `Pi Booklet` facts—zero hidden assumptions introduced only in Part 6. |
| **CHK-11** | **Red-Herring Compatibility** | Every red herring remains 100% compatible in time, space, and causality with the true timeline once resolved. |
| **CHK-12** | **Cross-Booklet & Two-Party Agreement Compatibility** | Mutual sightings, shift-swap directions, mutual awareness, and handoffs match cleanly across all booklets (excluding logged lies/misunderstandings). |
| **CHK-13** | **Booklets, Host Guide 3.3 & Ending Exclusivity** | Scan D passes: all 4 blocks of Host Guide 3.3 are complete, objectives align with booklets, and ending triggers are mutually exclusive and exhaustive. |
| **CHK-14** | **Booklets, Clue Attributes & Solution Alignment** | Scan B passes: all physical attributes/counts/timestamps in Part 5 and objective experiences in Part 4 align with Part 6; zero filler roles. |
| **CHK-15** | **Theme Integration, Tone Fidelity & Clean Output** | All 3 `theme_items` are structurally integrated (≥2 structural + 1 irreplaceable), `tone` and `special_requirements` are honored, and prose is clean English with zero placeholders or echoed template instructions. |

---

## 3. Single Source of Truth (SSOT) Repair Protocol (Part 7.3)

Whenever Scans A–D or `CHK-01`–`CHK-15` produce one or more `FAIL` entries, immediately execute targeted repairs in Part 7.3 using this strict authority hierarchy:

### 3.1 Authority Priority Hierarchy (Who Wins a Conflict)
1. **Level 1 (Highest)**: User Input Contract (`theme_items`, `number_of_players`, `setting`, `tone`, `difficulty`, `supernatural_mode`, `expected_playing_time`, `special_requirements`).
2. **Level 2**: Part 1.1 Central Truth Lock (truth, culprit/hidden cause, victim/target, motive, mechanism, exact time & location).
3. **Level 3**: Parts 1.2–1.7 Canonical Blueprint Tables (Master Timeline, Location Matrix, Character Matrix, Knowledge Ledger, Clue Registry, Ending Truth Table).
4. **Level 4**: Parts 2, 3, and 6 (Game Overview, Host Guide, Final Solution).
5. **Level 5 (Lowest)**: Parts 4 and 5 (Character Booklets and Clue Card prose).

> **SSOT Iron Rule**: Lower levels ALWAYS yield to higher levels. If a Character Booklet or Clue Card contradicts the Location Matrix or Part 1.0 Physics Baseline, **patch the Booklet/Clue to match Part 1**. Modify a higher-level table ONLY when that table violates Level 1 user constraints or creates an unsolvable deadlock (e.g., a decisive clue mistakenly set to culprit-private or reversed causality), and cascade the patch to all downstream references.

### 3.2 Mandatory Repair Patch Format
If ANY `FAIL` exists, output the following block in Part 7.3:

- **`Authoritative Revision Patch (Final Effective Override)`**
  - For each failure, provide:
    - **Patch #1 (`CHK-XX`)**
    - **Conflict Location**: `[Exact Part / Section / Character or Clue ID]`
    - **Root Cause**: `[1-sentence explanation]`
    - **Final Effective Replacement Text**: `[Complete, clean, drop-in replacement text that fully eliminates the contradiction]`
  - Conclude with: **`Re-Verification Confirmation: With the above Authoritative Revision Patches applied, all previously FAIL items re-verify as PASS.`**
