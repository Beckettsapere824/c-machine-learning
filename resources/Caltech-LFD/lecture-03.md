# Lecture 3: Linear Models I

**Source:** Learning From Data, Yaser S. Abu-Mostafa, Caltech.  
**Date:** Tuesday, April 10, 2012.

Bilingual guiding sentences added; original content preserved.

---

## Review of Lecture 2

Is Learning feasible? Yes, in a probabilistic sense.

$$\mathbb{P}\big[ |E_{\rm in}(h) - E_{\rm out}(h)| > \epsilon \big] \le 2e^{-2\epsilon^2 N}$$

When $g$ is chosen from $M$ hypotheses an extra $M$ factor appears via the union bound.  
当从 $M$ 个假设中选择 $g$ 时，通过并集界出现额外的 $M$ 因子。

---

## Outline

- Input representation
- Linear Classification
- Linear Regression
- Nonlinear Transformation

---

## A real data set

Handwritten digits (examples of 0–9). Raw images are high-dimensional pixel vectors.  
手写数字示例。原始图像是高维像素向量。

---

## Input representation

‘Raw’ input $\mathbf{x} = (x_0, x_1, \dots, x_{256})$ (pixel intensities).  
Linear model then needs $(w_0, w_1, \dots, w_{256})$.

**Features:** Extract useful information, e.g., intensity and symmetry  
$\mathbf{x} = (x_0, x_1, x_2)$ → linear model only needs three weights.

Feature engineering reduces dimensionality while preserving discriminative power.  
特征工程在保留判别能力的同时降低维度。

---

## Linear Classification

Hypothesis: $h(\mathbf{x}) = \operatorname{sign}(\mathbf{w}^{\top} \mathbf{x})$.

The decision boundary is a hyperplane. PLA can be used when data are linearly separable.  
决策边界是超平面。当数据线性可分时可用 PLA。

---

## Linear Regression

Hypothesis: $h(\mathbf{x}) = \mathbf{w}^{\top} \mathbf{x}$.

Closed-form solution (one-step learning):

$$\mathbf{w} = (\mathbf{X}^{\top}\mathbf{X})^{-1}\mathbf{X}^{\top}\mathbf{y}$$

where $\mathbf{X}$ is the data matrix with rows $\mathbf{x}_n^{\top}$.  
这是最小二乘的解析解。

---

## Nonlinear Transformation

Map $\mathbf{x} \xrightarrow{\Phi} \mathbf{z} = \Phi(\mathbf{x})$.  
Then apply a linear model in $\mathbf{z}$-space: $h(\mathbf{x}) = \operatorname{sign}(\tilde{\mathbf{w}}^{\top} \Phi(\mathbf{x}))$.

Example: $\Phi(x_1,x_2) = (x_1^2, x_2^2)$ can separate circular boundaries.  
非线性变换使线性模型能够表达更复杂的决策边界。

---

*End of Lecture 3. Next: Error and Noise.*
