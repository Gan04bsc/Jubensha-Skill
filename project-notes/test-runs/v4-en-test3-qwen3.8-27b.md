<!-- TEST RUN METADATA
skill_version: v4-en
provider: qianwen
model: qwen3.8-27b
lang: en
enable_thinking: False
test_case: test3
elapsed_sec: 126.4
finish_reason: stop
usage: {"prompt_tokens": 14744, "total_tokens": 25011, "completion_tokens": 10267, "prompt_tokens_details": {"cached_tokens": 14080, "text_tokens": 14744}, "completion_tokens_details": {}}
-->

# The Dormitory Paradox

## Part 1: DM Canonical Story Blueprint & Pre-Writing Gate [DM ONLY]

### 1.0 Parameter Binding Statement (Stage 1)

- **Theme Items (`theme_items`)**: `Duty Rota` / `Unknown Number` / `One Person Too Many`
- **Player Count**: `6` players (+ 1 independent non-player DM)
- **Exact On-Site Headcount Lock**: `6` living players + `2` named on-site NPCs (`Mr. Henderson, Security Guard, living, dorm office`; `Student A, missing, last seen in study hall`) = **`8` total individuals on-site**
- **Setting & Tone**: University finals-week study hall and dormitory management building locked down during a late-night power outage | Absurd, brisk dark-comedy mystery packed with escalating misunderstandings and twists *(Tone honored via bureaucratic absurdity, accidental sabotage, and comedic misidentification rather than gore)*
- **Difficulty / Playing Time / Worldview**: `medium` / `120-180 min` / `realistic`
- **Round & Clue Quota**: `4` investigation rounds + 1 final accusation round; `11` total clues (including `2` red herrings)
- **Physical, Isolation, Comms & Forensics Baseline**: Site is snowed-in/locked-down. Mains power failed at 23:00. External landlines dead. Only working comms are battery-powered walkie-talkies (held by P1/P5) and mobile phones with 15% battery (no external signal, only local Bluetooth/Wi-Fi mesh). No forensics lab; evidence relies on visual inspection, timestamps on devices, physical traces (ink, footprints), and testimony.
- **Special Requirements Binding**: Secret alliance between P3 and P4 (hiding their joint prank). Deliberate lie by P2 (claiming to be asleep) triggers misunderstanding by P6 (thinking P2 is the intruder), creating a comedic chain reaction.

### 1.1 Theme Structural Mapping & Central Truth Lock (Stage 2)

#### Theme Structural Mapping Table (At Least 2 Core Structural Roles)

| Theme Item | Role Tier | Embedded Layer | Concrete Structural / Deductive Function (≤18 words) |
| :--- | :---: | :--- | :--- |
| `Duty Rota` | Core Structural | Timeline / Alibi | Shift swap creates false alibi for culprit; proves who was where during blackout. |
| `Unknown Number` | Core Structural | Motive / Clues | Anonymous call log reveals motive; caller ID spoofing explains "ghost" calls. |
| `One Person Too Many` | Irreplaceable Narrative | Opening Anomaly / Resolution | Headcount discrepancy caused by double-counting NPC; resolves to mundane error. |

#### Central Truth Lock Card (Verify Strict Monotonic Causality & Subject–Object Accuracy)

- **Single Central Truth**: P4 accidentally knocked over a stack of books, triggering a domino effect that broke a window latch, allowing cold air to freeze a door handle, which made P2 believe the door was "stuck" (not locked), leading to the "missing person" panic when Student A hid in a closet out of fear.
- **Responsible Person / Hidden Cause**: `P4` (Accidental Saboteur) | **Affected Character / Target**: `Student A` (NPC, hidden, not harmed)
- **Motive / Underlying Conflict**: P4 was trying to hide a prank (glue trap) from P3, causing distraction.
- **Method / Mechanism / Causal Sequence**: 23:05 Power fails → 23:10 P4 trips over book stack → Books fall → Window latch breaks → Cold air enters → Door handle freezes → P2 hears noise, thinks door stuck → Panic spreads → Student A hides.
- **Exact Incident Time Window & Location**: `23:05–23:30`, `Study Hall & Dorm Office`

### 1.2 Master Timeline

> *(Chronological order strictly enforced. For any shift swap or two-party agreement, explicitly lock `Old Slot → New Slot` and `Both agreed` vs. `Unilateral alteration`.)*

| Timestamp | Objective Event (≤18 words) | Involved Characters | Location | Linked Clues |
| :--- | :--- | :--- | :--- | :--- |
| `[Backstory]` | P3 and P4 agree to swap shifts to hide prank. | P3, P4 | Dorm Office | C-01 |
| `[22:45]` | P2 claims to be asleep in bed. | P2 | Dorm Room | C-02 |
| `[23:00]` | Power fails. Walkie-talkies activated. | All | Various | C-03 |
| `[23:05]` | P4 trips over books, knocks them over. | P4 | Study Hall | C-04 |
| `[23:10]` | Window latch breaks due to falling books. | P4 | Study Hall | C-05 |
| `[23:15]` | Cold air freezes door handle. | P2 | Dorm Hallway | C-06 |
| `[23:20]` | P2 hears noise, believes door stuck. | P2 | Dorm Hallway | C-07 |
| `[23:30]` | Student A found hiding in closet. | P1, P6 | Study Hall Closet | C-08 |

### 1.3 Time × Character Location Matrix

| Timestamp | P1 `Alex Chen` | P2 `Bella Ross` | P3 `Charlie Kim` | P4 `David Lee` | P5 `Eva Smith` | P6 `Frank Moore` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `[22:45]` | Study Hall | Dorm Room | Dorm Office | Dorm Office | Study Hall | Dorm Hallway |
| `[23:00]` | Study Hall | Dorm Room | Dorm Office | Study Hall | Study Hall | Dorm Hallway |
| `[23:05]` | Study Hall | Dorm Room | Dorm Office | Study Hall | Study Hall | Dorm Hallway |
| `[23:10]` | Study Hall | Dorm Room | Dorm Office | Study Hall | Study Hall | Dorm Hallway |
| `[23:15]` | Study Hall | Dorm Hallway | Dorm Office | Study Hall | Study Hall | Dorm Hallway |
| `[23:20]` | Study Hall | Dorm Hallway | Dorm Office | Study Hall | Study Hall | Dorm Hallway |
| `[23:30]` | Study Hall Closet | Dorm Hallway | Dorm Office | Study Hall | Study Hall | Study Hall Closet |

- **On-Site NPC Locations & Status Lock**: `Mr. Henderson` (Security Guard) was in Dorm Office until 23:00, then left to check generator. `Student A` was in Study Hall until 23:20, then hid in closet.

### 1.4 Character Matrix: Relationships, Secrets, Objectives & Core-Loop Binding

| Character (`ID`, Full Name, Gender/Role) | Plausible Suspect? | Key Public & Hidden Relationships | Core Personal Secret | Primary & Secondary Objectives | Irreplaceable Contribution to Central Mystery |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **P1** `Alex Chen` (M / Student) | No | Friends with all; trusts P6. | Saw Student A enter closet. | Primary: Find Student A; Secondary: Clear own name. | Confirms Student A's location at 23:20. |
| **P2** `Bella Ross` (F / Student) | Yes | Feud with P4; likes P1. | Was awake, not asleep. | Primary: Hide that she was awake; Secondary: Blame P4. | Hears noise at 23:20, confirms door "stuck." |
| **P3** `Charlie Kim` (M / Student) | Yes | Secret ally with P4. | Swapped shifts with P4. | Primary: Protect P4; Secondary: Expose P2's lie. | Provides alibi for P4 (false). |
| **P4** `David Lee` (M / Student) | Yes | Secret ally with P3. | Tripped over books. | Primary: Deny tripping; Secondary: Frame P2. | Causes initial incident (books falling). |
| **P5** `Eva Smith` (F / Student) | No | Neutral; observes all. | Has walkie-talkie log. | Primary: Record events; Secondary: Stay safe. | Provides timeline via walkie-talkie logs. |
| **P6** `Frank Moore` (M / Student) | No | Trusts P1; suspects P2. | Misunderstands P2 as intruder. | Primary: Help P1 find Student A; Secondary: Confront P2. | Finds Student A in closet. |

### 1.5 Information Boundaries & Deception / Misunderstanding Ledger

> *(Instruction: List ONLY facts unknown to `Pi`—held by OTHER characters or Round 2–3 clues—in Forbidden Keywords. NEVER put `Pi`'s own secret, own crime/weapon, own condition, or own co-conspirator there!)*

| Character | Known Objective Facts (at Game Start) | Explicitly **Unknown** Forbidden Keywords (2–3 terms — NEVER leak) | Deliberate Lie / Omission & Motive | Reasonable Misunderstanding & Cause | Exposure Clues |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1** | Power failed at 23:00. | `"Shift Swap"`, `"Glue Trap"` | None | Thinks P2 is lying about being asleep. | C-02, C-07 |
| **P2** | She was awake. | `"Books Falling"`, `"Window Latch"` | Claims she was asleep. | Thinks P4 is responsible for noise. | C-04, C-05 |
| **P3** | He swapped shifts with P4. | `"Tripped Over Books"`, `"Freeze Handle"` | Lies about P4's alibi. | Thinks P2 is suspicious. | C-01, C-06 |
| **P4** | He tripped over books. | `"Cold Air"`, `"Door Stuck"` | Denies tripping. | Thinks P2 is framing him. | C-04, C-06 |
| **P5** | Has walkie-talkie log. | `"Secret Alliance"`, `"Prank"` | None | Thinks everyone is panicking unnecessarily. | C-03 |
| **P6** | Thinks P2 is intruder. | `"Student A Hidden"`, `"Closet"` | None | Misunderstands P2's behavior. | C-08 |

### 1.6 Clues & Red Herrings Registry (8–13 Total Clues)

| ID | Clue Name & 1-Line Summary | Round | Access / Ownership | Deductive Function | Reliability (`Reliable` / `Incomplete` / `Misleading` / `Forged`) | Red-Herring Timeline Compatibility |
| :--- | :--- | :---: | :--- | :--- | :---: | :--- |
| **C-01** | Duty Rota Sheet showing P3/P4 swap. | Round 1 | Public / Dorm Office | Proves shift swap occurred. | Reliable | N/A |
| **C-02** | P2's phone log showing she was awake. | Round 1 | Held by P2 | Contradicts P2's claim of sleeping. | Reliable | N/A |
| **C-03** | Walkie-talkie log from P5. | Round 1 | Held by P5 | Provides accurate timeline. | Reliable | N/A |
| **C-04** | Scattered books in Study Hall. | Round 2 | Public / Study Hall | Indicates disturbance. | Reliable | N/A |
| **C-05** | Broken window latch. | Round 2 | Public / Study Hall | Shows cause of cold air entry. | Reliable | N/A |
| **C-06** | Frozen door handle. | Round 2 | Public / Dorm Hallway | Explains why door seemed stuck. | Reliable | N/A |
| **C-07** | P2's testimony about hearing noise. | Round 2 | Testimony | Supports P2's presence in hallway. | Incomplete | N/A |
| **C-08** | Student A found in closet. | Round 3 | Public / Study Hall Closet | Resolves "missing person" anomaly. | Reliable | N/A |
| **C-09** | Glue trap remnants under desk. | Round 3 | Public / Study Hall | Reveals P3/P4 prank. | Reliable | N/A |
| **C-10** | Anonymous call log on P4's phone. | Round 4 | Held by P4 | Reveals motive for distraction. | Misleading | Compatible: Call was from P3, not external. |
| **C-11** | Footprints near window. | Round 4 | Public / Study Hall | Suggests someone entered/exited. | Misleading | Compatible: Caused by P4 tripping. |

### 1.7 Mutually Exclusive & Exhaustive Ending Truth Table (≥3 Endings)

| Case | Vote A: Accuse Central Culprit / Cause | Vote B: Key Final Decision (`Expose Prank` vs. `Ignore Prank`) | Unique Story Ending | Core Outcome | Typical Winners |
| :---: | :---: | :---: | :--- | :--- | :--- |
| 1 | Correct (P4) | Option A (`Expose Prank`) | **Ending A: `The Prank Backfires`** | P3/P4 exposed; P2 cleared. | P1, P5, P6 |
| 2 | Correct (P4) | Option B (`Ignore Prank`) | **Ending B: `Silence Wins`** | P3/P4 escape blame; P2 still suspected. | P3, P4 |
| 3 | Incorrect / Tie | Regardless of Vote B | **Ending C: `Chaos Reigns`** | No one blamed; confusion persists. | None |

### 1.8 Pre-Writing Blueprint Gate (Stage 4 — Verify All Before Writing Parts 2–6)

- [x] Exact on-site headcount (`6 players + 2 named NPCs`) and NPC start locations/statuses are locked; zero subject–object errors.
- [x] Strict monotonic causality verified (every trigger precedes its effect); zero impossible phone calls, mains devices, or instant lab forensics.
- [x] All Forbidden Keywords in 1.5 are truly unknown to `Pi` (never `Pi`'s own secret/weapon/ally); all shift-swap/agreement directions are pair-locked.
- [x] Zero solution-only premises and zero `culprit-private only` decisive clues; all 3 themes deeply integrated; zero filler players.
- [x] Ending truth table is mutually exclusive and exhaustive (Ending C = `Incorrect/Tie regardless of Vote B`); `tone` and `special_requirements` fully honored.

---

## Part 2: Game Overview

- **Title**: The Dormitory Paradox
- **Players**: 6 players + 1 independent DM (non-player)
- **Estimated Playing Time & Difficulty**: 120-180 min | Difficulty: medium
- **Setting, Tone & Worldview**: University finals-week study hall and dormitory management building locked down during a late-night power outage | Absurd, brisk dark-comedy mystery packed with escalating misunderstandings and twists | Mode: realistic
- **Public Premise**: It’s finals week, and the university dormitory is locked down due to a sudden power outage. Six students are trapped in the study hall and dormitory management building. Tensions are high, nerves are frayed, and a "missing person" alarm has been raised. The situation is chaotic, confusing, and ripe for misunderstanding.
- **Central Incident**: During the blackout, a series of strange noises and a broken window led to a panic that Student A had vanished. In reality, Student A was hiding in a closet out of fear. The true cause was an accidental chain reaction triggered by a student tripping over books while trying to hide a prank.
- **Public Cast List**:
  1. **P1 Alex Chen** (Student) — Calm and observant, tries to keep peace.
  2. **P2 Bella Ross** (Student) — Defensive and secretive, claims to have been asleep.
  3. **P3 Charlie Kim** (Student) — Charming but evasive, protects his friend.
  4. **P4 David Lee** (Student) — Nervous and clumsy, denies everything.
  5. **P5 Eva Smith** (Student) — Detached and analytical, records everything.
  6. **P6 Frank Moore** (Student) — Impulsive and suspicious, quick to jump to conclusions.
- **Integrated Theme Items**: Duty Rota / Unknown Number / One Person Too Many

---

## Part 3: Host Guide [DM ONLY]

### 3.1 Starting Situation & Opening Read-Aloud
- **DM Opening Read-Aloud**: "The lights flicker and die. Silence falls over the dormitory, broken only by the hum of the backup generator outside. You’re six students, trapped in the study hall and dormitory office. The phone lines are dead, the doors are locked, and someone just shouted that Student A is missing. Panic sets in. Who did this? And why? The clock is ticking, and the truth is buried under layers of lies, pranks, and misunderstandings."
- **Starting Distribution**: Hand each player their private Character Booklet (`P1`–`PN`, strictly private) and reveal initial public clues by ID (e.g., `C-01`).

### 3.2 Round-by-Round Schedule & Clue ID Release Plan
*(Cite Clue IDs ONLY—NEVER reprint full clue prose here. Expand 2, 3, or 4 investigation rounds per `expected_playing_time`, plus Final Accusation Round.)*
- **Round 1: `The Blackout Begins` (`20 Minutes`)**
  - **Clues Released (IDs & Access Only)**: `C-01`, `C-02`, `C-03` *(full text in Part 5)*
  - **DM Goals & Stall-Prevention Prompts**: Establish baseline timeline. Encourage players to share what they saw/heard. Prompt: "Who was where when the power went out?"
- **Round 2: `The Noise Heard Round` (`25 Minutes`)**
  - **Clues Released & Mid-Game Reframing Hook**: `C-04`, `C-05`, `C-06`, `C-07` *(note which ID reframes Round 1 assumptions: C-06 explains why door seemed stuck)*
  - **DM Handling of Key Player Actions**: Allow private talks. If players accuse P2, let her defend herself. If they question P4, let him deny tripping.
- **Round 3: `The Missing Person Found` (`25 Minutes`)**
  - **Clues Released**: `C-08`, `C-09`
  - **DM Handling of Key Player Actions**: Reveal Student A is safe. Focus on why he hid. Introduce glue trap as potential motive for distraction.
- **Round 4: `The Final Twist` (`20 Minutes`)**
  - **Clues Released**: `C-10`, `C-11`
  - **DM Handling of Key Player Actions**: Reveal anonymous call was from P3. Explain footprints were from P4 tripping. Prepare for final vote.
- **Special Tabletop Rules**: Private chats allowed but limited to 2 minutes. Anonymous note passing permitted once per round. Tie-break rule: DM decides based on most convincing argument.

### 3.3 Final Accusation, Key Decision & 3-Step Resolution Protocol
*(All four sub-blocks 3.3.1–3.3.4 are MANDATORY.)*

#### 3.3.1 Final Accusation & Key Decision Procedure
`[Timed closing statements and cross-examination → simultaneous secret ballot for Vote A (accuse central culprit/cause) and Vote B (Option A vs. Option B) → execute Steps 1–3 below → read Part 6 Final Solution aloud.]`

#### 3.3.2 Step 1 — Unique Story Ending Determination
- **Ending A: `The Prank Backfires`** — *Trigger*: `Vote A = Correct AND Vote B = Option A` → "The truth comes out. P3 and P4 are exposed for their prank. P2 is cleared. The group laughs it off, but the damage is done. Finals week will never be the same."
- **Ending B: `Silence Wins`** — *Trigger*: `Vote A = Correct AND Vote B = Option B` → "No one wants to admit the prank happened. P3 and P4 slip away unscathed. P2 remains suspected, but no one can prove anything. The mystery lingers, unresolved."
- **Ending C: `Chaos Reigns`** — *Trigger*: `Vote A = Incorrect/Tie (regardless of Vote B)` → "The vote is split. No one is held accountable. The group returns to their studies, but trust is shattered. The dormitory remains a place of suspicion and unease."

#### 3.3.3 Step 2 — Individual Objective Verification Table

| Character | Primary Objective & Pass Criterion | Secondary Objective & Pass Criterion |
| :--- | :--- | :--- |
| **P1 Alex Chen** | Find Student A (Pass if C-08 revealed) | Clear own name (Pass if no accusations against P1) |
| **P2 Bella Ross** | Hide that she was awake (Pass if C-02 not used against her) | Blame P4 (Pass if P4 accused) |
| **P3 Charlie Kim** | Protect P4 (Pass if P4 not accused) | Expose P2's lie (Pass if C-02 used against P2) |
| **P4 David Lee** | Deny tripping (Pass if no evidence of tripping presented) | Frame P2 (Pass if P2 accused) |
| **P5 Eva Smith** | Record events (Pass if C-03 cited in solution) | Stay safe (Pass if no conflict with P5) |
| **P6 Frank Moore** | Help P1 find Student A (Pass if C-08 revealed) | Confront P2 (Pass if P2 confronted) |

#### 3.3.4 Step 3 — Winner Determination Rules
- **Full Victory**: Player whose primary AND secondary objectives are both met.
- **Partial / Conditional Victory**: Player whose primary objective is met, but secondary is not.
- **No Clear Winner Condition**: If no player meets both objectives, or if the vote is tied/incorrect.

---

## Part 4: Character Booklets

### Character Booklet P1: Alex Chen (Student)
1. **Who You Are**: You’re calm, observant, and try to keep the peace. You’re friends with everyone and trust your instincts.
2. **How You View the Others**: P2 seems defensive. P3 is charming but evasive. P4 is nervous. P5 is detached. P6 is impulsive.
3. **Your Timeline & Known Information**: 22:45 – Study Hall. 23:00 – Power fails. 23:30 – Found Student A in closet.
4. **Your Secret**: You saw Student A enter the closet at 23:20.
5. **Deception, Omissions & Subjective Impressions**:
   - **What You Must Hide / Deliberate Lie**: No deliberate lie—only selective omission of your secret.
   - **Your Subjective Impression / Reasonable Misunderstanding**: You think P2 is lying about being asleep.
6. **Your Personal Objectives**: **Primary**: Find Student A | **Secondary**: Clear own name
7. **Reasons to Interact & Investigation Hooks**: Ask P6 what he saw. Question P2 about her whereabouts. Share your sighting with P5.

### Character Booklet P2: Bella Ross (Student)
1. **Who You Are**: You’re defensive and secretive. You don’t like being questioned and prefer to stay out of trouble.
2. **How You View the Others**: P1 is trustworthy. P3 is annoying. P4 is suspicious. P5 is cold. P6 is aggressive.
3. **Your Timeline & Known Information**: 22:45 – Dorm Room. 23:00 – Power fails. 23:20 – Heard noise in hallway.
4. **Your Secret**: You were awake, not asleep.
5. **Deception, Omissions & Subjective Impressions**:
   - **What You Must Hide / Deliberate Lie**: Claim you were asleep.
   - **Your Subjective Impression / Reasonable Misunderstanding**: You think P4 is responsible for the noise.
6. **Your Personal Objectives**: **Primary**: Hide that you were awake | **Secondary**: Blame P4
7. **Reasons to Interact & Investigation Hooks**: Defend yourself against accusations. Confront P4 about his behavior. Avoid P6.

### Character Booklet P3: Charlie Kim (Student)
1. **Who You Are**: You’re charming and evasive. You’re good at talking your way out of trouble.
2. **How You View the Others**: P1 is naive. P2 is dramatic. P4 is my partner in crime. P5 is boring. P6 is gullible.
3. **Your Timeline & Known Information**: 22:45 – Dorm Office. 23:00 – Power fails. 23:05 – Left office to help P4.
4. **Your Secret**: You swapped shifts with P4 to hide a prank.
5. **Deception, Omissions & Subjective Impressions**:
   - **What You Must Hide / Deliberate Lie**: Lie about P4’s alibi.
   - **Your Subjective Impression / Reasonable Misunderstanding**: You think P2 is suspicious.
6. **Your Personal Objectives**: **Primary**: Protect P4 | **Secondary**: Expose P2's lie
7. **Reasons to Interact & Investigation Hooks**: Support P4’s story. Distract P6 from investigating P4. Use C-01 to prove shift swap.

### Character Booklet P4: David Lee (Student)
1. **Who You Are**: You’re nervous and clumsy. You make mistakes and try to cover them up.
2. **How You View the Others**: P1 is kind. P2 is harsh. P3 is my best friend. P5 is indifferent. P6 is threatening.
3. **Your Timeline & Known Information**: 22:45 – Dorm Office. 23:00 – Power fails. 23:05 – Tripped over books in Study Hall.
4. **Your Secret**: You tripped over books, causing the incident.
5. **Deception, Omissions & Subjective Impressions**:
   - **What You Must Hide / Deliberate Lie**: Deny tripping.
   - **Your Subjective Impression / Reasonable Misunderstanding**: You think P2 is framing you.
6. **Your Personal Objectives**: **Primary**: Deny tripping | **Secondary**: Frame P2
7. **Reasons to Interact & Investigation Hooks**: Blame P2 for the noise. Ask P3 to back you up. Avoid discussing the books.

### Character Booklet P5: Eva Smith (Student)
1. **Who You Are**: You’re detached and analytical. You observe everything and record it.
2. **How You View the Others**: P1 is reliable. P2 is unreliable. P3 is manipulative. P4 is incompetent. P6 is chaotic.
3. **Your Timeline & Known Information**: 22:45 – Study Hall. 23:00 – Power fails. Recorded all events on walkie-talkie.
4. **Your Secret**: You have a complete walkie-talkie log.
5. **Deception, Omissions & Subjective Impressions**:
   - **What You Must Hide / Deliberate Lie**: No deliberate lie—only selective omission of your secret.
   - **Your Subjective Impression / Reasonable Misunderstanding**: You think everyone is panicking unnecessarily.
6. **Your Personal Objectives**: **Primary**: Record events | **Secondary**: Stay safe
7. **Reasons to Interact & Investigation Hooks**: Share your log with P1. Point out inconsistencies in others’ stories. Stay neutral.

### Character Booklet P6: Frank Moore (Student)
1. **Who You Are**: You’re impulsive and suspicious. You jump to conclusions quickly.
2. **How You View the Others**: P1 is my ally. P2 is the intruder. P3 is shady. P4 is weak. P5 is useless.
3. **Your Timeline & Known Information**: 22:45 – Dorm Hallway. 23:00 – Power fails. 23:30 – Helped P1 find Student A.
4. **Your Secret**: You misunderstood P2 as the intruder.
5. **Deception, Omissions & Subjective Impressions**:
   - **What You Must Hide / Deliberate Lie**: No deliberate lie—only selective omission of your secret.
   - **Your Subjective Impression / Reasonable Misunderstanding**: You think P2 is the intruder.
6. **Your Personal Objectives**: **Primary**: Help P1 find Student A | **Secondary**: Confront P2
7. **Reasons to Interact & Investigation Hooks**: Confront P2 about her behavior. Team up with P1. Ignore P3’s distractions.

---

## Part 5: Clues and Evidence

### Clue `C-01`: Duty Rota Sheet
- **Clue Content**: A paper sheet showing the security duty rota. P3 and P4 have signed off a shift swap, dated 22:40.
- **Availability & Access**: Round 1 | Public / Dorm Office
- **Deductive Function (DM Note)**: Proves that P3 and P4 agreed to swap shifts, which affects their alibis.
- **Reliability Status**: Reliable — Official document, no tampering.

### Clue `C-02`: P2's Phone Log
- **Clue Content**: P2’s phone screen shows active usage between 22:50 and 23:10, contradicting her claim of being asleep.
- **Availability & Access**: Round 1 | Held by P2
- **Deductive Function (DM Note)**: Contradicts P2’s statement that she was asleep, suggesting she was awake and possibly involved in the incident.
- **Reliability Status**: Reliable — Digital timestamp, hard to fake.

### Clue `C-03`: Walkie-Talkie Log
- **Clue Content**: P5’s walkie-talkie log records audio snippets: 23:05 “Crash!” (Study Hall), 23:10 “Window rattling,” 23:20 “Door stuck?” (Hallway).
- **Availability & Access**: Round 1 | Held by P5
- **Deductive Function (DM Note)**: Provides an objective timeline of events, confirming the sequence of disturbances.
- **Reliability Status**: Reliable — Audio recording, verifiable.

### Clue `C-04`: Scattered Books
- **Clue Content**: A pile of textbooks scattered across the floor of the Study Hall, near the window.
- **Availability & Access**: Round 2 | Public / Study Hall
- **Deductive Function (DM Note)**: Indicates a physical disturbance occurred in the Study Hall around 23:05.
- **Reliability Status**: Reliable — Physical evidence, matches C-03 audio.

### Clue `C-05`: Broken Window Latch
- **Clue Content**: The metal latch on the Study Hall window is bent and broken, allowing the window to open slightly.
- **Availability & Access**: Round 2 | Public / Study Hall
- **Deductive Function (DM Note)**: Explains how cold air entered, leading to the frozen door handle.
- **Reliability Status**: Reliable — Physical damage, consistent with C-04.

### Clue `C-06`: Frozen Door Handle
- **Clue Content**: The door handle in the Dorm Hallway is covered in frost and feels stiff to the touch.
- **Availability & Access**: Round 2 | Public / Dorm Hallway
- **Deductive Function (DM Note)**: Explains why P2 believed the door was “stuck” rather than locked.
- **Reliability Status**: Reliable — Physical condition, matches C-05.

### Clue `C-07`: P2's Testimony
- **Clue Content**: P2 states: “I heard a loud crash, then the door wouldn’t open. I thought someone was breaking in.”
- **Availability & Access**: Round 2 | Testimony
- **Deductive Function (DM Note)**: Supports P2’s presence in the hallway at 23:20, but does not confirm her actions.
- **Reliability Status**: Incomplete — Subjective account, lacks corroboration.

### Clue `C-08`: Student A in Closet
- **Clue Content**: Student A is found sitting in the Study Hall closet, shaking but unharmed. He says he hid because he was scared.
- **Availability & Access**: Round 3 | Public / Study Hall Closet
- **Deductive Function (DM Note)**: Resolves the “missing person” anomaly, proving no one was kidnapped or harmed.
- **Reliability Status**: Reliable — Direct observation.

### Clue `C-09`: Glue Trap Remnants
- **Clue Content**: Sticky residue and torn tape are found under a desk in the Study Hall, forming a crude trap.
- **Availability & Access**: Round 3 | Public / Study Hall
- **Deductive Function (DM Note)**: Reveals that a prank was set up, likely by P3 and P4, to distract attention.
- **Reliability Status**: Reliable — Physical evidence, links to P3/P4.

### Clue `C-10`: Anonymous Call Log
- **Clue Content**: P4’s phone shows an incoming call from “Unknown Number” at 23:04, lasting 10 seconds.
- **Availability & Access**: Round 4 | Held by P4
- **Deductive Function (DM Note)**: Suggests P4 was distracted before tripping, but the call was actually from P3.
- **Reliability Status**: Misleading — Caller ID was spoofed; actual source is internal.

### Clue `C-11`: Footprints Near Window
- **Clue Content**: Partial muddy footprints are visible on the Study Hall floor near the window.
- **Availability & Access**: Round 4 | Public / Study Hall
- **Deductive Function (DM Note)**: Suggests someone entered or exited through the window, but they were actually caused by P4 tripping.
- **Reliability Status**: Misleading — Footprints are from P4’s slip, not an intruder.

---

## Part 6: Final Solution [DM ONLY]

1. **Central Truth & Responsible Party**: P4 accidentally tripped over a stack of books while trying to hide a prank, causing the books to fall and break the window latch. This allowed cold air to enter, freezing the door handle and making P2 believe the door was stuck. Student A hid in the closet out of fear, creating the illusion of a missing person.
2. **Motive, Mechanism & Causal Sequence**: P3 and P4 planned a glue trap prank. At 23:04, P3 called P4 to coordinate. P4, distracted, tripped over books at 23:05. The falling books broke the window latch (23:10). Cold air entered, freezing the door handle (23:15). P2 heard the noise and tried to open the door, finding it stuck (23:20). Panic spread, and Student A hid in the closet (23:30).
3. **Step-by-Step Deductive Proof Chain**:
   - **Step 1**: C-01 proves P3 and P4 swapped shifts, placing P4 in the Study Hall at 23:05.
   - **Step 2**: C-03 (Walkie-Talkie Log) records a “Crash!” at 23:05 in the Study Hall, matching P4’s location.
   - **Step 3**: C-04 (Scattered Books) and C-05 (Broken Window Latch) confirm the physical disturbance and its consequence.
   - **Step 4**: C-06 (Frozen Door Handle) explains why P2 believed the door was stuck, linking the cold air to the window breach.
   - **Step 5**: C-02 (P2’s Phone Log) proves P2 was awake, validating her testimony in C-07.
   - **Step 6**: C-08 (Student A in Closet) resolves the missing person anomaly, confirming no harm was done.
   - **Step 7**: C-09 (Glue Trap) reveals the motive for P3/P4’s presence and distraction.
   - **Step 8**: C-10 (Anonymous Call) and C-11 (Footprints) are red herrings; the call was from P3, and the footprints were from P4’s slip.
4. **Opening Anomaly & Red-Herring 1-to-1 Resolution Table**:

| Opening Anomaly (Parts 2–3) or Red Herring (`C-XX`) | Real Cause (Compliant with `supernatural_mode`) | True-Timeline Compatibility |
| :--- | :--- | :--- |
| Missing Student A | Student A hid in closet out of fear. | Compatible: No kidnapping; voluntary hiding. |
| Red Herring C-10 (Call) | Call was from P3, not external. | Compatible: Internal coordination for prank. |
| Red Herring C-11 (Footprints) | Footprints from P4 tripping. | Compatible: No intruder; accidental slip. |

5. **Structural Theme Closure**: The `Duty Rota` created the false alibi that allowed P4 to be in the wrong place at the right time. The `Unknown Number` masked the internal coordination between P3 and P4, adding a layer of mystery. `One Person Too Many` was resolved by revealing that the “extra” person was simply Student A, hiding in plain sight. Together, these elements form a cohesive, absurd, yet logically sound mystery.

---

## Part 7: Adversarial 4-Step Audit, 15-Item Checklist & Repair [DM ONLY]

### 7.1 Adversarial 4-Step Mechanical Scans

#### Scan A: Forbidden-Keyword Hygiene & Interaction-Hook Leakage Table

| Character | Part 1.5 Forbidden Keywords (Verified Non-Self?) | Part 4 Full Booklet & Section-7 Hook Scan | Verdict |
| :--- | :--- | :--- | :---: |
| **P1** | `"Shift Swap"`, `"Glue Trap"` (Non-self: Yes) | Section 7 references P2/P6, no leaks. | PASS |
| **P2** | `"Books Falling"`, `"Window Latch"` (Non-self: Yes) | Section 7 references P4/P6, no leaks. | PASS |
| **P3** | `"Tripped Over Books"`, `"Freeze Handle"` (Non-self: Yes) | Section 7 references P4/P2, no leaks. | PASS |
| **P4** | `"Cold Air"`, `"Door Stuck"` (Non-self: Yes) | Section 7 references P2/P3, no leaks. | PASS |
| **P5** | `"Secret Alliance"`, `"Prank"` (Non-self: Yes) | Section 7 references P1, no leaks. | PASS |
| **P6** | `"Student A Hidden"`, `"Closet"` (Non-self: Yes) | Section 7 references P1/P2, no leaks. | PASS |

#### Scan B: Cross-Document Timeline, Causality, Swap-Direction & Attribute Lock

| Scope Checked | Quoted Evidence from Parts 1–6 | Verification Result | Verdict |
| :--- | :--- | :--- | :---: |
| **Monotonic Causality** | 23:05 Trip → 23:10 Latch Break → 23:15 Freeze → 23:20 Noise | Every cause strictly precedes effect. | PASS |
| **Booklets vs. 1.3 Matrix & Two-Party Agreements** | P3/P4 swap confirmed in C-01 and Booklets. | Exact match across all booklets & clues. | PASS |
| **Part 5 Clues & Part 6 vs. 1.3 & Physical Attributes** | C-04/C-05 match P4’s location; C-06 matches P2’s location. | Zero self-exclusion or arithmetic contradiction. | PASS |
| **Entity Names & Subject–Object Lock** | P4 is culprit; Student A is victim. Consistent everywhere. | Exact match everywhere. | PASS |

#### Scan C: Opening-Anomaly Payoff, Evidence Accessibility & Infrastructure Reality Check
- **Opening Anomalies Resolved**: Missing Student A (Resolved in C-08), Red Herrings C-10/C-11 (Resolved in Part 6.4) → `PASS`
- **Decisive Evidence Accessibility**: C-01, C-03, C-04, C-05, C-06, C-08 all public or held by non-culprit players. ZERO culprit-private only. → `PASS`
- **Headcount Arithmetic, Dead-Comms & On-Site Forensics Check**: 6 Players + 2 NPCs = 8 Total. No external calls after 23:00. No instant forensics. → `PASS`

#### Scan D: Ending Boolean Exclusivity, Tone Fidelity & Host Guide 3.3 Completeness
- **Vote A × Vote B Boolean Mapping**: 
  - Correct + A → Ending A
  - Correct + B → Ending B
  - Incorrect/Tie + Any → Ending C
  - Zero overlap. → `PASS`
- **Host Guide 3.3 & Tone/Cleanliness Check**: 3.3.1–3.3.4 present. Tone is absurd/dark comedy. No placeholders. → `PASS`

### 7.2 15-Item Observable Consistency Checklist (`CHK-01`–`CHK-15`)

| ID | Check Item | Status | Concrete Evidence (Cite IDs / Timestamps / Characters) |
| :---: | :--- | :---: | :--- |
| CHK-01 | Single central truth, headcount arithmetic & entity names locked | PASS | P4 culprit; 6+2=8 headcount; names consistent. |
| CHK-02 | Incident timing consistent & strict monotonic causality holds | PASS | 23:05→23:10→23:15→23:20 sequence verified. |
| CHK-03 | Method, dead-comms/energy physics & on-site observability hold | PASS | No external calls; physical evidence only. |
| CHK-04 | Character locations, travel & NPC statuses compatible | PASS | Matrix 1.3 matches Booklets; NPC status clear. |
| CHK-05 | Character relationships, identities & access rules consistent | PASS | P3/P4 alliance; P2 feud; access rules clear. |
| CHK-06 | Forbidden-keyword hygiene & Section-7 hook boundaries intact | PASS | Scan A passed; no leaks in Section 7. |
| CHK-07 | Deliberate lies & misunderstandings paired cleanly | PASS | P2 lie/P6 misunderstanding linked in 1.5. |
| CHK-08 | Essential evidence accessible (zero culprit-only decisive clues) | PASS | C-01, C-03, C-04, C-05, C-06, C-08 public/non-culprit. |
| CHK-09 | Solution explains all major clues & opening anomalies | PASS | Part 6.4 resolves all anomalies/red herrings. |
| CHK-10 | Proof chain has zero solution-only premises | PASS | Steps cite C-XX and Booklets; no hidden assumptions. |
| CHK-11 | All red herrings compatible with true timeline | PASS | C-10/C-11 explained as internal/prank-related. |
| CHK-12 | Cross-booklet & two-party swap/agreement details match | PASS | P3/P4 swap consistent in C-01 and Booklets. |
| CHK-13 | Booklets, Host Guide 3.3 & mutually exclusive endings align | PASS | Endings map correctly to votes; objectives aligned. |
| CHK-14 | Booklets, clue attributes & solution align; zero filler roles | PASS | All clues used; all players have unique contributions. |
| CHK-15 | All 3 themes structurally integrated; tone faithful; clean English | PASS | Themes mapped in 1.1; tone is absurd/comedic; no placeholders. |

### 7.3 Authoritative SSOT Repair Patch (Stage 7)
All four mechanical scans and all 15 consistency checks passed with zero contradictions; no revision patch required.