# Project 1: OpenCLIP 图像编码器 NumPy 复现

本项目使用纯 NumPy 从零实现了一个图像编码器（基于 OpenCLIP ViT-B/32 架构的图像塔）。项目不依赖 PyTorch 等深度学习框架，通过手写前向计算，将输入图像转换为 512 维的特征向量。代码严格对齐官方 FP32 参考值，所有阶段的数值校验均通过（PASS）。

## 📂 目录结构说明
- image_encoder.py：核心实现文件，包含补全的 6 个 TODO（切块、多头拆分、注意力、残差块、嵌入、投影）。
- 实验报告
## 💻 环境准备
- Python 3.9 或更高版本
- 依赖包：`numpy`, `Pillow`
请在命令行中运行以下命令安装依赖：
```bash
pip install numpy Pillow