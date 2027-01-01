+++
kind = "proof"
of = "corollary-open-direct-image-over-field"
order = 587
uses = ["definition-underived-base-change-map", "lemma-identity-pasting", "lemma-naturality-pasting-comparison", "definition-torsion-sheaves", "lemma-acyclic-resolutions", "theorem-cohomology-curves", "lemma-finiteness-small-etale-topoi", "proposition-proper-base-change-projective-line", "theorem-proper-base-change-classical-pro", "theorem-generic-constructibility-base-change-rj", "theorem-smooth-base-change-classical-torsion", "proposition-sp-unique-adjoint", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "definition-relative-picard-functor", "lemma-finite-direct-images", "lemma-finite-morphisms-cohomology"]
+++
We argue on the [étale site](stacks:021B). The theorem gives the case of
$\Fell$-sheaves, and we pass to $\mathbf Z/\ell^r$-sheaves by
filtrations, to $A$-sheaves by forgetting the $A$-structure,
and to complexes by truncation.

For a [constructible](@definition-constructible-sheaves) $\Fell$-sheaf this is
Theorem [theorem-generic-constructibility-base-change-rj] with $S=\operatorname{Spec}k$. A
[constructible sheaf](@definition-constructible-sheaves) $F$ killed by $\ell^r$ has the finite filtration
$F\supset\ell F\supset\cdots\supset\ell^rF=0$. Its successive quotients
$\ell^iF/\ell^{i+1}F$ are [constructible](@definition-constructible-sheaves) and killed by $\ell$, that is,
[constructible](@definition-constructible-sheaves) $\Fell$-sheaves. Each short exact sequence in the filtration
is a triangle in the [derived category](stacks:05RU), and $Rj_*$ carries it to a
triangle. By induction on $r$, the long exact cohomology sequences of
these triangles give (6.22). The [base change maps](@definition-derived-base-change-map) form
morphisms between the resulting triangles, and they are isomorphisms by
the five lemma.

For a finite $\ell$-primary ring $A$, we apply this to the
underlying $\mathbf Z/\ell^r\mathbf Z$-sheaf and carry the
$A$-action along all maps. This is possible for two reasons. First,
$Rj_*:D^+(X_{\acute{e}t},A)\to D^+(Y_{\acute{e}t},A)$ commutes with the
forgetful functors to $D^+(-_{\acute{e}t},\mathbf Z/\ell^r\mathbf Z)$
[Stacks, [0D6J](https://stacks.math.columbia.edu/tag/0D6J)]. Second, an $A$-sheaf is [constructible](@definition-constructible-sheaves) if and only if
its underlying sheaf is. To see this, consider a stratum where the
underlying sheaf is [finite locally constant](stacks:093Q). There the action of each of
the finitely many elements of $A$ is a section of the [finite locally
constant](stacks:093Q) sheaf of endomorphisms, hence constant étale locally. Therefore
the $A$-module is [locally constant](stacks:093Q) on that stratum. Truncation triangles extend both
conclusions from sheaves to bounded [constructible complexes](@definition-constructible-sheaves).
