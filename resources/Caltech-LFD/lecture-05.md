# Lecture 5: Training versus Testing

**Source:** Learning From Data, Yaser S. Abu-Mostafa, Caltech.  
**Date:** Tuesday, April 17, 2012.

---

## Review of Lecture 4

Error measures are user-specified. Noisy targets replace the deterministic $f$ by a distribution $P(y|\mathbf{x})$.  
误差度量由用户指定。噪声目标用分布 $P(y|\mathbf{x})$ 替代确定性 $f$。

---

## Outline

- From training to testing
- Illustrative examples
- Key notion: break point
- Puzzle

---

## The final exam (Hoeffding again)

**Testing** (single fixed hypothesis):

$$\mathbb{P}\big[ |E_{\rm in} - E_{\rm out}| > \epsilon \big] \le 2 e^{-2\epsilon^2 N}$$

**Training** (hypothesis chosen from a set of size $M$):

$$\mathbb{P}\big[ |E_{\rm in} - E_{\rm out}| > \epsilon \big] \le 2 M e^{-2\epsilon^2 N}$$

The $M$ factor arises from the union bound over the $M$ “bad events” $|E_{\rm in}(h_m)-E_{\rm out}(h_m)| > \epsilon$.  
$M$ 因子来自对 $M$ 个坏事件的并集界。

---

## Where did the $M$ come from?

Bad events $\mathcal{B}_m$: “$|E_{\rm in}(h_m) - E_{\rm out}(h_m)| > \epsilon$”.

Union bound:

$$\mathbb{P}[\mathcal{B}_1 \lor \mathcal{B}_2 \lor \dots \lor \mathcal{B}_M] \le \sum \mathbb{P}[\mathcal{B}_m] = M \cdot 2e^{-2\epsilon^2 N}$$

(ignoring overlaps, which only makes the bound looser).

---

## Key notion: break point

When the hypothesis set is infinite, $M$ is infinite and the bound becomes useless.  
The growth function and the Vapnik-Chervonenkis dimension later replace $M$ by a polynomial that still yields a useful generalization bound.  
当假设集无限时，$M$ 无限，界变得无用。后续的生长函数与 VC 维用多项式替代 $M$，仍能给出有用的泛化界。

A break point is the largest number of points that cannot be shattered by the hypothesis set.  
断点是假设集无法粉碎的最大点数。

---

## Puzzle

(Illustrative combinatorial questions about dichotomies that a hypothesis set can realize; leads into the theory of generalization.)

---

*End of Lecture 5. The subsequent lectures develop the full VC theory, bias-variance, and practical models.*
