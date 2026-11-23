# VLA 学习路线

下面是一条面向「先建立概念，再读懂主流架构，最后能够微调基础 VLA」的通用路径。它提炼自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 中的学习规划，已改写成知识库阅读顺序，不再绑定某一场赛事的日程或作业。

假设读者具备基础的 Python 和深度学习经验，全程大约需要数周，每天投入一到两小时。如果 [Transformer](../LLM/models/02-Transformer.md) 和 PyTorch 也较陌生，需要先在站点其他分区或官方教程里补最小集，不必在 VLA 目录里重开编程入门课。

目标可以分成四层：

1. **理解 VLA**：它与 VLM、LLM、传统模仿学习和机器人强化学习如何区分。
2. **理解模型**：能看懂 OpenVLA、π0、GR00T、LingBot 等模型的整体结构，知道 Action Expert、离散动作 token、Diffusion / Flow Matching 在做什么。
3. **理解训练**：数据如何进入模型、动作如何表示、预训练和微调如何衔接。
4. **具备实践能力**：能加载公开权重，读懂训练代码，准备自己的数据集，完成微调、推理和评估，并判断问题出在数据、动作空间、损失还是结构。

## 八个阶段

### 阶段 1：VLA 基础与机器人学习

先建立 Observation、State、Action、Policy、Demonstration、Trajectory、Episode 和闭环控制的直觉。读 [01 基础概念](./01-Foundations.md)，能解释一条演示如何变成训练样本，以及运行时如何根据新画面重新推理、却不必重新训练。

### 阶段 2：Transformer 与 VLM 基础

重点不是做完一门深度学习课，而是搞清楚图像和语言怎样变成 Token、Embedding 和 Hidden States，Self-Attention 与 Cross-Attention 如何融合多模态信息。可穿插阅读 [Transformer](../LLM/models/02-Transformer.md)、[注意力机制](../LLM/现代模型架构/00-Attention.md)，再回到 [01 基础概念](./01-Foundations.md) 中与 VLA 相关的最小集。

### 阶段 3：主流 VLA 架构与动作生成

这是最关键的基础。阅读 [02 架构范式](./02-Architectures.md) 和 [03 模型族](./03-Models.md)，比较端到端、模块化、双系统，以及「动作 token」与「连续 Action Expert」两条路线。接着用 [04 关键技术](./04-Techniques.md) 理解 Action Chunking、扩散策略和 Flow Matching。配套数学可参考 [Diffusion](../LLM/models/05-Diffusion.md) 与 [Flow-Based](../LLM/models/02-FlowBased.md)。

达标要求：能画出 OpenVLA、π0 和 LingBot 这类模型的概念结构，并说清动作生成方案的主要区别。

### 阶段 4：以一个完整模型为样本精读

建议以 [LingBot-VLA 2.0](./lingbot-vla.md) 为样本，按依赖而不是论文页码阅读：先统一动作空间，再看整体数据流，然后是 MoE 与 Dual-Query Distillation。也可以换成 π0 或 OpenVLA，但最好选定一个模型走完「输入 → 特征 → 动作 → 损失」。读完后可用 [结构图与自测](./review.md) 检验。

论文阅读可以按下面的依赖组织（以 LingBot 为例）：

| 学习单元 | 要解决的问题 |
|----------|--------------|
| 动机与定位 | 它在已有 VLA 范式上补了什么 |
| 数据结构 | 大规模机器人和人类视频如何过滤、对齐、标注 |
| 动作空间 | 为什么需要统一接口，不同本体怎样共用模型 |
| 整体架构 | 模块有哪些，数据怎样流动 |
| MoE 与蒸馏 | Router、Shared Expert、教师特征分别做什么 |
| 实验与消融 | 动作表示、损失和归一化如何影响结果 |
| 代码对照 | 论文模块在官方实现里如何落地 |

### 阶段 5：训练、微调与优化

阅读 [05 训练范式](./05-Training.md)，弄清 Forward、Loss、Backward、Optimizer 的分工，以及冻结骨干、LoRA、学习率、batch、EMA、归一化等旋钮。达标要求：训练损失下降但闭环成功率不升时，能系统排查，而不是只调学习率。

### 阶段 6：机器人数据与预处理

阅读 [06 数据集与评测](./06-Datasets.md)，把 Joint / EEF、绝对 / 相对动作、坐标系、归一化、padding / mask、时间同步和语言标注连成一条数据链路。达标要求：能把一条自有或公开轨迹转换成目标模型可用的样本，并检查单位、维度和时间戳。

### 阶段 7：代码与实际微调

沿着 Dataset → DataLoader → Forward → Loss → Optimizer → Checkpoint 阅读官方代码。以 LingBot 为例，可从 [官方仓库](https://github.com/Robbyant/lingbot-vla-v2)、[基础权重](https://huggingface.co/robbyant/lingbot-vla-v2-6b) 和 [数据教程](https://github.com/Robbyant/lingbot-vla-v2/blob/main/lingbotvla/data/vla_data/README.md) 入手。先复现已发布模型的推理，再从基础权重做自己的微调，不要把两种起点混用。

### 阶段 8：评估、部署与改进

阅读 [07 开源生态](./07-Ecosystem.md)，区分开环动作误差与闭环任务成功，理解仿真平台和评测协议的差异。进一步可探索 chunk 长度、观测历史、数据质量、微调策略、Sim-to-Real 和消融实验设计。

## 几条贯穿始终的判断标准

学习过程中反复用这些问题检查自己：

- 如果换一套机器人数据，哪些地方一定要改？动作空间、归一化、相机和时间对齐，通常比先改网络结构更优先。
- 如果训练效果不好，应该先怀疑数据、动作语义、损失，还是模型结构？
- VLM 已经理解「抓哪个杯子」，为什么还不能直接当成控制器？
- 相对动作到底是相对当前状态，还是相对上一个目标？

## 代表模型对照

| 代表模型 | 主要技术思路 | 建议先抓住的问题 |
|----------|--------------|------------------|
| OpenVLA | 动作离散化为 Token 再预测 | VLM 如何直接输出动作 |
| π0 / π0.5 | VLM + 连续动作 Flow Matching | 为什么引入 Action Expert |
| GR00T N1 | 视觉语言理解与动作生成结合的双系统 | 如何组织感知和运动控制 |
| LingBot-VLA 2.0 | Flow Matching Action Expert + MoE + 时空蒸馏 | 大规模通用 VLA 如何训练和适配 |

尤其需要先想清楚两件事：**为什么许多现代 VLA 要单独的 Action Expert；为什么常用 Flow Matching 或扩散，而不是只回归下一时刻动作。** 这两个问题清楚以后，再读 MoE、蒸馏和数据处理会轻松很多。

本分区各页可以按「基础 → 架构 → 模型 → 技术 → 训练 → 数据 → 生态」顺序读，遇到 LingBot 细节再进入专页和自测。

## Acknowledgement

- 本路线整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 的学习计划与课堂总览，已去掉竞赛日程和仓库作业口吻。
