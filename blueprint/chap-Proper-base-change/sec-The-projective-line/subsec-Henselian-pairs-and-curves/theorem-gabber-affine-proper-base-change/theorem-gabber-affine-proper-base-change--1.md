+++
id = "theorem-gabber-affine-proper-base-change--1"
kind = "theorem"
title = "Henselian-pair cohomology"
order = 355001
aliases = ["bp-r108-1"]
lean = ["AlgebraicGeometry.Etale.bijective_cohomologyMap_of_henselianRing"]
uses = ["definition-ind-etale-pro-etale-weakly--1", "definition-ind-etale-pro-etale-weakly--3", "lemma-stability--1", "lemma-stability--2", "lemma-stability--6", "definition-small-pro-etale-site--1", "proposition-topos-functoriality--1", "proposition-comparison-morphism-inverse-image--1", "definition-underived-base-change-map--1", "definition-torsion-sheaves--1", "definition-torsion-sheaves--3", "lemma-acyclic-resolutions--1", "lemma-finiteness-small-etale-topoi--1", "lemma-finiteness-small-etale-topoi--2", "lemma-finite-morphisms--1", "definition-compactification-refinement--1", "lemma-schematic-closure-uniqueness--1", "lemma-uniqueness-maps-dense-open--1", "theorem-chow-s-lemma-projective-form--3", "lemma-finite-direct-images--1", "lemma-finite-morphisms-cohomology--2"]
+++
*Gabber's affine analogue of proper base change.*
If $(B,J)$ is a henselian pair and $G$ is a torsion abelian sheaf on
$\operatorname{Spec}(B)_{\acute{e}t}$, restriction induces

$$
H^q(\operatorname{Spec}B,G)
\xrightarrow{\sim}
H^q(\operatorname{Spec}(B/J),G|)
\qquad(q\geq0).
$$

This is [Stacks, [09ZI](https://stacks.math.columbia.edu/tag/09ZI)], and its proof is an effacement argument on affines.
