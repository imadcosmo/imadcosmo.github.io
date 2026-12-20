---
title: 'Where does the fluid equation comes from?'
date: 2026-12-19
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Adiabatic fluid equation in cosmology

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

We begin with one form of the first law of thermodynamics equation which
relates the change in internal energy and volume of a system,
$$dQ = dE + P \, dV \,,$$ with $dQ$ is the rate of change of the systems' total energy. If the expanding universe is our whole system, by
energy conservation we can safely assume adiabatic case, $dQ = 0$,
$$\begin{align*}
    0 &= dE + P \, dV \\
    0 &= \dot{E} + P\dot{V} \,.
\end{align*}$$

Now let's try rewriting the dotted variables. The change in volume can
be found by differentiating the spherical volume of the universe,
$$V = \frac{4}{3} \pi (r \cdot a(t))^3\,.$$ Here we indicates the
universes' growing radius by $R=r \cdot a(t)$, where $r$ is a fixed
radius at a certain time. So, $$\begin{align*}
    \dot{V} &= \frac{4}{3} \pi r^3 3 a^2 \dot{a} \\
    &= \left(\frac{4}{3} \pi r^3 a^3\right) 3 \frac{\dot{a}}{a} \\
    &= 3V\frac{\dot{a}}{a} \,.
\end{align*}$$ Meanwhile, the energy can be written as the volume times
energy density, $E=V(t) \cdot \varepsilon(t)$. Differentiating this with
product rule, $$\dot{E} = \dot{V} \varepsilon + V \dot{\varepsilon}\,,$$
and inserting our previous expression found for $\dot{V}$,
$$\begin{align*}
    \dot{E} &= \left(3V\frac{\dot{a}}{a}\right) \varepsilon + V \dot{\varepsilon} \\
    \dot{E} &= V \left(3\frac{\dot{a}}{a}\varepsilon + \dot{\varepsilon}\right) \,.
\end{align*}$$

Having found our two expression, we can finally insert them again to our
original equation, $$\begin{align*}
    0 &= \dot{E} + P\dot{V} \\
    0 &= V \left(3\frac{\dot{a}}{a}\varepsilon + \dot{\varepsilon}\right) + P \left(3V\frac{\dot{a}}{a}\right) \\
    0 &= V \left(\dot{\varepsilon} + 3\frac{\dot{a}}{a} \varepsilon + 3 \frac{\dot{a}}{a} P\right)\,.
\end{align*}$$ Since the universe must have a volume $V$, the terms in
parentheses must be 0. So at last, we get
$$\dot{\varepsilon} + 3\frac{\dot{a}}{a} \varepsilon + 3 \frac{\dot{a}}{a} P = 0$$
$$\boxed{\dot{\varepsilon} + 3\frac{\dot{a}}{a}(\varepsilon + P) = 0}$$
which now expresses the behavior of universes' scale factor with its
energy density and pressure contents.
