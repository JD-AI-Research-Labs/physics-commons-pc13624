# Condensation and distinct sublattice biases

Let $\mu$ be the state in [selection](selection.md), with spin spectrum $\nu$ as in [spectrum](spectrum.md). Set
$$
 \begin{aligned}
 p&=\lfloor q/2\rfloor,\quad r=q-p,\quad D=2(d-1),\\
 H&=\frac1{2(q-1)}\left(\frac rp+\frac pr\right),\qquad
 J_0=H+\frac1{q-1},\\
 \epsilon&=\min\{1,e\,2^q\exp[-D/(32q^2)]\},\\
 u&=2^{-18},\qquad
 B=\frac{12\epsilon+296(192\sqrt u)^d}{u}.
 \end{aligned}
$$
For $d\ge3$ we obtain
$$
             \left|\nu(\{Q\})-J_0/2\right|
                     \le 5\epsilon+B .                         \tag{O1}
$$
For every fixed $q$ the error tends to zero as $d\to\infty$. The bound is on an actual atom in infinite volume at each fixed $d$. In particular the limiting staggered weight at $q=3$ is $9/16$. For any $q,d$ with positive lower bound in (O1), the even boxes in (I4) satisfy
$$
       \mathbb E\left\|\,|\Lambda_L|^{-1}
            \sum_{x\in\Lambda_L}(-1)^{\sum x_i} S_x\right\|^2
                      \ge J_0/2-5\epsilon-B
$$
by retaining just this atom.

## 1. Local palette entropy

We use the entropy argument of [Kuang, contribution 8771, §§1–2](https://github.com/fykuang02/open-problem/blob/a7d32fe0aff4f6ea870a573303f600122dcf2b5c/problems/PC-13624/README.md), building on [Engbers and Galvin, §4](https://arxiv.org/abs/1101.0840). We give the adaptation to the infinite-volume entropy hypothesis since our state is selected by a pressure comparison.

Use the last axis for height. For a base point $z\in\mathbb Z^{d-1}$ let $A_i(z)$ be the set of colors at the $D$ horizontal neighbors at height $i$. The allowed list from these neighbors is $A_i(z)^c$. A vertical edge is good if the two $A$ lists are complementary of sizes $p,r$ in either order. Let $\delta$ be its failure probability. Call the list of colors on **all** the neighbors of $x$ its full neighbor palette. At a site touching two good vertical edges the full and horizontal neighbor palettes agree. Indeed the vertical neighbor colors avoid their own horizontal lists. Three consecutive good edges give complementary balanced full neighbor palettes across the middle edge. By lattice symmetry this last property thus fails on any edge with probability at most $3\delta$.

In an $n$-cube take vertical columns over odd base points in lexicographic order. For an interior even base point $z$, let $N_z$ be the tuple of its $D$ neighboring odd columns and $E_z$ the odd columns preceding the earliest member of this tuple. Away from the boundary we can predict each $A_i(z)$ from $E_z$ by $A_i(z-4e_1)$, since the columns needed there all precede the earliest one. The error probability is at most $16\delta$, by comparing full and horizontal palettes at the endpoints and using complementary full palettes on four edges between them. The conditional entropy therefore satisfies
$$
      \operatorname{Ent}(A_i(z)\mid E_z)
                \le 16\delta\log(e\,2^q/\delta).               \tag{O2}
$$
Indeed encode the error bit and the new palette in case of error. Use $s\log(e\,2^q/s)$ for error probability $s$, increasing up to one, and the trivial bound if $16\delta>1$. Zero terms are read by continuity.

For a column with a nonempty list $C_i$ at each height the log number of proper words is at most
$$
  \sum_i\log|C_i|-\frac1{2q^2}\sum_{i=1}^{n-1}
                           \mathbf1_{\{C_i\cap C_{i+1}\ne\varnothing\}}.
                                                               \tag{O3}
$$
Take the better of the two matchings by height parity to capture at least half the overlaps. On each matched overlapping pair, independent uniform choices from the lists violate properness with probability at least $1/q^2$.

Write $O$ for all odd base columns. The chain rule gives
$$
     \operatorname{Ent}(O)\le D^{-1}\sum_z
             \operatorname{Ent}(N_z\mid E_z)+O_{d,q}(n^{d-1}),
$$
summing over even columns a fixed distance at least six from the sides. In each tuple the conditioning at a column in the chain uses only a subset of its earlier columns in the full order. Every odd column away from the boundary is counted $D$ times. The boundary strip costs at most its number of vertices times $\log q$.

In each tuple first specify all $A_i(z)$ by (O2). Then use (O3) for each of the $D$ columns with lists $A_i(z)$, which cancels the division by $D$ on this cost. For the even base columns given $O$, use (O3) once with lists $A_i(z)^c$ per interior column, allowing another boundary error. The two log sizes at each height sum to at most $\log(pr)$, with loss at least $1/q^2$ for unbalanced sizes by the integer product. Every bad vertical edge has an unbalanced endpoint or an overlap of the $A$ lists or their complements. Each endpoint can pay for two edges, so the loss is at least $1/(2q^2)$ per bad edge. Compare with the entropy lower bound $\tfrac12\log(pr)$ from [selection §5](selection.md). Divide by half the volume and take $n\to\infty$ to obtain
$$
       \frac{\delta}{2q^2}
                   \le\frac{16\delta}D\log(e\,2^q/\delta),
                  \qquad \delta\le\epsilon .                   \tag{O4}
$$

## 2. Spectrum of the conditional mean

Let $m_x$ be the uniform average of the simplex vectors for the colors outside the full neighbor palette of $x$, and put $v_x=S_x-m_x$. The Gibbs property makes $m_x$ the conditional spin mean given the opposite sublattice. On each parity the residuals $v_x$ are mutually orthogonal in expectation and have expected squared norm at most one. Cauchy between parities gives $\nu_v\le 2\,dk$, writing $\nu_f$ for the power measure of a field $f$ as in [spectrum](spectrum.md). In fact for finite coefficients $a_x$, $\mathbb E\|\sum a_x v_x\|^2\le2\sum |a_x|^2$, which implies the measure inequality by trigonometric approximation. Consequently $\nu_m\le2\nu+4\,dk$, and its atoms are exactly those of $\nu$, with equal masses, by applying the triangle inequality in $L^2$ to coefficients concentrating on each frequency.

For a list of size $s$ the squared norm of its mean vector is $(q-s)/(s(q-1))$. Across an edge with complementary balanced full palettes the average of these squared norms is $H$ and the scalar product is $-1/(q-1)$. Since all mean vectors have norm at most one, the edge error bound gives
$$
 \left|\nu_m(\mathbb T^d)-H\right|\le3\epsilon,\qquad
 \left|\int(1-J)\,d\nu_m-J_0\right|\le9\epsilon .               \tag{O5}
$$
For two independent uniform neighbors of the origin the mean vectors coincide if both edges have the complementary property. Thus
$$
        \int (1-J^2)\,d\nu_m
          =\frac12\mathbb E\|m_y-m_z\|^2\le12\epsilon ,         \tag{O6}
$$
where the expectation includes these two neighbor choices. This is the infinite-volume form of the integrated estimate in [Kuang, §3](https://github.com/OpenRSI-Foundation/physics-commons/issues/8771).

## 3. Excluding a band of nonzero momenta near the poles

For Haar momentum $k$, write $w=1-J(k)^2$. For $0<t<1$,
$$
             \Pr(w\le t)\le2(2\sqrt t)^d .
$$
Indeed $w\le t$ implies $1-|J|\le t$, so at one pole the squared coordinate distances sum to at most $\pi^2dt/2$. Apply Markov to the exponential of minus this sum divided by $\pi^2t$. Each one-dimensional integral is at most $\sqrt{\pi t}/2$ by extending the Gaussian integral to the line. Since $\sqrt{\pi e}/2<2$, the bound follows.

On $w\ge u$, (O6) gives mass at most $12\epsilon/u$. For $0<w<u$ use (I1) and $\nu_m\le2\nu+4\,dk$. The integral of $w^{-1}$ over this range against Haar measure is at most $6(2\sqrt u)^d/u$, using
$\Pr(w\le u)/u+\int_0^u t^{-2}\Pr(w\le t)\,dt$
for $d\ge3$. Consequently the total $\nu_m$ mass off $0,Q$ is at most
$$
       \frac{12\epsilon}u+
               (24K_d+8u)\frac{(2\sqrt u)^d}u\le B .
$$
Since $1-J$ takes the respective values zero and two at the poles, (O5) gives (O1). This step is where an integrated estimate alone could have left a shrinking band with positive mass.

## 4. Sublattice states

Let $G$ be the translation subgroup preserving parity. Project the fields $m_x$ in $L^2$ onto the $G$-invariant functions, obtaining two random mean vectors $M_{\rm even}, M_{\rm odd}$. The projection retains exactly $0,Q$, for example by averaging over growing cubes in $G$. On either parity the residual $v$ averages to zero by orthogonality. Thus these are also the sublattice mean spin vectors. In particular
$$
           \mathbb E\|m_x-M_{\operatorname{parity}(x)}\|^2\le B .
$$
For $q$ fixed and $d$ large enough that $3\epsilon+32q^2 B<1$, with positive probability a fixed even-odd edge has complementary balanced allowed lists and both mean vectors are within $1/(4q)$ of the corresponding list averages. This uses Markov's inequality twice. Distinct nonempty lists have means separated by at least $1/q$: their uniform probability vectors differ by at least this much on a color in their symmetric difference, and the simplex map multiplies Euclidean distances of probability vectors by $\sqrt{q/(q-1)}$.

By color symmetry and the one-step translation symmetry, every ordered balanced split of the colors therefore gives a disjoint positive-probability event specified by the two sublattice means in these neighborhoods. Condition on these events, using only the two means. They are $G$-invariant and measurable modulo null sets outside any fixed finite set by the sublattice averages. Each resulting state is still a Gibbs measure. It is $G$-invariant with distinct ordered biases. These states have maximal entropy rate as well. Indeed entropy rate is affine under a finite mixture, since revealing the mixture label costs only bounded entropy. For a $G$-invariant law the cube entropy rate exists by using even-sided cubes in the partition argument. Mixing with a unit translate makes it fully translation invariant without changing this rate, so the maximal stationary rate bounds each conditional rate above. Since their mixture, including any remaining event, attains the maximum, so do the positive-weight components.

At $q=3$ this gives six distinct ordered Gibbs states of maximal entropy. We do not claim a classification or extremality of these conditioned states.


## 5. Extremal components and box entropy

One can also take extremal Gibbs representatives with the distinct **empirical** sublattice biases, retaining maximal box entropy rate. This statement does not assert periodicity of the extremal representatives. We give details to distinguish it from the periodic statement of §4.

Write $h=h(\mu)$ and let $Z_n$ count all proper words on the $n$-cube $V_n$. Then
$$
                  \log Z_n\le h n^d+C_{d,q}n^{d-1}.           \tag{O7}
$$
In fact some fixed pattern on the boundary sites has at least $Z_n/q^{|\partial V_n|}$ fillings. Tile space by cubes of this type overlapping on their faces, with origin spacing $n-1$, reversing a coordinate on alternate tiles in that direction. All prescribed faces and their intersections agree by reflection. Choose the fillings independently and uniformly and randomize the phase modulo $2(n-1)$. This stationary proper law has entropy rate at least the log number of fillings divided by $(n-1)^d$, by counting complete tiles and conditioning on the phase. Maximality proves (O7).

Take the conditional laws $\mu_\omega$ given the tail, using reverse martingale limits of exterior conditional probabilities on the countable cylinder algebra. These are almost surely Gibbs by conditioning the specification identities on the tail. They are extremal. Indeed for each cylinder function from a countable determining family the conditional averages given the exterior of increasing cubes are specified by the same uniform filling kernels. Under $\mu$ they converge to its tail conditional average. That average is constant under $\mu_\omega$ for almost every $\omega$ by conditioning on the tail. Thus under almost every conditional law these same kernel averages converge almost surely to the constant expectation in that law. Any convex decomposition into two Gibbs measures with positive weights would preserve this almost sure assertion in both, forcing their expectations to agree for all the cylinder tests.

Now $H_n(\omega)$, the entropy of $V_n$ under $\mu_\omega$, satisfies
$$
       h n^d-C_{d,q} n^{d-1}\le\mathbb E H_n(\omega),
      \qquad H_n(\omega)\le h n^d+C_{d,q} n^{d-1}.
$$
The second bound follows from (O7). For the first, conditioning on the tail reduces entropy no more than conditioning on the whole exterior. The latter uses only the neighboring sites, costing at most their number times $\log q$. The unconditional entropy is at least $h n^d$ by partition into cubes. Hence the mean absolute error in $H_n/n^d$ is $O_{d,q}(1/n)$. Taking $n=j^2$ and using summability gives almost sure convergence along that sequence. Monotonicity of entropy on nested boxes and the ratios of successive sizes give the full limit almost surely.

The empirical spin means on both parities converge almost surely to the stated biases. Indeed the squared $L^2$ error for either normalized Fourier average at $0,Q$ on even boxes is $O_d(L^{2-d})$. Its atom has been projected out, the opposite atom cancels, and the density contributes the convolution in [spectrum §3](spectrum.md) divided by $L^d$. For each pole, integrate $r_a^{-2}$ against the product Fejér kernel using $r_a^{-2}\le L^2$ outside the $1/L$ neighborhood, and bound the kernel by $L^d$ inside. The integral is $O_d(L^2)$ for $d\ge3$. Summability along $L=2j^2$ and interpolation by the vanishing fraction of extra sites, using bounded spins, give almost sure convergence. Adding and subtracting the two averages gives the sublattice conclusion. The limits are unchanged by finite alterations and are tail measurable. Under the conditional law they have the specified values almost surely. Therefore each disjoint event supplies an extremal Gibbs representative with the asserted entropy rate.

## 6. Optional identification of the ordinary torus limit

The argument above is independent of the contour classification. In the dimension range of [Peled and Spinka, Theorems 1.2–1.3](https://arxiv.org/pdf/1808.03597#page=3), that classification also identifies $\mu$ as the local limit of the **unperturbed** uniform colorings of standard even tori.

Indeed for $L$ even take an $(L/2+1)$-cube with a most numerous boundary pattern. Use two reflected copies in each direction as in (O7), choosing interiors independently. They fit periodically, yielding log count per site on the torus at least $h-O_{d,q}(1/L)$, since the free cube log count is at least its entropy under $\mu$. Every local limit is stationary and Gibbs by the local specification. Its entropy rate is at least $h$ by the cube partition bound. By the cited classification it is a mixture of the ordered pattern states, just as $\mu$ is. Averaging the mixture over color permutations and a parity exchange gives the uniform mixture because the pattern family is a single orbit under these symmetries, by its boundary construction. Both laws are already invariant under this averaging, so they agree.

Consequently the discrete torus spectral measures converge weakly to the measure in (I1) in this range, by convergence of each fixed Fourier coefficient. This identification concerns a thermodynamic limit. It does not bound individual moving grid frequencies of the periodic laws.
