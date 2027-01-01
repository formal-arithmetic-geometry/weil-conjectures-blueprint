+++
id = "prose-02-56"
kind = "hidden"
title = "Continuous cohomology (1)"
order = 191
+++
The comparison theorems above concern discrete coefficients, whereas the integral
and rational $\ell$-adic coefficient rings of Section [sec-Coefficient-rings]
are defined directly on the [pro-étale site](@definition-small-pro-etale-site), because the discrete [constant
sheaves](stacks:093Q) with the same values have the wrong cohomology
(Example [example-first-cohomology-finite-field]). The main result of
this section,
Proposition [proposition-continuous-cohomology-pro-etale-cohomology],
says that pro-étale cohomology with coefficients $\mathbf Z_\ell$ is
the classical continuous cohomology, that is, the [derived limit](stacks:08TC) of
cohomology with coefficients $\mathbf Z/\ell^n$.

The sheaf $\mathbf Z_{\ell,X}$ is the inverse limit of the [classical](@definition-classical-pro-etale-sheaves) sheaves
$(\mathbf Z/\ell^n)_X$, with surjective transition maps
(Lemma [lemma-comparison-completed-coefficients]). For such a limit,
the cohomology is the [derived limit](stacks:08TC) of the cohomology of the terms. When
the terms are [classical](@definition-classical-pro-etale-sheaves), this is continuous étale cohomology.
