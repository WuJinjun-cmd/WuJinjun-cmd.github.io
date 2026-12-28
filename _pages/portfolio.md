---
permalink: /portfolio/
title: "Portfolio"
author_profile: true
---

<style>
  .page__content ul li {
    margin-bottom: 0;
  }
</style>

The full index behind the homepage: repositories, one-line summaries, and the topics I have worked through.

## Projects

### [EdgeHealth-ML](https://github.com/WuJinjun-cmd/EdgeHealth-ML)
On-device multimodal human activity recognition — dual-branch Vision+IMU fusion (MobileNetV3-Small + 1D-CNN), INT8 quantization + ONNX deployment, **87.6%** test accuracy on UCI HAR.

### [Stellar Classification — Kaggle S6E6](/files/Stellar-Classification.ipynb)
Galaxy / star / quasar classification — from classical baselines (decision stump, KNN, K-means, gradient-boosted trees) to deep models (MLP / RNN / LSTM / Transformer / GAN) + weighted ensemble, **96.3% balanced accuracy**.

### [Predicting Credit Card Fraud — Kaggle S6E11](/files/Credit-Card-Fraud-S6E11.ipynb)
Credit card fraud detection (ROC-AUC) — from decision stump and logistic regression (from scratch) to shallow gradient-boosted trees (LightGBM / XGBoost / CatBoost) and an MLP (PyTorch), combined by rank-based weighted ensemble, **~0.951 OOF AUC**.

### [Employee Attrition — Kaggle S6E12](/files/S6E12-Attrition.ipynb)
Employee attrition prediction (ROC-AUC) — single-feature rule → hand-written logistic regression → engineered interactions → shallow GBDTs → MLP → rank blend, **0.8364 OOF AUC**.

### [Future Prediction System](https://github.com/WuJinjun-cmd/Future-prediction-system)
A fortune-telling toy · [Live demo](https://wujinjun-cmd.github.io/Future-prediction-system/)

### Myshell — Simplified Linux Shell
A C/POSIX shell with fork-exec engine, I/O redirection, and multi-stage pipelines.

### [Agent Breaker](https://play.lakera.ai/) — Lakera
GenAI security competition — prompt injection attacks to hack real-world AI agents, **1787 points · top 200 (top 2%)**.

### [Skill Writer Skill](https://github.com/WuJinjun-cmd/skill-writer-skill)
A Claude Code skill to help write other skills — meta-tooling for skill authoring workflows.

## Learning Log

<details markdown="1">
<summary><strong>Machine Learning</strong></summary>

- Perceptron and multilayer perceptron (MLP)
- Backpropagation
- Convolutional neural networks (CNN)
- Recurrent neural networks (RNN) and LSTM
- Transformer and attention
- Naive Bayes
- k-nearest neighbors
- k-means clustering
- Linear and logistic regression
- Support vector machines (SVM)
- Decision trees, random forests, gradient boosting
- Principal component analysis (PCA)
- Cross-validation and regularization
- Generative models (VAE, GAN)
- PAC learning and VC dimension
- Generalization bounds
- Convex optimization
- Concentration inequalities

</details>

<details markdown="1">
<summary><strong>Data Structures and Algorithms</strong></summary>

- Arrays and linked lists
- Stacks and queues
- Hash tables
- Binary trees and binary search trees
- Heaps and priority queues
- Sorting: bubble, insertion, selection, merge, quick
- Balanced trees: AVL, red-black
- B-trees and B+ trees
- Union-Find (disjoint sets)
- Segment tree and Fenwick tree (binary indexed tree)
- Skip list
- Bloom filter
- Graph representation: adjacency list, adjacency matrix
- Traversal: BFS, DFS, topological sort
- Shortest paths: Dijkstra, Bellman-Ford, Floyd-Warshall
- Minimum spanning trees: Prim, Kruskal
- Strongly connected components: Kosaraju, Tarjan
- Network flow and min-cut
- Bipartite matching
- Complexity analysis: big-O, master theorem, amortized analysis
- Divide and conquer
- Greedy algorithms
- Dynamic programming
- Backtracking and search
- NP-completeness and reductions
- String algorithms: KMP, Trie, suffix array
- Randomized algorithms
- Approximation algorithms

</details>

<details markdown="1">
<summary><strong>Analysis</strong></summary>

- Real numbers and completeness
- Sequences and limits
- Series and convergence tests
- Topology: open, closed, compact, connected sets
- Continuous functions and uniform continuity
- Differentiation and the mean value theorem
- Riemann integration and the fundamental theorem of calculus
- Sequences of functions and uniform convergence
- Measure theory
- Measure-theoretic probability
- Functional analysis

</details>

## Elsewhere

- Claude Code skills: [schedule-skill](https://github.com/WuJinjun-cmd/schedule-skill), [skill-writer-skill](https://github.com/WuJinjun-cmd/skill-writer-skill), [emotion-value-skill](https://github.com/WuJinjun-cmd/emotion-value-skill)
- Reference forks: [vit-pytorch](https://github.com/WuJinjun-cmd/vit-pytorch), [Pytorch-VAE-tutorial](https://github.com/WuJinjun-cmd/Pytorch-VAE-tutorial)
