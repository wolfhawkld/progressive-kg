---
schema_version: '1.1'
title: UNREAL
aliases:
- UNREAL
- UNsupervised REinforcement and Auxiliary Learning
- Reinforcement Learning with Unsupervised Auxiliary Tasks
summary: 在 A3C 主任务之外附加像素控制与奖励预测等辅助任务的异步强化学习智能体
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
- https://arxiv.org/pdf/1611.05397
- https://gyh75520.github.io/2018/08/30/Unreal
- https://www.alphaxiv.org/abs/1611.05397
---

# UNREAL

> 在 A3C 主任务之外附加像素控制与奖励预测等辅助任务的异步强化学习智能体。

UNREAL（**UN**supervised **RE**inforcement and **A**uxiliary **L**earning，Jaderberg et al., 2016）
把 [[辅助任务学习]] 正式引入深度强化学习：**基座是 A3C**（异步优势 Actor-Critic），
在其上**外挂若干"无监督辅助任务"**——不用额外标注，信号从环境本身免费获得，
主要目的是**加速并稳定表征学习**，尤其在奖励稀疏的游戏里。

## 辅助任务的四条线

| 类别 | 任务 | 做什么 | 伪奖励怎么来 |
|---|---|---|---|
| **辅助控制** | **Pixel Control** | 学一个辅助策略 $Q^{aux}$，最大化输入图像各区域**像素变化** | 把画面切成格，每格像素强度差的均值 |
| **辅助控制** | **Feature Control** | 最大化**隐藏层单元激活** | 隐层激活数量本身 |
| **辅助奖励** | **Reward Prediction** | 给定最近 3 帧，预测下一个时间步的奖励 | 真实奖励（**reward-biased sampling** 缓解稀疏） |
| 重放 | **Value Function Replay** | 从 replay buffer 重采样旧序列做额外价值回归 | 真实回报 |

**为什么像素控制有意义**：感知流的剧烈变化通常对应环境里的**重要事件**；
训练一个策略去"主动控制"这些变化，比被动预测更能学到对控制有用的特征。

### 网络与损失

统一损失（各任务加权相加）：

$$L_{\text{UNREAL}}(\theta) = L_{\text{A3C}} + \lambda_{\text{VR}}L_{\text{VR}} + \lambda_{\text{PC}}\sum_c L_Q^{(c)} + \lambda_{\text{RP}}L_{\text{RP}}$$

- **基座**：CNN + LSTM；辅助任务各自挂辅助头（如 Pixel Control 用反卷积网络输出 $N_{act}\times20\times20$）
- 辅助控制任务内部用 **off-policy** 的 n-step Q-learning，因此可以吃 replay buffer

### 消融结论（值得记住）

| 对比 | 结论 |
|---|---|
| Pixel Control vs 直接预测像素变化 | **"学的能控制" 优于 "被动预测"** |
| 被动预测 vs 输入重建（reconstruction） | 重建能**加速初期**学习，但**损害最终得分**（过于关注与奖励无关的视觉细节） |
| 各辅助任务单独 vs 全组合 | 单个都有增益，**组合（完整 UNREAL）最好** |

## 定位

UNREAL 是"**辅助任务在 RL 里有用**"的里程碑证据。它的两个后嗣：

- [[PPG]]（2020）把价值函数当辅助任务、**分阶段蒸馏**以避免[[梯度干扰]]
- 工程上更常见的形态：**Critic 挂辅助预测头**（受伤/命中/回血等），共享隐藏层联合训练

## 关系网络
- 前置：[[强化学习]] — 深度 RL 的代表性辅助任务方案
- 前置：[[Actor-Critic]] — 基座是 A3C（异步优势 AC）
- 相关：[[辅助任务学习]] — UNREAL 是这一范式在 RL 的经典实现
- 相关：[[多任务学习]] — 多任务联合训练在 RL 中的落地形态
- 迭代：[[PPG]] — 之后的改进路线（分阶段、去干扰）
- 依赖：[[经验回放]] — Value Function Replay / 辅助任务的 off-policy 数据来源

## 参考资料

- [Reinforcement Learning with Unsupervised Auxiliary Tasks (arXiv:1611.05397)](https://arxiv.org/pdf/1611.05397) — 原论文：Pixel Control / Reward Prediction / VF Replay
- [UNREAL 算法笔记 - Howard](https://gyh75520.github.io/2018/08/30/Unreal) — 网络结构、辅助任务细节、完整损失
- [alphaXiv 摘要](https://www.alphaxiv.org/abs/1611.05397) — 消融结论（pixel control 最有效、reconstruction 有害）
