# Pointwise infrared bound from site reflections

This part uses only the covariance inequalities [(R1)](selection.md), translation and signed-coordinate-permutation invariance, and $\mathbb E\|S_0\|^2=1$. Let $\nu$ be the probability measure with
$$
      C(x)=\mathbb E(S_0\cdot S_x)
                    =\int e^{\mathrm i k\cdot x}\,d\nu(k).
$$
Existence follows by positive definiteness, or by taking limits of the expected squared Fourier sums on growing boxes with normalization by volume. We write $dk$ for **normalized** Haar measure on the momentum torus. Set
$$
       Q=(\pi,\ldots,\pi),\qquad
       J(k)=\frac1d\sum_i\cos k_i,\qquad K_d=12\cdot96^d .
$$
We will prove
$$
 \nu=a_0\delta_0+a_Q\delta_Q+S(k)\,dk,\qquad
            (1-J(k)^2)S(k)\le2K_d .                           \tag{I1}
$$
This has precisely the two allowed poles. The proof uses the diagonal planes to move spectral mass between different coordinates.

## 1. Conditional measures along lines

Use one of $n=e_i$ or $e_i\pm e_j$, and disintegrate $\nu$ on the circles $k=\eta+tn$, $-\pi\le t<\pi$, taking $\eta\perp n$ as in [selection §3](selection.md). More precisely, the quotient parameter is the character on $\mathcal L=n^\perp\cap\mathbb Z^d$, with $\eta$ chosen in a fundamental domain of its reciprocal lattice in $n^\perp$. Write $\nu_\eta$ for the conditional measure of $t$. Reflection invariance makes it symmetric.

For almost every $\eta$, its moments $c_j=\int e^{\mathrm ijt}\,d\nu_\eta(t)$ satisfy
$$
                 (c_{r+s})_{0\le r,s\le m}\succeq 0
                      \qquad(m\ge0).                          \tag{I2}
$$
Indeed use complex coefficients in (R1), conjugating the second one, which follows by the real symmetric form. Write $x=ra+v$ with an integer vector $a$ satisfying $n\cdot a=1$ and $v\in\mathcal L$. Then $k\cdot x=\eta\cdot x+rt$ and $k\cdot R_n x=\eta\cdot x-rt$. The tests in the integral of the matrix in (I2) are therefore arbitrary transverse trigonometric polynomials in each component $r$, times $e^{\mathrm i r\eta\cdot a}$. Those functions are dense in the $L^2$ space of the quotient measure. Since the entries are bounded, we can test any fixed vector times a measurable indicator. A countable dense family of vectors proves (I2).

Consequently $\nu_\eta$ is a mixture of Poisson kernels
$$
          \frac{1-\lambda^2}{1-2\lambda\cos t+\lambda^2}\,
                 \frac{dt}{2\pi},\quad -1<\lambda<1,
$$
and possible atoms at $0,\pi$. To check this, give real polynomials the semidefinite inner product $\langle x^r,x^s\rangle=c_{r+s}$. Multiplication by $x$ is a contraction. Indeed $\|x^j f\|^2$ is bounded as $j$ varies for each polynomial $f$ since $|c_l|\le1$, and is log-convex by Cauchy–Schwarz. This implies $\|xf\|\le\|f\|$, including when $\|f\|=0$. On quotienting out the null space and completing, apply the spectral theorem to this bounded self-adjoint operator at the constant polynomial. We get $c_j=\int_{[-1,1]}\lambda^j\,d\zeta(\lambda)$ for $j\ge0$. The stated mixture follows from the Fourier series of the Poisson kernel, taking $\lambda=1,-1$ as point masses at $0,\pi$ respectively.

## 2. Spreading high frequencies

Write $\mathcal A_n$ for averaging a measure by the shifts $k\mapsto k+u n$, $u$ uniform on the circle. Put
$$
  A_i=\{k:|\cos k_i|\le1/2\},\qquad
  s_n(k)=
  \begin{cases}
     |\sin k_i| & n=e_i,\\
     |\sin((k_i\pm k_j)/2)| & n=e_i\pm e_j .
  \end{cases}
$$
In each case $s_n=|\sin t|$ on the conditional circle. If $n$ involves $i$, then on this circle $A_i$ has normalized length $1/3$. For $r>0$ we have the following inequality of measures,
$$
        \nu|_{\{s_n\ge r\}}
          \ \le\ 12 r^{-2}\mathcal A_n(\nu|_{A_i}).             \tag{I3}
$$
For each Poisson kernel its value at $t$ with $|\sin t|\ge r$ is at most $4/r^2$ times its value at any other point. Indeed the denominator is at least $\sin^2 t$ and at most 4. Average the second point over $A_i$ and use the mixture, whose endpoint atoms do not enter the left side.

When $k\in A_i$ and $j\ne i$, at least one of the two squared diagonal sines is at least $1/4$. Their sum is $1-\cos k_i\cos k_j\ge1/2$. Thus
$$
    \nu|_{A_i}\le48\left(\mathcal A_{e_i+e_j}+
                             \mathcal A_{e_i-e_j}\right)(\nu|_{A_i}).
$$
Insert this inequality once for every $j\ne i$ on the right side of (I3) with $n=e_i$. Each resulting composition averages over a basis $e_i,e_i\pm e_j$ for $j\ne i$, and gives Haar measure multiplied by $\nu(A_i)\le1$. Therefore
$$
       \nu|_{\{|\sin k_i|\ge r\}}\le12\cdot96^{d-1}r^{-2}\,dk.
$$
In particular $\nu|_{A_i}\le 16\cdot96^{d-1}\,dk$. Using this in (I3) for a diagonal also gives $\nu|_{\{s_n\ge r\}}\le K_d r^{-2}\,dk$. Taking countably many rational $r$ proves absolute continuity off the common zeros $0,Q$ and gives
$$
                     S(k)\max_n s_n(k)^2\le K_d .
$$
For every $i,j$ including $i=j$, $1-\cos k_i\cos k_j$ is a sum of two such squared sines, allowing zero. Average over $i,j$ to prove (I1).

## 3. Uniform finite-box bound

For $d\ge3$, every even $L\ge2$ and $k\in(2\pi/L)\mathbb Z^d$ other than $0,Q$ modulo periods, write $\Lambda_L=\{0,\ldots,L-1\}^d$. For the restriction of the same state to $\Lambda_L$ we have
$$
      L^{-d}\,\mathbb E\left\|\sum_{x\in\Lambda_L}
                   e^{\mathrm i k\cdot x}S_x\right\|^2
             \ \le\ \frac{110\,d\pi^2 K_d}{1-J(k)^2}.         \tag{I4}
$$
This is a finite-window statement about the thermodynamic state. The box is observed with no taper and with its actual exterior.

Indeed the left side is the convolution of $\nu$ with the product of the one-dimensional Fejér kernels $F_L(t)=L^{-1}|\sum_{j=0}^{L-1}e^{\mathrm ijt}|^2$. Both atoms give zero at the indicated frequencies. For either pole $a=0,Q$ write $r_a(k)$ for the maximum of the coordinate circle distances to $a$. Then
$$
 \frac{2}{d\pi^2}\min_a r_a(k)^2
    \le 1-|J(k)|\le 1-J(k)^2\le\min_a r_a(k)^2 .
$$
This follows by bounding the coordinate averages of $1-\cos$ about each pole. Hence the density is bounded by $d\pi^2 K_d\sum_a r_a^{-2}$.

For one pole put $\rho=r_a(k)>0$. The part where $r_a(\theta)\ge\rho/2$ costs at most $4/\rho^2$ in the convolution of $r_a^{-2}$. Else choose coordinate $i$ attaining $\rho$. There
$F_L(k_i-\theta_i)\le 4\pi^2/(L\rho^2)$
by the geometric series. Integrating $r_a(\theta)^{-2}$ in $\theta_i$ costs at most $2/(\pi R)$ with $R$ the maximum remaining distance. Under the other Fejér factors as probability densities, $\Pr(R\le u)\le\min(1,(Lu/\pi)^2)$, using two of the coordinates and $F_L\le L$. Thus $\mathbb E(1/R)\le2L$. The total for one pole is at most $(4+16\pi)/\rho^2<55/\rho^2$, proving (I4).
