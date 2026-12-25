# Designing a Jubensha Generator

**JC4003 Natural Language Processing · Group 39**

*How to keep one mystery consistent across several private accounts*

## Q1. Design Philosophy

A player should be able to lie about a shift without the game itself losing track of who worked it. That distinction shaped our English Skill for four to six players and an independent game master (DM). It produces a social mystery with one discoverable past and several possible futures. Players can establish what happened and still disagree about what to do next.

### Start with the facts that several documents share

We treat a game as a set of accounts of the same event. The DM needs the full sequence, each player needs a limited perspective, and the group needs evidence that can settle disputes. A single request to write a five-player mystery leaves the model to decide these boundaries while it is already telling the story. A detail invented for atmosphere can become an impossible clue ten paragraphs later.

Our first output is a private plan. It names the people inside a defined area, fixes what can function there and records the act, motive, interval and discovery. It then gives the same events to the cast from different positions. This makes a statement such as “I heard the door” testable against distance, timing and the source of the sound.

### Plan the proof before the prose

We work backwards from the proposed answer. What observation distinguishes the responsible person from the strongest rival? When will the group see it? If the answer depends on a confession, the plan needs another observation. Only then do we write the opening, booklets, cards and solution.

> **Design test.** Take away every private booklet and every DM explanation. A group that keeps only the public material and the released card faces should still be able to reconstruct the incident. The booklets give players reasons to argue about that evidence.

### Keep the task manageable

The five text files divide the work between a short entry point, design rules, checks and two templates. Stable IDs let later sections refer to events and clues without retelling them. The target of 3,500–5,200 words leaves more room for a complete ending and audit on smaller models. A length target cannot guarantee completion.

We separate difficulty from length. Time controls the number of rounds and cards. Difficulty controls how much reasoning connects them. A short, hard game can ask players to align two clocks and question a record within two rounds. A longer, easy game can spread a direct chain across four rounds, leaving time for negotiations.

## Q2. What Makes It Fun?

The first round should give at least three people a plausible reason to be suspected, or four in a six-player game. Each player holds something useful and risks something by talking. A witness who can clear a colleague may first have to admit being somewhere they should never have been.

Every booklet asks its owner to approach two named people. A question must follow from a fact that character already knows. One player may trade an observation for a public statement, while another would prefer that the same statement never reach the DM’s action log. A player can score for obtaining help from a rival.

A later card changes the meaning of an earlier fact. The model must give a misleading trace a real origin and a way to date or explain it. Players who defended a suspect early can point to the exact observation that changed their minds. Even the culprit can offer a useful correction while defending a false alibi.

The two simultaneous votes separate responsibility from consequence. A player can identify the right person privately and still vote to keep the matter quiet. Because personal goals are scored separately, that decision can give two opponents a shared victory.

## Q3. Game Concept and Theme Design

**Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many**

**Proposed title.** *The Seventh Shift*. We want a five-player psychological mystery set on the night ward of a mountain sanatorium cut off by a blizzard. The staff follow a ritual of checking who is on duty. Tonight the records suggest one person too many, and an unidentified number seems to know who has broken the rules.

| Theme | Intended function in the design |
| --- | --- |
| Duty Rota | Give players an expected distribution of people across posts. A secret exchange makes the official version unsafe as an alibi. |
| Unknown Number | Introduce a frightening signal that can be traced within the isolated site. Its origin or use must change the investigation. |
| One Person Too Many | Force players to decide what the count measures and explain how the apparent surplus arose. |

The same routine that promises safety should make the anomaly frightening. We want players to move from dread to a physical explanation and finally to a choice between exposure and concealment. The input leaves the title, incident, mechanism and responsible party open so that the Skill must invent the solution.

## Q4. Generation Workflow

The Skill generates its plan first in a single response. Each stage has a visible output that the next stage can use. Stage 5 spans five parts because a single set of facts must support several audiences.

```mermaid
flowchart TD
    S1["1. Bind the input"]
    S2["2. Fix the truth"]
    S3["3. Build six tables"]
    S4["4. Check the plan"]
    S5["5. Write for each audience"]
    S6["6. Test the written game"]
    S7["7. Resolve conflicts"]
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

| Stage | Output | What the model does |
| --- | --- | --- |
| 1. Bind the input | Part 1.0 | Validate the eight fields, apply defaults, choose the scale and define the scene boundary. Record available services and any compromise. |
| 2. Fix the truth | Part 1.1 | Give each theme a function. Fix the answer, target, motive, means, time and place before creating any alibis. |
| 3. Build six tables | Parts 1.2–1.7 | Place events and people, then assign roles, knowledge, evidence and outcomes. Use the answer to decide what the players need to prove. |
| 4. Check the plan | Part 1.8 | Recount the people. Check routes, exchanges, knowledge, public proof and all vote combinations. Correct a faulty row before reusing it. |
| 5. Write for each audience | Parts 2–6 | Derive the public overview, DM guide, private booklets and evidence cards. Then reconstruct the solution using only released information. |
| 6. Test the written game | Parts 7.1–7.2 | Run four scans against the actual text. Record a specific reason for each of fifteen verdicts and flag missing evidence. |
| 7. Resolve conflicts | Part 7.3 | Give any replacement in full, follow its effects into other sections and repeat the failed test. Record remaining defects honestly. |

_Figure 1. The model writes stages 1–4 into a private blueprint. A correction in stage 7 supersedes the passage it names before any handouts are distributed._

### Why the order matters

A roster can tell the writer where someone was supposed to be. Only the position table can tell the writer whether that person actually saw the incident. The knowledge table therefore comes after positions, and conversation prompts come after knowledge. Reversing this order lets a vivid question accidentally disclose the answer.

The second check is deliberate. A sound plan can still acquire a contradictory timestamp when the model writes a card. The final scans compare the card itself with the plan and the private accounts, which a pre-writing check alone cannot do.

## Q5. How Do You Maintain Consistency?

### Separate what happened from what was reported

The DM records the incident once in Section 1.1. Each subsequent event gets an ID, a time, actors, place and supporting cards. Across midnight we keep a day label. An action must follow its trigger. A document that describes it must have been created afterwards, unless its false date is an intentional and detectable feature.

A position is attached to a person at a time. We check the journey between successive positions, including the time needed to do the work. We count people by identity within the same boundary. A missing person who is still inside counts once. A record or a second signal adds no body.

| Scan | Comparison | Example of a failed check |
| --- | --- | --- |
| A. Knowledge | Compare every booklet, its questions and the public opening with each role’s knowledge and two unknown facts. | An uninformed player asks who made a call that only another character heard. |
| B. Events | Match the timeline and location grid to both accounts of a trade, physical traces, permissions and channels. | Two players agree on a time but both claim the same new post. |
| C. Public proof | Hide private information. Trace every inference to a released card face and test the closest alternative. | A key was used, but no observation rules out a borrower. |
| D. Play | Compare deadlines, quotas, ballot cases and both objectives in the plan, DM table and each booklet. | A pair of goals demands incompatible results of one vote. |

### Keep intentional deception recoverable

A relationship may be public while the obligation behind it is private. Section 1.5 records how each player acquired a fact, what they choose to hide and why. A deliberate lie has a motive. A mistake has a plausible observation behind it. Either must have a correction. Each misleading trace must fit the true timeline and be explained in the solution.

The evidence register assigns the first recipient, round and public deadline. A search can earn an early look. Refusal cannot veto a deduction because the DM supplies the face by the deadline. The solution must still work without any private testimony.

### Repair the source of a conflict

The valid input and game rules take priority, followed by world limits and truth, the six tables, the public overview and host guide, then the remaining prose. We correct the lowest conflicting passage unless the higher fact makes the case impossible. A failed check requires a location, cause, complete replacement and retest. A missing premise belongs on a guaranteed card and must also be checked against the release plan.

## Q6. Evaluation and Failure Analysis

We kept Theme Set 15 constant and varied the other seven fields. Our first two versions were Chinese prototypes. Versions 3 and 4 were English. The archive contains 20 generation attempts, including three stopped at the output limit. We retained all three. A normal stop only tells us the generation ended voluntarily.

| Case | Setting and tone | Players and rules | Constraint tested |
| --- | --- | --- | --- |
| T1 | Snowbound sanatorium, rules horror | 5, medium, pseudo_supernatural, 90-120 min | A private shift swap, five secrets and opposing exposure decisions |
| T2 | Fogbound overnight ferry, restrained noir | 4, hard, realistic, 60-90 min | Confidential theft or concealment without graphic violence |
| T3 | University blackout, absurd dark comedy | 6, medium, realistic, 120-180 min | A hidden alliance, a lie and a mistaken belief that interact |
| T4 | Polar weather station, science-fiction horror | 5, hard, supernatural, 90-120 min | An anomaly whose trigger and traces can be inferred |

### How we compared attempts

We used the six game criteria from the brief. We checked whether removing a theme breaks a deduction (B1, 5), whether the requested material is complete (B2, 5), and whether events and knowledge agree (B3, 7). We then tested the evidence available to players (B4, 5), each role’s contribution and choices (B5, 5), and whether the payoff follows clearly from the opening (B6, 3).

| Input and logged model | v1 /30 | v2 /30 | v3 /30 | v4 /30 | v4 output tokens |
| --- | ---: | ---: | ---: | ---: | ---: |
| T1 qwen4-35b-a3b | 17.5\* | 24.0 | 25.0 | 27.5 | 13,648 |
| T1 qwen3.8-27b | 17.5 | 21.5 | 22.0 | 26.5 | 10,900 |
| T2 qwen4-35b-a3b | 19.5\* | 26.0 | 25.5 | 28.5 | 12,983 |
| T3 qwen3.8-27b | 17.5 | 24.0 | 21.5 | 24.5 | 10,267 |
| T1 deepseek-flash | — | — | 22.5 | 25.0 | 13,769 |
| T4 qwen4-35b-a3b | — | — | 25.5\* | 28.0 | 15,162 |

_Table 1. Development estimates from our archived B1–B6 score sheets. An asterisk marks a 16,000-token cutoff. A dash means no run. Names identify the recorded runs. Scores are internal judgements, not course marks._

Across the four input–model pairs present throughout, the means were 18.0, 23.9, 23.5 and 26.8. Across all six English pairs, the mean rose from 23.7 to 26.7. The v3 dip on the common four matters. Changing language and instructions together makes it difficult to attribute gains to one change. We therefore checked the underlying texts again.

### What the earlier runs got wrong

#### A complete response can still be unplayable

In v1, both qwen4-35b-a3b runs hit 16,000 output tokens. Long descriptions repeated the same clues before the model reached the solution and audit. The T1 qwen3.8-27b run finished but omitted tables. Its C-09 diary was given only to P1, the culprit. The proof cited the diary while the accessibility check passed. The culprit could prevent the group from obtaining a premise.

In v2 we put the plan first, referred to cards by ID and required an explicit access check. All four matched attempts finished, compared with two of four in v1. The v2 T1 qwen4 run made C-07 to C-09 public, searchable or accessible via another player. This improved access but still allowed searches to fail. The final version gives every card a public deadline.

#### Check what could actually have happened

The v2 T1 qwen4 game cited a coroner during a blizzard. Even after adding environmental guidance, v3 T1 on the same model cut the outside line at 19:00 in C-01 and let P3 call her son at 23:05. The model had treated the storm as atmosphere. We required a list of functioning channels and a comparison with each use. In v4, C-06 identified a battery-backed internal exchange. That explains a working handset, although the display alone still cannot establish who placed the call.

A different T1 failure appeared in v3 on deepseek-flash. A 02:14 call supposedly drove a killing at 01:40. We added a trigger-before-action check. On the next run, a 01:50 call preceded the 01:55 confrontation and 02:05 blow. The corrected order is observable even if the model’s verdict is ignored.

#### Separate format recovery from story quality

The v3 polar case ended at CHK-06. After we tightened the budget, the next output reached 7.3 at 15,162 tokens. In the dormitory case, v3 included a blackmail demand and an immediate DNA match during a blackout. After adding a tone check, v4 built a glue-trap farce, but the overview disclosed the hiding place. The public opening now has its own spoiler check.

#### Check the logic of an ending

In v3 T1 on qwen3.8-27b, the third ending allowed an incorrect accusation **or** any second vote. That last condition is always true. The v4 run restricted this ending to an incorrect or tied accusation. We went further in v5 by specifying a strict majority and a default for a tied second vote, which we can test with four or six players.

> **Why we revised v4 again.** In the original T1 selection, Section 1.0 claimed eight people while Section 1.8 listed seven real individuals and a phantom. The timeline placed the swap at 21:30, but both booklets and C-02 used 21:15. Its own audit passed. That is why we treat the earlier 27.5/30 estimate cautiously and now separate bodies from entries, and agreement time from time on duty.

### Testing the revised Skill

The table covers three Codex runs. Our submission preserves the T1 output from a fresh context containing the five v5 texts and the original eight fields.

| Case | Players | Minutes | Rounds | Cards | Primary test |
| --- | ---: | ---: | ---: | ---: | --- |
| T1 | 5 | 105 | 3 | 10 | Does the headcount reconcile? |
| T2 | 4 | 75 | 2 | 8 | Can a rival reach the scene? |
| T3 | 6 | 150 | 4 | 12 | Can a lie cause a fair comic reversal? |

#### T1. Can a reader solve the submitted game from ten cards?

In *The Sixth Bed Answers*, five people produce six connections. C-08 distinguishes the agreement at 00:51 from the exchange at 00:55. A separate model given only the ten card faces identified Orrin, Bath, track 17, the forty seconds of pressure and the motive. It ruled out the cassette and replay lamp. Nobody plays back the sealed copy, so the indicator is the strongest evidence of preservation.

Five labelled ballots with ten choice pairs each and two yes/no declarations give 400,000 final states. Enumeration reached all three endings. Every role could win. We found 35,232 states with no full winner, 170,560 with one and 194,208 with joint winners. These counts do not predict player behaviour.

#### Changing the setting and cast

**T2.** In *The Fifth Fare*, four people make five outward crossings. C-06 corrects C-03’s fast clock by 45 seconds. Cuff 52 had 20 seconds to reach the booth against C-05’s minimum of 35. Cuff 41 had 80. C-07 identifies the wearer independently of the revised rota.

**T3.** In *Six Present, One Washable*, an alliance, a false inspection and a noise in a hamper trigger the rescue of laundry. The model flagged CHK-07 and CHK-12 because C-11 recorded a receipt missing from two accounts. Its own Section 7.3 adds the 23:18 handover to both booklets and the plan.

#### How much transferred to the smaller models?

With thinking disabled and temperature 0.7, qwen3.8-27b finished T1 and T3 in 8,107 and 7,310 output tokens. Its T1 gave all five players the same named suspect as a goal. In T3 the initial truth says 23:00 while the timeline says 22:45. Both audits passed. On qwen4-35b-a3b, T1 and T4 stopped during the cards and T2 during the audit at 16,000 tokens.

At a 32,768-token limit, fresh 35B runs finished at 21,205 (T1), 20,077 (T2) and 21,479 (T4). The T4 audit missed conflicting times for the sixth signal in the timeline (02:15–03:00) and C-05 (02:10–02:55).

> **Limits.** Resampling prevents us from isolating the effect of the limit on quality. Some runs exceeded the soft length target. Live pacing remains untested.

## Q7. Skill Usage Guide

Use the submitted English **jubensha-skill** directory. Supply all five Markdown texts in the order below as the initial instructions to a general-purpose text model. In an ordinary chat, paste them together in one message above the input. A separate system field is optional. The model never needs to fetch a file or call a service.

| Order and relative path | Purpose |
| --- | --- |
| 1. `SKILL.md` | Contract, validation and generation order |
| 2. `references/game-design-guidelines.md` | Scale, evidence, voting and scoring rules |
| 3. `references/consistency-checklist.md` | Four scans, fifteen checks and repair priorities |
| 4. `assets/canon-blueprint-template.md` | Private plan, tables and pre-writing check |
| 5. `assets/game-output-template.md` | Playable sections and verification record |

### Supply one field per line in any order

The first four fields are required. If any are absent, the model requests them together and stops. The other four can be omitted independently. The following defaults apply only to omitted fields.

| Field | Meaning and permitted values | If omitted |
| --- | --- | --- |
| `theme_items` | Exactly three distinct, nonempty themes as a comma-separated sequence or list of strings. Use Set 15 for this assessment. | Request themes |
| `number_of_players` | Integer 4, 5 or 6. The independent DM is additional. | Request count |
| `setting` | Short, nonempty text giving place, era or physical limits. | Request setting |
| `tone` | Nonempty text describing mood or narrative style. | Request tone |
| `difficulty` | Deduction complexity. Choose easy, medium or hard. | medium |
| `supernatural_mode` | Use realistic for ordinary physics, pseudo_supernatural for eerie events with mundane causes, or supernatural for explicit, deducible exceptions. | `pseudo_supernatural` |
| `expected_playing_time` | Whole session including opening and reveal. Choose 60-90 min, 90-120 min or 120-180 min. | 90-120 min |
| `special_requirements` | Free text for extra constraints, relationships, prohibitions or desired consequences. | none |

### What happens if a request conflicts

Blank, repeated, unrecognised or invalid fields prompt correction. The seven structured controls and play rules take priority over conflicting extras. Section 1.0 records any compromise. An impossible or materially ambiguous brief requires clarification. Non-text media, live facts, existing franchises and open-ended play without a fixed truth are outside the contract.

### Running and using the Skill

#### Complete example used for the submitted game

Use the supplied input file after the five texts. For another run, keep the themes and vary the other fields.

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

#### What a complete run looks like

Expect one English Markdown reply with seven parts. In order of increasing duration, the three settings give 2, 3 or 4 investigation rounds and 8, 10 or 12 cards.

| Part | Distribution and use |
| --- | --- |
| 1 Blueprint | DM only. Check the fixed truth, location grid, knowledge and end states. |
| 2 Overview | Give everyone the public premise and cast. |
| 3 Host guide | DM only. Prepare the opening, schedule, action log, ballots and endings. |
| 4 Booklets | Give each player only the matching booklet. |
| 5 Cards | The DM releases each Face on schedule. Keep reliability and inference notes private. |
| 6 Solution | Hold until votes are locked. Use the evidence chain for the debrief. |
| 7 Verification | Read first as DM. Apply any superseding entries in 7.3 before distribution. |

#### Model limits and recovery

The design targets instruction-following models of roughly 70B parameters or fewer. For longer games, allow up to 32,768 output tokens where available, plus room for the five files and input. Check even a complete response for contradictions.

Check for Section 7.3, one booklet per player and every card. Rerun the whole input if truncated or unsolvable. Retain the unedited response, including any model-generated corrections.
