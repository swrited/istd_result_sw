# DNANet vs ACM Training Results Comparison

## 📊 Performance Summary

| Model | Best mIoU | Best Epoch | Final mIoU | Training Epochs | Convergence Speed |
|-------|-----------|------------|------------|-----------------|-------------------|
| **DNANet** | **0.8627** | 1172 | 0.8463 | 1500 | Slow & Steady |
| **ACM** | **0.6748** | 34 | 0.6639 | 1500 | Very Fast |

---

## 🔍 Key Findings

### 1. **Performance Gap**
- DNANet 显著优于 ACM：**86.27% vs 67.48%** (差距 ~19%)
- DNANet 在 NUDT-SIRST 数据集上接近 SOTA 水平
- ACM 的性能相对较低，可能原因：
  - 轻量级架构设计（参数量较少）
  - 注意力机制可能不如 DNANet 的 Dense Nested Attention 强大
  - 可能需要调整超参数（学习率、Batch Size 等）

### 2. **收敛速度**
- **ACM 极快收敛**：仅需 34 轮就达到最佳性能
  - 优点：训练时间短，资源消耗少
  - 缺点：可能陷入局部最优，未充分探索参数空间
  
- **DNANet 缓慢收敛**：需要 1172 轮才达到最佳
  - 优点：充分优化，性能更高
  - 缺点：训练时间长（约 3 小时）

### 3. **过拟合分析**
- **ACM**：
  - Epoch 34 之后，IoU 从 0.6748 下降到 0.6639
  - 明显的过拟合现象（训练 Loss 继续下降，但验证 IoU 下降）
  - **建议**：应该在 Epoch 50-100 左右就停止训练（Early Stopping）
  
- **DNANet**：
  - Epoch 1172 之后，mIoU 从 0.8627 轻微下降到 0.8463
  - 轻微过拟合，但幅度较小
  - 模型鲁棒性更好

---

## 💡 改进建议

### 对于 ACM：
1. **Early Stopping**：设置当验证 IoU 连续 20 轮不提升时自动停止
2. **学习率调整**：尝试更小的学习率（如 0.0005）以获得更精细的优化
3. **数据增强**：增加更多的数据增强策略
4. **架构改进**：
   - 增加模型深度（更多层）
   - 使用更强的 Backbone（如 ResNet-34 而非 ResNet-18）
   - 调整 ACM 模块的 reduction ratio

### 对于 DNANet：
1. **已经很好**：当前配置接近最优
2. **可选优化**：
   - 尝试 Cosine Annealing 学习率调度
   - 在 Epoch 1200 左右停止（避免轻微过拟合）

---

## 📈 论文写作建议

在你的论文中，可以这样呈现：

**Table: Quantitative Comparison on NUDT-SIRST Dataset**

| Method | mIoU (%) | Pd (%) | Fa (×10⁻⁶) | Params (M) | FLOPs (G) |
|--------|----------|--------|-------------|------------|-----------|
| ACM    | 67.48    | -      | -           | ~         | ~         |
| DNANet | **86.27** | -      | -           | ~         | ~         |
| Ours (Mamba-based) | ? | ? | ? | ? | ? |

**关键论述点**：
1. DNANet 作为当前 SOTA，在 NUDT-SIRST 上达到了 86.27% 的 mIoU
2. ACM 虽然收敛快，但最终性能受限于其轻量级设计
3. 你的 Mamba 方法需要在性能上**超过 86.27%** 才能证明其有效性
4. 或者在**速度/显存**上有显著优势（如推理速度快 2x，显存占用少 50%）

---

## 🎯 下一步行动

1. ✅ **已完成**：DNANet 和 ACM 的 Baseline 建立
2. 📊 **建议**：为 ACM 也生成训练曲线图（使用相同的脚本）
3. 🔬 **核心任务**：开始 Mamba 方法的研究与实现
4. 📝 **文档**：整理实验数据，准备论文 Table 和 Figure

---

**总结**：你现在拥有了一个**强 Baseline (DNANet)** 和一个**弱 Baseline (ACM)**，这为你的 Mamba 工作提供了很好的对比参照系。接下来的目标是让 Mamba 方法至少达到 DNANet 的水平，或者在某些方面（速度/效率）有明显优势。
