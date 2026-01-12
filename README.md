# 红外小目标检测实验结果

## 📊 实验概览

本仓库包含了在 NUDT-SIRST 数据集上训练的两个经典红外小目标检测模型的完整实验结果。

### 硬件环境
- **GPU**: NVIDIA RTX 5090 (32GB VRAM)
- **CPU**: Intel Xeon Platinum 8470Q (25 vCPU)
- **RAM**: 90GB
- **框架**: PyTorch 2.9.1 + CUDA 12.8

---

## 🎯 模型性能对比

| Model | Best mIoU | Best Epoch | Final mIoU | Training Time | Params |
|-------|-----------|------------|------------|---------------|--------|
| **DNANet** | **86.27%** | 1172 | 84.63% | ~3.5 hours | - |
| **ACM** | **67.48%** | 34 | 66.20% | ~3.5 hours | - |

---

## 📁 目录结构

```
experiment_results/
├── DNANet/
│   ├── training_curves.png      # 训练曲线图
│   ├── best_model.pth.tar       # 最佳模型权重
│   ├── training.log             # 完整训练日志
│   └── metrics.txt              # 性能指标摘要
├── ACM/
│   ├── training_curves.png      # 训练曲线图
│   ├── best_model.pth           # 最佳模型权重
│   ├── training.log             # 完整训练日志
│   ├── metrics.txt              # 性能指标摘要
│   └── VISUALIZATION_README.md  # 可视化说明文档
├── visualizations/
│   ├── DNANet/                  # DNANet 可视化结果（原图-GT-预测对比）
│   └── ACM/                     # ACM 可视化结果（50张样本）
├── TRAINING_COMPARISON.md       # 详细对比分析
└── README.md                    # 本文件

```

---

## 🔍 关键发现

### 1. DNANet 表现优异
- 在 NUDT-SIRST 数据集上达到 **86.27% mIoU**
- 接近该数据集的 SOTA 水平
- 训练稳定，收敛良好

### 2. ACM 快速收敛但性能受限
- 仅需 **34 个 Epoch** 就达到最佳性能
- 之后出现明显过拟合
- 最终性能比 DNANet 低约 **19%**

### 3. 训练策略建议
- **DNANet**: 建议训练 1200-1500 轮
- **ACM**: 建议使用 Early Stopping，在 50-100 轮停止即可

---

## 📈 可视化结果

### DNANet 训练曲线
![DNANet Training Curves](DNANet/training_curves.png)

### ACM 训练曲线
![ACM Training Curves](ACM/training_curves.png)

---

## 🚀 如何使用

### 加载训练好的模型

```python
import torch

# DNANet
checkpoint = torch.load('DNANet/best_model.pth.tar', weights_only=False)
model.load_state_dict(checkpoint['state_dict'])

# ACM
model.load_state_dict(torch.load('ACM/best_model.pth', weights_only=False))
```

---

## 📝 引用

如果使用了这些实验结果，请引用原论文：

**DNANet**:
```
@article{li2022dnanet,
  title={Dense nested attention network for infrared small target detection},
  author={Li, Boyang and Xiao, Chao and Wang, Longguang and Wang, Yingqian and Lin, Zaiping and Li, Miao and An, Wei and Guo, Yulan},
  journal={IEEE Transactions on Image Processing},
  year={2023}
}
```

**ACM**:
```
@inproceedings{dai2021asymmetric,
  title={Asymmetric contextual modulation for infrared small target detection},
  author={Dai, Yimian and Wu, Yiquan and Zhou, Fei and Barnard, Kobus},
  booktitle={WACV},
  year={2021}
}
```

---

## 📧 联系方式

如有问题，请通过 GitHub Issues 联系。

**实验日期**: 2026-01-12
**数据集**: NUDT-SIRST
