+++
id = "definition-correspondence"
kind = "definition"
title = "Correspondences"
order = 904
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.support", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence", "AlgebraicGeometry.Etale.CohomologicalCorrespondence", "AlgebraicGeometry.Scheme.fixedScheme", "AlgebraicGeometry.Scheme.fixedSchemeProj", "AlgebraicGeometry.Scheme.fixedSchemeι", "AlgebraicGeometry.Scheme.instIsClosedImmersionFixedSchemeιOfIsSeparated", "AlgebraicGeometry.Etale.CohomologicalCorrespondence.fixedScheme", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.FixedLocus", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.FixedLocus.isPullback"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-composition-open-restriction-compactifications-f", "theorem-f-shriek-ell-adic-coefficients", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $X$ be a [separated](stacks:01KK) $k$-[scheme](stacks:01IJ) [of finite type](stacks:01T1). A *correspondence*
on $X$ is a morphism of $k$-[schemes](stacks:01IJ) $c=(c_1,c_2):C\to X\times_sX$ from a
[separated](stacks:01KK) $k$-[scheme](stacks:01IJ) [of finite type](stacks:01T1) (similarly over a base $S$). For $K\in D^b_{\mathrm{ctf}}(X,A)$, a
*cohomological correspondence* on $(X,K)$ is a morphism

$$
u:c_2^*K\longrightarrow c_1^!K.
$$

The *fixed locus* of $c$ is the [closed subscheme](stacks:01IO)

$$
\Fix(c)=C\times_{X\times X,\Delta_X}X,
\qquad i_c:\Fix(c)\longrightarrow C,\quad d_c:\Fix(c)\longrightarrow X,
$$

where $i_c$ and $d_c$ are the two projections.
