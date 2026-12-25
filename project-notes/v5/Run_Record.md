# JC4003 第 39 组 | 生成与核查记录（仅组内留存）

课程平台只上传项目根目录 Group39_Submit 文件夹内的三份文件。这里是小组备查资料，无需随作业提交。

## 提交对应关系

| 课程入口 | 上传文件 | 内容 |
|---|---|---|
| Submission - Report | Group39_01_Report.pdf | 英文 Q1–Q7，含流程图、失败分析与完整输入 |
| Submission - Skill body | Group39_02_Skill.zip | 一个 jubensha-skill 根目录，共 5 份 Markdown |
| Submission - Full game generated | Group39_03_Full_Game.zip | final-input.md 和 final-generated-game.md 两个完整文件 |

按课程截图，三个入口均属 Group 39，截止时间为 2026-12-31 23:59（UTC+8）。课程简章没有指定必须使用 ZIP 或必须列出学号。未登录课程平台，未提交或覆盖任何线上内容。若具体上传页限制格式，以该页面为准。

## 生成记录

本次保留课程主题集 15 和小组原定的 5 人疗养院英文输入。原报告的 The Seventh Shift 是设计阶段拟题，输出标题由模型生成。最终游戏为 *The Sixth Bed Answers*。

使用英文 v5 的五份静态文本与原始 final-input.md，在独立的 Codex 模型上下文完成 T1。没有额外指定人物、剧情、线索或结局。模型直接生成 Markdown，文件工具只负责载入与保存。最终压缩包中的两份文件分别与原输入和本次选定的生成原件逐字节相同。请保留生成的第 7 部分及模型自行作出的修正。不要单独修改游戏内容。

保留的是实际输入、输出、版本、核验摘要及 SHA-256 文件指纹。指纹可检查后续字节变化，不能证明模型会逐字复现。没有虚构随机种子、采样温度、模型参数规模或服务端令牌消耗。Q6 历史模型记录与本次运行分开统计。本轮另以千问 27B、35B 完成 5 组首测及 3 组 35B 补测，见[千问复测报告](Qwen_Evaluation.md)。没有真人桌游测试。历史自评分不等于教师的评分。

| 场景 | 标题 | 玩家册 | 卡片 | 游戏部分 | 不同检查编号 |
|---|---|---:|---:|---:|---:|
| T1 | The Sixth Bed Answers | 5 | 10 | 7 | 15 |
| T2 | The Fifth Fare | 4 | 8 | 7 | 15 |
| T3 | Six Present, One Washable | 6 | 12 | 7 | 15 |

## 五份 Skill 文本的加载顺序和 SHA-256

按以下顺序把正文放入同一上下文，再提供 T1 原始输入。仅凭文本即可运行。若改动 Skill，请重新生成游戏、复核报告并更换成套文件。

1. SKILL.md  
   `72d9530923b04d63f7277785b6476fa466bf30c4130fed0ceecdae2fc32114b5`
2. references/game-design-guidelines.md  
   `89b884a773a7148bbce0c31dc481e65021788673e76614d521a99ec6568093be`
3. references/consistency-checklist.md  
   `aec85675c251bb69ec1ece6ef9eabe1b3b2f330ea3526c5cc1ed674c336f9735`
4. assets/canon-blueprint-template.md  
   `bff23ba088eb97c1edbf6696689042dc3d6f4f1fa95ecb5a0270281505544e35`
5. assets/game-output-template.md  
   `a0f374bd78013aa6239c1f2ece6066bb711ed6b678e9c556983081dc70f4cd17`

## 提交文件指纹

- Group39_01_Report.pdf  
  `24480c6733b0059de5c90d8de9c0757386302a610855307f6976a07a691a57cd`
- Group39_02_Skill.zip  
  `45a60539a0dc596011ab9af49a3b736fee16e1f81d8c8f317d002c425449044b`
- Group39_03_Full_Game.zip  
  `cb102a0286a6020b8a0a518fc1107f844845c8fa8832b48b392d2923d8dfce52`

## 原始输入与输出指纹

- T1 输入  
  `21578b8d0fe7767ca7582653522873a7b0dc0d90c6d26284bb2164c70c00d413`
- T1 原始游戏  
  `eda1240dc3964ef66b1163cf125fb34b9fd5db26b59c9fc9059fad1d1c905382`
- T2 输入  
  `1f9f0edde09902a6f0ff72aadf4d17d678e70a226fd3ec16e9958f2818b3e2d3`
- T2 原始游戏  
  `654497ec954620df26a9466f824d281055a3254c7ff4707e99aab0e5c922c294`
- T3 输入  
  `ea51c7fbd6cddeec44021ea37c3dccfd39a00411c1e8ee3c13440b209bec6734`
- T3 原始游戏  
  `cf3dfb940c6c8032c71d4f60b7f986a3b879e282f67d8819dc4e644a6c11a4bc`

T2 渡轮和 T3 宿舍是 Q6 的评测用例。它们与 T1 一并留档，仅 T1 属于第三个提交入口。原始的早期 20 次测试日志仍保留在原项目 project-notes/test-runs 中。

## Q6 补充核查（包含剧透）

1. T1 只给另一独立模型看 10 张卡片的 Face，不提供角色册、DM 说明或解答。它独立判断 Orrin Reed 在 Bath 于 01:04:50 选择第 17 轨，01:05:00 至 01:05:40 持续按下 SEND 与 KEEP，为在 02:00 销毁前保留母亲的控诉。它也排除了便携磁带和监听回路。核查保留一项边界，卡面证明录制机制和指示灯，但没有播放封存副本，也不能直接证明控诉内容属实。
2. 计分规则按第 3.3 节的五份具名选票与两项公开声明逐项检验。每票 5 个操作者选项 × 2 个处理选项，共 10^5 × 2² = 400,000 种状态。0 人全胜 35,232 种、1 人全胜 170,560 种、2 人全胜 164,768 种、3 人全胜 29,440 种。它们是逻辑可达性统计，并非实际玩家选择的概率。
3. v5 的字数目标为软约束。若用英文数字词单位计数并将连字符词合并，T1 约 5,792，T2 约 4,672，T3 约 5,955，含表格、编号和自检。课程 2,500–4,000 词建议仅适用于报告。
4. 组别依据课程截图，报告只标 Group 39，未添加未核实的姓名或学号。课程说明允许修改 Skill 后重跑，游戏内容必须保留模型输出，允许拆分与排版。内部核查脚本未放入 Skill，也不是生成游戏的依赖。
