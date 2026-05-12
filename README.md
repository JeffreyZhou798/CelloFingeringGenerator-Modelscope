# 🎻 Cello Fingering Generator

[![ModelScope](https://img.shields.io/badge/ModelScope-Live%20Demo-blue)](https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**English** | [中文](#中文)

---

## 📖 Overview

An automatic cello fingering generation tool developed based on academic research pre-trained models. The project uses a Variational Autoencoder (VAE) architecture with transfer learning to generate professional-quality fingerings for cello scores.

## ✨ Key Features

### 🎵 Core Fingering Generation

- Automatic fingering annotation for MusicXML/MXL cello scores
- Professional hand position and string selection
- Output format: finger number + circled string number above the note
- Compatible with MuseScore and other mainstream notation software

### 🏆 Ensemble Strategy Highlights 

1. **Weight Source**: Comprehensive scores from model evaluations
2. **Selective Filtering**: Remove low-quality models below 55 points
3. **Softmax Scaling Weights**: Temperature coefficient alpha=0.5 for balanced elite model dominance and diversity
4. **Ensemble Calculation**: Weighted probability fusion in probability space, not discrete voting

### 💡 Technical Advantages

- **Elite Model Dominance**: ~94.26% of weight from top two models
- **Preserve Diversity**: Other models contribute ~5.74% for special musical situations
- **Memory Optimized**: Model polling + immediate unloading to avoid OOM
- **Academic Foundation**: Based on published research work

## 🚀 Quick Start

### Live Demo

Try it out directly on ModelScope:
👉 [Live Demo](https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05) https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05

### Local Usage

1. Upload your MusicXML or MXL file
2. Click "Generate" button
3. Download automatically annotated score

## 📊 Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Cello Fingering Generator                          │
│                              Pipeline Architecture                            │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐
│   User Input    │
│  Upload .musicxml
│      or .mxl    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. MusicXML Parsing Module (musicxml_parser.py)               │
│  ─────────────────────────────────────────────────────────────  │
│  • Parse MusicXML file with music21                            │
│  • Extract: MIDI pitch, Onset (start time), Duration           │
│  • Assign unique note ID for alignment                         │
│  • Handle chords (take lowest note)                            │
│  • Filter: MIDI 36-81 (cello range)                           │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Data Preprocessing Module (preprocessor.py)                 │
│  ─────────────────────────────────────────────────────────────  │
│  • Split into chunks (seq_len=32, hop_size=32)                 │
│  • Encode Pitch: MIDI - 35                                      │
│  • Encode Start/Duration: use training dictionaries             │
│  • Pad chunks to fixed length 32                               │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Ensemble Inference Module (inference.py)                    │
│  ─────────────────────────────────────────────────────────────  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  For each chunk:                                           │ │
│  │                                                           │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Load Model i (0-17)                                │  │ │
│  │  │  • Embedder (emb.h5)                                │  │ │
│  │  │  • BiLSTM   (bls.h5)                                │  │ │
│  │  │  • Classifier (cla.h5)                              │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  │                     │ Predict                              │ │
│  │                     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Embedding → BiLSTM → Softmax Probabilities         │  │ │
│  │  │  → Argmax to get predicted index                    │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  │                     │ Unload & Cleanup                     │ │
│  │                     │ • del model                         │ │
│  │                     │ • gc.collect()                      │ │
│  │                     │ • keras.backend.clear_session()     │ │
│  │                     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Next Model (i+1)                                   │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                           │ │
│  │  After all 18 models:                                     │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Majority Voting                                     │  │ │
│  │  │  • Count votes for each position                    │  │ │
│  │  │  • Select most frequent prediction                  │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  └─────────────────────┼──────────────────────────────────────┘ │
│                        ▼                                        │
│  ┌─────────────────────────────────────────────────────┐     │
│  │  Decode SPF: 10000*xs + 100*xp + 10*xf + xe        │     │
│  │  • string (xs): 1-4                                 │     │
│  │  • position (xp): 1-26                              │     │
│  │  • finger (xf): 0-5                                 │     │
│  │  • expansion (xe): 0-1                              │     │
│  └─────────────────────────────────────────────────────┘     │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Fingering Annotation Module (annotator.py)                  │
│  ─────────────────────────────────────────────────────────────  │
│  • Convert Position → Fret:                                     │
│  │   Fret = MIDI_Pitch - Open_String_MIDI[String]              │
│  │   Open Strings: 4弦(C2)=36, 3弦(G2)=43, 2弦(D3)=50, 1弦(A3)=57│
│  • Write fingering to MusicXML:                                │
│  │   • Fingering (finger number)                               │
│  │   • StringIndication (string number)                        │
│  │   • FretIndication (fret number)                            │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Output Generation                                           │
│  ─────────────────────────────────────────────────────────────  │
│  • Save as .musicxml or .mxl                                    │
│  • Compatible with MuseScore                                    │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────┐
│   User Output   │
│  Download .musicxml
│      or .mxl    │
└─────────────────┘
```

## 📊 Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Cello Fingering Generator                          │
│                              Pipeline Architecture                            │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐
│   User Input    │
│  Upload .musicxml
│      or .mxl    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. MusicXML Parsing Module (musicxml_parser.py)               │
│  ─────────────────────────────────────────────────────────────  │
│  • Parse MusicXML file with music21                            │
│  • Extract: MIDI pitch, Onset (start time), Duration           │
│  • Assign unique note ID for alignment                         │
│  • Handle chords (take lowest note)                            │
│  • Filter: MIDI 36-81 (cello range)                           │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. Data Preprocessing Module (preprocessor.py)                 │
│  ─────────────────────────────────────────────────────────────  │
│  • Split into chunks (seq_len=32, hop_size=32)                 │
│  • Encode Pitch: MIDI - 35                                      │
│  • Encode Start/Duration: use training dictionaries             │
│  • Pad chunks to fixed length 32                               │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. Ensemble Inference Module (inference.py)                    │
│  ─────────────────────────────────────────────────────────────  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  For each chunk:                                           │ │
│  │                                                           │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Load Model i (0-17)                                │  │ │
│  │  │  • Embedder (emb.h5)                                │  │ │
│  │  │  • BiLSTM   (bls.h5)                                │  │ │
│  │  │  • Classifier (cla.h5)                              │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  │                     │ Predict                              │ │
│  │                     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Embedding → BiLSTM → Softmax Probabilities         │  │ │
│  │  │  → Argmax to get predicted index                    │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  │                     │ Unload & Cleanup                     │ │
│  │                     │ • del model                         │ │
│  │                     │ • gc.collect()                      │ │
│  │                     │ • keras.backend.clear_session()     │ │
│  │                     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Next Model (i+1)                                   │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                           │ │
│  │  After all 18 models:                                     │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Majority Voting                                     │  │ │
│  │  │  • Count votes for each position                    │  │ │
│  │  │  • Select most frequent prediction                  │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  └─────────────────────┼──────────────────────────────────────┘ │
│                        ▼                                        │
│  ┌─────────────────────────────────────────────────────┐     │
│  │  Decode SPF: 10000*xs + 100*xp + 10*xf + xe        │     │
│  │  • string (xs): 1-4                                 │     │
│  │  • position (xp): 1-26                              │     │
│  │  • finger (xf): 0-5                                 │     │
│  │  • expansion (xe): 0-1                              │     │
│  └─────────────────────────────────────────────────────┘     │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. Fingering Annotation Module (annotator.py)                  │
│  ─────────────────────────────────────────────────────────────  │
│  • Convert Position → Fret:                                     │
│  │   Fret = MIDI_Pitch - Open_String_MIDI[String]              │
│  │   Open Strings: string 4(C2)=36, string 3(G2)=43, string 2(D3)=50, string 1(A3)=57│
│  • Write fingering to MusicXML:                                │
│  │   • Fingering (finger number)                               │
│  │   • StringIndication (string number)                        │
│  │   • FretIndication (fret number)                            │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Output Generation                                           │
│  ─────────────────────────────────────────────────────────────  │
│  • Save as .musicxml or .mxl                                    │
│  • Compatible with MuseScore                                    │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────┐
│   User Output   │
│  Download .musicxml
│      or .mxl    │
└─────────────────┘
```

## 📊 Model Architecture

### Model Details

- **Total Models Used**: 17 (after filtering)
- **Architecture**: VAE + Bidirectional LSTM
- **Input Sequence Length**: 32
- **Fingering Space Size**: 1249

### Weight Distribution

| Tier       | Models         | Weight % |
| ---------- | -------------- | -------- |
| Core Elite | Model0, Model9 | ~94.26%  |
| Auxiliary  | Model1-7       | ~5.20%   |
| Marginal   | Others         | <1.0%    |

## 🔧 Technical Stack

- **Interface**: Gradio
- **Deep Learning**: TensorFlow/Keras
- **Music Notation**: music21
- **Deploy Platform**: ModelScope

## 📚 Citation

This project is based on the work:

```
Automatic Estimation of Fingerings by Note Information for Cello Performance
```

## 👤 Author

**Jeffrey Zhou**

## 📜 License

MIT License - feel free to use for educational and research purposes!

---

---

# 🎻 大提琴指法自动生成器

[![ModelScope](https://img.shields.io/badge/ModelScope-在线演示-blue)](https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[English](#cello-fingering-generator) | **中文**

---

## 📖 项目概述

基于学术研究预训练模型开发的大提琴指法自动生成工具。该项目使用变分自编码器（VAE）架构结合迁移学习，为大提琴乐谱生成专业级指法标注。

## ✨ 核心特性

### 🎵 指法生成核心功能

- 自动为 MusicXML/MXL 格式大提琴乐谱标注指法
- 专业的手位和琴弦选择
- 输出格式：音符上方显示手指数字 + 圆圈包裹的弦号
- 兼容 MuseScore 等主流制谱软件

### 🏆 集成策略亮点

1. **权重来源**：模型评估的综合得分
2. **选择性过滤**：剔除综合得分 <55 的低质量模型
3. **Softmax 缩放权重**：温度系数 alpha=0.5，平衡精英模型主导性与多样性
4. **集成计算**：在概率空间进行加权融合，而非离散投票

### 💡 技术优势

- **精英模型主导**：约94.26%权重来自前两名模型
- **保留多样性**：其他模型贡献约5.74%，应对特殊音乐场景
- **内存优化**：模型轮询 + 即时卸载，避免内存溢出
- **学术基础**：基于已发表的研究工作

## 🚀 快速开始

### 在线演示

直接在 ModelScope 上试用：
👉 [在线演示](https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05) https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05

### 本地使用

1. 上传您的 MusicXML 或 MXL 乐谱文件
2. 点击"生成"按钮
3. 下载自动标注好指法的乐谱

## 📊 Pipeline 架构

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           大提琴指法自动生成器                                 │
│                              Pipeline 架构                                    │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────┐
│   用户输入      │
│  上传 .musicxml
│      或 .mxl    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. MusicXML 解析模块 (musicxml_parser.py)                     │
│  ─────────────────────────────────────────────────────────────  │
│  • 使用 music21 解析 MusicXML 文件                             │
│  • 提取：MIDI 音高、Onset（开始时间）、Duration（持续时间）      │
│  • 为每个音符分配唯一 ID 用于对齐                               │
│  • 处理和弦（取最低音）                                         │
│  • 过滤：MIDI 36-81（大提琴音域）                              │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. 数据预处理模块 (preprocessor.py)                           │
│  ─────────────────────────────────────────────────────────────  │
│  • 分块处理（seq_len=32, hop_size=32）                         │
│  • 编码音高：MIDI - 35                                          │
│  • 编码开始时间/持续时间：使用训练时的字典                       │
│  • 填充块到固定长度 32                                          │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. 集成推理模块 (inference.py)                                │
│  ─────────────────────────────────────────────────────────────  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │  对每个分块：                                               │ │
│  │                                                           │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  加载模型 i (0-17)                                   │  │ │
│  │  │  • Embedder (emb.h5)                                │  │ │
│  │  │  • BiLSTM   (bls.h5)                                │  │ │
│  │  │  • Classifier (cla.h5)                              │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  │                     │ 预测                                 │ │
│  │                     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  Embedding → BiLSTM → Softmax 概率                   │  │ │
│  │  │  → Argmax 获取预测索引                               │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  │                     │ 卸载并清理内存                       │ │
│  │                     │ • del model                         │ │
│  │                     │ • gc.collect()                      │ │
│  │                     │ • keras.backend.clear_session()     │ │
│  │                     ▼                                      │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  下一个模型 (i+1)                                    │  │ │
│  │  └─────────────────────────────────────────────────────┘  │ │
│  │                                                           │ │
│  │  所有 18 个模型完成后：                                     │ │
│  │  ┌─────────────────────────────────────────────────────┐  │ │
│  │  │  多数投票                                             │  │ │
│  │  │  • 统计每个位置的票数                                 │  │ │
│  │  │  • 选择出现最频繁的预测                               │  │ │
│  │  └──────────────────┬──────────────────────────────────┘  │ │
│  └─────────────────────┼──────────────────────────────────────┘ │
│                        ▼                                        │
│  ┌─────────────────────────────────────────────────────┐     │
│  │  解码 SPF: 10000*xs + 100*xp + 10*xf + xe           │     │
│  │  • string (xs): 1-4（弦号）                          │     │
│  │  • position (xp): 1-26（把位）                       │     │
│  │  • finger (xf): 0-5（手指）                         │     │
│  │  • expansion (xe): 0-1（扩展）                       │     │
│  └─────────────────────────────────────────────────────┘     │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. 指法标注模块 (annotator.py)                                │
│  ─────────────────────────────────────────────────────────────  │
│  • 转换把位 → 品数：                                           │
│  │   Fret = MIDI_Pitch - Open_String_MIDI[String]              │
│  │   空弦：4弦(C2)=36, 3弦(G2)=43, 2弦(D3)=50, 1弦(A3)=57      │
│  • 将指法写入 MusicXML：                                       │
│  │   • Fingering（手指号）                                     │
│  │   • StringIndication（弦号）                                │
│  │   • FretIndication（品数）                                  │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. 输出生成                                                    │
│  ─────────────────────────────────────────────────────────────  │
│  • 保存为 .musicxml 或 .mxl                                    │
│  • 兼容 MuseScore                                               │
└──────────────────────────────────┬──────────────────────────────┘
                                   │
                                   ▼
┌─────────────────┐
│   用户输出      │
│  下载 .musicxml
│      或 .mxl    │
└─────────────────┘
```

## 📊 模型架构

### 模型详情

- **使用模型总数**：17个（过滤后）
- **架构**：VAE + 双向LSTM
- **输入序列长度**：32
- **指法空间大小**：1249

### 权重分布

| 层级     | 模型           | 权重占比 |
| -------- | -------------- | -------- |
| 核心精英 | Model0, Model9 | ~94.26%  |
| 辅助模型 | Model1-7       | ~5.20%   |
| 边缘模型 | 其余           | <1.0%    |

## 🔧 技术栈

- **界面框架**：Gradio
- **深度学习**：TensorFlow/Keras
- **音乐制谱**：music21
- **部署平台**：ModelScope

## 📚 引用

本项目基于以下研究工作：

```
Automatic Estimation of Fingerings by Note Information for Cello Performance
```

## 👤 作者

**Jeffrey Zhou**



## License

MIT License - See [LICENSE](../LICENSE) for details.

---



## ⚠️ Copyright Notice

© 2026 Jeffrey Zhou. All rights reserved.

This repository and its contents are protected by copyright law.  
No part of this project may be copied, reproduced, modified, or distributed without prior written permission from the author.

Commercial use is strictly prohibited.

*Built with ❤️ for music education*
