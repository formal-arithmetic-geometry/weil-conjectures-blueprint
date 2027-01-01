+++
kind = "proof"
of = "lemma-lift-correspondence-invariant-decomposition"
order = 938
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "proposition-pro-etale-affines-form-basis", "proposition-construction-independence-rf-shriek"]
+++
By the hypothesis $c_1^{-1}(Z)\subset c_2^{-1}(Z)$, [base change](@proposition-composition-base-change-rf-shriek) of
[$Rc_{1!}$](@proposition-construction-independence-rf-shriek) along $i$, and the adjunction $i^*\dashv Ri_*$, we have

$$
i^*\Theta K_U=0,\qquad
R\operatorname{Hom}_X(\Theta K_U,K_Z)
\simeq R\operatorname{Hom}_Z(i^*\Theta K_U,i^*K)=0.
$$

The second vanishing is that of the whole mapping complex, including
all shifts. Applying $\operatorname{Hom}(\Theta K_U,-)$ to the [localization
triangle](@proposition-extension-zero-restriction-closed-subscheme), composition with $\varepsilon$ is therefore a bijection
$\operatorname{Hom}(\Theta K_U,K_U)\to\operatorname{Hom}(\Theta K_U,K)$. So the composite
$\Theta K_U\xrightarrow{\Theta\varepsilon}\Theta K\xrightarrow{\widehat u}K$ factors through
$\varepsilon$ by a unique map $\widehat u_U:\Theta K_U\to K_U$. Under the adjunction
$Rc_{1!}\dashv c_1^!$ the maps $\varepsilon\circ\widehat u_U$ and
$\widehat u\circ\Theta\varepsilon$ correspond to $c_1^!(\varepsilon)\circ u_U$ and
$u\circ c_2^*(\varepsilon)$, where $u_U$ is adjoint to $\widehat u_U$; this proves the
existence and uniqueness in (1). By [base change](@proposition-composition-base-change-rf-shriek) for the [open immersion](stacks:01IO)
$j$, $\Theta K_U\simeq j_!Rc_{1U!}c_{2U}^*j^*K$, and the [extension by zero](stacks:03S3) of the
restriction of $u$ to $c_U$ is compatible with $\varepsilon$, so by uniqueness it is $u_U$.

For (2), [base change](@proposition-composition-base-change-rf-shriek) for the cartesian square formed by $i'$, $c_1$, $c_{1Z}$ and
$i$, together with nilpotent invariance (which lets us use the [reduced](stacks:01J0)
[scheme](stacks:01IJ) $C_Z$) and $c_2\circ i'=i\circ c_{2Z}$, gives

$$
i^*\Theta K\simeq Rc_{1Z!}i'^*c_2^*K\simeq Rc_{1Z!}c_{2Z}^*i^*K.
$$

The exceptional base change map $i'^*c_1^!K\to c_{1Z}^!i^*K$ is the transpose of
$Rc_{1Z!}i'^*c_1^!K\simeq i^*Rc_{1!}c_1^!K\xrightarrow{i^*\varepsilon_{c_1}}i^*K$. Transposing
the composite defining $u_{|Z}$ under $Rc_{1Z!}\dashv c_{1Z}^!$ therefore gives
$i^*(\varepsilon_{c_1}\circ Rc_{1!}(u))=i^*\widehat u$, read through the isomorphism above.
