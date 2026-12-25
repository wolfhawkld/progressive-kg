---
schema_version: '1.1'
title: PPO（Proximal Policy Optimization）
aliases:
- PPO
- Proximal Policy Optimization
- 近端策略优化
summary: 用裁剪替代目标限制单步更新幅度的同策略策略梯度算法，替代 TRPO 的信任域约束
type: concept
maturity: growing
confidence: high
tags:
- 强化学习
- 算法
- 策略梯度
created: '2026-12-26'
updated: '2026-12-26'
verified: '2026-12-26'
review_due: '2027-12-26'
sources:
- https://robotics.growbotics.ai/zh/glossary/terms/proximal-policy-optimization
- https://www.51cto.com/aigc/8258.html
- https://stein-wang0226.github.io/agentic-rl-guide.html
---

# PPO（Proximal Policy Optimization）

> 用裁剪替代目标限制单步更新幅度的同策略策略梯度算法，替代 TRPO 的信任域约束。

PPO（Proximal Policy Optimization，Schulman et al., 2017）是当下最常用的**同策略（on-policy）**
策略梯度算法。它要解决的问题很具体：朴素策略梯度**步长敏感**（太大策略崩、太小收敛慢），
而 TRPO 的**信任域约束**（二阶优化）又太复杂。PPO 用**裁剪重要性采样比**这个"保险栓"
实现了同样的"别走太远"，工程上简单得多，因此成为 RL 的默认基线。

## 裁剪替代目标

$$\mathcal{L}^{\text{CLIP}}(\theta) = \mathbb{E}_t\left[\min\left(r_t(\theta)\hat A_t,\ \text{clip}\big(r_t(\theta),1-\epsilon,1+\epsilon\big)\hat A_t\right)\right]$$

- **$r_t(\theta)=\dfrac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{\text{old}}}(a_t\mid s_t)}$**：新旧策略的概率比（[[重要性采样]]比）
- **$\hat A_t$**：优势估计（通常用 [[优势函数|GAE]]），$\hat A_t>0$ 是好动作、$<0$ 是坏动作
- **$\epsilon$**：裁剪幅度，常取 **0.1 ~ 0.2**
- **取 min**：只允许"朝有利方向走一小步"，超出部分**不再给梯度**

**"保守的家长"式直觉**：

| 优势 | 行为 | 裁剪的作用 |
|---|---|---|
| $\hat A_t>0$（好动作） | 希望提高概率 | $r_t$ 超过 $1+\epsilon$ 就截断收益 → 不会因一次特别好而过度自信 |
| $\hat A_t<0$（坏动作） | 希望降低概率 | $r_t$ 低于 $1-\epsilon$ 就截断损失 → 不会矫枉过正导致策略崩溃 |

## 整套训练长什么样

1. **采样**：用旧策略 $\pi_{\theta_{\text{old}}}$ 与环境交互，存 $\{s_t, a_t, r_t, \log\pi\}$
2. **算优势**：用 GAE 计算 $\hat A_t$ 与回报目标
3. **多轮优化**：在**同一批数据**上跑 $K$ 轮小批量梯度下降（PPO 的样本效率红利）
4. **损失**：策略裁剪损失 + 价值损失 + 熵正则

$$L = L^{\text{CLIP}} - c_1 L^{VF} + c_2 S[\pi]$$

## 定位与局限

| 维度 | 说明 |
|---|---|
| 在策略 | on-policy，采样数据只能有限复用（$K$ 轮） |
| 架构 | 依赖 [[Actor-Critic]]（需额外 Critic 网络，约 2× 显存） |
| 优点 | 稳定、理论基础清晰、适合大规模并行 |
| 局限 | Critic 估不准 → 优势有偏 → 梯度偏差；样本效率仍低于 off-policy |

现代 LLM 后训练的算法族谱里，PPO 属 **Critic-based** 家族；DPO（偏好）、GRPO（组内相对，
无需 Critic）是另两条路线。

## 关系网络
- 前置：[[策略梯度]] — PPO 是策略梯度的工程化改良
- 前置：[[Actor-Critic]] — PPO 通常跑在 AC 架构上
- 前置：[[优势函数]] — PPO 目标用优势加权（GAE）
- 依赖：[[重要性采样]] — 概率比 $r_t(\theta)$ 是重要性采样比
- 相关：[[PPG]] — PPO 的分阶段变体（降低策略/价值目标干扰）
- 相关：[[Q-learning]] — off-policy 对照路线
- 待建：TRPO — PPO 之前的信任域方法（二阶约束）

## 参考资料

- [Proximal Policy Optimization - Robotics Glossary](https://robotics.growbotics.ai/zh/glossary/terms/proximal-policy-optimization) — 定义、裁剪目标、GAE 与 AC 的关系
- [为什么 PPO 能成为强化学习的黄金标准 - 51CTO](https://www.51cto.com/aigc/8258.html) — 裁剪替代目标的双分支逻辑、总损失三部分
- [Agentic RL 全景指南](https://stein-wang0226.github.io/agentic-rl-guide.html) — PPO 公式（含 KL 惩罚项）、PPO/DPO/GRPO 三家族
