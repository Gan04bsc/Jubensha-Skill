# 项目推进笔记：Q3 概念草案、最终输入与 Q6 实测计划

> **合规提醒**：本目录 `project-notes/` 仅用于小组开发与撰写报告参考，**绝对不要放进最终提交的 Skill 目录中**（Skill 目录仅允许包含 `SKILL.md`、`references/`、`assets/`）。

---

## 一、Q3 游戏概念草案（对应报告 Q3，非生成后总结）

**Selected Theme Set: 15 — Duty Rota / Unknown Number / One Person Too Many**

- **拟定标题（Proposed Title）**：《零点第七班》（英文拟译：*The Seventh Shift*）
- **场景设定（Setting）**：因暴风雪封山断路而与外界隔离的旧山谷疗养院深夜值班楼层（仅留少数夜间值守与滞留人员，通讯信号极不稳定）。
- **类型（Genre）**：伪灵异心理惊悚 / 封闭空间推理剧本杀（`pseudo_supernatural`）。
- **核心前提（Central Premise）**：暴雪夜，按值班表（Duty Rota）原本只有固定人数在岗的疗养院值班层突发关键人员失踪/核心事故；然而门禁记录、值班签名、监控残影与物资消耗反复指向楼层内存在“多出来的一个人”（One Person Too Many）。与此同时，在场各人的手机陆续收到同一个“未知号码”（Unknown Number）发来的匿名讯息——对方似乎清楚每个人的暗中行踪与旧日秘密，将整栋楼推入猜忌与规则失灵的恐慌中。
- **整体基调（Tone）**：阴郁压抑、细节逼真的规则怪谈式心理惊悚，兼顾严密逻辑推理与道德抉择张力。
- **预期玩家体验（Intended Player Experience）**：玩家先因“多出一人”和“神秘来电”陷入怪谈般的恐慌与互相怀疑；随后通过交叉比对值班表、拆穿彼此隐瞒与核查匿名讯息规律，逐步从心理惊悚转向抽丝剥茧的硬核推理，并在终局面对“揭发真相还是保全自身/他人”的多结局道德博弈。
- **三个主题词的预期角色（全部具备强结构性或关键功能）**：
  1. **Duty Rota（值班表）— 核心结构角色（时间线 & 空间位置锚点）**：规定全员当晚值班时段与巡查区域，成为核验不在场证明、暴露私自换班或伪造记录的核心推理骨架。
  2. **Unknown Number（未知号码）— 核心结构角色（线索投放 & 操控机制）**：贯穿不同轮次向特定角色或全员发送半真半假的警告、提示或勒索，既是推动剧情反转的线索载体，也是暴露幕后操控手法的关键技术/行为线索。
  3. **One Person Too Many（多出来的一个人）— 核心结构角色（核心事件 & 核心诡计）**：作为全案最核心的悬念与异常现象，贯穿人数清点、物证矛盾与最终真相（通过现实人为手段/身份错位/隐藏在场者制造“多一人”的错觉或事实）。
- **游戏独特卖点（What Makes It Distinctive）**：把东亚流行的“深夜值班规则怪谈”氛围与严格的现实逻辑推理结合，在 `pseudo_supernatural` 框架下让每一个诡异细节都能在终局落地为公平、可验证的因果链，同时通过个人目标冲突衍生出不同赢家与多结局。
- **为何三者属于同一个游戏**：值班表定义了封闭空间内本应精确可控的“人数与时空秩序”；“多出来的一个人”直接击穿了这份秩序并制造核心恐怖悬念；而“未知号码”则像在暗处监视这份秩序的第三方声音，将恐惧转化为玩家之间的实时猜忌与博弈——三者共同构成“秩序 → 异变 → 监听与操控”的完整惊悚闭环。

---

## 二、最终输入草案（Final Input — 对应提交物 3）

> 未来定稿英文版 Skill 后，将此输入译为英文并输入**最终版 Skill**，真实生成最终提交的游戏（切勿手工改动生成正文）。

```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 5
setting: 暴风雪封山断路的偏远旧山谷疗养院深夜值班楼层
tone: 阴郁压抑、带有深夜规则怪谈氛围的心理惊悚推理
difficulty: medium
supernatural_mode: pseudo_supernatural
expected_playing_time: 90-120 min
special_requirements: 全员均须有隐藏动机或秘密，且至少设计一名角色在案发前后私自调换过值班时段；结局须包含揭露真相与掩盖秘密两条对立走向。
```

---

## 三、第 4 步实测计划（直接用于报告 Q6：至少 3 组差异输入 + 失败分析）

为充分暴露 v1 Skill 在不同人数、场景、基调、难度与特殊约束下的问题（并模拟助教的 C 项 Unseen Testing），按以下 **4 组输入**依次实测：

### Test Input 1：基准测试（5人 / 疗养院 / 伪灵异心理惊悚 / Medium）
直接使用上方“最终输入草案”，测试核心场景下 v1 Skill 的基线表现。

### Test Input 2：高难写实 + 换场景缩人数（模拟 C 项 Unseen Test）
```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 4
setting: 浓雾抛锚、无法靠岸的跨海夜航渡轮船员与值班甲板层
tone: 冷峻克制、偏硬核写实的暗黑悬疑
difficulty: hard
supernatural_mode: realistic
expected_playing_time: 60-90 min
special_requirements: 禁止血腥谋杀描写，核心事件须为重要机密物品失窃或关键人物主动藏匿失踪。
```
**测试目标**：检验换到 4 人、短时长、纯写实、禁谋杀后，Skill 是否能彻底摆脱方案 A 影子并生成紧凑硬核的全新游戏。

### Test Input 3：满员 6 人 + 反差基调（喜剧/黑色幽默）压力测试
```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 6
setting: 深夜停电且门禁锁死的高校期末自习与宿舍管理楼
tone: 荒诞轻快、充满反转误会的黑色幽默悬疑
difficulty: medium
supernatural_mode: realistic
expected_playing_time: 120-180 min
special_requirements: 包含一对彼此隐藏的秘密同盟；至少一名角色的刻意谎言与另一名角色的合理误解产生喜剧性的连锁反应。
```
**测试目标**：6 人 + 长时长 + 喜剧反差，最容易暴露 ≤70B 模型在长文本下的**边缘凑数角色、时间线撞车、遗漏第 6 人剧本或基调跑回沉重恐怖**等问题，极有价值用于 Q6 失败案例分析！

### Test Input 4：规则型超自然 + 棘手约束测试
```text
theme_items: Duty Rota, Unknown Number, One Person Too Many
number_of_players: 5
setting: 极夜断联的北极孤立气象监测站换班夜
tone: 幽闭、冰冷、克制的科幻微恐悬疑
difficulty: hard
supernatural_mode: supernatural
expected_playing_time: 90-120 min
special_requirements: 允许存在一种异常物理或超自然现象，但该现象的触发条件与留下的客观痕迹必须完全可由玩家线索推导，绝不能在结局靠神秘学硬解释。
```
**测试目标**：检验 `supernatural` 模式下，Skill 能否守住 B4“公平可解性”底线，不发生机械降神。

---

## 四、Q6 评估打分记录表模板（严格对齐第 11 节 B1–B6，满分 30 分）

每次跑完一个测试输入，立刻填下表并保留原始输出，**遇到明显问题绝不要删掉，原样记录进“失败案例分析”**：

| 测试编号 | Skill 版本 | 测试模型 | B1 主题融合 (/5) | B2 约束完整 (/5) | B3 逻辑一致 (/7) | B4 可解公平 (/5) | B5 可玩互动 (/5) | B6 叙事质量 (/3) | 总分 (/30) | 发现的典型问题 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| Test 1 | v1 | `[模型名]` | | | | | | | | |
| Test 2 | v1 | `[模型名]` | | | | | | | | |
| Test 3 | v1 | `[模型名]` | | | | | | | | |
| Test 4 | v1 | `[模型名]` | | | | | | | | |
| *(迭代后重测)* | v2 | `[模型名]` | | | | | | | | |

### 失败案例深度剖析记录模板（对应 Q6 五步法）
1. **测试输入（Input）**：`[粘贴完整输入]`
2. **出了什么问题（What went wrong）**：`[引用原文具体矛盾/缺失，例如：真相说 22:30 停电，但 P4 剧本写 22:35 在走廊开灯看到 P2]`
3. **根因分析（Why it happened）**：`[例如：v1 模板未强制要求角色本时间线逐条拷贝权威矩阵时间点，或单轮输出过长导致后半段注意力衰减]`
4. **对 Skill 做的修改（What changed in Skill）**：`[写明改动了哪个文件的哪条指令]`
5. **重测改进效果（Did it improve?）**：`[用同一/同类高难输入重跑后的前后对比与得分变化]`
