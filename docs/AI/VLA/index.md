# VLA（视觉 - 语言 - 动作）

视觉 - 语言 - 动作模型（Vision-Language-Action Models）把视觉感知、语言理解和动作控制统一到一个模型中，是具身智能和机器人控制的核心方向。

本分区在既有综述框架上，补充了以 [LingBot-VLA 2.0](https://github.com/Robbyant/lingbot-vla-v2) 为主线的架构、训练与数据说明。资料整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 的 `docs` 学习笔记，并与公开论文、官方实现对照；竞赛规则与提交材料不收录于此，需要实践代码时可直接访问该仓库。

## 知识框架

```mermaid
graph TD
    A[VLA 模型] --> B[架构范式]
    A --> C[模型族]
    A --> D[关键技术]
    A --> E[训练范式]

    B --> B1[端到端<br>RT-2, OpenVLA, π0]
    B --> B2[模块化<br>Octo, RDT-1B]
    B --> B3[双系统<br>Helix, GR00T N1]
    B --> B4[VLM + Action Expert<br>π0, LingBot-VLA]

    C --> C1[RT 系列<br>Google DeepMind]
    C --> C2[开源通才<br>Octo, OpenVLA]
    C --> C3[流匹配<br>π0, LingBot-VLA]
    C --> C4[扩散基础模型<br>RDT-1B]
    C --> C5[人形机器人<br>Helix, GR00T N1]
    C --> C6[具身推理<br>Gemini Robotics]

    D --> D1[动作 Tokenization]
    D --> D2[Diffusion Policy]
    D --> D3[Flow Matching]
    D --> D4[Action Chunking]
    D --> D5[Co-training]

    E --> E1[行为克隆 BC]
    E --> E2[RL 微调]
    E --> E3[Sim-to-Real]
    E --> E4[多具身训练]
```

## 章节

| 章节 | 内容 |
|------|------|
| [01 基础概念](./01-Foundations.md) | VLA 定义、问题形式化、闭环控制、发展脉络、表征空间、与相关领域关系 |
| [02 架构范式](./02-Architectures.md) | 端到端 / 模块化 / 双系统、VLM 到 VLA 的两条路线、Action Expert、动作空间 |
| [03 模型族](./03-Models.md) | RT-1/2/2-X、Octo、OpenVLA、π0、RDT-1B、Helix、GR00T N1、Gemini Robotics、LingBot-VLA 等 |
| [LingBot-VLA 2.0](./lingbot-vla.md) | Understanding / Action Expert、55 维统一动作、MoE、Dual-Query Distillation、训练与推理流程 |
| [04 关键技术](./04-Techniques.md) | 行为克隆、动作表示、Action Chunking、扩散策略、流匹配、推理策略、协同训练 |
| [05 训练范式](./05-Training.md) | 前向 / 损失 / 反向、冻结与 LoRA、数据处理与增广、BC → RL、Sim-to-Real、多具身训练 |
| [06 数据集与评测](./06-Datasets.md) | Open X-Embodiment、DROID、BridgeData、预训练数据体系、人类动作映射、评测基准 |
| [07 开源生态与趋势](./07-Ecosystem.md) | 开源模型与框架、RoboTwin、关键挑战、未来趋势 |
| [学习路线](./learning-path.md) | 从概念到微调的通用学习路径与阅读顺序 |
| [结构图与自测](./review.md) | LingBot-VLA 结构图、符号表与 30 题自测 |

## 经典论文速览

| 模型 | 年份 | 机构 | 核心贡献 |
|------|------|------|---------|
| RT-1 | 2022 | Google | 首个机器人 Transformer |
| RT-2 | 2023 | Google | web-scale VLM → 机器人 |
| Diffusion Policy | 2023 | Columbia | 扩散动作生成 |
| RT-X | 2024 | Google + 33 机构 | 跨具身 co-fine-tuning |
| Octo | 2024 | Berkeley | 开源通才策略 |
| OpenVLA | 2024 | Stanford/Berkeley | 全开源 7B VLA |
| RDT-1B | 2024 | 清华 | 双臂扩散基础模型 |
| π0 | 2024 | Physical Intelligence | 流匹配 VLA |
| LingBot-VLA 2.0 | 2025 | 蚂蚁灵波 | 统一动作空间 + MoE + 时空蒸馏 |
| Helix | 2025 | Figure AI | 双系统 200Hz |
| GR00T N1 | 2025 | NVIDIA | 人形基础模型 |
| Gemini Robotics | 2025 | Google | 具身推理 VLA |

## 学习资源

- [VLA 学习路线](./learning-path.md)
- [VLA Survey (2025)](https://vla-survey.github.io/)
- [Awesome-VLA-Papers](https://github.com/Psi-Robot/Awesome-VLA-Papers)
- [VLA 论文合集](https://github.com/Shuwn-Yuan/Awesome-VLA)
- [具身智能综述](https://github.com/embodied-generalist/awesome-embodied-generalist)
- [Awesome-VLA-Post-Training](https://github.com/AoqunJin/Awesome-VLA-Post-Training)
- [LeRobot (HuggingFace)](https://github.com/huggingface/lerobot)
- [LingBot-VLA 2.0](https://github.com/Robbyant/lingbot-vla-v2)
- [RoboTwin](https://robotwin-platform.github.io/)
