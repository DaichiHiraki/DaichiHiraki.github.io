---
title: "A Note on Exact Pólya–Gamma Sampling for Arbitrary Shape Parameters"
date: 2026-12-23
permalink: /posts/2026/12/exact-polya-gamma-sampling/
excerpt: "Two density bounds for the Pólya–Gamma distribution and their use in exact rejection sampling."
tags:
  - Bayesian statistics
  - MCMC
  - Pólya–Gamma distribution
---

**Research note — December 23, 2026 (preliminary, not peer reviewed).**

Pólya–Gamma data augmentation frequently requires drawing from a Pólya–Gamma distribution with a noninteger shape parameter. This note gives short proofs of two useful density bounds and explains how they can be used to justify rejection sampling for arbitrary positive shape parameters. The proposal distributions themselves have been studied by Windle, Polson and Scott (2014, Section 4) and Linderman (2016, Section 8.5).

## 1. An inverse-gamma upper bound

Let $$X=4\omega$$, where $$\omega\sim PG(b,0)$$, $$b>0$$. Its Laplace transform is

$$
\mathbb E[e^{-sX}]=\cosh^{-b}(\sqrt{2s}).
$$

Equivalently,

$$
X\overset{d}{=}\sum_{j=0}^{\infty}G_j,
\qquad
G_j\overset{\mathrm{ind}}{\sim}
\operatorname{Gamma}(b,\lambda_j),
\qquad
\lambda_j=\frac{\pi^2(2j+1)^2}{8},
$$

where the gamma distribution is parameterized by shape and rate. Write $$f_b$$ for the density of $$X$$. Let $$g_b$$ be the density of an inverse-gamma distribution with shape $$1/2$$ and scale $$b^2/2$$:

$$
g_b(x)=\frac{b}{\sqrt{2\pi x^3}}
\exp\left(-\frac{b^2}{2x}\right),\qquad x>0.
$$

**Proposition 1.** For every $$b>0$$ and $$x>0$$,

$$
f_b(x)\leq 2^b g_b(x).
$$

*Proof.* The Lévy densities associated with $$g_b$$ and $$f_b$$, respectively, are

$$
\frac{b}{\sqrt{2\pi}x^{3/2}},
\qquad
\frac{b}{x}\sum_{j=0}^{\infty}e^{-\lambda_jx}.
$$

Their difference is nonnegative. Indeed, Poisson summation gives

$$
\sum_{j=0}^{\infty}e^{-\lambda_jx}
=
\frac{1}{\sqrt{2\pi x}}
\left[1+2\sum_{k=1}^{\infty}(-1)^k
e^{-2k^2/x}\right]
\leq \frac{1}{\sqrt{2\pi x}}.
$$

Let $$D$$ denote this difference of Lévy measures. The difference of the Laplace exponents is

$$
\int_0^\infty(1-e^{-sx})D(dx)
=b\left[\sqrt{2s}-\log\cosh(\sqrt{2s})\right].
$$

Taking $$s\to\infty$$ and using monotone convergence shows that $$D((0,\infty))=b\log 2$$. Thus a random variable with density $$g_b$$ has the distribution of $$X+R$$, where $$R$$ is an independent compound Poisson random variable with intensity measure $$D$$. Since $$\Pr(R=0)=2^{-b}$$, its density satisfies $$g_b(x)\geq 2^{-b}f_b(x)$$. The result follows. □

The proof establishes the upper bound needed in Linderman's rejection sampler. It does not establish the stronger monotonicity assertion in his conjecture.

## 2. A gamma upper bound

The second bound is useful for large candidate values of $$x$$.

**Proposition 2.** Let $$m=\lceil 1/b\rceil$$ and let $$q_b$$ be the density of $$\operatorname{Gamma}(mb,\lambda_0)$$. Then

$$
\begin{aligned}
f_b(x)&\leq C_b q_b(x),\\
C_b&=\left(\frac{4}{\pi}\right)^b
\left[4^{m-1}(m-1)!\,m!\right]^b.
\end{aligned}
$$

In particular, for $$b\geq 1$$,

$$
f_b(x)\leq
\left(\frac4\pi\right)^b
\operatorname{Ga}(x;b,\pi^2/8).
$$

*Proof.* For each of the first $$m$$ independent gamma variables, its density at rate $$\lambda_j$$ is bounded above by the density at rate $$\lambda_0$$ multiplied by $$(\lambda_j/\lambda_0)^b$$. Convolve these bounds and write $$S=\sum_{j=m}^{\infty}G_j$$ for the remaining sum. Since $$mb\geq1$$,

$$
\frac{q_b(x-s)}{q_b(x)}
=
\left(1-\frac{s}{x}\right)^{mb-1}
e^{\lambda_0s}
\leq e^{\lambda_0s}
\qquad (0<s<x).
$$

Consequently,

$$
\frac{f_b(x)}{q_b(x)}
\leq
\prod_{j=0}^{m-1}\left(\frac{\lambda_j}{\lambda_0}\right)^b
\prod_{j=m}^{\infty}
\left(1-\frac{\lambda_0}{\lambda_j}\right)^{-b}.
$$

Substituting the rates and applying the Wallis product gives $$C_b$$. □

For $$b\geq1$$ this is the gamma bound used in Windle, Polson and Scott (2014, Section 4; compare their expression for the gamma kernel in Section 4.1, below Conjecture 8). Both upper bounds hold globally, so no overlap of numerically determined validity intervals is required.

## 3. Rejection sampling

For $$\omega\sim PG(b,z)$$, the density of $$X=4\omega$$ is

$$
f_{b,z}(x)=\cosh^b(z/2)e^{-z^2x/8}f_b(x).
$$

Exponentially tilting $$g_b$$ by the same factor gives a convenient proposal: an inverse-Gaussian distribution with mean $$2b/|z|$$ and shape $$b^2$$ for $$z\ne0$$, or the inverse-gamma distribution above for $$z=0$$. Proposition 1 gives the following algorithm.

1. Draw a candidate $$x$$ from this proposal and independently draw $$u\sim U(0,1)$$.
2. Reject immediately if $$u>C_bq_b(x)/(2^bg_b(x))$$.
3. Otherwise, accept if $$u\leq f_b(x)/(2^bg_b(x))$$, using the alternating-series test below.
4. If accepted, return $$x/4$$; otherwise repeat.

The acceptance probability of the algorithm is

$$
\Pr(\text{accept})=(1+e^{-|z|})^{-b}.
$$

In Step 2 the gamma bound serves only as an early-rejection test; it does not change the proposal or the acceptance probability.

To evaluate the test in Step 3, use

$$
\frac{f_b(x)}{2^b g_b(x)}
=\sum_{j=0}^{\infty}(-1)^j A_j(x),
$$

$$
A_j(x)=
\frac{\Gamma(j+b)}{\Gamma(b)\Gamma(j+1)}
\frac{2j+b}{b}
\exp\left(-\frac{2j(j+b)}{x}\right).
$$

For fixed $$x>0$$ the terms eventually decrease to zero. A sufficient check for decrease at all subsequent indices is

$$
\max\left\{1,\frac{j+b}{j+1}\right\}
\frac{2j+b+2}{2j+b}
e^{-2(2j+b+1)/x}\leq1.
$$

The left-hand side is nonincreasing in $$j$$. Once the check holds, consecutive partial sums bracket the target ratio. Continue until the uniform variable lies outside the bracket. The test terminates almost surely in exact arithmetic and requires no fixed truncation of the infinite series.

If $$b$$ is large, use the additive property of the Pólya–Gamma distribution. In particular, taking $$n=\lceil b\rceil$$ and generating $$n$$ independent $$PG(b/n,z)$$ variates ensures that each rejection sampler has acceptance probability at least one half. Their sum has the desired $$PG(b,z)$$ distribution.

This yields a distributionally exact construction for any positive real shape parameter. It does not provide a uniform bound on runtime as the shape parameter grows. A numerical implementation must also account for rounding error when evaluating alternating partial sums.

## References

- Biane, P., Pitman, J. and Yor, M. (2001). [Probability laws related to the Jacobi theta and Riemann zeta functions, and Brownian excursions](https://arxiv.org/abs/math/9912170). *Bulletin of the American Mathematical Society*, 38, 435–465.
- Devroye, L. (2009). [On exact simulation algorithms for some distributions related to Jacobi theta functions](https://luc.devroye.org/jacobi.pdf). *Statistics & Probability Letters*, 79, 2251–2259.
- Polson, N. G., Scott, J. G. and Windle, J. (2013). [Bayesian inference for logistic models using Pólya–Gamma latent variables](https://doi.org/10.1080/01621459.2013.829001). *Journal of the American Statistical Association*, 108, 1339–1349.
- Windle, J., Polson, N. G. and Scott, J. G. (2014). [Sampling Pólya–Gamma random variates: alternate and approximate techniques](https://arxiv.org/abs/1405.0506). arXiv:1405.0506.
- Linderman, S. W. (2016). [Bayesian Methods for Discovering Structure in Neural Spike Trains](https://dash.harvard.edu/entities/publication/73120378-fe70-6bd4-e053-0100007fdf3b). Ph.D. thesis, Harvard University, Section 8.5.
