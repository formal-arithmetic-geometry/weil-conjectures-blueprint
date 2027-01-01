+++
id = "lemma-cohomology-multiplicative-group"
kind = "lemma"
title = "Cohomology of the multiplicative group"
order = 1576
lean = ["AlgebraicGeometry.IsCurve.rightDerived_globalSections_comparisonUpperStar_gmSheaf", "AlgebraicGeometry.IsCurve.sheafH_gmSheaf_of_smooth"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-comparison-morphism-inverse-image", "definition-relative-picard-functor"]
+++
For a [smooth](stacks:01V5) [separated](stacks:01KK) curve $C$ [of finite type](stacks:01T1) over an [algebraically
closed](stacks:09GQ) field, one has

$$
H^1(C,\nu_C^*\mathbf G_m)=\operatorname{Pic}(C),
\qquad
H^q(C,\nu_C^*\mathbf G_m)=0\quad(q\geq2).
$$

The identifications are natural under restriction and extension of
the [algebraically closed](stacks:09GQ) ground field. In particular
$\operatorname{Br}(C)=H^2(C_{\acute{e}t},\mathbf G_m)=0$.
