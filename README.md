# JC4003 剧本杀生成 Skill · Group 39

当前提交版为英文 v5。第 15 组主题为 **Duty Rota / Unknown Number / One Person Too Many**。设计阶段拟题为 *The Seventh Shift*，最终生成游戏为 **The Sixth Bed Answers**。保留了原定的暴雪疗养院场景、5 名玩家、1 名独立 DM 和 105 分钟流程。

## 提交哪三个文件

从 [Group39_Submit](Group39_Submit/) 下载原文件，按课程平台的三个入口分别上传。无需上传仓库、评测档案或中文原型。

| 课程入口 | 提交文件 | 内容 |
|---|---|---|
| Submission - Report | [Group39_01_Report.pdf](Group39_Submit/Group39_01_Report.pdf) | 英文 Q1–Q7、工作流图、历史失败分析和 v5 复测 |
| Submission - Skill body | [Group39_02_Skill.zip](Group39_Submit/Group39_02_Skill.zip) | 一个 `jubensha-skill/` 目录，限五个静态 Markdown 文件 |
| Submission - Full game generated | [Group39_03_Full_Game.zip](Group39_Submit/Group39_03_Full_Game.zip) | 完整的 `final-input.md` 与 `final-generated-game.md` |

组内阅读可打开[英文报告原稿](submission/Submission_1_Group_Report.md)、[提交版 Skill](submission/Submission_2_Skill/jubensha-skill/)、[完整输入](submission/Submission_3_Final_Input_and_Game/final-input.md)和[完整游戏，含剧透](submission/Submission_3_Final_Input_and_Game/final-generated-game.md)。根目录的 [jubensha-skill](jubensha-skill/) 是同一份英文 Skill。

## 运行与评测

在新的文本对话中按下列顺序加载五个文件的**正文**，再发送一份输入。支持系统消息时可将五份正文合并为系统消息，并将输入单独作为用户消息。Skill 本身只需文字，不依赖脚本、服务或下载。

1. [SKILL.md](jubensha-skill/SKILL.md)
2. [game-design-guidelines.md](jubensha-skill/references/game-design-guidelines.md)
3. [consistency-checklist.md](jubensha-skill/references/consistency-checklist.md)
4. [canon-blueprint-template.md](jubensha-skill/assets/canon-blueprint-template.md)
5. [game-output-template.md](jubensha-skill/assets/game-output-template.md)

| 字段 | 输入要求 | 省略时 |
|---|---|---|
| `theme_items` | 三个不同的非空主题，逗号分隔或字符串列表。本作业固定为第 15 组 | 要求补齐 |
| `number_of_players` | 整数 4、5 或 6，DM 另计 | 要求补齐 |
| `setting` | 非空场景文字，注明地点和限制 | 要求补齐 |
| `tone` | 非空风格文字 | 要求补齐 |
| `difficulty` | easy、medium、hard | medium |
| `supernatural_mode` | realistic、pseudo_supernatural、supernatural | pseudo_supernatural |
| `expected_playing_time` | 60-90 min、90-120 min、120-180 min | 90-120 min |
| `special_requirements` | 额外要求，如禁止暴力、隐藏同盟 | none |

可复制的四个用例分别为 [T1 疗养院](project-notes/v5/T1/input.md)、[T2 渡轮](project-notes/v5/T2/input.md)、[T3 宿舍](project-notes/v5/T3/input.md) 和 [T4 极地站](project-notes/v5/T4/input.md)。每次只传一个输入，不把示例答案、评价或旧故事放入上下文。新测试可更换人数、场景、基调等字段，保留三个主题。

**千问复测结果**

| 模型 | 输出上限 | 正常结束 | B1–B6 内部均分 | 主要问题 |
|---|---:|---:|---:|---|
| qwen3.8-27b | 16,000 | 2/2 | 15.8/30 | 角色目标泄露答案、事件时间冲突 |
| qwen4-35b-a3b | 16,000 | 0/3 | 15.8/30 | 线索卡或自检中途截断 |
| qwen4-35b-a3b | 32,768 | 3/3 | 18.0/30 | 关键证据未公开、钥匙去向和投票规则矛盾 |

模型只在 T1 共用场景，补测是独立重跑。均分仅供组内定位问题，不用于模型排名或预测课程成绩。对长输出模型建议单独预留 32,768 输出 token，并给输入留足上下文。详细用量、补测和逐例证据见[千问复测报告](project-notes/v5/Qwen_Evaluation.md)。各次复测样本均已保留，未替换正式游戏。

**审阅方法。** 先查七部分是否齐全，时长是否包含开场、投票和揭晓，再核对角色册、时间线、角色位置、可用设备和证据的公开轮次。仅看公开材料与卡片 Face 尝试排除其他嫌疑人。最后检查投票平局、每人的两个目标和第 7.3 节的模型修补。评分权重按主题 5、完整度 5、一致性 7、可解性 5、互动 5、叙事 3 分。自检全通过不等于逻辑无误。

## 版本与记录

- [v5 运行记录](project-notes/v5/Run_Record.md)保留正式生成件的文件指纹及组内核验结果。正式版来自独立的 Codex 生成，未手改剧情。v5 的三个 Codex 测试、千问 16,000 上限首轮及 32,768 上限补测分别存档。
- [v1–v4 历史评估](project-notes/v3-v4-en-evaluation-report.md)及[原始日志](project-notes/test-runs/)保留原先的选稿和自评分，历史稿中的“最终版”指当时版本。上一版可按提交 `ed9f8de` 查阅。
- 课程允许改进 Skill 后完整重跑。若更改 Skill，务必重新生成，成套更新输入、输出、报告与压缩包。不要在提交游戏上手改正文。不要上传凭据、聊天记录、课件或复习资料。
