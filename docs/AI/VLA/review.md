# LingBot-VLA 结构图与自测

本页把 [LingBot-VLA 2.0](./lingbot-vla.md) 的模型、训练和推理压缩成三张结构图、一张符号表，以及 30 道自测题。题目与参考答案整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 学习笔记中的专题复习，已改写成可独立阅读的知识卡片；建议先自己作答，再对照答案。

## 图 A：模型整体架构

```mermaid
flowchart LR
    I[当前图像 I_t] --> U[VLM / Understanding Expert]
    L[语言指令 l] --> U
    QC0[Current Query 初值] --> U
    QF0[Future Query 初值] --> U
    U --> H[视觉语言上下文 H]
    U --> QT[当前 Query 表征 Q_t]
    U --> QF[未来 Query 表征 Q_t+T]
    S[机器人状态 s_t] --> AE
    X[带噪动作块 X_sigma] --> AE
    SIG[噪声程度 sigma] --> AE
    H --> AE
    AE[Action Expert + Sparse MoE] --> V[预测向量场]
    V --> LA[动作损失]
    QT --> P[Depth / Video Projector]
    QF --> P
    P --> LD[蒸馏损失]
    LA --> LT[总损失]
    LD --> LT
```

Understanding Expert 输出上下文特征 \(H\) 以及两个 Query 表征：

\[
(H, Q_t, Q_{t+T}) = U_\theta(I_t, \ell, q_c^{(0)}, q_f^{(0)})
\]

动作分支构造 \(X_\sigma = (1-\sigma)A_t^* + \sigma\epsilon\)，由 Action Expert 预测 \(\hat{v} = f(H, s_t, X_\sigma, \sigma)\)，目标为 \(v^* = \epsilon - A_t^*\)。损失应在有效时间步和有效动作维度的 mask 集合上聚合，L1 或 MSE 均可。MoE 与蒸馏公式见专页。

总损失可采用示意写法 \(\mathcal{L} = \mathcal{L}_{\text{action}} + \lambda_d \mathcal{L}_{\text{depth}} + \lambda_v \mathcal{L}_{\text{video}}\)，系数以实际训练配置为准。

## 图 B：训练流程

```mermaid
flowchart TD
    D[训练样本 I_t, l, s_t, A_t*, I_t+T] --> P[字段映射 / 相对化 / 归一化 / mask]
    P --> N[采样噪声 epsilon 与 sigma]
    N --> X["构造 X_sigma = (1-sigma) A* + sigma epsilon"]
    X --> F[Forward: VLM + Action Expert]
    F --> L[计算动作损失与可选蒸馏损失]
    L --> B[Backward]
    B --> O[Optimizer 更新可训练参数]
```

教师模型在启用蒸馏时提供目标特征，自身通常不更新。未来图像只作为监督来源，不应泄漏进 Student 的当前输入。

## 图 C：推理流程

```mermaid
flowchart TD
    O[当前观测 I_t, l, s_t] --> U[Understanding Expert]
    U --> AE[Action Expert 从噪声积分生成动作块]
    AE --> R[按 mask 取有效字段]
    R --> UN[反归一化]
    UN --> S{是否 state-relative?}
    S -->|是| ADD[加回当前状态]
    S -->|否| RAW[保持绝对目标]
    ADD --> C[还原到原始控制维度]
    RAW --> C
    C --> CTRL[交给仿真或真实控制器]
    CTRL --> LOOP[执行部分步后重新观察]
```

推理不计算训练损失，也不更新参数。一次 Action Chunk 可能对 Action Expert 前向多次。

## 符号表

| 符号 | 含义 |
|------|------|
| \(I_t, \ell, s_t\) | 当前图像、语言指令、机器人状态 |
| \(A_t^* \in \mathbb{R}^{H \times D}\) | 真实动作块；\(H\) 为 chunk 长度，\(D\) 为动作维 |
| \(X_\sigma, \sigma, \epsilon\) | 带噪动作、噪声程度、随机噪声 |
| \(v^*, \hat{v}\) | 目标速度场与模型预测 |
| \(Q_t, Q_{t+T}\) | 当前 / 未来 Query 的上下文化表征 |
| \(D_t, Z_t\) | Depth / Video 教师特征 |
| \(E^{(s)}, E_j^{(r)}\) | Shared Expert 与第 \(j\) 个 Routed Expert |
| \(s_j, b_j, g_j, R(x)\) | 路由分数、负载偏置、混合权重、Top-K 集合 |

## 30 题自测

### A 组：整体架构（1–5）

**1. Understanding Expert、Action Expert、Dual-Query Distillation 分别负责什么？它们是什么关系？**

Understanding Expert 形成视觉语言上下文，为动作和 Query 提供条件；Action Expert 根据上下文、状态和带噪动作生成连续动作；Dual-Query 在训练时对齐当前 / 未来的教师视觉表征。前两者构成推理时的主路径，蒸馏是辅助表征学习，监督目标不同，但可以通过共享特征影响动作分支。

**2. 为什么说它不是「单纯的 VLM 输出动作头」？**

「VLM + Action Head」是很宽泛的说法，头可以是离散 token、直接回归，也可以是扩散 / 流匹配。LingBot 的要点是：有专门做连续动作建模的 Action Expert，并在其中引入 MoE，而不是只把 VLM 当成 next-token 预测器。

**3. 若把训练分成主任务和辅助任务，分别是什么？为什么辅助任务不等于最终机器人任务？**

主任务是预测符合示范的动作；辅助任务是让 Query 表征对齐 Depth / Video 教师。本质区别在于优化目标不同，而不只是「推理时是否运行」。即使某个辅助模块在推理时仍计算，它也不等于最终要执行的控制动作。

**4. 哪些模块主要服务推理时的动作生成，哪些主要服务训练监督？**

推理主路径：Understanding Expert、Action Expert（含 MoE）、动作还原。训练监督：真实动作块、可选的未来图像、冻结的 Depth / Video 教师、投影模块和蒸馏损失。Query 和共享 Backbone 可能同时出现在两条路径中，是否影响动作取决于特征是否被 Action Expert 使用。

**5. 为什么「推理时不需要教师」并不意味着「教师在训练中没有价值」？**

教师只在训练时提供目标特征。学到的几何和时序信息可以留在 Student 的参数（以及可训练 Query / 投影）里，推理时不再调用教师。

### B 组：Query 与表征（6–10）

**6. 请区分 Learnable Query Token、Query Hidden State，以及 Attention 里的 Query（Q）。**

Learnable Query 是模型中可学习的初始向量，作为特殊 token 加入序列；经过 VLM 后得到的是依赖当前输入的 Query Hidden State。Attention 中的 \(Q = H W_Q\) 是对特征做线性投影得到的查询，与 K、V 一起参与注意力，不是三个独立的最终输出头，也不是上述两个 Query 的别名。

**7. 训练完成后，Current / Future Query 的初始参数在推理时是否固定？经过 VLM 后的表征是否固定？**

初始参数在推理时通常固定（除非继续训练）。经过 VLM 后的表征随当前图像、语言和上下文变化，不是常量。

**8. 为什么不直接用普通图像 token 的 hidden states 去做 depth / video 对齐？**

两个专门 Query 提供了两个可学习的表示位置，可以分别接受当前与未来监督，把两种目标更明确地组织起来。不是说不用 Query 就完全无法预测未来，而是这种设计更利于区分两种学习信号。

**9. 若冻结 VLM 主体、仍训练 Learnable Query，蒸馏还能更新什么？会不会改善动作？**

可以更新 Query 初值（以及未被冻结的投影等）。它们能否改善动作，取决于 Query 变化是否进入 Action Expert 使用的特征；若与动作路径完全隔离，则不会自然提升动作性能。

**10. 若 VLM 和 Query 都冻结、只训练两个 projector，蒸馏何时还有意义？**

若只是为了对齐已有表征和教师空间，或作为诊断，仍可能有意义；若期望由此改变动作策略，则几乎没有意义，因为动作路径看到的特征基本不变。

### C 组：Flow Matching（11–15）

**11. 为什么训练时预测 \(v^* = \epsilon - A_t^*\)，而不是直接预测 \(A_t^*\)？**

为了学习不同噪声程度下的速度场，推理才能从随机噪声积分出动作。另一个动机是：在多模态动作分布上，确定性 MSE 回归可能趋向条件均值；但并非所有直接回归都会如此，Flow Matching 也不是因为「模型不能输出动作」。

**12. 解释 \(X_\sigma = (1-\sigma)A_t^* + \sigma\epsilon\)。\(\sigma = 0\) 和 \(\sigma = 1\) 分别是什么？**

这是真实动作与噪声的线性插值。\(\sigma = 0\) 时就是 \(A_t^*\)，\(\sigma = 1\) 时就是 \(\epsilon\)。

**13. 为什么训练常只采样一个 \(\sigma\) 做一次前向，推理却往往要多步？**

训练有真实 \(A_t^*\)，可以在任意中间点直接构造 \(X_\sigma\) 并监督速度场。推理没有真值，只能从纯噪声出发逐步积分。

**14. 若 chunk 长度为 \(H\)、动作维为 \(D\)，真实动作、带噪动作和预测向量场的形状是什么？**

三者通常都是 \(H \times D\)（再加 batch 维），因为速度场与动作块逐元素对应。

**15. 比较单步直接回归、离散 Action Token、连续 Flow Matching。**

直接回归一次输出连续动作，延迟低，但在多峰动作上可能被均值化；离散 token 复用语言模型目标，但有量化误差；Flow Matching 生成连续动作块，常能表达多峰分布，但通常需要多步推理，开销更高。Covariate shift 是模仿学习的一般问题，不是直接回归独有，Flow Matching 也不会自动消除它。

### D 组：MoE（16–20）

**16. 为什么 MoE 能增加总参数量，却不必线性增加每次推理的激活量？**

每次只激活 Shared Expert 和被选中的 Top-K Routed Experts，其余专家不参与该 token 的计算。总参数可以更大，激活参数可以接近一个较小的 dense 模型。

**17. 为什么不是「一个机器人对应一个固定 expert」？**

路由发生在 token 级，由当前特征动态选择专家，而不是按机器人 ID 做硬分配。同一轨迹的不同 token 也可以走向不同专家。

**18. Shared Expert 与 Routed Experts 有何区别？为什么要让 Shared Expert 始终参与？**

Shared Expert 对每个 token 都计算，Routed Experts 只计算被选中的子集。设计动机是用共享分支捕捉跨任务、跨本体的共性，再用路由分支提供可选择的额外容量；这并不等于已经验证了明确的技能分工。

**19. \(R(x) = \operatorname{TopK}(s_j + b_j, K)\) 与 \(g_j = s_j / \sum_{k \in R(x)} s_k\) 有何区别？**

前者用「匹配分数 + 负载偏置」决定选谁，后者用原始 \(s_j\) 计算混合权重。这样可以调节专家负载，同时尽量不让负载偏置直接改写输出混合系数。

**20. Auxiliary-Loss-Free Load Balancing 是不是「不做负载均衡」？**

不是。它表示不把显式均衡项加进主训练损失，而是另外维护并更新路由偏置 \(b_j\) 来调节选择。负载均衡仍然存在。

### E 组：Dual-Query Distillation（21–25）

**21. LingBot-Depth 和 DINO-Video 如何互补？为什么可能不够只用一个？**

Depth 偏向几何与空间结构，Video 偏向外观与时间变化。抓取既需要判断夹爪和物体的空间关系，也需要理解过程如何随时间演化；单一教师覆盖的信息类型更窄。

**22. 为什么训练用了「未来监督」，推理却没有「未来信息泄漏」？**

关键不是「推理时不跑教师」，而是 Student 预测未来表征时不能把真实未来图像当作自身输入。教师可以用离线数据中的未来帧构造目标，Student 的前向必须遵守时间访问约束。

**23. Depth Loss 和 Video Loss 有何异同？**

二者都监督当前 / 未来 Query 表征，但教师来源不同：前者对齐 LingBot-Depth，用 L1；后者对齐 DINO-Video，用平方 Frobenius Norm。投影模块也不同。

**24. 为什么不能把它直接叫做完整的 World Model？**

它学习的是与教师视觉表征对齐的当前 / 未来表示，并没有单独证明具备「任意动作条件下的反事实预测」能力。世界模型通常还要回答：如果采取不同动作，未来会怎样不同。

**25. 蒸馏损失很低，是否必然意味着任务成功率高？**

不一定。表征对齐不等于动作正确，更不等于闭环成功。还取决于动作空间、还原、控制器和评测协议。

### F 组：训练、推理与微调（26–30）

**26. 一次训练迭代中，Forward、Loss、Backward、Optimizer Step 分别做什么？**

Forward 用当前参数产生预测；Loss 计算预测与监督的差距；Backward 沿计算图求梯度；Optimizer Step 按梯度更新可训练参数。计算损失不是反向传播。

**27. 微调时若只训练 Action Expert、冻结 Understanding Expert，后者是否仍需运行？**

需要。它仍要在 Forward 中提供视觉语言条件，只是参数不被更新。

**28. 原始动作是 14 维、统一表示是 55 维时，训练前要处理什么？**

至少包括：按机器人配置做字段映射（不是简单补零）、确认动作语义（绝对 / 相对、单位、夹爪量程）、计算并保存归一化统计、用 padding 与有效维 / 时间步 mask 避免虚假监督，并检查映射可以往返。

**29. 比较「相对当前状态」「相对上一个目标」「绝对目标」。`subtract_state: True` 对应哪一种？**

绝对目标直接存储未来目标值；相对当前状态是每个未来目标都减去当前观测；相对上一个目标是逐步增量，需要累加恢复。LingBot 中 `subtract_state: True` 对应**相对当前状态**，即 `actions - current_state`，不是逐步增量。

**30. 训练损失明显下降，但闭环成功率没有提高，应如何排查？**

先查数据对齐（时间戳、相机、单位、夹爪语义），再查动作表示与字段映射、mask 是否进入损失、归一化与推理逆变换是否一致，然后查 chunk 执行、replanning 和控制器接口，最后才重点怀疑超参或模型容量。开环误差下降也不等于闭环成功。

## 三条最容易记错的细节

1. **Loss Calculation ≠ Backward Pass。** 先算出标量损失，再反向求梯度，然后才是优化器更新。
2. **`subtract_state: True` 不是逐步增量。** 未来每一步都相对当前观测状态；把 \([2, 5, 7]\) 误当成 \([2, 3, 2]\) 去累加会得到错误目标。
3. **14 维转到 55 维不是简单补零。** 要按配置做字段映射，并用 mask 区分真实动作与填充；官方某版本还曾出现时间步 mask 未进入损失的问题，需要核对当前代码。

## Acknowledgement

- 结构图、符号与题目整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 学习笔记中的专题 A，并对照 LingBot-VLA 2.0 的论文表述与官方实现说明。
