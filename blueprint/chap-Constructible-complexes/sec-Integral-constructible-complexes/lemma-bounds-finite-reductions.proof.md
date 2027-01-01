+++
kind = "proof"
of = "lemma-bounds-finite-reductions"
order = 229
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "lemma-extremally-disconnected-covers", "proposition-pro-etale-affines-form-basis", "proposition-comparison-morphism-inverse-image", "theorem-classical-sheaves-essential-image", "theorem-bounded-below-cohomology-comparison", "proposition-comparison-immersions", "proposition-locally-constant-sheaves-finite-presentation", "lemma-reduction-derived-nakayama", "proposition-comparison-etale-derived-category", "definition-sp-scalar-extension", "definition-compactification-refinement"]
+++
Everything about $K_n$ is obtained from $K_1$ by induction on $n$, using
that $K_n$ is an extension of $K_{n-1}$ by $K_1$. The Tor bound needs an
extra argument with minimal resolutions, and the bound on $K$ itself then
follows from the [Milnor sequence](@proposition-milnor-sequence).

The filtration of $\mathcal O_E/\pi_E^n$ by the powers of $\pi_E$ has
graded pieces $\mathbf F_E$. Tensoring its short exact sequences with
$K$ over [$\mathcal O_{E,X}$](@lemma-comparison-completed-coefficients), we get triangles
$K_1\to K_{n}\to K_{n-1}$, up to the identification
$\pi_E^{n-1}\mathcal O_E/\pi_E^n\simeq\mathbf F_E$. Moreover, complexes with
[constructible](@definition-constructible-sheaves) cohomology in $[a,b]$ are closed under extensions in
triangles, by the long exact cohomology sequence and the fact
that [constructible sheaves](@definition-constructible-sheaves) form a [weak Serre subcategory](stacks:02MO). Induction on $n$ now shows
that $K_n$ is bounded in $[a,b]$ with [constructible](@definition-constructible-sheaves) cohomology. Since [locally constant](stacks:093Q)
finite sheaves of modules also form a [weak Serre subcategory](stacks:02MO), the same
induction works on a fixed stratum, and a single [stratification](stacks:09Y1) works for
all $n$. By the comparison theorem for constructible sheaves
(Theorem [theorem-comparison-constructible-sheaves]), these finite sheaves and
complexes are [classical](@definition-classical-pro-etale-sheaves), that is, pulled back from the [étale site](stacks:021B).

For the Tor bound we use
$K_n\otimes^{\mathbf L}_{\mathcal O_E/\pi_E^n}\mathbf F_E\simeq K_1$.
At an étale [geometric point](stacks:03PO) $\bar x$, take a bounded above resolution of the
stalk of $K_n$ by finite free modules over the [Artinian](stacks:00J5) [local ring](stacks:07BI)
$\mathcal O_E/\pi_E^n$. Cancelling a two-term identity summand whenever
a differential matrix has a unit entry, we obtain a minimal resolution, whose
differentials have entries in $(\pi_E)$, so they vanish after
tensoring with $\mathbf F_E$. Since stalks commute with derived tensor
products, the minimal resolution tensored with $\mathbf F_E$ computes the
stalk of $K_1$ at $\bar x$, with zero differential. Its rank
in degree $q$ is therefore $\dim_{\mathbf F_E}H^q(K_1)_{\bar x}$. This vanishes
outside $[a,b]$, and we conclude that the stalk has a bounded finite free
resolution in $[a,b]$. Such a bound on stalks gives the same Tor bound on the
[étale site](stacks:021B), and Corollary [corollary-finite-tor-amplitude-under-comparison] carries
it to the [pro-étale site](@definition-small-pro-etale-site), for Tor against arbitrary sheaves of modules there.

By [completeness](@definition-derived-adic-completeness) $K=R\varprojlim K_n$, so the Milnor sequence
(2.2) gives the lower bound and the vanishing above
$b+1$. For $H^{b+1}(K)$ we use the top degree, where
$H^b(K_n)=H^b(K_{n+1})\otimes_{\mathcal O_E/\pi_E^{n+1}}\mathcal O_E/\pi_E^n$,
so the transition maps are epimorphisms. Their $R^1\varprojlim$ vanishes by the
last assertion of Proposition [proposition-milnor-sequence], and this means
that $H^{b+1}(K)=0$.
