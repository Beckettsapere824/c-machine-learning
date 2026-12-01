# Lecture 2: Is Learning Feasible?

**Source:** Learning From Data, Yaser S. Abu-Mostafa, California Institute of Technology.  
**Date:** Thursday, April 5, 2012.

Content preserved from slides. Bilingual (English / Chinese) explanatory sentences added.

---

## Review of Lecture 1

Learning is used when:
- A pattern exists
- We cannot pin it down mathematically
- We have data on it

Focus on supervised learning:
- Unknown target function $y = f(\mathbf{x})$
- Data set $(\mathbf{x}_1, y_1), \dots, (\mathbf{x}_N, y_N)$
- Learning algorithm picks $g \approx f$ from a hypothesis set $\mathcal{H}$

Learning an unknown function seems impossible because the function can take any value outside the observed data.  
学习一个未知函数似乎不可能，因为函数在观测数据之外可以取任意值。

So what now? Probability will come to the rescue.  
那么现在怎么办？概率将前来救援。

---

## Feasibility of learning - Outline

- Probability to the rescue
- Connection to learning
- Connection to real learning
- A dilemma and a solution

---

## A related experiment (bin of marbles)

Consider a bin with red and green marbles:

$$\mathbb{P}[\text{picking a red marble}] = \mu$$
$$\mathbb{P}[\text{picking a green marble}] = 1 - \mu$$

$\mu$ is unknown. We pick $N$ marbles independently. The fraction of red marbles in the sample is $\nu$.

$\mu$ = probability of red marbles in the bin.  
$\nu$ = fraction of red marbles in the sample.

---

## Does $\nu$ say anything about $\mu$?

**No!** It is possible that the sample is mostly green while the bin is mostly red.  
**是的！** 样本频率 $\nu$ 很可能接近箱频率 $\mu$。

The distinction is between what is *possible* and what is *probable*.  
区别在于什么是*可能的*与什么是*可能发生的*（概率意义上）。

---

## What does $\nu$ say about $\mu$?

In a large sample (large $N$), $\nu$ is probably close to $\mu$ (within $\epsilon$).

Formally (Hoeffding's Inequality):

$$\mathbb{P}[|\nu - \mu| > \epsilon] \le 2 e^{-2 \epsilon^2 N}$$

The statement "$\mu = \nu$" is PAC (Probably Approximately Correct).  
“$\mu = \nu$” 这一陈述是 PAC（Probably Approximately Correct）的。

Properties:
- Valid for all $N$ and $\epsilon$
- Bound does not depend on $\mu$
- Tradeoff among $N$, $\epsilon$, and the probability bound

---

## Connection to learning

**Bin:** The unknown is a number $\mu$.  
**Learning:** The unknown is a function $f: \mathcal{X} \to \mathcal{Y}$.

Each marble is a point $\mathbf{x} \in \mathcal{X}$.
- Green: hypothesis got it right, $h(\mathbf{x}) = f(\mathbf{x})$
- Red: hypothesis got it wrong, $h(\mathbf{x}) \neq f(\mathbf{x})$

Thus $\mu$ becomes the probability that $h$ errs on a random $\mathbf{x}$, and $\nu$ is the in-sample error rate.  
因此 $\mu$ 变成 $h$ 在随机 $\mathbf{x}$ 上出错的概率，$\nu$ 是样本内错误率。

---

## Notation for learning

Both $\mu$ and $\nu$ depend on the chosen hypothesis $h$:

- $\nu$ is **in-sample** error, denoted $E_{\text{in}}(h)$
- $\mu$ is **out-of-sample** error, denoted $E_{\text{out}}(h)$

Hoeffding becomes:

$$\mathbb{P}\big[ |E_{\text{in}}(h) - E_{\text{out}}(h)| > \epsilon \big] \le 2 e^{-2 \epsilon^2 N}$$

---

## Multiple hypotheses

When we choose among $M$ hypotheses $h_1, \dots, h_M$, a union bound introduces an $M$ factor:

$$\mathbb{P}\big[ |E_{\text{in}}(g) - E_{\text{out}}(g)| > \epsilon \big] \le 2 M e^{-2 \epsilon^2 N}$$

where $g$ is the hypothesis selected by the learning algorithm.

This is the price of selection: more hypotheses make the guarantee weaker.  
这是选择的代价：假设越多，保证越弱。

---

## Summary

Learning is feasible in a probabilistic sense. With high probability the in-sample error of a fixed hypothesis is close to its out-of-sample error. When the hypothesis is chosen from a finite set, an extra $M$ factor appears.  
学习在概率意义上是可行的。固定假设的样本内误差以高概率接近其样本外误差。当从有限集中选择假设时，会出现额外的 $M$ 因子。

*End of Lecture 2. Next: Linear Models I.*
