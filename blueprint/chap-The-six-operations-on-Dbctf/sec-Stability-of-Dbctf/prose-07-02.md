+++
id = "prose-07-02"
kind = "hidden"
title = "Stability of $\\Dctf$"
order = 624
+++
Pullback and tensor product are local, and they preserve the description
of a complex of [$D^b_{\mathrm{ctf}}$](@definition-constructible-sheaves) on the strata of a [stratification](stacks:09Y1) as
$\Lambda_S\otimes P$ with $P$ perfect. The direct images and internal Hom
are not local. For the direct images a compactification $f=pj$ helps.
Since $Rf_*=Rp_*Rj_*$, it suffices to know proper direct image and direct
image along an [open immersion](stacks:01IO). Internal Hom hides both of these
operations and also [$f^!$](@theorem-existence-exceptional-inverse-image). For an [open immersion](stacks:01IO) $j$ we have
$\cHom(j_!\Lambda,K)=Rj_*j^*K$, and for a [closed immersion](stacks:01IO) $i$ we have
the formula $\cHom(i_*\Lambda,K)\simeq i_*i^!K$ recalled at the beginning
of this chapter. If $a$ is the [locally closed immersion](stacks:01IO) of a
stratum and $P$ is a [perfect complex](stacks:08G5) on it, the formula

$$
\cHom(a_!P,K)\simeq Ra_*\bigl(P^\vee\otimes^{\mathbf L}a^!K\bigr)
$$

combines the two. Every [constructible complex](@definition-constructible-sheaves) is built from objects
$a_!P$ by finitely many cones. By this formula, internal Hom is therefore
expressed through $Ra_*$, [$a^!$](@theorem-existence-exceptional-inverse-image) and tensor products. This is one reason we
needed [$f^!$](@theorem-existence-exceptional-inverse-image) on [$D^b_{\mathrm{ctf}}$](@definition-constructible-sheaves) first. The result is Proposition [proposition-six-operations-dctf].
