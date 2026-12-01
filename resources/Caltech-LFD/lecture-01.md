# Lecture 1: The Learning Problem

**Source:** Learning From Data, Yaser S. Abu-Mostafa, California Institute of Technology.  
**Date:** Tuesday, April 3, 2012.

This Markdown preserves the original slide content. Explanatory and guiding sentences are added in alternating English and Chinese.

---

## Outline of the Course

This course covers the fundamental theory and practice of machine learning from data.  
本课程涵盖从数据中进行机器学习的基本理论与实践。

1. The Learning Problem (April 3)  
2. Is Learning Feasible? (April 5)  
3. The Linear Model I (April 10)  
4. Error and Noise (April 12)  
5. Training versus Testing (April 17)  
6. Theory of Generalization (April 19)  
7. The VC Dimension (April 24)  
8. Bias-Variance Tradeoff (April 26)  
9. The Linear Model II (May 1)  
10. Neural Networks (May 3)  
11. Overfitting (May 8)  
12. Regularization (May 10)  
13. Validation (May 15)  
14. Support Vector Machines (May 17)  
15. Kernel Methods (May 22)  
16. Radial Basis Functions (May 24)  
17. Three Learning Principles (May 29)  
18. Epilogue (May 31)

- theory; mathematical  
- technique; practical  
- analysis; conceptual

---

## Title Slide

**Learning From Data**  
Yaser S. Abu-Mostafa  
California Institute of Technology

**Lecture 1: The Learning Problem**

Sponsored by Caltech's Provost Office, E&AS Division, and IST · Tuesday, April 3, 2012.

This lecture introduces the core learning problem and its components.  
本讲介绍核心学习问题及其组成部分。

---

## The learning problem - Outline

- Example of machine learning  
- Components of Learning  
- A simple model  
- Types of learning  
- Puzzle

We begin by motivating the problem with a real example.  
我们首先用一个真实例子来引出问题。

---

## Example: Predicting how a viewer will rate a movie

10% improvement = 1 million dollar prize

The essence of machine learning:

- A pattern exists.  
- We cannot pin it down mathematically.  
- We have data on it.

Machine learning is useful precisely when a pattern exists but cannot be written as a closed-form mathematical formula, yet data about the pattern is available.  
机器学习正好适用于存在模式但无法用封闭数学公式表达，同时拥有相关数据的情况。

---

## Movie rating - a solution

Viewer factors (likes comedy?, likes action?, prefers blockbusters?, likes Tom Cruise?) are matched against movie factors (comedy content, action content, blockbuster?, Tom Cruise in it?).  
观众因素（喜欢喜剧？喜欢动作？偏好大片？喜欢汤姆·克鲁斯？）与电影因素（喜剧内容、动作内容、是否大片？是否有汤姆·克鲁斯？）进行匹配。

Contributions from each matched factor are added to produce the predicted rating.  
每个匹配因素的贡献被加总以产生预测评分。

This illustrates a factorized latent model approach common in recommender systems.  
这展示了推荐系统中常见的因子化潜在模型方法。

---

## The learning approach

Viewer feature vector and movie feature vector are combined through learning to predict the rating.  
观众特征向量与电影特征向量通过学习结合以预测评分。

Learning discovers the appropriate matching weights from historical ratings.  
学习从历史评分中发现合适的匹配权重。

---

## Components of learning

**Metaphor: Credit approval**

Applicant information example:

| Attribute              | Value     |
|------------------------|-----------|
| age                    | 23 years  |
| gender                 | male      |
| annual salary          | $30,000   |
| years in residence     | 1 year    |
| years in job           | 1 year    |
| current debt           | $15,000   |
| ...                    | ...       |

Approve credit?

We formalize the credit decision as a learning problem.  
我们将信贷决策形式化为一个学习问题。

---

## Components of learning (Formalization)

- **Input:** $\mathbf{x}$ (customer application)  
- **Output:** $y$ (good/bad customer?)  
- **Target function:** $f: \mathcal{X} \to \mathcal{Y}$ (ideal credit approval formula)  
- **Data:** $(\mathbf{x}_1, y_1), (\mathbf{x}_2, y_2), \dots, (\mathbf{x}_N, y_N)$ (historical records)  
- **Hypothesis:** $g: \mathcal{X} \to \mathcal{Y}$ (formula to be used)

The target function $f$ is unknown; we only observe samples generated from it.  
目标函数 $f$ 是未知的；我们只观察到由其生成的样本。

---

## The learning diagram

```
UNKNOWN TARGET FUNCTION
f: X → Y
(ideal credit approval function)
         |
         v
TRAINING EXAMPLES
(x1,y1), ..., (xN,yN)
(historical records of credit customers)
         |
         +----> LEARNING ALGORITHM A ----> FINAL HYPOTHESIS g ≈ f
         |
HYPOTHESIS SET H
(set of candidate formulas)
```

The learning algorithm selects a hypothesis $g$ from the hypothesis set $\mathcal{H}$ that approximates the unknown target $f$.  
学习算法从假设集 $\mathcal{H}$ 中选择一个假设 $g$，以近似未知目标 $f$。

---

## Solution components

The 2 solution components of the learning problem:

- The Hypothesis Set $\mathcal{H} = \{h\}$, $g \in \mathcal{H}$  
- The Learning Algorithm $\mathcal{A}$

Together, they are referred to as the **learning model**.  
二者合称为**学习模型**。

---

## A simple hypothesis set - the 'perceptron'

For input $\mathbf{x} = (x_1, \dots, x_d)$ 'attributes of a customer'

Approve credit if $\sum_{i=1}^{d} w_i x_i >$ threshold,  
Deny credit if $\sum_{i=1}^{d} w_i x_i <$ threshold.

This linear formula $h \in \mathcal{H}$ can be written as

$$h(\mathbf{x}) = \operatorname{sign}\left( \left( \sum_{i=1}^{d} w_i x_i \right) - \text{threshold} \right)$$

The perceptron is a linear classifier defined by a weight vector and a threshold.  
感知机是由权重向量和阈值定义的线性分类器。

---

## Perceptron in vector form

$$h(\mathbf{x}) = \operatorname{sign}\left( \left( \sum_{i=1}^{d} w_i x_i \right) + w_0 \right)$$

Introduce an artificial coordinate $x_0 = 1$:

$$h(\mathbf{x}) = \operatorname{sign}\left( \sum_{i=0}^{d} w_i x_i \right)$$

In vector form, the perceptron implements

$$h(\mathbf{x}) = \operatorname{sign}(\mathbf{w}^{\top} \mathbf{x})$$

When the data are linearly separable, a hyperplane exists that correctly classifies all points.  
当数据线性可分时，存在一个超平面能正确分类所有点。

---

## A simple learning algorithm - PLA

The perceptron implements $h(\mathbf{x}) = \operatorname{sign}(\mathbf{w}^{\top} \mathbf{x})$.

Given the training set $(\mathbf{x}_1, y_1), \dots, (\mathbf{x}_N, y_N)$,

pick a misclassified point: $\operatorname{sign}(\mathbf{w}^{\top} \mathbf{x}_n) \neq y_n$

and update the weight vector:

$$\mathbf{w} \leftarrow \mathbf{w} + y_n \mathbf{x}_n$$

The Perceptron Learning Algorithm (PLA) iteratively corrects misclassified examples.  
感知机学习算法（PLA）通过迭代纠正错误分类的样本。

---

## Iterations of PLA

- One iteration of the PLA: $\mathbf{w} \leftarrow \mathbf{w} + y \mathbf{x}$ where $(\mathbf{x}, y)$ is a misclassified training point.  
- At iteration $t = 1, 2, 3, \dots$, pick a misclassified point from the training set and run a PLA iteration on it.  
- That's it!

If the data are linearly separable, PLA is guaranteed to converge to a separating hyperplane.  
如果数据线性可分，PLA保证收敛到一个分离超平面。

---

## Types of learning

Basic premise of learning: “using a set of observations to uncover an underlying process”

broad premise $\implies$ many variations

- Supervised Learning  
- Unsupervised Learning  
- Reinforcement Learning

Different supervision signals lead to different learning paradigms.  
不同的监督信号导致不同的学习范式。

---

## Supervised learning

Example from vending machines – coin recognition.

Points in (Size, Mass) space are labeled by denomination (1, 5, 10, 25). Linear decision boundaries can separate the classes.  
在（尺寸，质量）空间中的点按面额标注。线性决策边界可以分离这些类别。

---

## Unsupervised learning

Instead of (input, correct output), we get (input, ?).

Only the feature vectors are observed; the algorithm must discover structure (clusters, density, etc.).  
只观察到特征向量；算法必须发现结构（聚类、密度等）。

---

## Reinforcement learning

Instead of (input, correct output), we get (input, some output, grade for this output).

The world champion (in backgammon) was a neural network!  
世界冠军（西洋双陆棋）是一个神经网络！

The agent receives a scalar reward/grade and must improve its policy.  
智能体接收标量奖励/评分，并必须改进其策略。

---

## A Learning puzzle

Several 3×3 binary patterns are labeled $f = -1$ or $f = +1$.  
A new pattern is given and we must predict $f = ?$.

This illustrates that without assumptions on the hypothesis set, generalization is impossible; many functions can fit the observed labels.  
这说明如果没有对假设集的假设，泛化是不可能的；许多函数都能拟合观察到的标签。

---

*End of Lecture 1. Next: Is Learning Feasible?*
