# 05 | VLA 训练范式

## 一次训练迭代里实际发生了什么

VLA 训练同样遵循深度学习的基本循环，但要把四个步骤分清：

1. **Forward Pass**：用当前参数计算预测。对 Flow Matching 类模型，通常包括编码图像 / 语言、对真实动作加噪、预测向量场；若启用表征蒸馏，还会形成当前 / 未来 Query。
2. **Loss Calculation**：衡量预测与监督的差距，例如动作损失，再加上可选的深度 / 视频蒸馏损失。损失常需在有效时间步和有效动作维度上用 mask 聚合。
3. **Backward Pass**：根据损失计算可训练参数的梯度。计算损失本身不等于反向传播。
4. **Optimizer Step**：用 AdamW 等优化器更新参数。

Teacher 模型在蒸馏中通常冻结，只提供目标特征；Student 仍可从这些目标学习。参与 Forward、收到梯度、真正被优化，三者不必相同：VLM 可以继续出特征但被冻结，Action Expert 可以是主要训练对象。

概念性流程（不是某个仓库的源代码）：

```python
# 1. 读取对齐好的样本
context, q_cur, q_fut = understanding_expert(images, language)
noise, sigma = torch.randn_like(gt_actions), sample_noise_levels(gt_actions)
noised = (1 - sigma) * gt_actions + sigma * noise
pred_v = action_expert(context, states, noised, sigma)
loss_action = masked_flow_matching_loss(pred_v, noise - gt_actions, batch)

# 2. 可选：冻结教师提供当前 / 未来视觉目标
with torch.no_grad():
    depth_t, video_t = depth_teacher(...), video_teacher(...)
loss = loss_action + lambda_d * depth_loss(q_cur, q_fut, depth_t) \
                 + lambda_v * video_loss(q_cur, q_fut, video_t)

optimizer.zero_grad()
loss.backward()
optimizer.step()
```

## 训练与推理的差别

| 环节 | Training | Inference |
|------|----------|-----------|
| 当前图像、语言、状态 | 需要 | 需要 |
| 真实示范动作 | 需要，用于监督 | 不需要 |
| Flow Matching 噪声 | 随机采样一个 \(\sigma\) 构造中间态 | 从纯噪声初始化，多步积分 |
| Loss / Backward / Optimizer | 需要 | 不需要，参数保持不变 |
| 真实未来画面与教师 | 启用蒸馏时用于监督 | 常规动作推理不需要 |

重新推理不等于重新训练。推理步数、上下文是否在生成步之间缓存，会明显影响延迟。

## 模仿学习（Behavior Cloning, BC）

VLA 最主要的训练范式：从人类遥操作演示中学习观测 → 动作的映射。

### 数据来源

| 方法 | 设备 | 典型场景 |
|------|------|---------|
| 遥操作（Teleop） | ALOHA, Franka, 力反馈手柄 | 双臂操作、精细任务 |
| 示教（Kinesthetic） | 手把手拖动机械臂 | 简单轨迹 |
| 自主采集 + 人工纠正 | 机器人自主执行 + 人干预 | 大规模高效采集 |

### BC 的局限

- **分布偏移（Distribution Shift）**：测试时微小误差累积导致状态偏离训练分布
- **上限受限于演示质量**：无法超越人类演示水平
- **长序列退化**：误差随序列长度放大

> 解决方向：Action Chunking、历史条件、质量过滤、RL 微调。生成式动作模型不会自动取消这些限制。

## 微调策略与训练旋钮

常见选择包括：全参数微调、冻结视觉编码器或整个 VLM、只训练 Action Expert、以及 LoRA / PEFT。LoRA 只训练低秩增量，部署前如果目标是一份完整权重，通常需要 merge 回基座。具体哪些模块 `requires_grad`，要以实现为准。

| 旋钮 | 作用 | 备注 |
|------|------|------|
| 学习率与 schedule | 控制更新步长，如 cosine 衰减 | 过大易不稳，过小则欠拟合 |
| batch size / 梯度累积 | 影响噪声和显存 | 显存不够时可先降 batch、再开累积 |
| 精度 | bf16 更省显存，fp32 更稳 | 需确认训练与推理一致 |
| 最大步数 | 决定总更新次数 | 小数据上猛加步数容易过拟合 |
| EMA | 训练期权重滑动平均 | 仍可产出一份权重 |
| seed | 复现实验 | 对比时一次只改一个变量 |

每任务只有几十条演示时，数据量很小，**增广和正则往往比一味加长训练更有效**。判断曲线时：训练损失居高不下可能是欠拟合；训练损失很低但评测成功率不升或下降，更像过拟合或动作接口不匹配。

### 数据处理与增广

视觉增广若只做像素级退化（亮度 / 对比度 / 色温抖动、噪声、轻微模糊、小范围裁剪平移、随机遮挡、JPEG 伪影），通常仍可视为「同一场景的更差拍摄」。若变成抠图换背景、物体级 CutMix / Copy-Paste、重光照或改相机 / 桌面几何，就更接近场景重建，语义也可能被破坏。镜像翻转在双臂或有左右语义的任务里尤其危险。

轨迹质量过滤可以依据数据自身统计量，例如速度、加速度、jerk（加加速度）和 Z-score，剔除明显损坏或几乎没有有效操作的 episode。接触瞬间的突变未必是坏样本，阈值应来自数据并需要人工抽查。按环境奖励或在线 rollout 打分来筛选，已经超出纯离线 BC 的范围。

指令侧常见做法是在已经对齐的 seen 指令池内做替换，而不是把从未见过的测试指令注入训练。采样上可以采用任务均衡或覆盖轨迹的起始 / 中段 / 结束，避免长任务或某一阶段支配梯度。

归一化统计量应从**当前训练分区**重算，并在推理时原样使用；不要用测试观测更新统计，也不要混用不同机器人或不同动作表示的统计文件。相机、状态和动作的时间戳必须对齐，当前动作输入不应读取真实未来图像。字段映射要能往返：左 / 右臂、夹爪符号与量程、padding mask 都不能静默错位。

## 当损失下降但成功率不升

开环动作误差和闭环任务成功不是同一个指标。一个系统的排查顺序可以是：

1. 数据是否对齐：时间戳、相机左右、RGB / BGR、动作单位和夹爪语义。
2. 动作表示是否一致：绝对 / 相对（相对当前状态还是逐步增量）、字段映射、mask 是否进入损失。
3. 归一化与逆变换是否互逆，训练和推理是否共用同一套统计量。
4. 损失是否只在有效维度上计算，padding 是否泄漏进监督。
5. 推理还原是否正确，chunk 执行和 replanning 是否与控制器接口匹配。
6. 最后才重点怀疑学习率、模型容量或需要更多数据。

## RL 微调（Reinforcement Fine-tuning）

2024-2025 年重要趋势：BC 预训练后用 RL 微调提升泛化和鲁棒性。

### 典型工作流

```mermaid
graph LR
    A[BC 预训练<br>遥操作数据] --> B[RL 微调<br>在线交互]
    B --> C[蒸馏<br>回 VLA]
    C --> D[部署]
```

### 关键工作

| 工作 | 会议 | 核心方法 |
|------|------|---------|
| **ConRFT** | RSS 2025 | Consistency Policy 一致性正则化 + RL 微调 |
| **VLA-RFT** | OpenReview 2025 | VLA + RL Fine-Tuning 统一框架 |
| **RL-VLA** | 清华 2025 | 系统实证 RL 对 VLA 泛化的作用 |

### RL 对 VLA 的增益（RL-VLA 结论）

- **目标泛化**：未见物体的操作成功率显著提升
- **视觉鲁棒性**：光照、背景变化下更稳定
- **在原本零成功率的任务上取得突破**

参考：[Awesome-VLA-Post-Training](https://github.com/AoqunJin/Awesome-VLA-Post-Training)

## Sim-to-Real 迁移

### 主流技术

| 技术 | 说明 |
|------|------|
| **领域随机化（DR）** | 仿真中随机化视觉 / 物理参数，迫使模型学鲁棒表征 |
| **渐进式迁移** | 先仿真 → 仿真 + 真实混合 → 纯真实 |
| **3D 资产渲染** | 高质量 3D 场景用于训练视觉 backbone |

### 代表系统

- **NVIDIA Isaac Sim**：GR00T N1 的仿真训练平台
- **SIM2REAL VLA**（OpenReview 2025）：专门研究 VLA 的仿真到现实迁移

需要注意：评测基准所用的仿真引擎不一定是 Isaac。例如 RoboTwin 2.0 默认基于 SAPIEN，详见 [07 开源生态](./07-Ecosystem.md)。

## 多具身训练（Multi-Embodiment）

### 统一动作空间

| 方法 | 代表 | 特点 |
|------|------|------|
| 归一化映射 | RDT-1B | 所有动作归一化到 [-1, 1] |
| 相对偏移 | RT-X | 动作表示为相对当前位置的偏移 |
| 统一 token 空间 | RT-2 | 连续 → 离散 token，跨机器人统一 |
| 统一字段向量 | LingBot-VLA 2.0 | 55 维接口 + padding / mask |

### 关键发现

- 多具身预训练 + 目标机器人微调 **显著优于** 仅目标机器人训练
- 更多样的训练机器人 → 更好的泛化（数据多样性定律）
- 统一接口不会自动解决运动学和可达空间的差异

## 训练流程总览

```mermaid
graph TD
    subgraph "阶段一: 预训练"
        A[互联网数据] --> B[VLM 预训练]
    end
    subgraph "阶段二: 机器人预训练"
        C[Open X-Embodiment 或多机器人数据] --> D[多具身 BC]
    end
    subgraph "阶段三: 任务微调"
        E[目标机器人数据] --> F[LoRA / 全参数微调]
    end
    subgraph "阶段四: 强化提升(可选)"
        G[在线交互] --> H[RL 微调]
        H --> I[蒸馏]
    end
    B --> D
    D --> F
    F --> H
```

预训练与微调可以共用同一套网络和同一类动作损失，区别主要在于初始化、数据规模和目标分布。是否继续启用辅助蒸馏，取决于具体配方，不是微调阶段必然关闭。

## Acknowledgement

- 本页部分训练与数据处理说明整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 的学习笔记与实验计划中的通用要点。
- [ConRFT: Reinforced Fine-tuning for VLA](https://arxiv.org/abs/2502.05450)
- [RL-VLA (清华实证研究)](https://arxiv.org/abs/2503.11411)
- [Awesome-VLA-Post-Training](https://github.com/AoqunJin/Awesome-VLA-Post-Training)
