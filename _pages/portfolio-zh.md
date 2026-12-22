---
permalink: /zh/portfolio/
title: "作品集"
author_profile: true
---

<style>
  .page__content ul li {
    margin-bottom: 0;
  }
</style>

一个朴素的计算机科学大二学生的公开学习日志。我目前的研究和学习兴趣为概率、图论与机器学习理论。

## 项目

### [EdgeHealth-ML](https://github.com/WuJinjun-cmd/EdgeHealth-ML)
端侧多模态人体活动识别 —— 双分支视觉+IMU 融合（MobileNetV3-Small + 1D-CNN），INT8 量化 + ONNX 部署，UCI HAR 测试准确率 **87.6%**。

### [Stellar Classification — Kaggle S6E6](/files/Stellar-Classification.ipynb)
星系 / 恒星 / 类星体分类 —— 从经典基线（决策桩、KNN、K-means、梯度提升树）到深度模型（MLP / RNN / LSTM / Transformer / GAN）+ 加权集成，**96.3% 平衡准确率**。

### [Predicting Credit Card Fraud — Kaggle S6E11](/files/Credit-Card-Fraud-S6E11.ipynb)
信用卡欺诈检测（ROC-AUC）—— 从决策桩、手写逻辑回归到浅层梯度提升树（LightGBM / XGBoost / CatBoost）和 MLP（PyTorch），再用秩加权集成，**~0.951 OOF AUC**。

### [Future Prediction System](https://github.com/WuJinjun-cmd/Future-prediction-system)
一个算命小玩具 · [在线演示](https://wujinjun-cmd.github.io/Future-prediction-system/)

### Myshell — 简化版 Linux Shell
一个 C/POSIX shell，实现 fork-exec 执行、I/O 重定向与多阶段管道。

### [Agent Breaker](https://play.lakera.ai/) — Lakera
GenAI 安全竞赛 —— 通过 prompt injection 攻击黑掉真实世界的 AI 智能体，**1787 分 · 前 200（前 2%）**。

### Skill Writer Skill
一个用于编写其他 Claude Code 技能的元工具。

## 学习日志

<details markdown="1">
<summary><strong>机器学习</strong></summary>

- 感知机与多层感知机（MLP）
- 反向传播
- 卷积神经网络（CNN）
- 循环神经网络（RNN）与 LSTM
- Transformer 与注意力机制
- 朴素贝叶斯
- k-近邻
- k-means 聚类
- 线性回归与逻辑回归
- 支持向量机（SVM）
- 决策树、随机森林、梯度提升
- 主成分分析（PCA）
- 交叉验证与正则化
- 生成模型（VAE、GAN）
- PAC 学习与 VC 维
- 泛化界
- 凸优化
- 集中不等式

</details>

<details markdown="1">
<summary><strong>数据结构与算法</strong></summary>

- 数组与链表
- 栈与队列
- 哈希表
- 二叉树与二叉搜索树
- 堆与优先队列
- 排序：冒泡、插入、选择、归并、快速
- 平衡树：AVL、红黑树
- B 树与 B+ 树
- 并查集
- 线段树与树状数组
- 跳表
- 布隆过滤器
- 图的表示：邻接表、邻接矩阵
- 遍历：BFS、DFS、拓扑排序
- 最短路：Dijkstra、Bellman-Ford、Floyd-Warshall
- 最小生成树：Prim、Kruskal
- 强连通分量：Kosaraju、Tarjan
- 网络流与最小割
- 二分图匹配
- 复杂度分析：大 O、主定理、摊还分析
- 分治
- 贪心算法
- 动态规划
- 回溯与搜索
- NP 完全性与归约
- 字符串算法：KMP、Trie、后缀数组
- 随机化算法
- 近似算法

</details>

<details markdown="1">
<summary><strong>分析</strong></summary>

- 实数与完备性
- 序列与极限
- 级数与收敛判别
- 拓扑基础：开集、闭集、紧集、连通集
- 连续函数与一致连续
- 微分与中值定理
- 黎曼积分与微积分基本定理
- 函数序列与一致收敛
- 测度论
- 测度意义下的概率论
- 泛函分析

</details>

## 技能

- **编程语言:** Python, C++, C
- **机器学习 / 深度学习框架:** Scikit-Learn, Keras, PyTorch
- **数据处理与可视化:** NumPy, Pandas, Matplotlib
- **操作系统:** Linux
- **排版:** LaTeX
- **语言:** 普通话（母语），英语（IELTS 7.0）

## 荣誉与奖项

- **工程学院 院长荣誉名单（Dean's List）**，HKUST — 2025-26 秋季、2025-26 春季
- **本科生继续学习奖学金计划**（HKD 40,000，2026）

## 笔记

自编 LaTeX 课程笔记 —— 见 [课程](/zh/courses/) 页面。

## 个人

<div style="font-style:italic; display:flex; flex-wrap:wrap; column-gap:3em; row-gap:1.5em; align-items:flex-start;">
  <div>我的少年心气<br>已经腐烂在过去，<br>而如今的我<br>只是一具平庸的躯壳。</div>
  <div>我试图探寻人活着的意义，<br>但唯独感受到<br>连续的不幸<br>与离散的幸福<br>交织着贯穿，<br>皆是我的煎熬。</div>
</div>
<div style="text-align:right; font-style:italic; margin-top:0.3em;">——2026.11.27</div>

- Claude Code 技能：[schedule-skill](https://github.com/WuJinjun-cmd/schedule-skill)、[skill-writer-skill](https://github.com/WuJinjun-cmd/skill-writer-skill)、[emotion-value-skill](https://github.com/WuJinjun-cmd/emotion-value-skill)
- 参考 fork：[vit-pytorch](https://github.com/WuJinjun-cmd/vit-pytorch)、[Pytorch-VAE-tutorial](https://github.com/WuJinjun-cmd/Pytorch-VAE-tutorial)
