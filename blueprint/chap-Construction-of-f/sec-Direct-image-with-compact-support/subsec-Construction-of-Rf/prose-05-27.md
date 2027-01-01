+++
id = "prose-05-27"
kind = "hidden"
title = "Construction of $Rf_!$ (1)"
order = 501
+++
From now on, $\Lambda$ is any admissible coefficient ring.
Lemmas [lemma-uniform-bound-proper-direct-image] and [lemma-proper-direct-image-unbounded-complexes] only treat $E$ and $\overline{\mathbf Q}_\ell$, but we use them only through the fact that $Rp_*$ preserves direct
sums for [proper](stacks:01W1) $p$. For finite and integral coefficients this fact was proved separately, and the next proof collects the references.

[Proper base change](@theorem-proper-base-change-classical-pro) shows, by one and the same argument, that $Rp_*\circ j_!$
does not depend on the compactification and is compatible with
composition and base change. The comparison maps are maps out of an
[extension by zero](stacks:03S3) $j_!K$. They are therefore determined by their restriction to
$X$, where they are the identity. On the closed complement of $X$,
[proper base change](@theorem-proper-base-change-classical-pro) shows that both sides vanish, and so the map is an
isomorphism. For instance, if $h:Z'\to Z$ is [proper](stacks:01W1) and
$h^{-1}(X)=X$, then $Rh_*j'_!K$ restricted to $Z\setminus X$ is the direct
image of the restriction of $j'_!K$ to $Z'\setminus X$, which is zero.
Since [proper base change](@proposition-proper-direct-image-constructible-complexes) is only known on [$D^b_{\mathrm{ctf}}$](@definition-constructible-sheaves), we first show that all
the functors involved preserve direct sums, so that it suffices to check
isomorphisms on [$D^b_{\mathrm{ctf}}$](@definition-constructible-sheaves) (Lemma [lemma-checking-isomorphisms-constructible-complexes]).

That both factors of $Rp_*\circ j_!$ preserve the [localizing
categories](@definition-localizing-subcategory) comes from the definition of [$\Loc(D^b_{\mathrm{ctf}}(X,\Lambda))$](@definition-localizing-subcategory) in the following
form: if the objects of [$\Loc(D^b_{\mathrm{ctf}}(X,\Lambda))$](@definition-localizing-subcategory) with some property form
a triangulated subcategory that is closed under direct sums and contains
[$D^b_{\mathrm{ctf}}(X,\Lambda)$](@definition-constructible-sheaves), then every object of [$\Loc(D^b_{\mathrm{ctf}}(X,\Lambda))$](@definition-localizing-subcategory) has the
property.
