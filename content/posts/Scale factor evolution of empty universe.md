---
title: 'Why is $a \propto t$?'
plain_title: "Why is a propotional to t?"
date: 2026-12-05
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Scale factor evolution of empty (and flat)
universe

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

Consider Friedmann equation :
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{r,0}}{a^4}+\frac{\Omega_{m,0}}{a^3}+\frac{\Omega_{curv}}{a^2}+\frac{\Omega_{\Lambda,0}}{a^0}\right).$$
If the universe contains curvature only (sadly very empty), we found the
equation becomes
$$\left(\frac{\dot{a}}{a}\right)^2=H_0^2\left(\frac{\Omega_{curv}}{a^2}\right).$$
With $\Omega_{curv}$ equals to 1, meaning we only look at universe with
flat geometry, then $$\begin{align*}
    \frac{\dot{a}^2}{a^2} &= H_0^2\frac{1}{a^2} \\
    \dot{a}^2 &= H_0^2 \\
    \dot{a} &= H_0 \\
    \frac{da}{dt} &= H_0 \\
    da &= H_0\,dt\,.
\end{align*}$$

Now with relatively simpler integration, $$\begin{align*}
    \int da &= \int H_0\,dt \\
    a &= H_0t \,. \tag{1}
\end{align*}$$ Because the universe now is set to have $a=a_0=1$,
$$\begin{align*}
    1 &= H_0t_0 \\
    \frac{1}{t_0} &= H_0 \,.\tag{2}
\end{align*}$$ This can be inserted into equation (1) so that we found
$$a=\frac{t}{t_0}$$ $$\boxed{a\propto t}$$

Pretty much linear and simple, makes sense since in this case the
universe has literally nothing to make itself complicated. Now the
Hubble time for this empty universe is clear from equation (2) :
$$t_0=\frac{1}{H_0}\,.$$
