+++
id = "prose-02-07"
kind = "hidden"
title = "w-local and w-contractible rings (1)"
order = 42
+++
To compute limits of sheaves by taking sections, we want objects over
which every cover splits, so that sheafification changes nothing there.
On the [étale site](stacks:021B) the spectrum of a [strictly henselian](stacks:04GF) [local ring](stacks:07BI),
such as the étale [local ring](stacks:07BI) of a [variety](stacks:020D) at a [geometric point](stacks:03PO), has
this property, but such spectra do not cover $X$. Instead, the rings we need are
families of [strictly henselian](stacks:04GF) [local rings](stacks:07BI) over a [profinite set](stacks:08ZX) of
components. Moreover, we require this set to be [extremally disconnected](stacks:08YI), which means
that the closure of every open subset is open, because under this condition a cover
splits. Namely, over each component of $\operatorname{Spec}(R)$ we choose a
component of the cover lying above it, and extremal disconnectedness lets us
make this choice continuously. The model case is the ring of locally
constant functions from a [profinite set](stacks:08ZX) to a separably closed field
(Example [example-locally-constant-functions-w-local]), which is a family
of copies of one field indexed by the [profinite set](stacks:08ZX). Below we define these
rings, the w-contractible rings, by a hierarchy of local conditions, and we show that every
ring has a [faithfully flat](stacks:00HB) [ind-étale](@definition-ind-etale-pro-etale-weakly) cover by one of them
(Theorem [theorem-existence-contractible-covers]).

Recall that [spectral spaces](stacks:08YG) are [quasi-compact](stacks:005A) and sober, with a basis
of [quasi-compact](stacks:005A) opens closed under finite intersections, and that the space of
[connected components](stacks:004S) of a [spectral space](stacks:08YG) is profinite.
