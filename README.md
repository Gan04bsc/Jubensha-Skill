# Jubensha-Skill — Controllable LLM Skill for Jubensha-Style Mystery Game Generation

> **NLP Course Group Assignment**  
> **Selected Theme Set**: `15 — Duty Rota / Unknown Number / One Person Too Many`  
> **Game Concept (Q3)**: *The Seventh Shift* (5-player snowed-in mountain valley sanatorium night-shift ward, `pseudo_supernatural` psychological rules-horror suspense)

本仓库用于小组共享、复查与评测我们设计的纯文本通用剧本杀生成 Skill（`jubensha-generator`），以及最终打包好的全部课程交付物与 4 轮迭代实测档案。

---

## 一、📦 最终交付文件清单（Deliverables vs. Non-Deliverables）

> ⚠️ **组员提交前必看**：课程仅要求提交 **3 项交付物**，请严格按照下表区分「最终要交的文件」与「仓库内部参考/评测文件」，**切勿把 `README.md`、`project-notes/` 或任何脚本放进 Submission 2 的 Skill 目录！**

### ✅ 最终会交付的 3 项文件（统一整理在 `submission/` 目录）

| 交付项 | 对应作业要求 | 仓库路径 | 当前状态与说明 |
| :--- | :--- | :--- | :--- |
| **交付物 1：Group Report** | 英文小组报告，严格 `Q1–Q7`，建议 2,500–4,000 词 | [`submission/Submission_1_Group_Report.md`](submission/Submission_1_Group_Report.md) | **3,878 词**（符合字数范围），已包含 Q1–Q7 全部要求、Q3 精确主题行、Q5 全部 12 项一致性机制与 Q6 四轮跨模型实证。提交前只需补上组员姓名/学号封面（可按课程要求导出 PDF/Word）。 |
| **交付物 2：Skill Directory** | 纯文本 Skill 目录，**仅允许** `SKILL.md` + `references/` + `assets/` | [`submission/Submission_2_Skill/jubensha-skill/`](submission/Submission_2_Skill/jubensha-skill/)（与根目录 [`jubensha-skill/`](jubensha-skill/) 完全一致） | 仅含 **5 个纯 Markdown 文件**，**零代码、零脚本、零工具/API/插件依赖、零硬编码 Theme Set 15 剧情**。 |
| **交付物 3：Final Input & Generated Game** | 完整最终输入 + 由最终提交版 Skill 真实生成的 4–6 人完整游戏 | [`submission/Submission_3_Final_Input_and_Game/final-input.md`](submission/Submission_3_Final_Input_and_Game/final-input.md)<br>[`submission/Submission_3_Final_Input_and_Game/final-generated-game.md`](submission/Submission_3_Final_Input_and_Game/final-generated-game.md) | 游戏标题 *The Seventh Patient*（8,452 词，`finish_reason=stop`，自评 **27.5/30**），由最终定稿 `jubensha-skill/` 在 `qwen4-35b-a3b`（35B-A3B MoE，满足 ≤70B 要求）上**原样一次生成、零手工内容改写**，可通过 50% 随机重生成抽查。 |

### ❌ 仅供组内查看/评测、不随最终作业提交的文件

| 路径 | 用途说明 |
| :--- | :--- |
| `README.md`、`.gitignore` | 本仓库说明与 Git 配置（**不要放进 Skill 提交压缩包**）。 |
| `project-notes/` | 开发笔记与完整 4 轮迭代评测归档（含 [选题与测试计划](project-notes/step1-2-concept-and-test-plan.md)、[v1 失败分析](project-notes/v1-evaluation-and-failure-analysis.md)、[v1→v2 对比](project-notes/v2-evaluation-comparison.md)、[v3→v4 英文三模型评测报告](project-notes/v3-v4-en-evaluation-report.md)，以及 `project-notes/test-runs/` 下全部 20 份原始模型生成记录）。 |

---

## 二、🗂️ 仓库目录结构

```text
Jubensha-Skill/
├── README.md                                  # [仅仓库说明，不提交] 交付清单与评测指南
├── jubensha-skill/                            # [核心 Skill 源目录 — 纯 Markdown，仅 5 个文件]
│   ├── SKILL.md                               #   入口规范：角色、8字段输入契约、7阶段流程、篇幅预算
│   ├── references/
│   │   ├── game-design-guidelines.md          #   参数定量映射、基调忠实度、物理/超自然底线、可玩性铁律
│   │   └── consistency-checklist.md           #   对抗式四步机械扫描、15项自检清单、5级 SSOT 修复协议
│   └── assets/
│       ├── canon-blueprint-template.md        #   Part 1 权威事实账本与蓝图闸门模板 (1.0–1.8)
│       └── game-output-template.md            #   Part 2–7 完整游戏包与终审输出模板
├── submission/                                # [✅ 最终打包提交专用目录]
│   ├── Submission_1_Group_Report.md           #   交付物 1：英文小组报告 (Q1–Q7, 3,878 词)
│   ├── Submission_2_Skill/
│   │   └── jubensha-skill/                    #   交付物 2：纯净 Skill 目录镜像
│   └── Submission_3_Final_Input_and_Game/
│       ├── final-input.md                     #   交付物 3a：完整英文最终输入
│       └── final-generated-game.md            #   交付物 3b：最终版 Skill 真实原样生成的游戏包
└── project-notes/                             # [仅组内复查档案，不提交]
    ├── step1-2-concept-and-test-plan.md       #   Q3 概念草案与 4 组差异化测试设计
    ├── v1-evaluation-and-failure-analysis.md  #   v1 逐行法医式评估与根因分析
    ├── v2-evaluation-comparison.md            #   v1 → v2 量化提分对比
    ├── v3-v4-en-evaluation-report.md          #   v3 → v4 英文三模型跨厂商评测报告
    └── test-runs/                             #   20 份未修改的原始模型生成记录 (v1/v2/v3/v4)
```

---

## 三、🧪 如何使用本 Skill 进行生成与评测（How to Run & Evaluate）

本 Skill 是**纯文本、模型无关**的指令系统，适用于任意通用指令遵循大模型（课程要求：**约 70B 参数及以下**，如 `qwen4-35b-a3b`、`qwen3.8-27b`、`deepseek-flash`、本地 Ollama/vLLM 部署的 ≤70B 开源模型等），无需安装任何插件或脚本。

### 第一步：遵循 8 字段输入契约（Input Contract）

| 字段名 | 必填/选填 | 合法取值 / 类型 | 缺失时默认行为 |
| :--- | :---: | :--- | :--- |
| `theme_items` | **必填** | 恰好 3 个非空主题词 | 拒绝生成并提示补齐 |
| `number_of_players` | **必填** | 整数：`4`、`5` 或 `6`（不含独立 DM） | 拒绝生成（仅支持 4–6 人） |
| `setting` | **必填** | 简短自由文本（空间与环境约束） | 拒绝生成并提示指定 |
| `tone` | **必填** | 自由文本（整体基调与风格） | 拒绝生成并提示指定 |
| `difficulty` | 选填 | `easy` / `medium` / `hard` | 默认 `medium` |
| `supernatural_mode` | 选填 | `realistic` / `pseudo_supernatural` / `supernatural` | 默认 `pseudo_supernatural` |
| `expected_playing_time` | 选填 | `60-90 min` / `90-120 min` / `120-180 min` | 默认 `90-120 min` |
| `special_requirements` | 选填 | 自由文本（禁用元素、秘密同盟、结局要求等） | 默认 `none` |

### 第二步：运行 Skill（两种方式）

#### 方式 A：网页端 / Chat UI 直接手动运行（零代码，推荐组员快速体验）
1. 打开任意支持长输出的通用大模型界面（建议选择 ≤70B 通用模型，设置 `max_tokens ≥ 16000`、`temperature ≈ 0.6–0.7`，无需开启长思考模式）。
2. 将 `jubensha-skill/` 下的 **全部 5 个 `.md` 文件内容**按以下顺序拼接放入 **System Prompt**（或首轮提示词）：
   1. `SKILL.md`
   2. `references/game-design-guidelines.md`
   3. `references/consistency-checklist.md`
   4. `assets/canon-blueprint-template.md`
   5. `assets/game-output-template.md`
   并在开头附一句执行指令：
   > *"You are a general-purpose instruction-following LLM executing the Jubensha Game Generator Skill below. Strictly follow ALL rules, constraints, templates, and the exact Part 1 through Part 7 output order in a single complete response without pausing."*
3. 在 **User Message** 中粘贴一条符合 8 字段契约的测试输入（可直接复制下方「标准评测用例」），发送后等待模型一次性输出完整 **Part 1 – Part 7**。

#### 方式 B：通过 OpenAI 兼容 API 批量评测（适合多模型对比）
- 将上述 5 个文件读入字符串作为 `messages[0]`（`role: "system"`），用户输入作为 `messages[1]`（`role: "user"`）。
- **强烈建议参数**：
  - `max_tokens`: `16000`（单局完整输出通常为 `10,000–15,000` tokens，低于 `12,000` 易在 Part 7 截断）；
  - `temperature`: `0.7`；
  - `stream`: `true`（强烈建议流式接收，防止部分 API 网关在 120 秒无首包时断开连接）；
  - 常规非思考模式（例如千问传 `"enable_thinking": false`，DeepSeek 传 `"thinking": {"type": "disabled"}`）；
  - **API Key 必须通过环境变量传入，严禁写入仓库中的任何文件！**

---

### 第三步：4 组可直接复用的标准评测输入（覆盖 B 项与 C 项 Unseen 泛化）

组员评测时建议至少跑 **2–4 组差异化输入**（全部保持 Theme Set 15 不变，改动人数、场景、基调、难度、超自然模式与特殊约束，模拟助教的 **Unseen Testing**）：

<details>
<summary><b>Test 1（Baseline / 最终提交输入）：5人 · 暴雪疗养院 · 伪灵异心理惊悚 · Medium</b></summary>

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
</details>

<details>
<summary><b>Test 2（Unseen 模拟）：4人 · 浓雾抛锚夜航渡轮 · 硬核写实黑色悬疑 · Hard · 禁谋杀</b></summary>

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
</details>

<details>
<summary><b>Test 3（6人反差基调压力测试）：6人 · 深夜停电高校宿舍自习楼 · 荒诞黑色幽默 · 120-180 min</b></summary>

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
</details>

<details>
<summary><b>Test 4（规则型超自然压力测试）：5人 · 极夜孤立北极气象站 · 科幻微恐 · Hard · Supernatural</b></summary>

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

### 第四步：如何对生成结果进行打分与法医式评测

评测时**不要只看 Part 7 模型自己的自检表**（≤70B 模型单轮自检存在一定“橡皮图章偏差”），请结合课程 **Section 11（B1–B6，满分 30 分）** 与以下 **6 项必查法医清单** 逐条核对并引用具体行号/证据打分：

#### 1. 课程 B1–B6 评分表（满分 30 分，B 项与 C 项共用同一套标准）

| 维度 | 满分 | 核心考察点 |
| :--- | :---: | :--- |
| **B1. Theme Integration** | 5 | 3 个主题词是否全部出现、**至少 2 个承担核心结构角色**（机制/时间线/线索链/真相），非表面贴标签？ |
| **B2. Constraint Satisfaction & Completeness** | 5 | 人数、场景、基调、难度、时长、`supernatural_mode`、`special_requirements` 是否全部满足？Part 1–7 零截断、零跳表？ |
| **B3. Logical Consistency** | 7 | 核对 Section 12 全部 15 项可观测属性：唯一真相、时间/地点/人物关系/物理常识一致、知识边界零越界、刻意谎言与意外矛盾可区分、跨文档无冲突。 |
| **B4. Solvability & Fairness** | 5 | 能否仅凭玩家可见证据公平推导出唯一真相？无“仅真相可见”前提、无“仅真凶私持”的关键定罪线索、红鲱鱼与真实时间线兼容？ |
| **B5. Playability & Engagement** | 5 | 全员均有核心推理贡献（零凑数工具人）、≥3 合理嫌疑人、冲突目标、中后期信息反转、互斥完备多结局与清晰赢家判定？ |
| **B6. Narrative Quality** | 3 | 英文表达清晰连贯、无冗余复述、无模板占位符残留、反转前期有伏笔。 |

#### 2. 组员法医式人工抽查 6 大必查项（专抓 LLM 隐蔽漏洞）
1. **完整性检查**：确认 `finish_reason = stop`，Part 1（1.0–1.8 全部表格）、Part 3.3（3.3.1–3.3.4 全部四小节）、全部 `P1–PN` 角色本、全部 `C-01..` 线索卡、Part 6 与 Part 7 无一缺失。
2. **单调因果与时间线对表**：确认所有动机/触发事件时间戳严格早于案发时间；把 Part 4 角色本、Part 5 线索时间戳逐条回对 Part 1.3《位置矩阵》，确认无分身瞬移、无换班时段互翻。
3. **封闭隔离与物理/刑侦常识**：在断网/断电/暴雪/孤海场景下，确认**没有**角色在断联后随口打外线电话、**没有**断电后仍亮的市电设备、**没有**孤岛中凭空出现的 DNA/毒理/法医报告或警察提前抵达。
4. **知识边界与第 7 节互动钩子审查**：检查每位角色在 Part 4 角色本（尤其是第 7 节 *Reasons to Interact*）中，是否提前提及了他人私密来电、未公开线索或 Part 1.5 的禁区词。
5. **可解性底线核查**：逐条核对 Part 6.3 证明链引用的所有关键线索 `C-XX`，确认**没有任何定罪关键证据仅归真凶私持**。
6. **泛化性核查（针对 Unseen 测试）**：对比 Test 2/3/4 与 Test 1，确认角色、案件机制、时间线、真相与结局为**完全独立的新游戏**，绝非换皮复刻。

---

## 四、📊 当前基准评测成绩（v1 → v2 → v3 → v4）

完整逐行审查细节见 [`project-notes/v3-v4-en-evaluation-report.md`](project-notes/v3-v4-en-evaluation-report.md)：

| 测试用例与模型 | v1 (ZH) | v2 (ZH) | v3 (EN) | **v4 (EN 定稿)** | v4 状态 / Tokens |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Test 1** (`qwen4-35b-a3b`, 5p 疗养院 — 最终提交) | 17.5 *(截断)* | 24.0 | 25.0 | **27.5 / 30** | `stop` / 13,648 |
| **Test 1** (`qwen3.8-27b`, 5p 疗养院 — 27B Dense) | 17.5 *(跳表)* | 21.5 | 22.0 | **26.5 / 30** | `stop` / 10,900 |
| **Test 1** (`deepseek-flash`, 5p 疗养院 — 跨厂商) | — | — | 22.5 | **25.0 / 30** | `stop` / 13,769 |
| **Test 2** (`qwen4-35b-a3b`, 4p 雾航渡轮/硬核禁谋杀) | 19.5 *(截断)* | 26.0 | 25.5 | **28.5 / 30** | `stop` / 12,983 |
| **Test 3** (`qwen3.8-27b`, 6p 停电宿舍/黑色幽默) | 17.5 | 24.0 | 21.5 | **24.5 / 30** | `stop` / 10,267 |
| **Test 4** (`qwen4-35b-a3b`, 5p 极夜气象站/规则超自然) | — | — | 25.5 *(截断)* | **28.0 / 30** | `stop` / 15,162 |
| **核心 4 组均值** *(qwen4 T1/T2 + qwen3.8 T1/T3)* | **18.0** | **23.9 (+5.9)** | **23.5** | **26.8 (+8.8)** | **4/4 零截断** |
| **英文 6 路总均值** *(3 模型 × 4 输入)* | — | — | **23.7** *(1路截断)* | **26.7 (+3.0)** | **6/6 `stop` (0% 截断)** |

---

## 五、⚠️ 组员协作与作业合规红线

1. **严禁手工改写 `final-generated-game.md` 正文**：助教将对 50% 提交做随机重生成核验，手工篡改游戏正文会导致 **Component B 直接 0/30**。如需提升质量，必须先修改 `jubensha-skill/`、重新生成，再同步更新 `submission/Submission_2_Skill/` 和 `Submission_3_Final_Input_and_Game/`。
2. **严禁往 `jubensha-skill/` 中加入任何代码、工具配置或硬编码剧情**：包含禁止功能会导致 **Component A 直接 0/35**；Unseen 测试产出高度雷同会导致 **Component C 直接 0/30**。
3. **严禁将 API Key 提交到本仓库**：本地测试请通过环境变量或临时命令行参数传入密钥。
