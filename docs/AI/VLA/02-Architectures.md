# 02 | VLA 架构范式

## 三大架构范式

```mermaid
graph TD
    subgraph "端到端 End-to-End"
        A1[视觉] --> B1[共享 Encoder]
        A2[语言] --> B1
        B1 --> C1[动作 Decoder]
        C1 --> D1[动作输出]
    end
    subgraph "模块化 Modular"
        A3[视觉 Encoder] --> C3[融合层]
        A4[语言 Encoder] --> C3
        C3 --> D3[动作 Decoder]
        D3 --> E3[动作输出]
    end
    subgraph "双系统 Dual-System"
        A5[视觉+语言] --> B5["System 2 慢思考<br>7B VLM, 7-9Hz"]
        B5 --> C5["潜在指令"]
        C5 --> D5["System 1 快执行<br>80M, 200Hz"]
        D5 --> E5[动作输出]
    end
```

### 端到端架构

视觉 + 语言 + 动作在同一模型中联合推理，通常基于预训练 VLM 扩展。

| 模型 | VLM 骨干 | 动作输出 | 参数 |
|------|---------|---------|------|
| RT-2 | PaLI-X / PaLM-E | 离散 token 回归 | 55B |
| OpenVLA | Llama-2 7B + SigLIP + DINOv2 | 离散动作 token | 7B |
| π0 | PaliGemma 3B + 流匹配专家 | 流匹配连续值 | 3B |
| LingBot-VLA 2.0 | Understanding Expert + 流匹配 Action Expert | 流匹配连续值 | 约 6B |

**优点**：表征统一，端到端优化；**缺点**：推理慢（1-10Hz），难以高频控制。

### 模块化架构

视觉编码器、语言模型、动作解码器独立设计，通过中间表征桥接。

| 模型 | 视觉 | 语言 | 动作 | 参数 |
|------|------|------|------|------|
| Octo | DINOv2 | Gemma (可选) | 扩散 Transformer | 27-93M |
| RDT-1B | SigLIP | T5-XXL | 扩散 Transformer | 1.2B |
| GR00T N1 | 视觉编码器 | 语言模块 | 动作模块 | — |

**优点**：灵活组合、轻量高效；**缺点**：模块间信息传递可能损失。

### 双系统架构

模仿人脑快慢系统：System 2 慢思考（VLM，低频推理）→ System 1 快执行（轻量网络，高频控制）。

#### 代表：Figure Helix (2025)

- **System 2**：7B VLM，7-9 Hz，负责场景理解、任务规划
- **System 1**：80M 交叉注意力头，200 Hz，将潜在指令实时转换为电机信号
- 关键技巧：训练时引入 temporal offset 模拟部署延迟

**优点**：解耦推理 / 控制频率，兼顾智能与实时；**缺点**：系统复杂，双模型需协同训练。

## 从 VLM 到 VLA

典型 VLM 的数据流是：

```text
Image  → Vision Encoder → Visual Tokens
Text   → Tokenizer      → Text Tokens
Visual Tokens + Text Tokens → LLM / Multimodal Transformer → Text
```

Vision Encoder 把图像变成视觉 Token；Projector 负责把视觉特征对齐到语言模型的维度和空间；LLM Backbone 再联合处理两种 Token。Transformer 的直接产物是 Hidden States，文字只是其中一种用法。

要把 VLM 变成 VLA，关键是增加动作输出路径，而不是先让模型说出「向左移动 2 厘米」再解析自然语言。当前有两条很有代表性的路线。

### 路线 A：把动作转换成 Token

OpenVLA 一类模型把连续动作离散化，每个维度映射到有限区间（例如 256 个 bin），再当作离散 Token，用语言模型熟悉的自回归方式预测，最后解码回连续值。

优点是可以复用 LLM 的 token 预测能力。代价包括量化误差、长动作序列需要预测大量 Token，以及语言 Token 与动作 Token 的统计特性并不完全相同。

### 路线 B：直接生成连续动作

π0、LingBot-VLA 等模型让 VLM / Understanding Expert 提供任务相关特征，再由专门的 **Action Expert** 结合机器人状态生成连续动作（常用 Diffusion 或 Flow Matching）：

```text
Visual Tokens + Text Tokens + Robot State
        → Multimodal Hidden States
        → Action Expert
        → Action Chunk
```

| 方面 | 离散动作 Token | 连续动作生成 |
|------|----------------|--------------|
| 典型代表 | OpenVLA、部分 RT-2 | π0、LingBot-VLA |
| 动作表示 | 离散 Token | 连续数值 |
| 常见训练目标 | Token Cross-Entropy | 连续生成损失，如 Flow Matching |
| 需要重点关注 | 量化、Token 编码 | 动作分布、噪声、生成过程 |

不是所有连续动作模型都使用 Flow Matching，也不是所有 VLA 都能严格归入这两类。一条关键原则是：**理解「应该做什么」和预测「具体怎么运动」相关，但不相同。** Action Expert 也不是所有 VLA 的必需模块。

Understanding Expert 与 Action Expert 通常通过内部数值特征交互，而不是先生成一段自然语言再交接。LingBot-VLA 2.0 还在 Action Expert 中引入 MoE，并用 Dual-Query 做额外的时空表征监督，详见 [LingBot-VLA 2.0](./lingbot-vla.md)。

## Action Chunk 与动作空间

### Action Chunking

许多现代 VLA 一次预测未来连续 \(H\) 步动作：

\[
A_t = [a_t, a_{t+1}, \ldots, a_{t+H-1}] \in \mathbb{R}^{H \times D}
\]

若双臂控制维度 \(D = 14\)、一次预测 50 步，输出形状就是 \(50 \times 14\)。若控制频率为 30 Hz，这段 chunk 大约覆盖 1.67 秒。这里的数字只用于建立数量级直觉，不是某个模型的统一配置。

Action Chunking 可以减少大型模型的调用次数，并在一段动作内保留时序关系。权衡是：如果一次生成很长的序列并全部执行，环境在中途发生变化时，剩余动作可能已经过时。因此需要区分：

- **Prediction Horizon**：一次预测多长。
- **Execution Horizon**：实际执行多少步后再重新观察、重新规划。

### 三种动作序列表示

同一条关节轨迹可以写成完全不同的数字。假设当前关节角为 \(30^\circ\)，未来三个目标是 \(32^\circ, 34^\circ, 35^\circ\)：

| 表示 | 数值 | 含义 |
|------|------|------|
| 绝对目标 | \([32, 34, 35]\) | 每个数直接是未来目标关节角 |
| 相对当前状态 | \([2, 4, 5]\) | 每个未来目标都减去当前的 \(30^\circ\) |
| 相对前一步目标 | \([2, 2, 1]\) | 逐步增量，可累加恢复绝对目标 |

三种表示描述同一条轨迹，训练和执行时的解码方式却完全不同。若把 \([2, 4, 5]\) 误当成逐步增量去累加，目标会错。LingBot 官方在 `subtract_state: True` 时采用的是第二种：相对**当前观测状态**，而不是逐步增量，详见 [LingBot-VLA 2.0](./lingbot-vla.md)。

相对动作往往数值更集中，也可能减少对绝对初始姿态的依赖，但并不自动具备跨机器人泛化能力。选择哪一种必须与数据集定义、归一化和控制器接口保持一致。

### 关节空间与末端空间

| 空间 | 输出 | 特点 |
|------|------|------|
| Joint Space | 关节角度或关节增量 | 容易接关节控制器，但要学习关节协调 |
| EEF Space | 末端位置和姿态 | 更贴近任务空间，通常需要 [逆运动学](../../Robotics/Model/3-InverseKinematics.md) 转关节控制 |

末端位姿常用位置 + 四元数，单臂 7 维，双臂共 14 维。哪种更好没有绝对答案，往往与任务的物理约束和数据分布有关。

跨机器人训练时，还可能使用统一动作向量（如 LingBot 的 55 维表示）：它提供的是共享接口容量，并不要求每台机器人都有 55 个真实自由度。无效维度用 padding 和 mask 处理。

## 核心组件设计

### 视觉编码器

| 编码器 | 特点 | 使用模型 |
|--------|------|---------|
| **SigLIP** | 强视觉 - 语言对齐，ViT 架构 | OpenVLA, RDT-1B |
| **DINOv2** | 强视觉表征，自监督 | Octo |
| **CLIP** | 经典多模态对齐 | RT-2, 早期工作 |
| **PaliGemma** | 原生 VLM 视觉编码器 | π0 |

趋势：**多编码器融合**（OpenVLA 同时使用 SigLIP + DINOv2）以兼顾语义和细节。

### 语言模型骨干

| 骨干 | 参数 | 特点 |
|------|------|------|
| Llama-2 | 7B | OpenVLA 选型，生态成熟 |
| Gemma | 2B | Octo 选型，轻量高效 |
| PaLI-X | 55B | RT-2 选型，超大规模 |
| Gemini | — | Gemini Robotics，原生多模态 |
| Qwen | — | Qwen-VLA，中文友好 |

### 动作解码器

| 方法 | 推理步数 | 延迟 | 代表工作 |
|------|---------|------|---------|
| 连续回归 | 1 | 低 | RT-1/2 |
| 离散 token | 1 | 低 | RT-2 (PaLM-E 模式), OpenVLA |
| 扩散去噪 | 10-50 | 中 | Diffusion Policy, RDT |
| 流匹配 | 5-10 | 中低 | π0, LingBot-VLA, FlowPolicy |
| 连续输出 | 1 | 极低 | Helix System 1 |

## 推理频率对比

| 模型 | 推理频率 | 适用场景 |
|------|---------|---------|
| RT-2 | 1-3 Hz | 桌面操作，低频控制 |
| OpenVLA | 1-5 Hz | 通用操作 |
| π0 | 10-50 Hz | 高频操作（叠衣、装袋） |
| RDT-1B | ~381 Hz | 双臂高速操作 |
| Helix | 200 Hz (System 1) | 人形全身控制 |

## Acknowledgement

- 本页部分架构说明整理自 [Phil-Fan/poco-vla](https://github.com/Phil-Fan/poco-vla) 的学习笔记。
- [VLA Survey: A Survey on Vision-Language-Action Models](https://vla-survey.github.io/)
- [Helix: A VLA Model for Generalist Humanoid Control](https://www.figure.ai/news/helix)
