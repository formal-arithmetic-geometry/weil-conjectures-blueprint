+++
id = "lemma-lift-correspondence-invariant-decomposition"
kind = "lemma"
title = "Lifting a correspondence to an invariant decomposition"
order = 937
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.openPieceCoeff_comp_map_counit", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.eq_openPieceCoeff_of_comp_map_counit", "AlgebraicGeometry.ProEtale.CondensedRing.homEquiv_symm_restrictedCoeffOfIsPullback", "AlgebraicGeometry.ProEtale.CondensedRing.Correspondence.pointOpenPieceCoeff_comp_map_counit"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "proposition-proper-direct-image-constructible-complexes", "lemma-inverse-image-tensor-product", "proposition-composition-base-change-rf-shriek", "theorem-f-shriek-ell-adic-coefficients", "proposition-six-operations-dctf", "proposition-sp-unique-adjoint", "definition-correspondence", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness", "lemma-passing-schematic-closure", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
Let $c:C\to X\times X$ be a [correspondence](@definition-correspondence), $i:Z\to X$ a [closed
immersion](stacks:01IO) with open complement $j:U\to X$, and suppose

$$
c_1^{-1}(Z)\subset c_2^{-1}(Z),
\qquad\text{equivalently }c_2^{-1}(U)\subset c_1^{-1}(U).
$$

Let $u$ be a [cohomological correspondence](@definition-correspondence) on $(X,K)$, and write
$K_U=j_!j^*K$ and $K_Z=Ri_*i^*K$ for the two pieces of the [localization
triangle](@proposition-extension-zero-restriction-closed-subscheme) $K_U\xrightarrow{\varepsilon}K\xrightarrow{\eta}K_Z$. Then:

1. there is a unique [cohomological correspondence](@definition-correspondence) $u_U$ on $(X,K_U)$
   with $c_1^!(\varepsilon)\circ u_U=u\circ c_2^*(\varepsilon)$; it is the [extension by
   zero](stacks:03S3) of the restriction of $u$ to $c_U$;
2. the restriction $u_{|Z}$ of $u$ to $c_Z$, the [cohomological correspondence](@definition-correspondence) on
   $(Z,i^*K)$ given by
   $c_{2Z}^*i^*K\simeq i'^*c_2^*K\xrightarrow{i'^*u}i'^*c_1^!K\to c_{1Z}^!i^*K$, the last
   map being the exceptional base change map, has exceptional adjoint
   $$
   Rc_{1Z!}c_{2Z}^*i^*K\simeq i^*\Theta K
   \xrightarrow{i^*\widehat u}i^*K.
   $$
