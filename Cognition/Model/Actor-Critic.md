---
schema_version: '1.1'
title: Actor-Critic
aliases:
- Actor-Critic
- AC
- 演员评论家
summary: 用策略网络选动作、价值网络评估动作的强化学习架构，两者分工并通过优势估计连接
type: concept
maturity: growing
confidence: high
tags:
- 强化学习
- 架构
created: '2026-12-26'
updated: '2026-12-26'
verified: '2026-12-26'
review_due: '2027-12-26'
sources:
- https://www.51cto.com/aigc/8258.html
- https://www.technolynx.com/post/a2c-reinforcement-learning-explained-how-advantage-actor-critic-works
- https://blog.csdn.net/jiangziben/article/details/149725735
---

# Actor-Critic

> 用策略网络选动作、价值网络评估动作的强化学习架构，两者分工并通过优势估计连接。

Actor-Critic（AC）是强化学习最主流的架构范式：**Actor**（策略网络 $\pi_\theta$）负责
"该怎么做"，输出动作概率分布；**Critic**（价值网络 $V_\phi$）负责"做得好不好"，输出状态
价值估计。Critic 不直接选动作，它的作用是**给 Actor 提供一个低方差的评分信号**——
这就是从纯策略梯度通往 [[PPO]] 等现代算法的桥梁。

## 两条网络各管什么

| 组件 | 输出 | 损失 | 作用 |
|---|---|---|---|
| **Actor** | 动作概率 $\pi_\theta(a\mid s)$ | 策略梯度（用优势加权） | 提升高优势动作的概率 |
| **Critic** | 状态价值 $V_\phi(s)$ | 回归到实际回报（MSE） | 估得越准，优势越准 |

- 两者**常共享底层隐藏层**（共享表征、省样本），也可以**完全解耦**（见 [[PPG]]）
- Critic 的训练本质是**监督回归**：目标为回报 $G_t$ 或 TD 目标 $r + \gamma V(s')$

### 为什么用 Critic 而不是用回报

纯策略梯度用整段回报 $G_t$ 做权重 → 方差大（同一段轨迹的偶然性全算进来）。
引入 $V_\phi$ 后可算**优势**（相对平均行为好多少），方差大幅降低 → 见 [[优势函数]]。

$$\nabla_\theta J \approx \mathbb{E}_t\left[\nabla_\theta \log \pi_\theta(a_t\mid s_t)\,\hat A_t\right]$$

## 与相邻概念的关系

- **A2C / A3C**：直接以优势估计代替回报的 AC 变体（同步 / 异步并行）
- **[[PPO]]**：AC + 裁剪替代目标 + 多轮小批量更新（现代默认选择）
- **[[PPG]]**：AC 的"分阶段"改造，解决策略/价值目标互相干扰
- **[[DQN]] 系列**：只有 Critic 类似物（动作价值网络），不需要独立的 Actor（argmax 即策略）

**共同问题**：Critic 若估计不准，优势信号就有偏 → Actor 更新方向被带偏。这也是为什么
RL 里 Critic 的**辅助任务**（见 [[辅助任务学习]]）能提升整体表现。

## 关系网络
- 前置：[[强化学习]] — AC 是最主流的 RL 架构范式
- 前驱：[[策略梯度]] — Actor 侧的训练方法
- 工具：[[优势函数]] — 连接 Actor 与 Critic 的关键量
- 工具：[[贝尔曼方程]] — Critic 的价值学习目标来自贝尔曼关系
- 相关：[[PPO]] — 现代 AC 事实标准算法
- 相关：[[PPG]] — 把 AC 的策略/价值优化分阶段解耦
- 对比：[[DQN]] — 只有价值网络、不需要独立 Actor

## 参考资料

- [为什么 PPO 能成为强化学习的黄金标准 - 51CTO](https://www.51cto.com/aigc/8258.html) — Actor-Critic 分工与 GAE 的引入
- [A2C Reinforcement Learning Explained - TechnoLynx](https://www.technolynx.com/post/a2c-reinforcement-learning-explained-how-advantage-actor-critic-works) — 优势函数的 n-step 估计形式
- [强化学习笔记：策略梯度与 Actor-Critic - CSDN](https://blog.csdn.net/jiangziben/article/details/149725735) — A(s,a)=Q(s,a)−V(s) 的推导与更新
