---
schema_version: '1.1'
title: PPG（Phasic Policy Gradient）
aliases:
- PPG
- Phasic Policy Gradient
- 分阶段策略梯度
summary: 把策略与价值优化拆成交替两阶段并用辅助阶段蒸馏特征的近端策略优化变体
type: concept
maturity: growing
confidence: high
tags:
- 强化学习
- 算法
- 辅助任务
created: '2026-12-26'
updated: '2026-12-26'
verified: '2026-12-26'
review_due: '2027-12-26'
sources:
- https://arxiv.org/pdf/2009.04416
- http://proceedings.mlr.press/v139/cobbe21a/cobbe21a.pdf
- https://www.alphaxiv.org/abs/2009.04416
---

# PPG（Phasic Policy Gradient）

> 把策略与价值优化拆成交替两阶段并用辅助阶段蒸馏特征的近端策略优化变体。

PPG（Phasic Policy Gradient，Cobbe et al., 2020, OpenAI）要解决 [[PPO]] 里的一个根本张力：
**共享网络能共享特征，但两个目标的梯度会互相干扰（[[梯度干扰|gradient interference]]）；分开网络能避免
干扰，却拿不到特征共享的收益。** PPG 的做法是"两全"——**把优化拆成两个交替阶段**：
一个阶段专心推策略，另一个阶段专心把价值网络的特征**蒸馏**进策略网络。

## 两个交替阶段

**① Policy phase（策略阶段）**
- 用 PPO 的目标优化策略
- 用 **disjoint（分离）** 的策略网络和价值网络 → 减少目标之间的干扰
- 策略网络自带一个**辅助价值头**（auxiliary value head），为下一阶段做准备

**② Auxiliary phase（辅助阶段）**
- 把价值函数的特征**蒸馏**进策略网络，改善未来 policy phase 的表征
- 优化一个联合目标：

$$L^{\text{joint}} = L^{\text{aux}} + \beta_{\text{clone}}\,\hat{\mathbb{E}}_t\left[\mathrm{KL}\left(\pi_{\theta_{\text{old}}}(\cdot\mid s_t),\,\pi_{\theta}(\cdot\mid s_t)\right)\right]$$

- $L^{\text{aux}}$：任意辅助损失（这篇论文里取**价值函数误差**）
- **行为克隆项（KL 约束）**：防止辅助阶段把策略本身改坏 → 只在"不改策略"的前提下蒸馏特征

## 主要贡献与收益

- 相比 PPO，**新增的是周期性辅助阶段**（periodic auxiliary phases）
- **更激进地优化价值函数**：有了专门阶段，价值网络可以**更高度复用样本**
- 结论：**显著提升样本效率**（在困难的 Procgen benchmark 上）
- 视角升级：**把价值函数视为策略学习的辅助任务** → 正是 [[辅助任务学习]] 的一个特例

### 与 PPO 的对比

| | PPO | PPG |
|---|---|---|
| 策略/价值网络 | 通常共享 | **分离（disjoint）** |
| 优化结构 | 单一阶段，多轮小批量 | **交替两阶段** |
| 价值目标干扰 | 与策略梯度竞争 | 隔离到辅助阶段 |
| 价值复用 | 受策略目标牵制 | 可更激进复用 |
| 额外机制 | — | 辅助价值头 + KL 克隆约束 |

## 关系网络
- 前置：[[PPO]] — PPG 是 PPO 的分阶段变体
- 前置：[[Actor-Critic]] — 沿用 AC 架构，但策略/价值网络分离
- 相关：[[辅助任务学习]] — 把价值函数当辅助任务，分阶段蒸馏
- 前驱：[[UNREAL]] — 更早的"辅助任务提升 RL 表现"证据
- 对比：[[优势函数]] — 两方法都要估优势，PPG 让 Critic 能更充分训练
- 相关：[[梯度干扰]] — PPG 要解决的核心问题（多目标梯度互相冲突）

## 参考资料

- [Phasic Policy Gradient (arXiv:2009.04416)](https://arxiv.org/pdf/2009.04416) — 两阶段算法、$L^{joint}$ 公式、disjoint 网络
- [PMLR v139 - Phasic Policy Gradient](http://proceedings.mlr.press/v139/cobbe21a/cobbe21a.pdf) — 正式版：摘要、算法细节、Procgen 结果
- [alphaXiv - Phasic Policy Gradient](https://www.alphaxiv.org/abs/2009.04416) — 动机解读："共享 vs 干扰"的取舍、价值函数即辅助任务

---
