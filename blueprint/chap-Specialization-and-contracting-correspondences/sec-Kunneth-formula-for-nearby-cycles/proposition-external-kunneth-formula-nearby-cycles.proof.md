+++
kind = "proof"
of = "proposition-external-kunneth-formula-nearby-cycles"
order = 1661
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "definition-w-local-w-strictly-local", "proposition-w-local-components", "lemma-extremally-disconnected-covers", "proposition-splitting-ind-etale-covers", "theorem-existence-contractible-covers", "theorem-pro-etale-refinements-weakly-etale", "proposition-pro-etale-affines-form-basis", "lemma-w-contractible-affines-projective", "theorem-enough-affine-weakly-contractible-objects", "definition-weak-contractibility", "corollary-evaluation-weakly-contractible-objects", "proposition-exact-products", "proposition-milnor-sequence", "corollary-continuity-cohomology", "proposition-comparison-morphism-inverse-image", "theorem-classical-sheaves-essential-image", "lemma-acyclicity-pulled-back-injectives", "theorem-bounded-below-cohomology-comparison", "theorem-comparison-direct-images", "lemma-comparison-direct-images-compatibilities", "proposition-comparison-immersions", "proposition-locally-constant-sheaves-finite-presentation", "proposition-pro-etale-site-separably-closed", "lemma-comparison-completed-coefficients", "lemma-reduction-derived-nakayama", "definition-constructible-sheaves", "lemma-descent-finite-coefficient-field", "lemma-integral-models", "proposition-inverting-ell", "definition-underived-base-change-map", "definition-derived-base-change-map", "lemma-identity-pasting", "definition-pro-etale-base-change-map", "lemma-naturality-pasting-comparison", "theorem-comparison-over-henselian-pair-degree", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "lemma-finite-morphisms", "lemma-finite-cover-projective-space", "theorem-proper-base-change-classical-pro", "corollary-cohomology-geometric-fibres", "definition-projection-formula-map", "lemma-completed-ordinary-base-change", "proposition-proper-direct-image-constructible-complexes", "proposition-comparison-etale-derived-category", "lemma-inverse-image-tensor-product", "proposition-construction-independence-rf-shriek", "proposition-open-direct-image-preserves-finite", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "definition-change-of-coefficients-maps", "lemma-extension-scalars-preserves-dctf", "lemma-change-coefficients-direct-image", "proposition-six-operations-change-coefficients", "lemma-degree-zero-calculation", "lemma-reduction-curve-over-normal-base", "lemma-base-change-along-product-projection", "lemma-kunneth-field-coefficients", "proposition-sp-unique-adjoint", "definition-sp-scalar-extension", "lemma-perfect-complexes-geometric-point", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection", "theorem-chow-s-lemma-projective-form", "definition-relative-picard-functor", "theorem-riemann-roch-coherent-serre-duality", "lemma-coherent-base-change-invertible-sheaves", "theorem-picard-scheme-jacobian-over-separably", "corollary-torsion-jacobian-field-extension", "lemma-finite-direct-images", "lemma-cohomology-multiplicative-group", "proposition-p-torsion-smooth-proper-curve", "lemma-finite-morphisms-cohomology", "lemma-sheaves-finite-support-finite-morphisms", "lemma-kunneth-map-proper-direct-image", "lemma-finite-support-global-sections", "lemma-kunneth-map-slice"]
+++
We argue by induction on
$n=\dim(X_{\bar\eta}\times_{\bar\eta}Y_{\bar\eta})$, simultaneously for
all such traits.  Before slicing we need two reductions: global sections require [proper](stacks:01W1) families, and
bounding fibre dimensions after slicing requires flatness, so we
arrange both.  For properness, note first that the assertion is local on $X_s\times_kY_s$.  We may therefore pass to
[affine](stacks:01HW) neighbourhoods of the two factors, take projective closures
over $S$ and extend the coefficients by zero on their generic fibres.
By the base change isomorphism for nearby cycles along [open immersions](stacks:01IO),
the restriction of the new map is the original map, so we may assume
that $X$ and $Y$ are [projective](stacks:01W8).  For flatness, the base change isomorphism for
the [closed immersions](stacks:01IO) of the closures of their generic fibres, together with
invariance under nilpotent [thickenings](stacks:04EX), lets us also assume that they are
[reduced](stacks:01J0) with dense generic fibres, hence [flat](stacks:01U3)
over the trait.  Moreover, none of these reductions increases $n$.

Let $Q$ be the cone of (E.4). For [proper](stacks:01W1)
families, global sections of nearby cycles on the special fibre are
cohomology of the geometric generic fibre, so by the base change
isomorphism for the [proper](stacks:01W1) structure maps and
Lemma [lemma-kunneth-map-proper-direct-image], the map of global
complexes induced by $\Pi_{L,M}$ is the [ordinary Künneth isomorphism](@proposition-ordinary-external-kunneth)

$$
R\Gamma(X_{\bar\eta},L)\otimes_A^{\mathbf L}
R\Gamma(Y_{\bar\eta},M)
\xrightarrow{\sim}
R\Gamma(X_{\bar\eta}\times Y_{\bar\eta},L\boxtimes M),
$$

and therefore

$$
R\Gamma(X_s\times_kY_s,Q)=0.
\tag{E.5}
$$

By Lemma [lemma-finite-support-global-sections], $Q=0$ as soon as
$Q$ has finite support.  When $n=0$, the special fibres are
zero-dimensional by flatness, so the support is finite. Let $n>0$.
By Lemma [lemma-quasi-finite-coordinates], $X_s\times_kY_s$ is
covered by finitely many products $V_s\times W_s$ of [open subschemes](stacks:01IO)
with [quasi-finite](stacks:01TD) maps $b:V\to\mathbf A^q_S$ and $c:W\to\mathbf A^r_S$,
where $q+r\leq n$ and $\dim V_{\bar\eta}\leq q$,
$\dim W_{\bar\eta}\leq r$. The restriction of $Q$ to $V_s\times W_s$ is
the cone of $\Pi_{L|_V,M|_W}$. If $q+r<n$, it vanishes by the induction
hypothesis. By symmetry we may therefore
assume $q+r=n$ and $q>0$, and compose $b$ with one of
the coordinate projections $\mathbf A^q_S\to\mathbf A^1_S$. In the
notation of Lemma [lemma-kunneth-map-slice] for $V$, $W$ and this
map, the map $V'\to\mathbf A^q_S\times_{\mathbf A^1_S}S'=\mathbf
A^{q-1}_{S'}$ is a base change of $b$, hence [quasi-finite](stacks:01TD), and
therefore

$$
\dim V'_{\bar\eta'}\leq q-1,\qquad
\dim W'_{\bar\eta'}\leq r.
$$

By the induction hypothesis $\Pi_{L',M'}$ is an isomorphism. By
Lemma [lemma-kunneth-map-slice], the restriction of $Q$ over $s'$
is therefore zero. In other words, the support of $Q$ has no point over
the [generic point](stacks:004X) of this coordinate line in the special fibre. Its
image in that line is constructible and does not contain the [generic
point](stacks:004X), so it is a finite set of closed points.

We repeat this argument for each of the $q$ coordinates of $b$. After
interchanging the factors, we do the same for each of the $r$
coordinates of $c$; the analogue of Lemma [lemma-kunneth-map-slice]
with the roles of $X$ and $Y$ exchanged holds by symmetry of
$\boxtimes$. The support of $Q$ on $V_s\times W_s$ is then contained in
the inverse image under $b_s\times c_s$ of a finite set. This inverse
image is finite, because $b_s\times c_s$ is [quasi-finite](stacks:01TD). With finite
support, (E.5) and
Lemma [lemma-finite-support-global-sections] show that $Q=0$.
