+++
kind = "proof"
of = "theorem-picard-scheme-jacobian-over-separably"
order = 1553
uses = ["lemma-acyclic-resolutions", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "definition-abelian-variety", "lemma-rigidification-along-section", "theorem-riemann-roch-coherent-serre-duality", "corollary-serre-duality-field-extension", "lemma-coherent-base-change-invertible-sheaves", "theorem-hilbert-schemes-points-smooth-curve", "proposition-divisors-degree-g-open-chart", "lemma-twisting-h-0-1-h", "lemma-representability-picard-functor", "lemma-tangent-space-picard-functor"]
+++
Representability is Lemma [lemma-representability-picard-functor].
The tangent space is given by
Lemma [lemma-tangent-space-picard-functor]. Fix the point
$P\in C(k)$ used to define $F$.

For an [invertible sheaf](stacks:01CS) $\mathcal L$ on $C_T$, the Euler characteristic
$\chi(C_t,\mathcal L_t)$ is a locally constant function of $t\in T$.
This holds because $C_T\to T$ is [proper](stacks:01W1) and [flat](stacks:01U3) and $Rf_{T,*}\mathcal L$
is perfect (Lemma [lemma-coherent-base-change-invertible-sheaves]).
By [Riemann–Roch](@theorem-riemann-roch-coherent-serre-duality) the degree of $\mathcal L_t$ is locally constant as well.
This gives the displayed decomposition into open and closed pieces. The
charts in $\operatorname{Hilb}^{g}_{C/k}$ and their translates show
that the [scheme](stacks:01IJ) is [smooth](stacks:01V5) of dimension $g$.

It remains to see that the [scheme](stacks:01IJ) is [separated](stacks:01KK). A $k$-rational point of a
[scheme](stacks:01IJ) [locally of finite type](stacks:01T1) over a field is closed. Hence the unit
section of the [group scheme](stacks:022S) is a [closed immersion](stacks:01IO). The diagonal is the
preimage of the unit section under $(x,y)\mapsto xy^{-1}$, so it is
closed as well.

The [universal divisor](@theorem-hilbert-schemes-points-smooth-curve) defines the Abel map

$$
\operatorname{Hilb}^{g}_{C/k}\longrightarrow\operatorname{Pic}^g_{C/k},
\qquad D\longmapsto\mathcal O_C(D).
$$

For a [line bundle](stacks:01CS) $\mathcal L$ of degree $g$ on $C_{k'}$, with $k'$
[algebraically closed](stacks:09GQ), [Riemann–Roch](@theorem-riemann-roch-coherent-serre-duality) gives
$h^0(\mathcal L)\geq\chi(\mathcal L)=g+1-g=1$. A nonzero section has an
effective divisor $D$ of degree $g$ with $\mathcal O(D)\simeq\mathcal L$.
Hence the Abel map is surjective on points over [algebraically closed](stacks:09GQ)
fields, and this suffices for surjectivity. It follows that
$\operatorname{Pic}^g_{C/k}$ is [quasi-compact](stacks:005A). It is [of finite type](stacks:01T1) since
the charts are [locally of finite type](stacks:01T1). A [separated](stacks:01KK) [scheme](stacks:01IJ) [of finite
type](stacks:01T1) that is the surjective image of the [proper](stacks:01W1) [scheme](stacks:01IJ)
$\operatorname{Hilb}^{g}_{C/k}$ is [proper](stacks:01W1). It is [geometrically irreducible](stacks:0365)
because $\operatorname{Hilb}^{g}_{C/k}$ is.
Translation by $\mathcal O_C((d-g)P)$ identifies
$\operatorname{Pic}^g_{C/k}$ with the component of each degree $d$. In
particular, the component of degree zero is [smooth](stacks:01V5), [proper](stacks:01W1), [connected](stacks:004S) and
commutative. Such a [group scheme](stacks:022S) is an [abelian variety](@definition-abelian-variety)
(see [Stacks, [0BA0](https://stacks.math.columbia.edu/tag/0BA0)]).

The tangent space $T_0J(C)$ is the kernel of
$\operatorname{Pic}_{C/k}(k[\varepsilon])\to\operatorname{Pic}_{C/k}(k)$,
where $\varepsilon^2=0$. Since $\operatorname{Pic}(k[\varepsilon])=0$, this is
the kernel of $\operatorname{Pic}(C_{k[\varepsilon]})\to\operatorname{Pic}(C)$,
which is $H^1(C,\mathcal O_C)$ by
Lemma [lemma-tangent-space-picard-functor].

For a field extension $k'/k$, the [Picard functor](@definition-relative-picard-functor) of $C_{k'}$ is the
restriction of [$\operatorname{Pic}_{C/k}$](@definition-relative-picard-functor) to $k'$-[schemes](stacks:01IJ). Hence its
representing [scheme](stacks:01IJ) is the base change. The degree of $\mathcal L_t$ is
computed on the fibre $C_t$, so the decomposition by degree, and with it
$J(C)$, is compatible with this base change.
