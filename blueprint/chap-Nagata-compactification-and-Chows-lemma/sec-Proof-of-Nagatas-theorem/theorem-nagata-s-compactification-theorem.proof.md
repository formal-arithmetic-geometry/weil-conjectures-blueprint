+++
kind = "proof"
of = "theorem-nagata-s-compactification-theorem"
order = 1468
uses = ["lemma-schematic-closure-uniqueness", "proposition-compactifying-union-two-opens", "lemma-affine-covers-dense-intersection"]
+++
If $S$ is [Noetherian](stacks:01OV), we choose a cover as in
Lemma [lemma-affine-covers-dense-intersection] and argue by induction on the
unions $X_r=U_1\cup\cdots\cup U_r$. For $r=1$, the lemma gives a
[compactification](@definition-compactification-refinement) of $U_1$. If $X_r$ has a [compactification](@definition-compactification-refinement), we apply
Proposition [proposition-compactifying-union-two-opens] to
$M=X_{r+1}$, with $M_1=X_r$ and $M_2=U_{r+1}$. Each piece has a
[compactification](@definition-compactification-refinement), by induction and by the lemma. The overlap
$X_r\cap U_{r+1}$ is dense in $X_{r+1}$, since it contains the total
intersection, which contains all [generic points](stacks:004X) of $X$. Hence $X_{r+1}$
has a [compactification](@definition-compactification-refinement). The last union is $X$ itself, and taking the
schematic closure of $X$ makes the [compactification](@definition-compactification-refinement) dense.

Now let $S$ be a general qcqs [scheme](stacks:01IJ), and suppose first that $X\to S$
is [separated](stacks:01KK) and [of finite presentation](stacks:01TP). By absolute Noetherian
approximation we can write

$$
S=\varprojlim_i S_i
$$

with $S_i$ [Noetherian](stacks:01OV) and [affine](stacks:01S6) transition maps [Stacks, [01ZA](https://stacks.math.columbia.edu/tag/01ZA)].
Since $X\to S$ is [of finite presentation](stacks:01TP), it descends to a model
$X_i\to S_i$ for some $i$, and after increasing $i$ the model is
[separated](stacks:01KK) [Stacks, [01ZM](https://stacks.math.columbia.edu/tag/01ZM), [01ZQ](https://stacks.math.columbia.edu/tag/01ZQ)]. We then compactify this model by the [Noetherian](stacks:01OV) case and base change the [compactification](@definition-compactification-refinement) to $S$. The result is a [compactification](@definition-compactification-refinement), because [open immersions](stacks:01IO) and [proper](stacks:01W1) morphisms are stable under base change, and taking
the schematic closure of $X$ makes the result dense.

Finally, let $X\to S$ be [separated](stacks:01KK) [of finite type](stacks:01T1). By [Stacks, [01ZJ](https://stacks.math.columbia.edu/tag/01ZJ)],
there is a [closed immersion](stacks:01IO) $X\hookrightarrow X_0$ with $X_0\to S$
[separated](stacks:01KK) [of finite presentation](stacks:01TP). We compactify $X_0$ by the case
already proved, and take the schematic closure of $X$ in that
[compactification](@definition-compactification-refinement). This closure is [proper](stacks:01W1) over $S$. Its restriction to
the open $X_0$ is the [closed subscheme](stacks:01IO) $X$ itself, so $X$ is open in
the closure, and it is [schematically dense](stacks:01RB) there by
Lemma [lemma-schematic-closure-uniqueness].
