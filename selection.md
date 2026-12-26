# Selecting a state with all the plane inequalities

The main obstacle to using diagonal reflections on an ordinary torus is geometric. A diagonal wall need not cut the torus into two halves. Instead we use a period lattice appropriate to each direction **in a pressure comparison**. The resulting infinite-volume covariance obeys all the inequalities at once. No classification of Gibbs states or prior symmetry breaking is used.

## 1. The selected state

Use unit vectors $S_x$ of a regular simplex on $q$ vertices to encode the colors $\sigma_x$. The measure we construct is translation, signed-coordinate-permutation and color invariant on $\mathbb Z^d$. Its correlation
$$
     C(x)=\mathbb E(S_0\cdot S_x)
$$
will satisfy the following two-point reflection inequalities. Let $n$ run over the coordinate vectors $e_i$ and $e_i\pm e_j$ for $i<j$. Put $R_n x=x-2n(n\cdot x)/|n|^2$. For all finitely supported real $(f_x)$ on $n\cdot x\ge0$,
$$
        \sum_{x,y} f_x f_y C(x-R_n y)\ge0.                      \tag{R1}
$$
Including the wall is important.

We first work with a finite penalty $\beta>0$ per equal-color nearest-neighbor bond. In the exponent of the Gibbs weight add a translation-invariant perturbation
$$
       \varepsilon\sum_{x,y} B(x-y) S_x\cdot S_y,\qquad
       \varepsilon>0,                                         \tag{R2}
$$
using ordered pairs, allowing the constant term at $x=y$. Write the momentum torus as $[-\pi,\pi)^d$ and set
$$
 \begin{aligned}
 J_*(k)&=2d\sum_i\cos k_i+\sum_{i<j}\cos k_i\cos k_j,\\
 \widehat B(k)&=\sum_{m=m_0}^{\infty}
                         \frac{2^{-m}}{m-J_*(k)},\qquad m_0=4d^2+2 .
 \end{aligned}
$$
This defines a real even absolutely summable kernel. Indeed the Fourier coefficients of $J_*$ have absolute sum $J_*(0)<m_0$, so use the geometric series. On finite period lattices all such interactions are periodized by summing their translates, equivalently by sampling their Fourier symbols at the allowed momenta.

Take any local limit of the periodic laws along even standard tori tending to infinity at fixed $\beta,\varepsilon$. We prove (R1) for this limit. Then take a further local subsequential limit as $\beta\to\infty,\varepsilon\downarrow0$. This last limit, denoted by $\mu$, satisfies (R1) as well.

## 2. A class of allowable tests

The test in (R1) corresponds to the real trigonometric polynomial
$$
       P(k)=\sum_{x,y} f_x f_y\cos\big(k\cdot(x-R_n y)\big).
$$
It is invariant under $R_n$ by exchanging $x$ and $y$. For a real even symbol $U$ on a finite torus write
$$
       E_U=|V|^{-1}\sum_{x,y\in V} U^\vee(x-y)S_x\cdot S_y,
$$
where $V$ is the vertex set and $U^\vee$ is the inverse Fourier kernel. By Parseval this is the integral of $U$ against the spin power spectrum of a configuration, a nonnegative measure of mass one. Hence $|E_U|\le\|U\|_\infty$. The expectation of $E_P$ under any translation-invariant law is exactly the left side in (R1), with positions read periodically.

For a fixed direction and test choose a positive integer $s$ larger than the degree in $\cos t$ of $P(\eta+tn)$ for all $\eta\perp n$. This degree is bounded since the expression is an even trigonometric polynomial in $t$. Approximate $P$ uniformly by
$$
   U_M(k)=P(k)\prod_{m=M}^{M+s-1}\frac{m}{m-J_*(k)}
                \qquad(M\to\infty,\ M\ge m_0).
$$
Each kernel is absolutely summable as before. We claim that for every fixed $M$, for all sufficiently small $u>0$, the symbol
$$
                    W=\varepsilon\widehat B-uU_M                \tag{R3}
$$
gives a reflection-positive interaction across the wall normal to $n$ on the adapted tori specified below. Smallness may depend on the test and on $M,\varepsilon,d$, but is independent of the volume.

To check the claim fix $\eta\perp n$ and write $z=\cos t$. For $n=e_i$ the function $J_*(\eta+tn)$ is affine in $z$ with slope $2d+\sum_{j\ne i}\cos\eta_j\ge d+1$. For $n=e_i\pm e_j$ it is quadratic in $z$ with leading coefficient one. Indeed the two varying cosines have sum $2\cos\eta_i\cos t$ and product $z^2-\sin^2\eta_i$. Thus $1/(m-J_*)$ as a function of $z$ is a positive combination of
$$
          \frac1{a-z},\qquad \frac1{b+z},\qquad a,b>1,         \tag{R4}
$$
using only the first term in the affine case. In the quadratic case the denominator is $(a-z)(b+z)$, strictly positive on $[-1,1]$. Its two simple-pole coefficients are $1/(a+b)$.

The rational function $U_M$ in $z$ has only the poles from these $s$ terms of $\widehat B$. It has no polynomial part by the choice of $s$. Its signed coefficients in (R4) are bounded uniformly in $\eta$, since the finitely many distinct roots stay separated and bounded, with the leading coefficients bounded away from zero. These assertions also follow by compactness, taking $\eta$ modulo the transverse periods. The corresponding coefficients in $\varepsilon\widehat B$ are uniformly positive for this finite list. Taking $u$ small proves that $W$ along **every** such line is a nonnegative mixture of (R4). This use of many resolvents lets us test arbitrarily high degrees.

## 3. Reflection positivity on the adapted torus

Let $H$ be a large even integer. For $n=e_i$ use the ordinary torus of side $H$. For $n=e_i\pm e_j$ take periods $Hn,H(e_i\mp e_j)$ and $He_l$ for all other indices $l$. With $T=H|n|^2$, the height $r=n\cdot x$ is defined modulo $T$. Reflection fixes the two walls $r=0,T/2$ pointwise and exchanges the two open halves. A nearest-neighbor step changes height by at most one, so no such bond directly connects the open halves.

The matrix of the interaction between one open half and its reflection has entries $W^\vee(x-R_n y)$ for $0<r_x,r_y<T/2$. It is positive semidefinite. To verify this, decompose the allowed frequencies into transverse characters $\eta$ and the $T$ choices $k=\eta+tn$, $t=2\pi l/T$, $0\le l<T$. Here $\eta\perp n$ runs through representatives for the characters of the lattice $n^\perp\cap\mathbb Z^d$ modulo $H$ times itself. Indeed restriction to this transverse lattice leaves exactly the stated $T$ extensions, since the integer height is primitive. The transverse factor is
$\exp(\mathrm i\eta\cdot x)\overline{\exp(\mathrm i\eta\cdot y)}$.
Each term of (R4) has Fourier coefficients in $t$ equal to a positive constant times $\lambda^{|j|}$ with $-1<\lambda<1$, by summing the geometric series. On the cycle the coefficient at $r_x+r_y$ becomes the same constant times
$$
              \frac{\lambda^{r_x+r_y}+
                    \lambda^{T-r_x-r_y}}{1-\lambda^T}.
$$
Both terms are positive semidefinite kernels, the second using the powers $\lambda^{T/2-r_x}$ and $\lambda^{T/2-r_y}$. This proves the matrix claim.

Consequently the finite spin measure with symbol (R3) replacing $\varepsilon\widehat B$ in (R2) satisfies (R1) whenever the test lies in one closed half. Indeed fix the spins on both walls. The two one-sided weights are reflected copies, including interactions with the walls. The exponential of the remaining cross term is a positive semidefinite kernel on pairs of half configurations after reflection. To see it, the bilinear form with the positive matrix just proved is a Gram kernel on vector-valued configurations. Its entrywise exponential is positive semidefinite by the power series and Schur products. This gives nonnegative reflection forms for each spin component separately, including observables of wall spins. Summing and averaging proves (R1).

## 4. Passing the test between shapes

Let $\Psi_V(u)$ be the log partition function per site at fixed $\beta,\varepsilon$ with symbol (R3). It is convex in $u$ with derivative $-\mathbb E_u E_{U_M}$. On the adapted tori, for $u>0$ as above and $H$ sufficiently large, (R1) implies
$$
          \frac{\Psi_V(u)-\Psi_V(0)}{u}
              \le \Psi'_V(u)\le\|U_M-P\|_\infty.               \tag{R5}
$$
On ordinary tori the same difference quotient is at least $\Psi'_V(0)$. At both $0$ and $u$ the pressure limits are independent of these two shapes. For completeness, truncate the summable kernel at a fixed range at a cost bounded per site by the absolute tail. In either fundamental parallelepiped, tile all but a vanishing fraction by large fixed cubes. Deleting interactions between the cubes and across the period boundary changes log partition per site by at most a constant times the range divided by cube side, plus a vanishing error. All finite-energy terms are bounded and the leftover sites cost at most an additional $\log q$ each in entropy. Thus the limsup and liminf for either shape lie within this error of the same free cube pressure. Let cube side grow and then remove the truncation.

Combining the two convexity bounds through this common limit, the standard-torus local limit has the left side of (R1) at least $-2\|U_M-P\|_\infty$, since $E_P$ and $E_{U_M}$ differ by at most that norm. Send $M\to\infty$. This proves (R1) for all tests. Each comparison uses only one direction. No derivative of the limiting pressure is required.

## 5. Returning to proper colorings

The limiting law $\mu$ of §1 is a translation-invariant Gibbs state of maximal entropy for proper colorings. Here are details to justify both properties.

Compare the finite-volume pressure at $u=0$ with any stationary proper law $\xi$ restricted to a fundamental cube, using the finite entropy variational inequality. The only possible equal-color bonds of that trial law are at the seam, a vanishing cost per site for fixed $\beta$. The perturbation costs at most $\varepsilon\|\widehat B\|_\infty$ per site in either law. Consequently for the soft torus measure its entropy per site minus $\beta$ times its mean number of equal-color bonds per site has lower limit at least
$$
                     h(\xi)-2\varepsilon\|\widehat B\|_\infty ,
$$
where $h$ denotes entropy per site. This persists for its local limit, since entropy per site is bounded above by each fixed cube entropy divided by volume, up to a vanishing boundary error, by partition into cubes. The infimum of these cube bounds equals the entropy rate by the same partition argument. Entropy is at most $\log q$, so the limiting equal-bond probability vanishes as $\beta\to\infty$. Upper semicontinuity from the same cube bounds now gives $h(\mu)\ge h(\xi)$ for every stationary proper law. In particular it is at least $\tfrac12\log(\lfloor q/2\rfloor\lceil q/2\rceil)$ by a uniformly shifted product of disjoint palettes on the two sublattices.

For a fixed finite set, when a proper filling compatible with the exterior exists, every improper filling has relative penalty at most $\exp(-\beta+O(\varepsilon))$ compared with it, and all compatible proper fillings have weights in ratio $\exp(O(\varepsilon))$. The constants may depend on the set, uniformly in the torus, by summability. Compatibility of at least one such filling depends only on the nearest exterior sites and holds almost surely in the final proper limit. Testing conditional expectations against exterior cylinder functions and taking the indicated limits proves the uniform proper-coloring specification.
