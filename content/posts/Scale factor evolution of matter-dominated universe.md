---
title: 'Why is $a \propto t^{2/3}$?'
plain_title: "Why is a propotional to t^(2/3)?"
date: 2026-12-05
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Scale factor evolution of matter-dominated
universe

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

Consider Friedmann equation :
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{r,0}}{a^4}+\frac{\Omega_{m,0}}{a^3}+\frac{\Omega_{curv}}{a^2}+\frac{\Omega_{\Lambda,0}}{a^0}\right).$$
If the universe contains matter only (what usually called Einstein-de Sitter universe), the equation simplify as
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{m,0}}{a^3}\right).$$
With $\Omega_{m,0}=1$, $$\begin{align*}
    \frac{\dot{a}^2}{a^2} &= H_0^2 \frac{1}{a^3}\\
    \dot{a}^2 &= \frac{H_0^2}{a} \\
    \left(\frac{da}{dt}\right)^2 &= \frac{H_0^2}{a} \\
    \frac{da}{dt} &= \frac{H_0}{\sqrt{a}}\\
    \sqrt{a} \, da &= H_0 \, dt \,.
\end{align*}$$

After integrating both sides, $$\begin{align*}
    \int \sqrt{a} \, da &= \int H_0 \, dt \\
    \frac{2}{3}a^{3/2} &= H_0 t \\
    a^{3/2} &= \frac{3}{2} H_0 t \\
    a &= \left(\frac{3}{2} H_0 t\right)^{2/3}. \tag{1}
\end{align*}$$

Scale factor $a$ of the universe now is 1, so it can be written
$$\begin{align*}
    a_0=1 &= \left(\frac{3}{2} H_0 t_0\right)^{2/3} \\   
    1 &= \frac{3}{2} H_0 t_0 \\
    \frac{1}{t_0} &= \frac{3}{2}H_0 \,. \tag{2}
\end{align*}$$ Putting this expression into (1), we get the desired
relation : $$a = \left(\frac{t}{t_0}\right)^{2/3}$$
$$\boxed{a\propto t^{2/3}}$$

This is a useful relation that works for matter-dominated universe. The
corresponding Hubble time can be seen from equation (2),
$$t_0=\frac{2}{3H_0}\,.$$
