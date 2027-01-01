+++
id = "corollary-torsion-jacobian-field-extension"
kind = "corollary"
title = "Torsion of the Jacobian and field extension"
order = 1561
lean = ["AlgebraicGeometry.Scheme.Hom.pic_proper_ntorsion", "AlgebraicGeometry.Scheme.surjective_pow_picardZero"]
uses = ["definition-abelian-variety", "lemma-abelian-variety-commutative", "theorem-picard-scheme-jacobian-over-separably"]
+++
Let $k$ be [algebraically closed](stacks:09GQ), let $C/k$ be a [smooth](stacks:01V5) [proper](stacks:01W1)
[connected](stacks:004S) curve of [genus](stacks:0BY7) $g$, and let $n>0$ be invertible in $k$.
Then there is a noncanonical isomorphism

$$
J(C)[n](k)\simeq(\mathbf Z/n\mathbf Z)^{2g}.
$$

For every [algebraically closed](stacks:09GQ)
extension $k'/k$, the natural map

$$
J(C)[n](k)\longrightarrow J(C_{k'})[n](k')
$$

is an isomorphism. Multiplication by $n$ on [$J(C)(k)$](@theorem-picard-scheme-jacobian-over-separably) is
surjective, and consequently

$$
\operatorname{Pic}(C)[n]=J(C)[n](k),
\qquad
\operatorname{Pic}(C)/n\operatorname{Pic}(C)
\xrightarrow[\deg]{\ \sim\ }\mathbf Z/n\mathbf Z.
$$
