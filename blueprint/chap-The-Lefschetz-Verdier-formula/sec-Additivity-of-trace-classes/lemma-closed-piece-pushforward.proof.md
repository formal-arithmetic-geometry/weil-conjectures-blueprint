+++
kind = "proof"
of = "lemma-closed-piece-pushforward"
order = 941
uses = ["proposition-etale-implications", "proposition-pro-etale-coverings", "proposition-pro-etale-affines-form-basis", "proposition-construction-independence-rf-shriek", "lemma-lift-correspondence-invariant-decomposition", "theorem-nagata-s-compactification-theorem"]
+++
The maps $\alpha$ and $\beta$ of
Definition [definition-pushforward-correspondence] are here

$$
c_2^*Ri_*M\xrightarrow{\eta_{i'}}
Ri'_*i'^*c_2^*Ri_*M
=Ri'_*c_{2Z}^*i^*Ri_*M
\xrightarrow{Ri'_*c_{2Z}^*\varepsilon_i}Ri'_*c_{2Z}^*M
$$

and the map $Ri'_*c_{1Z}^!M\to c_1^!Ri_*M$ adjoint to

$$
Rc_{1!}Ri'_*c_{1Z}^!M
=Ri_*Rc_{1Z!}c_{1Z}^!M\xrightarrow{Ri_*\varepsilon_{c_{1Z}}}Ri_*M.
$$

The exceptional adjoint of the [pushforward](@definition-pushforward-correspondence) is thus a map
$\widehat u_Z:\Theta Ri_*M\to Ri_*M$. After applying $i^*$ and the [base change](@proposition-composition-base-change-rf-shriek)
identity $i^*\Theta Ri_*M\simeq Rc_{1Z!}c_{2Z}^*M$, it becomes the
exceptional adjoint of $u_{|Z}$, which is $i^*\widehat u$ by
Lemma [lemma-lift-correspondence-invariant-decomposition](2).

Under $Rc_{1!}\dashv c_1^!$ the two sides of $u_Z\circ c_2^*(\eta)=c_1^!(\eta)\circ u$
correspond to $\widehat u_Z\circ\Theta\eta$ and $\eta\circ\widehat u$, two maps
$\Theta K\to K_Z=Ri_*M$. A map into $Ri_*M$ is determined by its adjoint under
$i^*\dashv Ri_*$. The adjoint of $\eta\circ\widehat u$ is $i^*\widehat u$, and by the
preceding paragraph, together with $i^*\Theta\eta$ being the isomorphism
$i^*\Theta K\simeq Rc_{1Z!}c_{2Z}^*M\simeq i^*\Theta Ri_*M$ given by [base change](@proposition-composition-base-change-rf-shriek) and
$i^*Ri_*\simeq\mathrm{id}$, so is the adjoint of $\widehat u_Z\circ\Theta\eta$. This proves the
compatibility.

For uniqueness, let $v$ be the difference of two such correspondences, so that
$\widehat v\circ\Theta\eta=0$. Applying $\Theta$ to the [localization triangle](@proposition-extension-zero-restriction-closed-subscheme), $\widehat v$
factors through $\Theta K_U[1]$, and every map $\Theta K_U[1]\to K_Z$ vanishes by the
proof of Lemma [lemma-lift-correspondence-invariant-decomposition]. Hence $\widehat v=0$
and $v=0$.
