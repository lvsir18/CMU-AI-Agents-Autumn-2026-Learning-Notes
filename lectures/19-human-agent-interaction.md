# L19 · 人与 Agent 的交互

[课程目录](../README.md) · [上一讲 L18](18-multi-agent-systems.md) · [下一讲 L20](20-reranking-and-critics.md)

2026 年 11 月 10 日 · Valerie Chen  
[官方课件](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf) · [Completion ≠ Collaboration](https://arxiv.org/abs/2510.25744) · [PULSE](https://arxiv.org/abs/2510.09801)

本讲把评价对象从“最终产物是否好看”转到协作过程。课件用同一道数据科学题对照两条轨迹：一条让 Agent 独自做完再把长报告和大量代码交给用户；另一条在中途展示初步统计、询问数据如何收集，再继续分析。对许多 Agent 场景，过程本身就是产品。用户需要在过程中获得领域与数据知识，才能做后续判断。[官方课件，开场案例](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf)

## 协作目标怎样改写“有用”

开场案例的任务是：根据给定数据，判断是否在西雅图开咖啡店。若把 Agent 看成端到端执行器，成功标准是最后报告有洞察。若把 Agent 看成协作伙伴，成功标准还要包括：用户能否核对中间结果、能否补充采集背景、以及后续分析是否建立在已确认的假设上。课件把后一种目标写成：支持用户的分析过程，承担子任务，并提供脚手架。[Scaling Collaborative Effort with Agents](https://arxiv.org/abs/2510.25744)

| 轨迹 | 用户看到什么 | 过程提供什么 | 失败时的代价 |
| --- | --- | --- | --- |
| 端到端交付 | 长说明和大量代码 | 最终结论 | 出错后只能回头读代码 |
| 分段协作 | 初步统计与澄清问题 | 数据背景、可核对假设 | 用户可在早期纠正口径 |

## 旧的人机交互原则仍然适用

课件回顾混合主动交互：人和系统各自在合适时机贡献自己更擅长的部分。Amershi 等人的 18 条人机交互准则覆盖开始前、交互中、出错时和长期使用。对照 2019 年的假设与今天的 Agent 场景，变化主要在交互形态，原则本身仍然成立。[Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)

| 阶段 | 2019 年常见假设 | Agent 时代的对应要求 | 相关准则 |
| --- | --- | --- | --- |
| 开始前 | 调用预定义服务 | 说清目标与约束 | G1、G2、G3 |
| 进行中 | 等待一次预测 | 监视进度，打断或转向 | G4、G7、G8 |
| 结束后 | 接受或覆盖模型预测 | 检查结果并要求后续动作 | G9、G11、G16 |

主动式 Agent 进一步决定何时展示、展示什么。它读取用户提示、历史会话和当前代码，而不只是等待下一条指令。ToM-SWE 用用户心智模型帮助软件工程 Agent 处理不够明确的请求。课件中的实地反馈是：它能帮用户把旧对话里已有的规则写清楚；对有上下文、但表述略含糊的请求最有用；对非常空泛的请求仍然吃力。[ToM-SWE](https://arxiv.org/abs/2510.21903)

另一项五日现场研究收集了 229 次交互、5732 个干预点。系统可用性评分较高，例如易学、易用、愿意常用的同意比例分别约为 93%、87%、86%，集成感约为 67%。干预更多出现在改代码和代码审查。结论是：主动介入可以改善交互，但时机和打扰成本需要仔细设计。[Developer Interaction Patterns with Proactive AI](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf)

## 从交互中学习

协作依赖多轮交互，而大多数交互没有显式点赞或打分。PULSE 用少量带标签样本训练一个预测用户评分的模型，再把有标签和无标签交互合在一起估计两种 Agent 设计的效应量。输入是高维轨迹：动作、观察、用户消息数、情绪，以及“有没有测代码”“有没有提交”这类过程特征。课件报告，这种特征比直接把原始轨迹交给基线模型，相关性提高超过 26%。[PULSE](https://arxiv.org/abs/2510.09801)

在真实平台上，研究覆盖数月、超过 1.5 万名用户。更换底层模型对体验影响最大，约 6%–8%；更换推理策略约有 3% 的显著影响；减少记忆没有显著差别。PULSE 相对只看已标注样本的朴素估计，置信区间最多缩短约 40%，同时与朴素基线保持一致。

同一类隐式信号还可以进入模型开发。课件提到用稀疏真实结果训练 rubric critic，以及把用户交互蒸馏成奖励、再更新权重的实时训练循环。要点是：显式成功信号稀疏时，交互过程本身仍携带可用反馈；这些信号既能优化 harness，也能训练模型。[A Rubric-Supervised Critic from Sparse Real-World Outcomes](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf)

## 下游影响：完成任务不等于理解任务

自动评测之外，还要看用户是否理解自己交付的代码。一组对照先让用户用 Agent 或聊天机器人按测试用例建网站，再用即时生成的个性化问题检查理解，最后在不能继续使用 Agent 的条件下扩展代码。结果显示：用 Agent 的用户更高效，但即时测验暴露出理解不足；他们在后续扩展上略好，主要是因为初始正确率更高，而不是因为真正掌握了代码。[Code with Me or for Me?](https://arxiv.org/abs/2507.08149) · [(Im)Paired Programming](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf)

课件从高效用户中归纳出三条习惯：少用空泛提示，改用技术表述；真正阅读生成代码；追求更短、更少注释堆砌的代码。冗长代码也会伤害后续 Agent。相对人类修改，Agent 修改往往增加更多行，并且常在输入校验或错误处理处补代码，后续却没有把这些分支处理完整。基于 Agent 代码继续修仓库时，resolve rate 会下降。[Is Agent Code Less Maintainable Than Human Code?](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf)

最后一部分讨论能力培养。课件把会用 Agent 视为新的职业技能，并以 forward deployed engineer 为例。一项四周训练显示，学生能在综合 rubric 下产出更好的交付物；使用 Claude Code 的增益更大。学习曲线并不线性，善于创造的学生可能获得更大提升。四周里，人机分工也从更多人工独立完成，转向更多共同完成或由 Agent 主导；审查和编辑 Agent 输出的比例上升。[Upskilling Together](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf)

## 复习

- **为什么最终报告有洞察仍可能是失败的协作？** 用户若无法核对中间假设、补充数据背景或理解代码，后续决策和修改都会失去依据。
- **PULSE 为什么要用无标签交互？** 真实部署里显式评分很少，预测模型可以把大量无标签轨迹变成可用的比较信号。
- **Agent 提高了完成率，还要测什么？** 用户理解、后续扩展能力、代码可维护性，以及人是否学会更有效地使用 Agent。
