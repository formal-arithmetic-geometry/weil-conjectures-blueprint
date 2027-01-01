+++
id = "lemma-base-change-cone-x-z"
kind = "lemma"
title = "Base change for the cone of $\\tau_{X,Z}$"
order = 1635
lean = ["AlgebraicGeometry.ProEtale.CondensedRing.nonempty_specializationDefect_lowerStar_iso", "AlgebraicGeometry.ProEtale.CondensedRing.nonempty_specializationDefect_upperStar_iso", "AlgebraicGeometry.ProEtale.CondensedRing.isZero_specializationDefect_lowerStar_centreι", "AlgebraicGeometry.ProEtale.CondensedRing.nonempty_specializationDefect_lowerShriek_upperStar_iso", "AlgebraicGeometry.ProEtale.CondensedRing.nonempty_specializationDefect_lowerStar_iso_finiteCoefficient", "AlgebraicGeometry.ProEtale.CondensedRing.isZero_specializationDefect_lowerStar_centreι_finiteCoefficient", "AlgebraicGeometry.ProEtale.CondensedRing.nonempty_specializationDefect_lowerShriek_iso_finiteCoefficient"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "lemma-extremally-disconnected-covers", "proposition-comparison-morphism-inverse-image", "proposition-pro-etale-site-separably-closed", "corollary-finite-quotients-their-transition-maps", "lemma-inverse-image-coefficient-sheaves", "lemma-constructible-sheaves", "lemma-integral-models", "lemma-inverse-image-tensor-product", "definition-deformation-normal-bundle", "lemma-functoriality-deformation"]
+++
Let $f:X'\to X$ be a morphism of [separated](stacks:01KK) $k$-[schemes](stacks:01IJ) [of finite type](stacks:01T1),
let $Z'=f^{-1}Z$ schematically, and let $f_Z:Z'\to Z$ be the
restriction of $f$.  There are isomorphisms

$$
\begin{aligned}
C_{X,Z}(Rf_*L')&\simeq Rf_{Z*}C_{X',Z'}(L')
&&(f\text{ proper}),\\
C_{X',Z'}(f^*L)&\simeq f_Z^*C_{X,Z}(L)
&&(f\text{ smooth}).
\end{aligned}
$$

Moreover, $C_{X,Z}(i_*M)=0$ for every $M\in D^b_c(Z_{\acute et},A)$.
Consequently, writing $j:X\setminus Z\hookrightarrow X$, we have

$$
C_{X,Z}(j_!j^*L)\xrightarrow{\sim}C_{X,Z}(L).
$$
