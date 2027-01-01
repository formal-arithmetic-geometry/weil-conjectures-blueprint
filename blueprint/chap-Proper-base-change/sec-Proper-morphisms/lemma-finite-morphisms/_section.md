+++
id = "lemma-finite-morphisms"
kind = "lemma"
title = "Finite morphisms and base change"
order = 384
lean = ["AlgebraicGeometry.Etale.isIso_baseChangeMap_of_isFinite", "AlgebraicGeometry.Etale.isBaseChangeIso_of_isFinite"]
uses = ["definition-underived-base-change-map", "definition-derived-base-change-map"]
+++
Let $u:V\to W$ be [finite](stacks:01WH). The formation of $u_*$ on abelian sheaves
commutes with arbitrary base change: for every base change $W'\to W$, the
[underived base change map](@definition-underived-base-change-map) (4.2) is an
isomorphism. Consequently, for every constant coefficient ring
$\Lambda$, the [derived base change map](@definition-derived-base-change-map)
(4.3) is an isomorphism
for every $K\in D^+(V_{\acute{e}t},\Lambda)$.
