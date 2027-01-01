# 科研论文写作与审校

`$nature-science-writing` 是一个用于中英文科研稿件的 Codex Skill，面向 Nature、Science 等综合性期刊的跨学科读者。默认从论文文字开始检查，先看引言承诺了什么、结果支持了什么、摘要和讨论有没有扩大结论，再处理句子。

## 开始使用

在 Codex 中附上论文文件或粘贴一段原文。需要检查全文时，可以直接发送下面这句话。

> 请用 $nature-science-writing 检查这版论文的文字。先核对标题、摘要、引言、结果和讨论的主张是否一致。按影响排序，给出章节、原句、问题、依据和最小改法。意见用中文，英文改句保留英文。先给报告，不改动原文件。

只检查一段时，可以说“用 $nature-science-writing 看这段 Results。保留数字、比较对象和限定词，只改确实会误导读者的句子。”

### 一条意见会是什么样子

下面是虚构的简例。假设 Results 只报告所分析样本中的相关性。

| 项目 | 审查意见 |
| --- | --- |
| 位置与原句 | Abstract 末句 “X drives Y in all tissues.” |
| 对照依据 | Results 第二段只报告 X 与 Y 的关联，研究范围仅覆盖受分析样本。 |
| 为什么要改 | “drives” 引入了因果方向，“all tissues” 超出了样本范围。 |
| 建议替换 | “X was associated with Y in the samples analyzed.” |

如果材料缺少关键数值或比较基准，Skill 会标记待核项。原句准确时可以直接保留。

## 选择任务

- [文字审查](skills/nature-science-writing/references/text-review.md) 给出跨章节核对、逐段阅读和局部改句的方法。
- [故事与结构](skills/nature-science-writing/references/story-and-structure.md) 从已有材料整理主张、图表顺序和证据缺口，辅助分章节起草。
- [改稿与审查](skills/nature-science-writing/references/editing-and-audit.md) 用于投稿前精修、模拟审稿及文献核验。
- [图表与配色](skills/nature-science-writing/references/figures-and-color.md) 用于图表层级、配色和图注检查。
- [审稿与返修](skills/nature-science-writing/references/rebuttal-and-revision.md) 将审稿意见与回复、稿件位置和实际改动逐条对应。

具体期刊要求随稿型和版本而变，按投稿时的作者指南核实。审查意见需作者结合原始证据确认。

## 安装

在有仓库读取权限的 Codex 中发送以下请求。

> 请用 $skill-installer 从 GitHub 仓库 wanziw/nature-science-writing 安装 skills/nature-science-writing。

也可以把 [skills/nature-science-writing](skills/nature-science-writing) 整个目录复制到 `~/.codex/skills/` 下，保留内部目录层级。安装后在新对话中使用 `$nature-science-writing`。无需另行下载原始材料。
