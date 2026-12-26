<p align="center">
  <a href="https://www.tencentcloud.com/act/pro/cps?intl_cps_key=2f4a8cf72cac09dbb3628515d50f836e" target="_blank" rel="sponsored noopener noreferrer">
    <img src="https://lvsir18.github.io/assets/img/tencent-cloud-promo.svg?v=2" width="100%" alt="腾讯云国际站限时特惠：Lighthouse、CVM 云服务器、云数据库低至 $1.68/月起（推广）">
  </a>
</p>
<p align="center"><sub>推广</sub> · <strong><a href="https://www.tencentcloud.com/act/pro/cps?intl_cps_key=2f4a8cf72cac09dbb3628515d50f836e" target="_blank" rel="sponsored noopener noreferrer">腾讯云国际站热门云产品限时特惠，低至 $1.68/月起 →</a></strong></p>

# CMU 11-768 AI Agents 2026 秋季课程笔记

Daniel Fried 和 Graham Neubig 主讲。全套 23 篇中文笔记按课程官网的教学顺序编排，涵盖工具使用、上下文管理、规划、Agent 训练、系统安全、人机协作与推理时搜索。每讲包含机制、应用例子、复习问答及相应资料。纯教学例子用于解释方法，课堂资料链接列在每篇内。[课程官网](https://www.cmu-agents.com/) · [官方课表](https://www.cmu-agents.com/#/schedule)

## 逐讲目录

| 讲次 | 上课日期 | 独立笔记 | 主要材料 |
| --- | --- | --- | --- |
| L01 | 08-25 | [什么是 Agent，它如何工作](lectures/01-agent-loop.md) | 课件、录像 |
| L02 | 08-27 | [语言模型如何使用工具](lectures/02-tool-use.md) | 课件、录像 |
| L03 | 09-01 | [长上下文管理](lectures/03-long-context.md) | 课件、录像 |
| L04 | 09-03 | [记忆与技能](lectures/04-memory-and-skills.md) | 课件、录像 |
| L05 | 09-08 | [规划、任务分解与多 Agent 协调](lectures/05-planning.md) | 课件、录像 |
| L06 | 09-10 | [代码与软件工程 Agent](lectures/06-coding-agents.md) | 课件、录像 |
| L07 | 09-15 | [计算机操作 Agent](lectures/07-computer-use.md) | 课件、录像 |
| L08 | 09-17 | [Agent 的监督微调](lectures/08-agent-sft.md) | 课件、录像 |
| L09 | 09-22 | [Agent 强化学习基础](lectures/09-rl-foundations.md) | 课件、录像 |
| L10 | 09-24 | [深度研究 Agent](lectures/10-deep-research.md) | 课件、录像 |
| L11 | 09-29 | [Agent 进阶强化学习](lectures/11-advanced-rl.md) | 课件、录像 |
| L12 | 10-01 | [强化学习系统](lectures/12-rl-systems.md) | 课件、录像 |
| L13 | 10-06 | [Agent 安全、沙箱与凭据管理](lectures/13-agent-safety.md) | 课件、录像 |
| L14 | 10-08 | [OpenHands 的架构与实践](lectures/14-openhands.md) | 课件、录像 |
| L15 | 10-20 | [工作流编排与监控](lectures/15-orchestration.md) | 课件 |
| L16 | 10-22 | [Agent 可观测性与监控](lectures/16-observability.md) | 课表列出阅读材料，课件未公开 |
| L17 | 10-27 | [Agent 与未来工作](lectures/17-future-of-work.md) | 课件 |
| L18 | 10-29 | [多 Agent 系统](lectures/18-multi-agent-systems.md) | 课件 |
| L19 | 11-10 | [人与 Agent 的交互](lectures/19-human-agent-interaction.md) | 课件 |
| L20 | 11-12 | [轨迹采样、重排序与 Critic](lectures/20-reranking-and-critics.md) | 课件 |
| L21 | 11-17 | [树搜索与环境规划](lectures/21-tree-search.md) | 课件 |
| L22 | 11-19 | [如何信任 AI Agent](lectures/22-trusting-agents.md) | 课件 |
| L23 | 11-24 | [构建代码 Agent 的经验](lectures/23-sasha-rush.md) | 课表已确认讲题，课件未公开 |

L19 已按现已公开的 [Valerie Chen 课件](https://www.cmu-agents.com/slides/2026-11-10-valerie-chen.pdf) 补全。L23 的课表题目已确认为 Lessons in Building a Coding Agent，公开课件和录像仍未放出，笔记里的自摘要材料是延伸阅读。L16 的课表列出 Eric Wallace 与阅读材料，独立课件仍未公开。

## 官网与录像对照

截至 2026 年 12 月 26 日，官网课表有 23 个教学主题，含嘉宾场。项目答疑、海报展示和假期单列。Graham Neubig 的讲师版可核对 L01–L14 共 14 个讲次，课程列表正文未提供可读取的实时总数。CMU CS Learn 官方频道的列表快照显示 3 个视频，第 1 讲已有两个版本。L01 的时间轴对应校方剪辑版，L02–L14 的回看链接对应讲师版。[官方课表](https://www.cmu-agents.com/#/schedule) · [讲师版播放列表](https://www.youtube.com/playlist?list=PLSN0qpDfUvTM) · [录像索引](https://youtubecollector.com/lectures/carnegie-mellon-university-11-768) · [CS Learn 版播放列表](https://www.youtube.com/playlist?list=PLf0BEPn2BGr0) · [CS Learn 官方频道](https://www.youtube.com/channel/UCqvooOJo8792T83va7LMMSA)

## 与 CS336 的概念对照

| CS336 概念 | 在 Agent 中对应的问题 | 相关讲次 |
| --- | --- | --- |
| Token 化与模板 | 消息、工具调用和观察如何序列化 | [L02](lectures/02-tool-use.md)、[L08](lectures/08-agent-sft.md) |
| 推理与 KV cache | 长轨迹的输入量、延迟和复用 | [L03](lectures/03-long-context.md)、[L12](lectures/12-rl-systems.md) |
| 策略梯度、GRPO | 如何给多步动作分配训练信号 | [L09](lectures/09-rl-foundations.md)、[L11](lectures/11-advanced-rl.md) |
| 评测 | 如何判断一次动作、整条轨迹及多次交付真正成功 | [L06](lectures/06-coding-agents.md)、[L20](lectures/20-reranking-and-critics.md)、[L22](lectures/22-trusting-agents.md) |

## 课程速览

[工具、上下文与应用](lectures/02-07-capabilities-and-domains.md) · [训练、运行边界与编排](lectures/08-15-training-and-systems.md) · [交互、搜索与可信度](lectures/16-23-interaction-and-search.md)

