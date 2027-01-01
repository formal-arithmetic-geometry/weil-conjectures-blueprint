+++
id = "proposition-purity-vector-bundles"
kind = "proposition"
title = "Purity for vector bundles"
order = 741
lean = ["AlgebraicGeometry.Etale.nonempty_iso_rightDerivedUpperShriek_affineSpace"]
uses = ["definition-constructible-sheaves", "proposition-composition-open-restriction-compactifications-f", "definition-compactification-refinement", "lemma-schematic-closure-uniqueness"]
+++
Let $\pi:V\to S$ be a [vector bundle](stacks:062M) of rank $d$.
For $K\in D^b_{\mathrm{ctf}}(S_{\mathrm{pro}\acute{e}t},\mathbf Z/\ell^n\mathbf Z)$, the trace map induces an
isomorphism

$$
\pi^{*}K(d)[2d]\xrightarrow{\sim}\pi^{!}K.
$$
