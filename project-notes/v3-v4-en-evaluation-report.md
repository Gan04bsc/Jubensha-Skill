# English v3 → v4 Multi-Model Evaluation & Failure Analysis Archive

> **Scope**: Controlled evaluation of the final English Skill (`jubensha-skill/`) across **3 general-purpose LLMs** (`qwen4-35b-a3b` 35B-A3B MoE, `qwen3.8-27b` 27B Dense, and cross-vendor `deepseek-flash` non-thinking) and **4 diverse valid inputs** (Tests 1–4), extending the Chinese prototype iterations (`v1 → v2`) into English production (`v3 → v4`).
> **Scoring Rubric**: Strictly aligned with Brief Section 11 **B1–B6** (30 marks total: B1 Theme Integration /5, B2 Constraint Satisfaction & Completeness /5, B3 Logical Consistency /7, B4 Solvability & Fairness /5, B5 Playability & Engagement /5, B6 Narrative Quality /3) and Section 12 15-point observable criteria.

---

## 1. Master Quantitative Comparison Across All Four Iterations (`v1 → v2 → v3 → v4`)

| Test Case & Model | Ver. | Status / Completion Tokens | B1 (/5) | B2 (/5) | B3 (/7) | B4 (/5) | B5 (/5) | B6 (/3) | **Total (/30)** | **Δ vs Prev** |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Test 1**: 5p Sanatorium (`qwen4-35b-a3b`) | v1 (ZH) | `length` (16,000) | 4.0 | 2.0 | 3.5 | 1.5 | 4.0 | 2.5 | **17.5** | — |
| **Test 1**: 5p Sanatorium (`qwen4-35b-a3b`) | v2 (ZH) | `stop` (12,987) | 4.5 | 4.5 | 4.5 | 4.0 | 4.0 | 2.5 | **24.0** | +6.5 |
| **Test 1**: 5p Sanatorium (`qwen4-35b-a3b`) | v3 (EN) | `stop` (14,743) | 4.5 | 5.0 | 4.0 | 4.5 | 4.5 | 2.5 | **25.0** | +1.0 |
| **Test 1**: 5p Sanatorium (`qwen4-35b-a3b`) | **v4 (EN)** | **`stop` (13,648)** | **5.0** | **5.0** | **5.5** | **5.0** | **4.5** | **2.5** | **27.5** | **+2.5** |
| **Test 1**: 5p Sanatorium (`qwen3.8-27b`) | v1 (ZH) | `stop` (12,115, skipped tables) | 3.5 | 3.5 | 2.5 | 2.5 | 3.5 | 2.0 | **17.5** | — |
| **Test 1**: 5p Sanatorium (`qwen3.8-27b`) | v2 (ZH) | `stop` (9,950) | 4.0 | 4.5 | 3.5 | 4.0 | 3.5 | 2.0 | **21.5** | +4.0 |
| **Test 1**: 5p Sanatorium (`qwen3.8-27b`) | v3 (EN) | `stop` (9,997) | 3.5 | 4.5 | 4.0 | 4.0 | 4.0 | 2.0 | **22.0** | +0.5 |
| **Test 1**: 5p Sanatorium (`qwen3.8-27b`) | **v4 (EN)** | **`stop` (10,900)** | **4.5** | **5.0** | **5.5** | **4.5** | **4.5** | **2.5** | **26.5** | **+4.5** |
| **Test 1**: 5p Sanatorium (`deepseek-flash`) | v3 (EN) | `stop` (10,381) | 4.5 | 4.5 | 3.5 | 4.0 | 4.0 | 2.0 | **22.5** | — |
| **Test 1**: 5p Sanatorium (`deepseek-flash`) | **v4 (EN)** | **`stop` (13,769)** | **4.5** | **5.0** | **4.5** | **4.5** | **4.0** | **2.5** | **25.0** | **+2.5** |
| **Test 2**: 4p Ferry / Hard / No-Murder (`qwen4-35b-a3b`) | v1 (ZH) | `length` (16,000) | 4.5 | 2.5 | 3.5 | 2.5 | 4.0 | 2.5 | **19.5** | — |
| **Test 2**: 4p Ferry / Hard / No-Murder (`qwen4-35b-a3b`) | v2 (ZH) | `stop` (11,663) | 4.5 | 5.0 | 5.5 | 4.5 | 4.0 | 2.5 | **26.0** | +6.5 |
| **Test 2**: 4p Ferry / Hard / No-Murder (`qwen4-35b-a3b`) | v3 (EN) | `stop` (12,783) | 4.5 | 5.0 | 4.5 | 4.5 | 4.5 | 2.5 | **25.5** | -0.5 |
| **Test 2**: 4p Ferry / Hard / No-Murder (`qwen4-35b-a3b`) | **v4 (EN)** | **`stop` (12,983)** | **4.5** | **5.0** | **6.5** | **5.0** | **4.5** | **3.0** | **28.5** | **+3.0** |
| **Test 3**: 6p Dorm / Dark Comedy (`qwen3.8-27b`) | v1 (ZH) | `stop` (14,423) | 3.5 | 4.0 | 2.0 | 3.0 | 3.0 | 2.0 | **17.5** | — |
| **Test 3**: 6p Dorm / Dark Comedy (`qwen3.8-27b`) | v2 (ZH) | `stop` (11,315) | 4.5 | 4.5 | 4.5 | 4.5 | 4.0 | 2.0 | **24.0** | +6.5 |
| **Test 3**: 6p Dorm / Dark Comedy (`qwen3.8-27b`) | v3 (EN) | `stop` (12,326) | 4.0 | 4.0 | 3.5 | 4.0 | 4.0 | 2.0 | **21.5** | -2.5 |
| **Test 3**: 6p Dorm / Dark Comedy (`qwen3.8-27b`) | **v4 (EN)** | **`stop` (10,267)** | **4.0** | **4.5** | **5.0** | **4.5** | **4.5** | **2.0** | **24.5** | **+3.0** |
| **Test 4**: 5p Arctic / Hard / Supernatural (`qwen4-35b-a3b`) | v3 (EN) | `length` (16,000, cut at CHK-06) | 5.0 | 4.5 | 4.5 | 4.5 | 4.5 | 2.5 | **25.5** | — |
| **Test 4**: 5p Arctic / Hard / Supernatural (`qwen4-35b-a3b`) | **v4 (EN)** | **`stop` (15,162)** | **5.0** | **5.0** | **5.5** | **5.0** | **4.5** | **3.0** | **28.0** | **+2.5** |

### Aggregate Summary
- **Core 4-Pair Benchmark (`qwen4` T1/T2 + `qwen3.8` T1/T3)**: `18.0` (v1) → `23.9` (v2) → `23.5` (v3 EN) → **`26.8 / 30` (v4 EN, +8.8 pts overall)**.
- **Full 6-Run English Benchmark (3 Models × 4 Inputs)**: `23.7` (v3 EN, 1/6 truncated) → **`26.7 / 30` (v4 EN, 0/6 truncated, +3.0 pts)**.
- **Model Portability (v4 EN)**: `qwen4-35b-a3b` avg **28.0/30**; `qwen3.8-27b` (27B Dense) avg **25.5/30**; `deepseek-flash` (cross-vendor) **25.0/30**.

---

## 2. Specific v3 Failures Diagnosed and Fixed in v4

1. **Causal-Order Reversal (`v3-en-test1-deepseek-flash`)**:
   - *Failure*: P3 killed Dr. Vos at `01:40` "driven by the `02:14` call from an unknown number" (effect preceded cause by 34 minutes), and P5's generator restart drifted between `23:52` (Timeline/`C-09`) and `01:40` (Matrix/Booklet).
   - *v4 Fix*: Added **Strict Monotonic Causality** rule in Part 1.1, Part 1.8 Gate, and Scan B row 1.
   - *v4 Result*: `v4-en-test1-deepseek-flash` achieved a strictly monotonic timeline (`3w prior → 10d prior → 21:40 → 01:50 call → 01:55 confrontation → 02:05 blow → 02:10 blackout → 02:15 forgery → 02:20 staging → 05:55 discovery`), jumping from `22.5 → 25.0/30`.

2. **Dead-Infrastructure & Instant-Forensics Violations (`v3-en-test1-qwen4`, `v3-en-test3-qwen3.8`)**:
   - *Failure*: In `v3-en-test1-qwen4`, `C-01` declared the landline dead at `19:00` and satellite signal unavailable at `18:45`, yet P3's booklet casually stated she used the ward phone at `23:05` for a 9-minute call to her son. In `v3-en-test3-qwen3.8`, `C-06` asserted `"DNA matches Gable"` inside a locked, blacked-out university dorm.
   - *v4 Fix*: Added **Infrastructure, Dead-Comms & On-Site Observability (No Instant Forensics)** baseline to Guidelines 1.4, Part 1.0, Part 5, and Scan C.
   - *v4 Result*: 0/6 v4 runs contained dead-line external calls or DNA/coroner impossibilities. `v4-en-test1-qwen4` explicitly grounded extension `#7` on the battery-backed internal exchange (`C-06`) and kept every clue strictly observational/documentary.

3. **Forbidden-Keyword Self-Inclusion, Section-7 Interaction-Hook Leaks & Swap-Direction Flips (`v3-en-test1-qwen4`, `v3-en-test1-qwen3.8`, `v3-en-test2-qwen4`)**:
   - *Failure*: `qwen3.8-27b` and `deepseek-flash` placed a character's *own* secret/weapon in Part 1.5 Forbidden Keywords; `v3-en-test1-qwen4` flipped the P3/P4 shift-swap direction between Part 1.2/P3 Booklet vs. `C-05`/P4 Booklet, had P4 both agree to and be unaware of the swap, and let P5's Section 7 prompt ask about "Clara" and Nora's camera log before learning them; `v3-en-test1-qwen3.8` wrote Ending C's trigger as `Vote A = No/Tie OR Vote B = Any`, causing boolean overlap.
   - *v4 Fix*: Added **Forbidden-Keyword Hygiene** (non-self only), **Section-7 Interaction-Hook Guard** (start-of-game known facts only), **Two-Party Agreement Pair-Lock** (`Old → New`, mutual awareness), and **Ending Boolean Syntax Lock** (`Incorrect/Tie regardless of Vote B`).
   - *v4 Result*: Swap directions and mutual awareness locked cleanly across `v4-en-test1-qwen4` (`P4→P2`, both initialed), `v4-en-test1-qwen3.8` (`P2/P4` at 23:30), and `v4-en-test2-qwen4` (unilateral by P2, P1 unaware). All 6/6 v4 runs achieved mutually exclusive ending boolean triggers and dramatically cleaner Section 7 hooks.

4. **Tone Drift on Dark Comedy & 16K Length Spillover on Hard/Supernatural (`v3-en-test3-qwen3.8`, `v3-en-test4-qwen4`)**:
   - *Failure*: `v3-en-test3-qwen3.8` ignored `"absurd dark comedy"` and wrote a $50,000 embezzlement murder; `v3-en-test4-qwen4` wrote 9,592 words and hit `finish_reason=length` at 16,000 tokens during `CHK-06`.
   - *v4 Fix*: Added explicit **Tone Fidelity Rule** in Guidelines 1.3 and tightened target length budget to **4,500–6,800 words** across `SKILL.md` and templates.
   - *v4 Result*: `v4-en-test3-qwen3.8` generated a genuine dark-comedy farce (a glue-trap prank → tripping over books → broken window latch → frozen door handle → terrified Student A hiding in a closet, zero murder, `21.5 → 24.5/30`); `v4-en-test4-qwen4` finished cleanly with `finish_reason=stop` at 15,162 tokens and scored **`28.0/30`**.

---

## 3. Selection of Submission 3 Final Game

Among the three Test 1 outputs genuinely generated by the **final frozen `jubensha-skill/` (v4)**:
- **`v4-en-test1-qwen4-35b-a3b.md` (*The Seventh Patient*) — 27.5/30** is selected for Submission 3.
- Generated cleanly (`finish_reason=stop`, 13,648 completion tokens, `enable_thinking=false`) on `qwen4-35b-a3b` (35B-A3B MoE, well within the ≤70B requirement).
- Submitted **100% verbatim without any manual content edits** (only our external Python runner's `<!-- TEST RUN METADATA ... -->` header comment is stripped).
