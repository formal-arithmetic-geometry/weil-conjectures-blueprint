+++
id = "situation-conventions"
kind = "hidden"
title = "Convention"
order = 309
+++
**Convention.** For proper base change, [schemes](stacks:01IJ) are arbitrary unless an additional
hypothesis is stated. The theorem concerns the [classical](@definition-classical-pro-etale-sheaves) part of
$D^+(T_{\mathrm{pro}\acute{e}t},\Lambda)$, for a discrete commutative ring $\Lambda$,
but the intermediate calculations (acyclicity, curves, [Chow's lemma](@theorem-chow-s-lemma-projective-form)) are made on
$T_{\acute{e}t}$, with abelian sheaves or modules over its discrete constant
ring. There we write $D^+(T_{\acute{e}t},\Lambda)$ for the bounded below [derived
category](stacks:05RU). Inverse image of étale sheaves along $u:S\to T$ is written
$u^*:\Sh(T_{\acute{e}t})\to\Sh(S_{\acute{e}t})$, as for module sheaves; it is exact,
and so is its extension to $D^+(T_{\acute{e}t},\Lambda)\to D^+(S_{\acute{e}t},\Lambda)$. The derived direct image is written $Ru_*$. Torsion always
means torsion of the underlying abelian sheaves.

[Proper base change](@theorem-proper-base-change-classical-pro) holds for torsion coefficients of every
characteristic. Accordingly, until Section [sec-Finite-coefficients], $\ell$
denotes an arbitrary prime, which may equal a residue
characteristic. From that section on, we return to the standing
[finite-type](stacks:01T1) hypotheses and the standing condition on $\ell$.
