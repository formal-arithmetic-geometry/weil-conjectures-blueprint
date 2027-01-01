+++
id = "lemma-twisted-envelope"
kind = "lemma"
title = "Twisting and adding the dual"
order = 1280
lean = ["AlgebraicGeometry.WeilSheaf.LisseOnDenseOpen.isReal_realifiedKernel"]
uses = ["definition-ind-etale-pro-etale-weakly", "lemma-stability", "definition-small-pro-etale-site", "proposition-pro-etale-coverings", "proposition-topos-functoriality", "example-locally-constant-functions-w-local", "proposition-sp-unique-adjoint", "definition-weights", "proposition-weights-under-usual-operations", "definition-real-sheaves", "lemma-artin-schreier-character-sheaf"]
+++
Let $\mathcal A$ be [lisse](@definition-lisse-sheaves) and [pure](@definition-weights) of weight zero, and let $\mathcal L$
be [lisse](@definition-lisse-sheaves) of rank one with local eigenvalues of finite order. Then

$$
(\mathcal A\otimes\mathcal L)
\oplus(\mathcal A^\vee\otimes\mathcal L^{-1})
$$

is [real](@definition-real-sheaves) and [pure](@definition-weights) of weight zero, and its [extension by zero](stacks:03S3) along an
[open immersion](stacks:01IO) is [real](@definition-real-sheaves) as well.
