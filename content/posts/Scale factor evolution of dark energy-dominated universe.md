---
title: 'Why is $a \propto e^t$?'
plain_title: "Why is a propotional to e^t?"
date: 2026-12-05
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Scale factor evolution of dark energy-dominated
universe

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

Consider Friedmann equation :
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{r,0}}{a^4}+\frac{\Omega_{m,0}}{a^3}+\frac{\Omega_{curv}}{a^2}+\frac{\Omega_{\Lambda,0}}{a^0}\right).$$
If the universe only contains $\Lambda$ (dark energy or cosmological
constant or whatever), the above equation becomes
$$\frac{\dot{a}^2}{a^2}=H_0^2\Omega_{\Lambda,0}\,.$$ Now with $\Lambda$
fully filling the universe, $\Omega_{\Lambda,0}=1$, $$\begin{align*}
    \frac{\dot{a}^2}{a^2} &= H_0^2 \\
    \dot{a}^2 &= H_0^2a^2 \\
    \dot{a} &= H_0a \\
    \frac{da}{dt} &= H_0a \\
    \frac{da}{a} &= H_0\,dt \,.
\end{align*}$$

We can use the recripocal integration here for a, $$\begin{align*}
    \int \frac{da}{a} &= \int H_0\,dt \\
    \ln{a} &= H_0t \,.
\end{align*}$$ Putting the expressions on both sides as exponent of $e$,
we get our result $$\begin{align*}
    e^{\ln{a}} &= e^{H_0t} \\
    a &= e^{H_0t}
\end{align*}$$ $$\boxed{a \propto e^t}$$ where in the second line we
have used one of logarithm properties.

The relation for this type of universe might seems the most different
than the other single-component variations. It has an interesting place
as it found its use especially in the discussion of cosmic inflation
models and the dark energy mystery that drives universes' accelerated
expansion today.
