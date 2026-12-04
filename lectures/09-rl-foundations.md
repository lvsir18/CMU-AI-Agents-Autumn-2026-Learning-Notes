# L09 · Agent 强化学习基础

[课程目录](../README.md) · [上一讲 L08](08-agent-sft.md) · [下一讲 L10](10-deep-research.md)

2026 年 9 月 22 日 · Daniel Fried  
[官方课件](https://www.cmu-agents.com/slides/lecture-09-rl-basics.pdf) · [讲师录像](https://www.youtube.com/watch?v=paAcPaaYZGM)

## 录像回看

[20:00 轨迹概率与期望回报](https://www.youtube.com/watch?v=paAcPaaYZGM&t=1200s) · [32:00 REINFORCE](https://www.youtube.com/watch?v=paAcPaaYZGM&t=1920s) · [52:00 历史相关基线](https://www.youtube.com/watch?v=paAcPaaYZGM&t=3120s) · [1:04:00 组内基线](https://www.youtube.com/watch?v=paAcPaaYZGM&t=3840s)

## 状态、动作、奖励与轨迹

策略根据历史 $h_t$ 采样动作 $a_t$，环境返回新观察。一次完整尝试称为轨迹 $\tau$，结果被验证器映射成回报 $R(\tau)$。课程的数字搜索例子只给高低提示与终点成功信号。Agent 需要把每次提示合并成一个可行区间，再选择下一次猜测。即便动作实现为多 token 的工具调用，环境通常要等动作完整才给出观察。[官方课件，数字搜索示例](https://www.cmu-agents.com/slides/lecture-09-rl-basics.pdf#page=2)

假设隐藏数在 1–16。先猜 8，返回“大于 8”。猜 12 得到“小于 12”，可行区间收缩到 9–11。接着猜 10，得到“大于 10”，最后猜 11 成功。若只按终点打分，这条轨迹的每个动作都共享同一个回报，无法直接得知哪一个动作使搜索效率提高。

## 从概率分解到 REINFORCE

记策略在同一任务上的期望回报为 $J(\theta)=\mathbb E_{\tau\sim\pi_\theta}[R(\tau)]$。假设给定动作后环境转移与模型参数无直接关系，轨迹对数概率的参数梯度来自模型动作。忽略折扣时有

```math
\nabla_\theta J=\mathbb E[(R(\tau)-b)\sum_t\nabla_\theta\log\pi_\theta(a_t\mid h_t)].
```

当基线 $b$ 与当前采样动作独立时，减去它可以改变估计方差而保留期望梯度。$b=0$ 且回报只有 0 和 1 时，失败轨迹的直接权重为零。课程将这种情形和从模型采样、筛选成功并拟合的 ReST 思路联系起来，并指出采样与更新协议的差异。[官方课件，第 23–28 页](https://www.cmu-agents.com/slides/lecture-09-rl-basics.pdf#page=23)

## 组内优势的直觉

若同一任务采四条轨迹，奖励为 $[1,0,1,0]$，组均值为 $0.5$，用减均值的简化优势得到 $[0.5,-0.5,0.5,-0.5]$。成功动作在采样到的上下文中被推高，失败动作被压低。当组内全败或全胜，组内中心化后全为零。任务太难时可先检查冷启动能力和预算，任务太简单时可以加入覆盖新行为的例子。[DeepSeekMath](https://arxiv.org/abs/2402.03300)

SFT 从已有示范学习行为，RL 依赖当前策略生成的尝试和可测的结果。可以用同一个可恢复任务检验两者。SFT 需要呈现如何从异常观察恢复的示范，终点奖励的 RL 还有机会探索多种成功恢复路径，但实际探索到何种行为取决于初始策略和采样预算。

## 为什么减基线仍能保持期望

对固定历史 $h$ 和与当前动作无关的基线 $b(h)$，有

```math
\mathbb E_{a\sim\pi_\theta}[b(h)\nabla_\theta\log\pi_\theta(a\mid h)]
=b(h)\nabla_\theta\sum_a\pi_\theta(a\mid h)=0.
```

推导里把基线看作权重常量。实际代码要确认基线是否借用了同一动作的回报。组内平均若包含本样本，其统计行为与独立价值基线不同。只用其他独立样本的留一均值，可以更直接地对应与本次采样动作无关的控制变量。组内标准化还能改变不同任务接受的权重，所以实现和报告需要说明采用的是减均值、除标准差，还是其他方式。[课件基线部分](https://www.cmu-agents.com/slides/lecture-09-rl-basics.pdf) · [录像，历史相关基线](https://www.youtube.com/watch?v=paAcPaaYZGM&t=3120s)

## 复习

- **环境输出为什么没有策略梯度？** 在给定动作时，它由环境产生，梯度作用于模型实际生成的动作。
- **奖励为零怎样还会有更新？** 只要减掉适当基线后优势为负，该轨迹上的采样动作仍会收到信号。
- **训练全组同分时该看什么？** 看任务难度、验证器区分能力以及采样使成功和失败共存的机会。
