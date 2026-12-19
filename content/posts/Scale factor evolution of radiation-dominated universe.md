---
title: 'Why is $a \propto t^{1/2}$?'
plain_title: "Why is a propotional to t^(1/2)?"
date: 2026-12-04
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Scale factor evolution of radiation-dominated universe

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

Consider Friedmann equation :
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{r,0}}{a^4}+\frac{\Omega_{m,0}}{a^3}+\frac{\Omega_{curv}}{a^2}+\frac{\Omega_{\Lambda,0}}{a^0}\right).$$
If the universe contains radiation only, then the equation becomes
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{r,0}}{a^4}\right).$$
With $\Omega_{r,0}=1$ (you could think of this as universe is *fully*
made up of radiation), $$\begin{align*}
    \frac{\dot{a}^2}{a^2} &= H_0^2 \frac{1}{a^4} \\
    \dot{a}^2&=\frac{H_0^2}{a^2} \\
    \left(\frac{da}{dt}\right)^2 &= \frac{H_0^2}{a^2} \\
    \frac{da}{dt}&=\frac{H_0}{a} \\
    a\,da&=H_0\,dt \,.
\end{align*}$$

Next is to integrate, $$\begin{align*}
    \int a \, da &= \int H_0 \, dt \\
    \frac{1}{2}a^2 &= H_0 t \\
    a &= \sqrt{2H_0 t} \,. \tag{1}
\end{align*}$$ The scale factor of present universe is set as 1, that
makes $$\begin{align*}
    a_0 = 1 &= \sqrt{2H_0t_0} \\
    1 &= 2H_0t_0 \\
    \frac{1}{t_0} &= 2 H_0 \, . \tag{2}
\end{align*}$$

Substituting this back into (1), $$\begin{align*}
    a &= \sqrt{\frac{1}{t_0} t } \\
    a &= \left(\frac{t}{t_0}\right)^{1/2},
\end{align*}$$ and we get the ever useful relation for
radiation-dominated universe : $$\boxed{a\propto t^{1/2}}$$ What's
called the Hubble time (for this type of universe) is found in (2), $$t_0=\frac{1}{2H_0}\, .$$
