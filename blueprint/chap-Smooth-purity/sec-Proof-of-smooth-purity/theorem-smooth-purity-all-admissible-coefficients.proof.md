+++
kind = "proof"
of = "theorem-smooth-purity-all-admissible-coefficients"
order = 816
uses = ["definition-w-local-w-strictly-local", "lemma-extremally-disconnected-covers", "proposition-splitting-ind-etale-covers", "theorem-existence-contractible-covers", "theorem-pro-etale-refinements-weakly-etale", "proposition-pro-etale-affines-form-basis", "definition-weak-contractibility", "proposition-comparison-morphism-inverse-image", "theorem-classical-sheaves-essential-image", "theorem-bounded-below-cohomology-comparison", "proposition-comparison-immersions", "proposition-locally-constant-sheaves-finite-presentation", "lemma-reduction-derived-nakayama", "definition-constructible-sheaves", "lemma-descent-finite-coefficient-field", "lemma-integral-models", "definition-underived-base-change-map", "definition-derived-base-change-map", "lemma-identity-pasting", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "theorem-proper-base-change-classical-pro", "proposition-proper-direct-image-constructible-complexes", "proposition-comparison-etale-derived-category", "lemma-inverse-image-tensor-product", "proposition-forgetting-supports-composition", "proposition-composition-open-restriction-compactifications-f", "proposition-exceptional-inverse-image-smooth-morphism", "lemma-extension-scalars-preserves-dctf", "lemma-change-coefficients-compact-support", "lemma-change-coefficients-exceptional-inverse-image", "proposition-isomorphisms-reduce-finite-coefficients", "theorem-smooth-base-change-classical-torsion", "lemma-kunneth-one-identity-factor", "proposition-relative-dualizing-complex", "proposition-sp-unique-adjoint", "definition-sp-scalar-extension", "lemma-finite-direct-images", "lemma-finite-morphisms-cohomology"]
+++
We recall $\gamma_f$ for each kind of coefficient ring, prove the trace
normalization (1) first with finite and then with integral coefficients,
and cite (2)–(4).

*The isomorphisms $\gamma_f$.* For finite $A$ it is $\gamma_{f,A}$ of
Proposition [proposition-smooth-purity-finite-coefficients]. For $\mathcal O_E$
(and $\mathbf Z_\ell$) it is $R\varprojlim$ of the map on towers
(9.19), which is an isomorphism with target [$f^!$](@theorem-existence-exceptional-inverse-image) by
Proposition [proposition-sp-integral-adjunction]. For $E$ (and $\mathbf Q_\ell$) it is the
inverse of the counit-preserving isomorphism of
Proposition [proposition-sp-unique-adjoint] between [$f^!$](@theorem-existence-exceptional-inverse-image) and the right adjoint
of Proposition [proposition-sp-rational]. For $\overline{\mathbf Q}_\ell$ it is the
extension of scalars along $\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$ of the canonical integral
orientation $\gamma_{f,\mathbf Z_\ell}(\mathbf Z_{\ell,Y})$, followed by the tensor map
$\mu_K$ (Subsection [subsec-Field-coefficients]). In
every case, therefore, $\gamma_f$ is natural in $K$.

*Property (1), finite coefficients.* The orientation obtained from the
diagonal is built from the Kummer classes. On the chart $\mathbf A^1_Y$ it
agrees, up to the sign $-1$, with the one given by the adjunction in
coordinates, whose counit at the constant sheaf is [$\operatorname{Tr}_p$](@definition-trace-map-affine-line) (the
comparison following Proposition [proposition-relative-dualizing-complex]).
So $\varepsilon_p\circ Rp_!(\gamma_p)=-\operatorname{Tr}_p$, and
$\gamma^{\mathrm{std}}_p=-\gamma_p$ is normalized by $\operatorname{Tr}_p$.

*Property (1), integral and rational coefficients.* For
$\Lambda=\mathcal O_E$ we write $\phi=\varepsilon_p\circ Rp_!(\gamma^{\mathrm{std}}_p)$ as
$u\circ\operatorname{Tr}_p$ and show that $u=1$ by reducing modulo $\ell^n$.

First, the trace map [$\operatorname{Tr}_p$](@definition-trace-map-affine-line) of
(9.1) is an isomorphism, and this is what
makes $u$ well defined. Its reduction modulo $\ell$ is the trace map with
coefficients $\mathcal O_E/\ell$, because the trace of
Proposition [proposition-ell-adic-cycle-class-diagonal] lifts the
finite ones, and this reduction is an isomorphism. Indeed, it is obtained by
[extension of scalars](@definition-sp-scalar-extension) along the free map $\mathbf Z/\ell\to\mathcal O_E/\ell$
from the trace map with coefficients $\mathbf Z/\ell$, which is an
isomorphism (Section [sec-The-trace-map-of-affine-space]). So the cone $C$ of
[$\operatorname{Tr}_p$](@definition-trace-map-affine-line) has $C/\ell=0$, and hence
$C/\pi_E=(C/\ell)\otimes^{\mathbf L}_{\mathcal O_E/\ell}\mathcal O_E/\pi_E=0$.
Since the source and target of [$\operatorname{Tr}_p$](@definition-trace-map-affine-line) lie in
[$\Dbc(Y,\mathcal O_E)$](@definition-constructible-sheaves), the complex $C$ is [derived complete](@definition-derived-adic-completeness), and derived Nakayama
(Lemma [lemma-reduction-derived-nakayama]) gives $C=0$. Thus
$\phi=u\circ\operatorname{Tr}_p$ for a unique endomorphism $u$ of
[$\mathcal O_{E,Y}$](@lemma-comparison-completed-coefficients), that is, for an element
$u\in H^0(Y,\mathcal O_E)=\varprojlim_nH^0(Y,\mathcal O_E/\ell^n)$.

Next, we show that $u\equiv1$ modulo $\ell^n$ for every $n$, so that $u=1$.
The trace part of
Proposition [proposition-compatibility-purity-change-coefficients] for
$\mathcal O_E\to\mathcal O_E/\ell^n$ shows that the reduction of $\phi$
modulo $\ell^n$ is the corresponding map with coefficients
$\mathcal O_E/\ell^n$, which by the finite case equals the trace map with
these coefficients. This is also the reduction of [$\operatorname{Tr}_p$](@definition-trace-map-affine-line),
and that reduction is an isomorphism. Hence $u\equiv1$ modulo $\ell^n$.
For $E$ and $\overline{\mathbf Q}_\ell$ both sides are obtained from the integral ones by inverting
$\ell$, respectively by extending scalars along $\mathbf Z_\ell\to\overline{\mathbf Q}_\ell$.

*Properties (2)–(4).* These are
Propositions [proposition-compatibility-purity-base-change],
[proposition-compatibility-purity-composition]
and [proposition-compatibility-purity-change-coefficients].
