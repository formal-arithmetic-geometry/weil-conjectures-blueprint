+++
kind = "proof"
of = "theorem-cohomology-curves"
order = 362
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-comparison-morphism-inverse-image", "lemma-cohomology-modules-underlying-abelian", "definition-underived-base-change-map", "definition-derived-base-change-map", "lemma-identity-pasting", "lemma-acyclic-resolutions", "lemma-finiteness-small-etale-topoi", "lemma-finite-morphisms", "proposition-sp-unique-adjoint", "lemma-proper-smooth-model", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-uniqueness-maps-dense-open", "definition-abelian-variety", "lemma-abelian-variety-commutative", "definition-tate-module", "definition-relative-picard-functor", "theorem-riemann-roch-coherent-serre-duality", "theorem-picard-scheme-jacobian-over-separably", "corollary-degree-jacobian", "corollary-torsion-jacobian-field-extension", "lemma-finite-direct-images", "lemma-cohomology-multiplicative-group", "proposition-cohomology-smooth-affine-curve", "proposition-p-torsion-smooth-proper-curve", "lemma-p-torsion-affine-curve-characteristic", "lemma-finite-morphisms-cohomology", "lemma-sheaves-finite-support-finite-morphisms", "lemma-normalization-constant-sheaf", "lemma-removing-finitely-many-points", "lemma-reduction-unipotent-local-system"]
+++
The proof is in Appendix [chap-Cohomology-of-torsion-sheaves-on-curves]. For a [smooth](stacks:01V5) [proper](stacks:01W1) [connected](stacks:004S) curve and $n$
invertible in $k$, one computes $H^q(C,\mu_n)$ with the Kummer
sequence and the Jacobian (Appendix [chap-The-Picard-scheme-of-a-curve]), while for $p$-primary
coefficients one uses the Artin–Schreier sequence instead. The case of
general [torsion](@definition-torsion-sheaves) sheaves is then reduced to these cases by [normalization](stacks:035N), removal of
finitely many points and a [finite](stacks:01WH) [étale](stacks:02GI) cover of degree prime to the
torsion order.
