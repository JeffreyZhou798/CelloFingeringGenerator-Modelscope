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

### 🏆 Ensemble Strategy Highlights (Research Highlights)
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
👉 [Live Demo](https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05)

### Local Usage
1. Upload your MusicXML or MXL file
2. Click "Generate" button
3. Download automatically annotated score

## 📊 Model Architecture

### Model Details
- **Total Models Used**: 17 (after filtering)
- **Architecture**: VAE + Bidirectional LSTM
- **Input Sequence Length**: 32
- **Fingering Space Size**: 1249

### Weight Distribution
| Tier | Models | Weight % |
|------|--------|---------|
| Core Elite | Model0, Model9 | ~94.26% |
| Auxiliary | Model1-7 | ~5.20% |
| Marginal | Others | <1.0% |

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

### 🏆 集成策略亮点（科研亮点）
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
👉 [在线演示](https://www.modelscope.cn/studios/JeffreyZhou02/CelloFingeringGenerator-05)

### 本地使用
1. 上传您的 MusicXML 或 MXL 乐谱文件
2. 点击"生成"按钮
3. 下载自动标注好指法的乐谱

## 📊 模型架构

### 模型详情
- **使用模型总数**：17个（过滤后）
- **架构**：VAE + 双向LSTM
- **输入序列长度**：32
- **指法空间大小**：1249

### 权重分布
| 层级 | 模型 | 权重占比 |
|------|------|---------|
| 核心精英 | Model0, Model9 | ~94.26% |
| 辅助模型 | Model1-7 | ~5.20% |
| 边缘模型 | 其余 | <1.0% |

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

## 📜 许可证

MIT License - 欢迎用于教育和研究用途！
---



## ⚠️ Copyright Notice

© 2026 Jeffrey Zhou. All rights reserved.

This repository and its contents are protected by copyright law.  
No part of this project may be copied, reproduced, modified, or distributed without prior written permission from the author.

Commercial use is strictly prohibited.


*Built with ❤️ for music education*
