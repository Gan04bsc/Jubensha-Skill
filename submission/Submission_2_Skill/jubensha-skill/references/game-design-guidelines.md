# Game Design Guidelines & Parameter Mapping

This reference defines the reusable design rules for `SKILL.md`, ensuring that any valid user input produces a **playable, tone-faithful, structurally theme-integrated, logically fair, physically grounded, and replayable** Jubensha-style mystery game.

---

## 1. Quantitative Input-to-Structure Mapping

During **Stage 1 (Parameter Binding)**, convert the user's input fields into binding structural quotas:

### 1.1 Player Count (`number_of_players`)
- **4 Players**: Tight high-stakes chamber mystery; all 4 players must be deeply entangled in the central incident, with **at least 3 plausible suspects**.
- **5 Players**: Balanced classic structure; **3–4 plausible suspects**, with at least 1 hidden alliance or sharp conflict of interest.
- **6 Players**: Ensemble web; **at least 4 plausible suspects** and 2 interwoven secondary secrets, **provided every secondary thread intersects the central timeline, physical evidence, or a suspect's alibi—zero isolated subplots**.

### 1.2 Playing Time (`expected_playing_time`) → Rounds & Clue Quotas

| Playing Time | Recommended Structure | Core Clues | Red Herrings / Misleading Clues | Pacing Profile |
| :--- | :--- | :---: | :---: | :--- |
| `60-90 min` | 2 investigation rounds + 1 final accusation round | 6–8 | 1–2 | Tight, fast-moving focus on one sharp core mystery |
| `90-120 min` *(default)* | 3 investigation rounds + 1 final accusation round | 8–10 | 2 | Full three-act escalation with a mid-game reframing twist |
| `120-180 min` | 4 investigation rounds + 1 final accusation round | 10–12 | 2–3 | Multi-layered secrets, shifting alliances, and deeper deduction |

*(Length guardrail: Keep total clues—core plus red herrings—within **8–13 total cards** and stay within the 4,500–6,800 word budget so ≤70B LLMs never truncate.)*

### 1.3 Difficulty & Tone Fidelity (`difficulty`, `tone`)

| Difficulty | Clue Directness | Lie & Omission Complexity | Twist Requirement |
| :--- | :--- | :--- | :--- |
| `easy` | Key clues point cleanly to the timeline and mechanism | 1–2 characters hide minor secrets; culprit tells few lies | 1 clear late-stage reveal |
| `medium` *(default)* | Requires combining 2–3 clues to break an alibi or trick | 2–3 characters lie or hold reasonable misunderstandings; 2 red herrings | At least 1 mid-game reveal that reframes Round 1 assumptions |
| `hard` | Requires cross-checking timestamps, physical constraints, and testimony gaps | Multiple characters lie for distinct motives; includes tampered or double-layered evidence | At least 2 structural reframings while remaining 100% fairly deducible |

- **Tone Fidelity Rule**: Never default to a generic grim murder thriller when `tone` requests something else. For example, if `tone` specifies `"dark comedy"` or `"absurd"`, design an appropriately comedic/farce-ready central incident (e.g., a prized stolen item, faked disappearance, comical cover-up, or ridiculous academic/bureaucratic scandal), witty secrets, and escalating misunderstandings rather than a grim bloodshed plot.

### 1.4 Worldview, Isolation, Energy & On-Site Forensics Baseline (`supernatural_mode`)
- **`realistic`**: Every anomaly, mechanism, communication, and clue MUST obey strict real-world physics and on-site capabilities.
  - *Isolation & Headcount*: If the site is snowed-in, storm-locked, or stalled at sea, NO external police, coroner, or rescue team arrives mid-game; NO character escapes without an accounted-for vessel/route; and if an NPC is listed as ashore/off-site, that NPC cannot speak on the local intercom.
  - *Power & Comms*: Once mains power or external phone lines fail at time `T`, NO mains-only device works without explicit battery/UPS/generator backing, and NO character may place an external call after `T` on a dead line!
  - *On-Site Observability (No Instant Forensics)*: Inside a cut-off site with no forensics lab, clues MUST rely on directly observable physical/documentary traces (handwriting, footprints, timestamps, logs, missing inventory, odor, torn paper, bruises, visible tampering)—NEVER invoke impossible instant `"DNA match"`, `"lab toxicology"`, or `"coroner autopsy"` results before rescue arrives!
- **`pseudo_supernatural` *(default)***: Atmosphere, local rumors, and subjective fear may feel intensely eerie or uncanny, **but every uncanny phenomenon introduced in Part 2 or Part 3.1 MUST receive a 100% mundane, physically valid explanation in Part 6** obeying all isolation, power/comms, and on-site observability rules above.
- **`supernatural`**: Genuine supernatural or anomalous physical phenomena are permitted, **but their exact trigger conditions, hard limitations, and observable physical byproducts MUST be locked in Part 1 and fully deducible from player-visible clues**. Never invent a surprise supernatural power at the end (*deus ex machina*), and never let a pre-event clue describe an anomaly before it occurred!

---

## 2. Structural Theme Integration Rules

The 3 `theme_items` supplied by the user must form an interlocking causal loop:
1. **Structural Quota**: At least **2 theme items** MUST serve direct structural functions in the central mechanism, motive, canonical timeline, clue chain, key secret, or final solution.
2. **Third-Item Floor**: The 3rd theme item MUST serve a clear, irreplaceable narrative, psychological, or deductive role—never a one-line decorative prop.
3. **Unrelated Illustrative Example (`Umbrella / Library Card / Debt`)**:
   - *Weak / Prohibited*: An umbrella stands in the corner; the victim carries a library card; the culprit has debt.
   - *Strong / Target*: Wet footprints and a snapped rib from the `Umbrella` pin down exact entry time and exit route (`timeline & mechanism`); checkout dates on the `Library Card` expose a secret rendezvous that breaks an alibi (`clue & relationship`); `Debt` drives both the culprit's motive and an innocent suspect's panicked ledger tampering that creates a fair red herring (`motive & red herring`).

---

## 3. Engagement & Solvability Guardrails

Every generated game MUST satisfy all eight engineering guardrails:

1. **Multi-Suspect Architecture**: At least 3 characters must hold a plausible motive, an unverified time gap, or suspicious conduct during the incident window.
2. **Mandatory Core-Loop Binding (Zero Filler Roles)**:
   - Every character (`P1`–`PN`) MUST declare an **Irreplaceable Contribution to the Central Mystery** in Part 1.4: at least **1 objective sighting, testimony, or physical fact** missing from other players that directly resolves the incident timeline, validates the mechanism, or breaks a suspect's alibi—plus 1 personal secret and ≥2 concrete reasons to confront or trade with specific named players.
3. **No-Culprit-Only-Evidence Rule (Solvability Floor)**:
   - Any **decisive clue** required to identify the culprit, expose the core mechanism, or refute the culprit's alibi **MUST NEVER be restricted to `culprit-private only`**. It must be public, discoverable at a shared search location, or held by a non-culprit player.
4. **Strict Monotonic Causality**:
   - Every cause, trigger, warning, or motive event MUST carry an earlier timestamp than the action it triggers (e.g., an 02:14 call cannot motivate a 01:40 crime; a note dated "yesterday" cannot describe an anomaly created "today").
5. **Pair-Locked Agreements & Knowledge Hygiene**:
   - Whenever two characters share a shift swap, secret alliance, or conversation, lock the exact slot direction (`Old Slot → New Slot`) and mutual awareness (`Both agreed` vs. `Unilateral alteration`) in Part 1.2 so neither booklet contradicts the other or itself.
   - A character's **Forbidden Keywords** (Part 1.5) must list ONLY facts unknown to them (held by other characters or future clues)—NEVER their own secret, crime, weapon, or co-conspirator.
   - Character Booklet **Section 7 (`Reasons to Interact`)** may reference ONLY facts that character ALREADY knows at game start—never leak another player's private phone call, a hidden victim's name, or an unrevealed Round 2–3 clue!
6. **Conflicting Individual Objectives**:
   - Assign every character 1 Primary Objective + 1 Secondary Objective creating genuine table tension (expose truth vs. protect an ally, conceal an old scandal, recover an item, clear suspicion, steer the vote, protect institutional reputation).
7. **Staged Information Reframing & Fair Red Herrings**:
   - Round 2+ MUST introduce at least 1–2 clues that **reframe the surface meaning of Round 1 facts**, foreshadowed earlier.
   - Every red herring must stem from an innocent secret, misunderstanding, or coincidence that remains **100% compatible with the true timeline** once exposed.
8. **Entity, Headcount & Attribute Lock**:
   - Character names, role IDs (`P1`–`PN`), exact on-site headcount arithmetic (`living + deceased + missing = Total`), NPC status/location, and physical attributes (shoe size, signature count, badge code, shift hour) must remain strictly identical across Parts 1–6.

---

## 4. Mutually Exclusive Multiple Endings & 3-Step DM Resolution

1. **Fixed Truth, Branching Outcomes**: Keep the central truth single and fixed, while branching into **at least 3 distinct endings** (`Ending A`, `Ending B`, `Ending C`) based on player decisions.
2. **Mutually Exclusive & Collectively Exhaustive Triggers (Zero Overlap)**:
   - Model the endgame using two binary axes:
     - **Vote A (Final Accusation)**: `Correct` vs. `Incorrect / Tie`
     - **Vote B (Key Final Decision)**: `Option A` vs. `Option B`
   - Map all 4 logical combinations unambiguously:
     - `Vote A = Correct AND Vote B = Option A` → **Ending A**
     - `Vote A = Correct AND Vote B = Option B` → **Ending B**
     - `Vote A = Incorrect/Tie (regardless of Vote B)` → **Ending C** *(NEVER write `OR Vote B = Any`, which creates a boolean overlap!)*
3. **Mandatory 3-Step DM Resolution Protocol (Host Guide Section 3.3)**:
   - **Step 1**: Match Vote A + Vote B to the unique Story Ending and read its ending narrative.
   - **Step 2**: Check each player's (`P1`–`PN`) Primary and Secondary Objective against objective pass/fail criteria.
   - **Step 3**: Declare winners cleanly—supporting a single winner, multiple co-winners, ending-dependent winners, and a clearly defined no-clear-winner condition.
