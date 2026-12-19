# Jubensha-Skill

NLP 课程小组作业仓库：面向约 70B 参数及以下通用大模型的纯文本剧本杀生成 Skill（`jubensha-generator`），支持生成 4–6 名玩家 + 1 名独立非玩家 DM 的完整游戏包。

- **选定主题集**：`15 — Duty Rota / Unknown Number / One Person Too Many`
- **游戏概念（Q3）**：*The Seventh Shift*（5 人，暴雪封山孤立疗养院夜班层，`pseudo_supernatural`）

---

## 1. 交付文件与内部文件区分

### 最终需要提交的文件（统一位于 `submission/`）

| 交付项 | 路径 | 说明 |
| :--- | :--- | :--- |
| **交付物 1：小组报告** | [`submission/Submission_1_Group_Report.md`](submission/Submission_1_Group_Report.md) | 英文报告（严格使用 `Q1`–`Q7` 编号，3,878 词）。提交前仅需补加组员姓名/学号封面并按需导出 PDF 或 Word。 |
| **交付物 2：Skill 目录** | [`submission/Submission_2_Skill/jubensha-skill/`](submission/Submission_2_Skill/jubensha-skill/) | 与根目录 [`jubensha-skill/`](jubensha-skill/) 完全一致，仅含 5 个合规纯 Markdown 文件（`SKILL.md`、`references/`、`assets/`）。 |
| **交付物 3：最终输入与生成游戏** | [`submission/Submission_3_Final_Input_and_Game/final-input.md`](submission/Submission_3_Final_Input_and_Game/final-input.md)<br>[`submission/Submission_3_Final_Input_and_Game/final-generated-game.md`](submission/Submission_3_Final_Input_and_Game/final-generated-game.md) | 完整 8 字段英文输入 + 最终版 Skill 在 `qwen4-35b-a3b` 上原样生成的游戏（*The Seventh Patient*，8,452 词，27.5/30）。**严禁手工修改正文内容**。 |

### 仅限组内参考的文件（不要随作业提交）

| 路径 | 用途 |
| :--- | :--- |
| `README.md`、`.gitignore` | 仓库说明与 Git 忽略规则。不要放入交付物 2 的 Skill 压缩包。 |
| `project-notes/` | 选题计划、`v1`–`v4` 迭代评测报告及 `project-notes/test-runs/` 下全部 20 份原始生成日志。 |

### 目录结构

```text
Jubensha-Skill/
├── README.md
├── jubensha-skill/                           # 纯文本 Skill 源目录（仅 5 个文件）
│   ├── SKILL.md
│   ├── references/
│   │   ├── game-design-guidelines.md
│   │   └── consistency-checklist.md
│   └── assets/
│       ├── canon-blueprint-template.md
│       └── game-output-template.md
├── submission/                               # 最终提交专用目录
│   ├── Submission_1_Group_Report.md
│   ├── Submission_2_Skill/jubensha-skill/
│   └── Submission_3_Final_Input_and_Game/
│       ├── final-input.md
│       └── final-generated-game.md
└── project-notes/                            # 内部开发与评测归档（不提交）
```

---

## 2. 如何使用 Skill 生成游戏

本 Skill 不依赖任何脚本、工具、插件或厂商特性，可直接运行在任意约 70B 参数及以下的通用指令遵循大模型上。

### 输入契约（8 个字段）

| 字段 | 要求 | 可接受取值 | 缺失时行为 |
| :--- | :--- | :--- | :--- |
| `theme_items` | 必填 | 恰好 3 个非空主题词 | 拒绝生成并提示补齐 |
| `number_of_players` | 必填 | `4`、`5` 或 `6`（不含独立 DM） | 拒绝生成 |
| `setting` | 必填 | 自由文本（场景与环境约束） | 拒绝生成 |
| `tone` | 必填 | 自由文本（整体基调与风格） | 拒绝生成 |
| `difficulty` | 选填 | `easy` / `medium` / `hard` | 默认 `medium` |
| `supernatural_mode` | 选填 | `realistic` / `pseudo_supernatural` / `supernatural` | 默认 `pseudo_supernatural` |
| `expected_playing_time` | 选填 | `60-90 min` / `90-120 min` / `120-180 min` | 默认 `90-120 min` |
| `special_requirements` | 选填 | 自由文本（自定义约束） | 默认 `none` |

### 运行步骤

1. **载入 Skill（作为 System Prompt）**：将 `jubensha-skill/` 下全部 5 个 Markdown 文件按以下顺序拼接放入系统提示词：
   1. `SKILL.md`
   2. `references/game-design-guidelines.md`
   3. `references/consistency-checklist.md`
   4. `assets/canon-blueprint-template.md`
   5. `assets/game-output-template.md`
   并附一句指令：要求模型按模板顺序在单轮回复中完整执行全部 7 个阶段并输出 Part 1–7，中途不停顿。
2. **发送用户输入**：在 User Message 中粘贴符合 8 字段契约的输入（下方提供 4 组标准用例）。
3. **推荐推理参数**：
   - `max_tokens`：`>= 16000`（完整输出通常消耗 10,000–15,000 tokens）
   - `temperature`：`0.6–0.7`
   - `stream`：`true`（通过 API 调用时开启流式，防止 120 秒网关超时）
   - 使用常规非思考模式（如 Qwen 设 `enable_thinking: false`，DeepSeek 设 `thinking: {"type": "disabled"}`）
   - API Key 仅通过环境变量传入，禁止写入仓库文件。

<details>
<summary>4 组标准评测输入（点击展开复制）</summary>

**Test 1：基准 / 最终提交输入（5人，疗养院，`pseudo_supernatural`，`medium`，`90-120 min`）**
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

**Test 2：Unseen 泛化模拟（4人，浓雾夜航渡轮，`realistic`，`hard`，`60-90 min`，禁谋杀）**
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

**Test 3：6 人反差基调压力测试（6人，停电高校宿舍，`realistic`，`medium`，`120-180 min`，黑色幽默）**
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

**Test 4：规则型超自然测试（5人，北极孤立气象站，`supernatural`，`hard`，`90-120 min`）**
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

## 3. 如何评测生成结果

评测时请直接按课程 **Section 11 的 B1–B6 评分标准（满分 30 分）** 做人工核对，不要仅依赖模型在 Part 7 的自检结论。

| 维度 | 满分 | 核对要点 |
| :--- | :---: | :--- |
| **B1. 主题融合** | 5 | 3 个主题词全部出现，且至少 2 个承担核心结构角色（机制、时间线、不在场证明、线索链或真相）。 |
| **B2. 约束满足与完整度** | 5 | 人数、场景、基调、难度、时长、`supernatural_mode` 与 `special_requirements` 均落实；Part 1–7 完整且 `finish_reason=stop`。 |
| **B3. 逻辑一致性** | 7 | 核对 Section 12 全部 15 项可观测项：唯一真相、时间线、地点、人物关系、知识边界、刻意谎言与意外矛盾区分、物理常识自洽。 |
| **B4. 可解性与公平性** | 5 | 仅凭玩家可见线索即可推出唯一真相；无“仅真相可见”前提；无真凶独占的核心定罪线索；红鲱鱼与真实时间线兼容。 |
| **B5. 可玩性与互动性** | 5 | 无凑数角色（全员均有核心推理贡献）、至少 3 名合理嫌疑人、冲突目标、中后期信息反转、互斥完备多结局。 |
| **B6. 叙事质量** | 3 | 英文表达清晰连贯、无冗余重复、反转有前期伏笔、无占位符残留。 |

### 人工复核 6 项重点

1. **完整性**：确认为 `stop` 正常结束，Part 1 全部表格（`1.0`–`1.8`）、Host Guide `3.3.1`–`3.3.4`、全部 `P1`–`PN` 角色本、全部 `C-01..` 线索卡、Part 6 与 Part 7 无缺失。
2. **因果与时间线**：确认所有动机与触发事件严格早于案发时间；Part 4 角色本、Part 5 线索与 Part 1.3 位置矩阵及换班方向一致。
3. **隔离与物理常识**：断联后无外线通话，断电后无未声明备用电源的市电设备，孤立场景中无凭空出现的 DNA、毒理或法医报告。
4. **知识边界**：核查 Part 4 各角色本（特别是第 7 节 *Reasons to Interact*）是否泄露 Part 1.5 禁区词或他人未公开秘密。
5. **可解性与结局互斥**：Part 6.3 证明链引用的关键线索均非真凶独占；Vote A 与 Vote B 的组合唯一映射到互斥结局。
6. **Unseen 泛化检查**：保持 Theme Set 15 不变并改动人数、场景、基调或超自然模式，确认生成内容为全新独立故事，不与 Test 1 雷同。

---

## 4. 当前基准成绩（`v1` -> `v4`）

详细逐行分析见 [`project-notes/v3-v4-en-evaluation-report.md`](project-notes/v3-v4-en-evaluation-report.md)。

| 测试用例与模型 | v1 (中文) | v2 (中文) | v3 (英文) | **v4 (英文定稿)** | v4 状态 / Tokens |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Test 1**（`qwen4-35b-a3b`，5人疗养院） | 17.5 *(截断)* | 24.0 | 25.0 | **27.5 / 30** | `stop` / 13,648 |
| **Test 1**（`qwen3.8-27b`，5人疗养院） | 17.5 *(跳表)* | 21.5 | 22.0 | **26.5 / 30** | `stop` / 10,900 |
| **Test 1**（`deepseek-flash`，5人疗养院） | — | — | 22.5 | **25.0 / 30** | `stop` / 13,769 |
| **Test 2**（`qwen4-35b-a3b`，4人渡轮/禁谋杀） | 19.5 *(截断)* | 26.0 | 25.5 | **28.5 / 30** | `stop` / 12,983 |
| **Test 3**（`qwen3.8-27b`，6人宿舍/黑色幽默） | 17.5 | 24.0 | 21.5 | **24.5 / 30** | `stop` / 10,267 |
| **Test 4**（`qwen4-35b-a3b`，5人极夜/超自然） | — | — | 25.5 *(截断)* | **28.0 / 30** | `stop` / 15,162 |
| **英文 6 路总均值** | — | — | **23.7** | **26.7 / 30** | **6/6 `stop`（0% 截断）** |

---

## 5. 协作与合规红线

- **禁止手工改写 `final-generated-game.md` 正文**：助教会对 50% 提交做随机重生成核查，手工改写正文会导致 Component B 计 0/30。如需改进，必须修改 `jubensha-skill/` 后重新生成，并同步更新交付物 2 和交付物 3。
- **保持 `jubensha-skill/` 纯净**：目录内严禁加入脚本、工具配置、`README.md` 或任何 Theme Set 15 的预写剧情（违规将导致 Component A 计 0/35 或 Component C 计 0/30）。
- **禁止提交 API Key**：本地测试仅通过环境变量传入密钥。
