# 红外小目标检测 - 下一步计划与论文推荐

## 🎯 下一步工作计划

### 第一阶段：深入理解 Mamba（1-2天）

#### 必读论文（按顺序）
1. **Mamba 原论文** ⭐⭐⭐⭐⭐
   - 标题: "Mamba: Linear-Time Sequence Modeling with Selective State Spaces"
   - 作者: Albert Gu, Tri Dao (2023)
   - 链接: https://arxiv.org/abs/2312.00752
   - **重点关注**: 
     - Selective SSM 机制
     - 为什么比 Transformer 快
     - 如何处理长序列

2. **Vision Mamba** ⭐⭐⭐⭐⭐
   - 标题: "Vision Mamba: Efficient Visual Representation Learning with Bidirectional State Space Model"
   - 作者: Lianghui Zhu et al. (2024)
   - 链接: https://arxiv.org/abs/2401.09417
   - **重点关注**:
     - 如何将 Mamba 应用到图像
     - 2D 扫描策略
     - 与 ViT 的对比

3. **VMamba** ⭐⭐⭐⭐
   - 标题: "VMamba: Visual State Space Model"
   - 作者: Yue Liu et al. (2024)
   - 链接: https://arxiv.org/abs/2401.10166
   - **重点关注**:
     - Cross-Scan Module (CSM)
     - 多方向扫描策略

---

### 第二阶段：Mamba 在检测任务中的应用（2-3天）

#### 推荐论文
4. **Mamba-UNet** ⭐⭐⭐⭐⭐ (最相关！)
   - 标题: "U-Mamba: Enhancing Long-range Dependency for Biomedical Image Segmentation"
   - 作者: Jun Ma et al. (2024)
   - 链接: https://arxiv.org/abs/2401.04722
   - **为什么重要**: 
     - 分割任务与小目标检测类似
     - U-Net 架构可以直接借鉴到红外检测
     - 有完整的代码实现

5. **Mamba-YOLO** (如果有的话)
   - 搜索关键词: "Mamba object detection" "Mamba YOLO"
   - 2024年可能有新工作

6. **LocalMamba** ⭐⭐⭐
   - 标题: "LocalMamba: Visual State Space Model with Windowed Selective Scan"
   - 作者: Tao Huang et al. (2024)
   - 链接: https://arxiv.org/abs/2403.09338
   - **重点**: 局部窗口机制，适合小目标

---

### 第三阶段：实验设计与实现（3-5天）

#### 行动计划
1. **选择基础架构**
   - 推荐: U-Mamba 或 VMamba
   - 原因: 代码开源，易于修改

2. **设计改进方案**
   - 将 DNANet 的 Decoder 替换为 Mamba blocks
   - 或者设计 Mamba + Attention 混合架构

3. **实验对比**
   - Baseline: DNANet (86.27% mIoU)
   - 目标: 超越 86.27% 或在速度上有优势

4. **撰写报告**
   - 整理实验结果
   - 准备 PPT

---

## 📚 组会分享论文推荐（2024-2025 最新）

### 选项 1: **Mamba 综述** ⭐⭐⭐⭐⭐ (强烈推荐)
- **标题**: "State Space Models for Event Cameras"
- **或者**: "A Survey on Visual Mamba"
- **优点**: 
  - 系统性强，适合组会
  - 能展示你对领域的全面理解
  - 引出你的工作方向

### 选项 2: **Vision Mamba (2024.01)** ⭐⭐⭐⭐⭐
- **标题**: "Vision Mamba: Efficient Visual Representation Learning with Bidirectional State Space Model"
- **亮点**:
  - 开创性工作（Mamba 在视觉领域的首次应用）
  - 性能超越 DeiT
  - 有完整实验和消融研究
- **适合人群**: 想深入讲技术细节的

### 选项 3: **Mamba-UNet (2024.01)** ⭐⭐⭐⭐⭐ (最推荐！)
- **标题**: "U-Mamba: Enhancing Long-range Dependency for Biomedical Image Segmentation"
- **为什么最适合**:
  - 与你的任务（小目标检测/分割）高度相关
  - 2024年1月的新工作
  - 有清晰的动机和实验设计
  - 可以直接引出你的工作："我们将 U-Mamba 的思想应用到红外小目标检测"

### 选项 4: **PlainMamba (2024.03)** ⭐⭐⭐⭐
- **标题**: "PlainMamba: Improving Non-Hierarchical Mamba in Visual Recognition"
- **亮点**: 
  - 简化的 Mamba 架构
  - 更容易理解和实现
  - 性能不错

### 选项 5: **EfficientVMamba (2024.05)** ⭐⭐⭐⭐
- **标题**: "EfficientVMamba: Atrous Selective Scan for Light Weight Visual Mamba"
- **亮点**:
  - 轻量化设计
  - 适合资源受限场景
  - 可以与你的 ACM (轻量级) 对比

---

## 🎤 组会分享建议结构

### 如果选择 **U-Mamba** (推荐)

#### 1. 背景介绍 (5分钟)
- Transformer 的局限性（计算复杂度 O(n²)）
- Mamba 的提出（线性复杂度 O(n)）
- 为什么需要 Mamba-UNet

#### 2. 方法讲解 (10分钟)
- Selective SSM 核心机制
- U-Mamba 架构设计
- 与传统 U-Net 的对比

#### 3. 实验结果 (5分钟)
- 在医学图像分割上的表现
- 消融实验
- 可视化结果

#### 4. 启发与展望 (5分钟)
- **引出你的工作**: "我们计划将 U-Mamba 应用到红外小目标检测"
- 展示你已经完成的 DNANet/ACM baseline
- 讨论可能的改进方向

---

## 📖 学习资源

### 代码仓库
1. **Mamba 官方实现**
   - https://github.com/state-spaces/mamba

2. **Vision Mamba**
   - https://github.com/hustvl/Vim

3. **U-Mamba**
   - https://github.com/bowang-lab/U-Mamba

4. **VMamba**
   - https://github.com/MzeroMiko/VMamba

### 视频讲解
- YouTube 搜索: "Mamba explained"
- B站搜索: "Mamba 论文精读"

---

## ⏰ 时间规划（接下来7天）

### Day 1-2: 论文阅读
- [ ] 精读 Mamba 原论文
- [ ] 精读 Vision Mamba
- [ ] 精读 U-Mamba
- [ ] 准备组会 PPT

### Day 3-4: 代码探索
- [ ] 安装 mamba-ssm 库
- [ ] 运行 Vision Mamba demo
- [ ] 理解代码结构

### Day 5-6: 实验设计
- [ ] 设计 Mamba-ISTD 架构
- [ ] 修改 U-Mamba 代码适配 NUDT-SIRST
- [ ] 开始训练

### Day 7: 总结汇报
- [ ] 整理实验结果
- [ ] 完成组会 PPT
- [ ] 准备答辩问题

---

## 🎯 你的优势

1. ✅ **已有完整的 Baseline**
   - DNANet: 86.27% mIoU
   - ACM: 67.48% IoU
   - 完整的训练/测试流程

2. ✅ **环境配置完善**
   - RTX 5090 + PyTorch 2.9.1
   - CUDA 12.8 支持最新模型

3. ✅ **数据集准备充分**
   - NUDT-SIRST (1328张)
   - 标准 50-50 划分

**你现在的任务就是站在巨人的肩膀上，把 Mamba 引入红外小目标检测！**

---

**我的建议**: 
- 组会分享选 **U-Mamba**（最新、最相关）
- 自己深入学习 **Vision Mamba + VMamba**（理解核心机制）
- 实验时参考 **U-Mamba 的代码**（快速上手）

加油！🚀
