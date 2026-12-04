# L11 · Agent 进阶强化学习

[课程目录](../README.md) · [上一讲 L10](10-deep-research.md) · [下一讲 L12](12-rl-systems.md)

2026 年 9 月 29 日 · Graham Neubig  
[官方课件](https://www.cmu-agents.com/slides/lecture-11-rl-advanced.pdf) · [讲师录像](https://www.youtube.com/watch?v=jKx7_fOZRzg)

## 录像回看

[16:44 GAE](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=1004s) · [27:46 重要性采样](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=1666s) · [34:44 PPO 裁剪](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=2084s) · [1:03:36 On-policy 蒸馏](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=3816s)

## 信用分配与更新稳定性

终点回报易于从任务结果获得，长轨迹中每一步对结果的贡献却可能差很多。价值估计可以给不同历史状态提供基线，逐步奖励可以对中间结果补充信号。二者都依赖估计质量。若检查点只奖励“找到了三个链接”，策略可能花更多步骤收集重复证据。只有验证链接与任务相关、来源满足要求后再赋分，过程奖励才更接近目标。[官方课件](https://www.cmu-agents.com/slides/lecture-11-rl-advanced.pdf)

PPO 用新旧策略对已采样动作的概率比 $r_t$ 控制更新。在常见的裁剪目标中最大化

```math
\mathbb E[\min(r_t A_t,\operatorname{clip}(r_t,1-\epsilon,1+\epsilon) A_t)].
```

例如 $A_t=1$、$r_t=1.3$、$\epsilon=0.2$，该样本的目标贡献由 1.3 裁为 1.2。负优势项的裁剪方向由最小值与负号共同决定。裁剪限制目标从持续推高或压低某些样本概率中获益，实际策略偏移仍要靠统计监测。[PPO](https://arxiv.org/abs/1707.06347)

## 对读 PPO、GRPO 与序列层方法

| 方法 | 观察模型更新时重点看什么 |
| --- | --- |
| PPO | 优势估计、概率比、裁剪比例、策略漂移。 |
| GRPO | 同任务组内回报差异、优势归一化、样本和 token 权重。 |
| GSPO | 对序列重要性比的构造和长度归一化，以及它如何用于稳定更新。 |

模型为一次工具动作生成多 token。逐 token 比值和序列比值会把同一条轨迹的权重分到不同位置，大量重复 token 也会改变每一步占的份额。对比方法时应核对哪些 token 进入优化、轨迹在何时终止、每批哪些组因为同分而没有相对信号。课堂还讨论了 DAPO、CISPO 等方法，可以用“优势怎么得到、比值怎么算、更新在哪裁剪”三个问题阅读。[课件对照表](https://www.cmu-agents.com/slides/lecture-11-rl-advanced.pdf#page=35) · [DeepSeekMath](https://arxiv.org/abs/2402.03300)

## 用评测发现奖励偏差

如果训练分数提高、独立验证变差，追踪奖励是否能被格式、答案长度、简单启发式或数据重叠主导。比如验收只看余额数值，模型可能遗漏报告中的日期条件。增加终态检查和独立人工抽查，再复盘高分失败轨迹。比较算法时固定基础模型、任务、采样预算与数据划分，同时报告验证成功率、训练计算、平均步数与输出长度。

## GAE、异步采样与蒸馏

GAE 将一步时序差分误差 $\delta_t=r_t+\gamma V(h_{t+1})-V(h_t)$ 按 $(\gamma\lambda)^l$ 加权求和得到优势估计。较大的 $\lambda$ 让更远的误差参与估计，效果受价值模型误差与回报噪声影响。异步采样的动作概率可能由较旧策略产生，通常要保留行为策略 logprob，才能计算新旧比值。课堂把信用分配和离策略校正作为两项不同的设计问题。[录像，GAE](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=1004s) · [录像，重要性采样](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=1666s)

On-policy 蒸馏可让学生先在自己的状态上行动，再由教师对相同状态提供监督。这样学生在偏离理想轨迹时仍能得到反馈。比较这种方法与离线教师轨迹时，应记录教师能否看到额外信息、教师建议是否和当前工具状态一致、以及达到同等验证水平需要多少采样或调用。[录像，on-policy 蒸馏](https://www.youtube.com/watch?v=jKx7_fOZRzg&t=3816s)

## 复习

- **组内完全同分会怎样？** 相对优势失去区分能力，要检查任务难度、分组与验证器。
- **clip fraction 高时先看什么？** 估计新旧策略偏移、采样策略版本与更新次数。
- **为什么高奖励需要人工抽查？** 判分规则提供代理指标，抽查可以暴露规则漏测的任务条件。
