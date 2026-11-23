# LingBot-VLA 2.0

LingBot-VLA 2.0 是蚂蚁灵波提出的多机器人基础 VLA。它并不试图另起一套完全不同的范式，而是在「预训练 VLM + 连续动作生成」这条主线上，用统一动作空间、Action Expert 中的 MoE，以及当前 / 未来视觉表征蒸馏，提升基础 VLA 在实际机器人上的能力。

公开入口：

- 代码：[github.com/Robbyant/lingbot-vla-v2](https://github.com/Robbyant/lingbot-vla-v2)
- 基础权重：[huggingface.co/robbyant/lingbot-vla-v2-6b](https://huggingface.co/robbyant/lingbot-vla-v2-6b)
- 数据集与仿真常与 [RoboTwin](https://robotwin-platform.github.io/) 一起使用

下文根据论文与官方实现整理，公式采用笔记中与官方 `flow_match.py` 一致的记号。论文 Method 并未逐项展开全部 Flow Matching 细节，因此通用推导不能全部当成原文。

## 整体架构

```mermaid
flowchart LR
    I["图像 I_t"] --> U[Understanding Expert / VLM]
    L["语言指令 l"] --> U
    QC0["Current Query 初值"] --> U
    QF0["Future Query 初值"] --> U
    U --> H["上下文 Hidden States"]
    U --> QT["当前 Query 表征 Q_t"]
    U --> QF["未来 Query 表征 Q_t+T"]
    H --> AE
    S["机器人状态 s_t"] --> AE
    X["带噪动作 X_σ"] --> AE
    SIG["噪声程度 σ"] --> AE
    AE["Action Expert<br/>Transformer + Sparse MoE"] --> V["预测向量场 v̂"]
    QT --> PD[Depth / Video Projector]
    QF --> PD
    PD --> LD[蒸馏损失]
    V --> LA[动作损失]
```

可以把它看成两条相互配合、但监督不同的路径：

- **动作路径**：Understanding Expert 提供视觉语言条件，Action Expert 用 Flow Matching 生成未来一段连续动作。
- **表征路径**：两个可学习 Query 分别形成当前与未来表征，训练时对齐 LingBot-Depth 和 DINO-Video 的教师特征。

Action Expert 的连续动作生成，与 Dual-Query 的未来视觉表征预测，是两件不同的事情。推理时常规动作生成不需要教师模型，也不读取尚未发生的未来画面。

## 55 维统一动作空间

为了在不同机器人数据上共用一套输入输出接口，论文第 3.1.3 节设计了 55 维统一状态 / 动作表示（据论文第 6 页 Section 3.1.3 与 Figure 4 整理）：

| 字段 | 维度 |
|------|-----:|
| 双臂关节位置 | 14 |
| 双臂末端位姿 | 14 |
| 双夹爪位置 | 2 |
| 灵巧手关节位置 | 12 |
| 腰部 | 4 |
| 头部 | 2 |
| 移动底盘 | 3 |
| 预留 | 4 |
| **总计** | **55** |

**55 维是统一的表示容量，不是要求每台机器人都有 55 个真实控制自由度。** 关节表示和末端位姿也可以描述同一条机械臂运动。统一向量解决的是数据接口兼容，不会自动消解不同本体之间的运动学差异。

以 RoboTwin 中的 Aloha-AgileX 为例，官方映射下原始 State / Action 各 14 维：左臂 6 关节 + 左夹爪 + 右臂 6 关节 + 右夹爪。12 个关节映射到 `arm.position`，2 个夹爪映射到 `effector.position`；没有对应数据的字段通过 padding 与 mask 处理。14 维并不是简单地补零到 55 维再计算损失，还要按机器人配置做字段映射，并用有效维度 mask 避免让不存在的关节参与监督。

还要区分另一种 mask：`action_is_pad`，用于标记 Action Chunk 越过 Episode 边界的填充时间步。有效关节 mask 与时间填充 mask 含义不同，都需要确认是否真正进入损失。

### 相对动作与配置差异

论文第 6.1 节在四项真实机器人任务上比较了绝对关节动作（absQpos）与相对关节动作（relQpos），平均成功率分别为 33.7% 与 55.0%；相对动作的标准差也更小，汇总数据中约从 0.80 降到 0.28。这支持「相对动作把目标从绝对构型变成局部运动」这一设计，但并不意味着相对动作永远更好。

官方代码里，`subtract_state: True` 的核心操作相当于 `relative_actions = actions - current_state`，即 Action Chunk 中每个未来目标都相对于**当前观测状态**，不是逐步增量。推理时再在 `unapply()` 中加回当前状态。

一个容易忽略的细节：官方当前 RoboTwin 配置把 `action.arm.position` 和 `action.effector.position` 的 `subtract_state` 设为 `False`（按绝对目标学习）；自定义真实机器人教程则常建议手臂使用 `subtract_state: True`、夹爪保持 `False`。因此不能说「LingBot 2.0 默认永远使用相对动作」，必须以当前训练配置为准。

## Action Expert 与 Flow Matching

训练时在真实动作块 \(A^*\) 与噪声 \(\epsilon\) 之间做线性插值，构造带噪动作，并学习对应的速度场：

\[
x_\sigma = (1-\sigma)A^* + \sigma\epsilon, \qquad v^* = \epsilon - A^*
\]

\(\sigma = 0\) 表示真实动作，\(\sigma = 1\) 表示纯噪声。官方 [flow_match.py](https://github.com/Robbyant/lingbot-vla-v2/blob/main/lingbotvla/schedulers/flow_match.py) 中的实现对应：

```python
sample = (1 - sigma) * original_samples + sigma * noise
target = noise - sample  # 这里的 sample 传入的是原始动作
```

网络预测 \(\hat{v}_\theta = f_\theta(x_\sigma, \sigma, c)\)，其中条件 \(c\) 包含视觉语言特征和机器人状态。损失可以是 MSE Flow Matching（`loss_type: fm`）或 L1 Flow Matching（`L1_fm`）。官方配置文档区分了真实机器人和 RoboTwin 2.0：前者默认 MSE，后者常用 L1，并可能搭配不同的动作归一化。

推理时没有 \(A^*\)，从 \(x_1 \sim \mathcal{N}(0, I)\) 出发，按噪声程度下降做欧拉更新：

\[
x_{\sigma_{\text{next}}} = x_\sigma + (\sigma_{\text{next}} - \sigma)\, f_\theta(x_\sigma, \sigma, c)
\]

训练通常随机采一个 \(\sigma\) 只做一次向量场预测；推理则往往需要多步积分。更一般的推导见 [04 关键技术](./04-Techniques.md)。

## MoE：Shared Expert 与 Routed Experts

LingBot 并没有替换整个 Transformer，而是在 Action Expert 的部分 FFN 位置引入 Sparse MoE。论文第 4.1 节采用 **Shared Expert + Routed Experts**：Shared Expert 始终计算，Routed Experts 由 Router 按 Token 动态选择 Top-K。这是 token-level routing，不是「一台机器人固定对应一个专家」。

单个 MoE 层（省略层号与位置下标）可以写成论文公式 (2)：

\[
m(x) = E^{(s)}(x) + \lambda \sum_{j \in R(x)} g_j(x)\, E_j^{(r)}(x)
\]

| 符号 | 含义 |
|------|------|
| \(E^{(s)}(x)\) | Shared Expert 输出 |
| \(E_j^{(r)}(x)\) | 第 \(j\) 个 Routed Expert 输出 |
| \(R(x)\) | Router 选中的 Top-K 集合 |
| \(g_j(x)\) | 选中专家的混合权重 |
| \(\lambda\) | Routed 分支的缩放系数 |

每个专家是可微分的 SwiGLU MLP（论文公式 (3)）。Router 先用线性映射和 Sigmoid 得到各专家匹配分数 \(s_j(x)\)，再结合负载校正偏置选择专家：

\[
R(x) = \operatorname{TopK}_j(s_j(x) + b_j, K), \qquad
g_j(x) = \frac{s_j(x)}{\sum_{k \in R(x)} s_k(x)}
\]

**用 \(s_j + b_j\) 决定选谁，用原始 \(s_j\) 计算混合权重。** 这是 Auxiliary-Loss-Free Load Balancing 的关键：当某个专家最近负载过高，就降低它的 \(b_j\)，反之提高；负载均衡不靠在主损失里再加一项显式均衡损失。这并不表示 MoE 不做负载均衡。偏置更新会按相对平均负载的偏差调整，并在 micro-batch 和分布式进程间汇总（论文公式 (8)）。

论文第 9 页 Figure 7 有一组对比：Dense 0.6B 与 MoE 1.6B-A-0.6B（约 0.6B 激活参数）。该实验中 MoE 取得了更低的训练损失和验证集动作误差。但相同激活参数量并不等于相同显存占用或相同速度，总参数、优化器状态和跨设备路由开销仍然在。

研究和复现时还要区分论文描述与具体配置：官方部分 RoboTwin post-training 配置仍可能包含可选的 sequence-wise auxiliary loss 和 router z-loss，也可以关闭它们以贴近 loss-free routing。

## Dual-Query Distillation

仅学习动作，模型未必充分获得空间几何和时序演化信息。论文第 4.2 节引入两个可学习 Query \(Q_t\) 与 \(Q_{t+T}\)，\(T\) 设为与 Action Chunk Size 对应的跨度，把它们加入视觉语言 Token 序列，经过 VLM 得到 Query States。

两个教师互补：

| Teacher | 主要信息 | 损失形式 |
|---------|----------|----------|
| LingBot-Depth | 场景几何、空间结构 | L1（论文公式 (9)） |
| DINO-Video | 视频内容与时间变化 | 平方 Frobenius Norm（论文公式 (10)） |

DINO-Video 基于 DINOv3，引入 Block-wise Causal Temporal Attention 和 3D-RoPE；笔记转述论文称其使用约 500 万个视频片段训练，每个片段采样 16 帧。投影模块用 Cross-Attention 把 Query 对齐到教师特征空间，不只是简单的维度相减。

概念上：

\[
\mathcal{L}_{\text{depth}} = \mathbb{E}\big[\|\mathrm{Proj}_d(Q_t) - D_t\|_1 + \|\mathrm{Proj}_d(Q_{t+T}) - D_{t+T}\|_1\big]
\]

\[
\mathcal{L}_{\text{video}} = \mathbb{E}\big[\|\mathrm{Proj}_v(Q_t) - Z_t\|_F^2 + \|\mathrm{Proj}_v(Q_{t+T}) - Z_{t+T}\|_F^2\big]
\]

训练时，未来画面已经存在于离线数据中，只作为教师特征的监督来源，不是让 Student 直接把未来图像当作输入。推理必须保持时间上的访问约束（causal），只能根据当前可用信息形成未来 Query。这与「完整的动作条件世界模型」不是一回事：该蒸馏模块并未被证明能够回答「如果采取不同动作，未来会有何不同」。

总损失可以写成示意式 \(\mathcal{L} = \mathcal{L}_{\text{action}} + \lambda_d \mathcal{L}_{\text{depth}} + \lambda_v \mathcal{L}_{\text{video}}\)。论文第 4.2 节没有完整公布所有组合系数；官方配置中可见 `depth_loss_weight`、`future_depth_loss_weight`、`future_video_loss_weight` 等项，部分示例值为 0.004，且不一定每种后训练配方都启用全部蒸馏项。

## 训练与推理流程

一次训练迭代应区分为四个步骤，不能把「计算损失」和「反向传播」混为一谈：

1. **Forward**：Understanding Expert 处理图像和语言，构造 \(X_\sigma\)，Action Expert 预测向量场；若启用蒸馏，再用冻结教师提取当前 / 未来特征。
2. **Loss Calculation**：在有效时间步和有效动作维度上聚合动作损失，并按配置加入蒸馏损失。
3. **Backward**：沿 Student 的计算图求梯度。教师作为固定目标时不更新。
4. **Optimizer Step**：更新允许训练的参数。

参与 Forward、接收梯度、实际更新参数，并不是同一回事。VLM 可以继续提供特征但被冻结；`train_expert_only`、`freeze_vision_encoder` 等开关的具体作用要以代码里的 `requires_grad` 为准。即使冻结 VLM 主体，如果 Learnable Query 仍可训练，并且这些 Query 能够影响 Action Expert 使用的特征，蒸馏仍可能间接作用于动作路径；若表征路径与动作路径被隔离，只训练 projector 往往难以改变策略本身。

训练需要真实示范动作和（可选的）未来画面；推理不需要它们，也不做反向更新。一次 Action Chunk 的推理可能对 Action Expert 前向多次，VLM 上下文能否在生成步之间缓存取决于实现。

模型输出还要经过训练变换的逆过程，才能交给控制器：按 mask 取出有效字段、反归一化、若使用 state-relative 表示则加回当前状态，再还原成原始控制维度。训练与推理必须使用同一套统计量和互逆的 `apply()` / `unapply()`。

更一般的微调旋钮、过拟合判断和排查顺序见 [05 训练范式](./05-Training.md)；数据从 Episode 走到统一动作表示的过程见 [06 数据集与评测](./06-Datasets.md)。

## Acknowledgement

- 本页整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 的学习笔记，并对照 LingBot-VLA 2.0 论文与 [官方实现](https://github.com/Robbyant/lingbot-vla-v2)。
