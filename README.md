# 🧬 Multi-Objective Optimization with Genetic Algorithm (ZDT1)

## 1. 项目简介

本项目基于**多目标遗传算法（NSGA-II）**，求解经典多目标优化问题 **ZDT1**，并通过可视化分析算法的收敛性与解集分布情况。

该项目旨在模拟“多目标权衡优化”过程，展示遗传算法在复杂搜索空间中逼近 Pareto 最优解的能力。

---

## 2. 问题定义：ZDT1

ZDT1 是经典的双目标优化问题，其目标函数定义如下：

* 决策变量：
$$
  [
  x = (x_1, x_2, ..., x_n), \quad x_i \in [0,1]
  ]
$$

* 目标函数：
$$
  [
  f_1(x) = x_1
  ]

  [
  g(x) = 1 + 9 \cdot \frac{1}{n-1} \sum_{i=2}^{n} x_i
  ]

  [
  f_2(x) = g(x) \cdot \left(1 - \sqrt{\frac{f_1(x)}{g(x)}}\right)
  ]
$$
* Pareto 最优前沿：
$$
  当 ( g(x) = 1 ) 时：

  [
  f_2 = 1 - \sqrt{f_1}
  ]
$$
---

## 3. 方法：NSGA-II

本项目采用经典多目标遗传算法 **NSGA-II（Non-dominated Sorting Genetic Algorithm II）**：

核心机制包括：

* 非支配排序（Non-dominated Sorting）
* 拥挤度距离（Crowding Distance）
* 精英保留策略（Elitism）
* 交叉（Crossover）与变异（Mutation）

---

## 4. 实验设计

| 项目   | 设置     |
| ---- | ------ |
| 问题   | ZDT1   |
| 变量维度 | n = 30 |
| 种群大小 | 100    |
| 迭代代数 | 200    |
| 交叉概率 | 0.9    |
| 变异概率 | 1/n    |

---

## 5. 项目结构

```
.
├── main.py              # 主程序（运行算法）
├── zdt1.py              # 问题定义
├── nsga2.py             # NSGA-II 实现
├── plot.py              # 可视化模块
├── results/
│   ├── pareto.png       # 最终 Pareto 前沿
│   ├── convergence.png  # 收敛曲线
│   └── data.csv         # 解集数据
├── requirements.txt
└── README.md
```

---

## 6. 运行方式

### 1. 创建环境（推荐 uv）

```bash
uv venv
source .venv/bin/activate
```

### 2. 安装依赖

```bash
uv pip install -r requirements.txt
```

### 3. 运行实验

```bash
python main.py
```

---

## 7. 可视化结果

### 1. Pareto Front 对比

* 蓝色点：算法求得解
* 红色曲线：真实 Pareto 前沿

👉 用于验证：

* 收敛性（是否逼近真实曲线）
* 分布均匀性

---

### 2. 收敛曲线

展示：

* 每一代的最优解变化
* 或 Hypervolume / IGD 指标变化

👉 用于验证：

* 算法是否收敛
* 收敛速度

---

## 8. 实验分析（可写在报告中）

关键分析点：

1. **收敛性**

   * 解集是否逐步逼近真实 Pareto front

2. **多样性**

   * 解是否均匀分布

3. **局部最优问题**

   * 是否出现解集塌缩

4. **参数影响**

   * 种群大小 / 变异率对结果的影响

---

## 9. 核心结论

* NSGA-II 能有效逼近 ZDT1 的 Pareto 前沿
* 拥挤度距离保证了解的分布均匀性
* 变异操作对跳出局部区域具有关键作用
* 多目标优化本质是对多个冲突目标的权衡过程

---

## 10. TODO 列表

### ✅ 已完成（Done）

* [x] 理解多目标优化与 Pareto 最优概念
* [x] 选择测试问题 ZDT1
* [x] 实现 ZDT1 目标函数
* [x] 实现 NSGA-II 核心流程
* [x] 实现非支配排序（Fast Non-dominated Sorting）
* [x] 实现拥挤度距离计算
* [x] 实现交叉与变异操作
* [x] 完成主循环（进化迭代）
* [x] 生成 Pareto 前沿可视化
* [x] 绘制真实 Pareto front 进行对比
* [x] 输出实验数据（CSV）
* [x] 编写 README 与实验说明

---

### ⏳ 待优化（Optional）

* [ ] 引入 Hypervolume / IGD 指标
* [ ] 参数敏感性分析（population size / mutation rate）
* [ ] 对比其他算法（如 NSGA-III）
* [ ] 三目标扩展（DTLZ2）
* [ ] 使用 GPU 加速（可选）

---

## 11. 扩展方向

* 多目标优化 → 工程设计（成本 vs 性能）
* AI模型调参 → 准确率 vs 推理速度
* 自动驾驶 → 安全 vs 效率

---

## 12. 参考

* Deb, K. et al. NSGA-II (2002)
* Zitzler, Deb, Thiele. ZDT Benchmark
* pymoo documentation

---

# 📌 一句话总结

本项目通过 NSGA-II 成功求解 ZDT1，多目标优化本质上是一个在冲突目标之间寻找最优权衡解集的过程，而非单一最优解问题。

