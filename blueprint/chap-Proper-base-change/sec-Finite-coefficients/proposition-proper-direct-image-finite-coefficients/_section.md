+++
id = "proposition-proper-direct-image-finite-coefficients"
kind = "proposition"
title = "Proper direct image for finite coefficients"
order = 410
lean = ["AlgebraicGeometry.Etale.isBoundedConstructible_hasTorAmplitudeIn_rightDerivedLowerStar_of_proper"]
+++
Let $A$ be a finite admissible ring, and let $p:X\to Y$ be a [proper](stacks:01W1)
morphism of [separated](stacks:01KK) [schemes](stacks:01IJ) [of finite type](stacks:01T1) over $k$. Then $Rp_*$ maps
[$D^b_{\mathrm{ctf}}(X,A)$](@definition-constructible-sheaves) into [$D^b_{\mathrm{ctf}}(Y,A)$](@definition-constructible-sheaves). More precisely, if $C\in D^b_{\mathrm{ctf}}(X,A)$ has [Tor
amplitude](@definition-constructible-sheaves) in $[a,b]$ and $\operatorname{cd}_\ell(X_{\bar y})\leq d$ for all
[geometric points](stacks:03PO) $\bar y$ of $Y$, then $Rp_*C$ has [Tor amplitude](@definition-constructible-sheaves) in $[a,b+d]$.
