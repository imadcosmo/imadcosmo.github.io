---
title: 'Why is $\varepsilon = \varepsilon_0 a^{-3(1+w)}$?'
plain_title: "Why is epsilon equals to epsilon_zero times a^(-3(1+w))?"
date: 2026-12-20
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Energy density evolution with scale factor and equation of state parameter

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

The equation of state relates the pressure and energy density contents
of the universe, $$P = w\cdot\varepsilon\,,$$ where $w$ would be a
constant that differs depending on the content types. For example,
photons or any relativistic radiation have $w\approx1/3$, so the
presence of them contribute to the pressure inside the universe.
Meanwhile heavy matter have $w\approx0$, and the pressure that comes
from this type of components are negligible.

We can substitute the above equation into the $P$ term in [fluid
equation](https://imadcosmo.github.io/posts/adiabatic-fluid-equation-in-cosmology/),
$$\begin{align*}
    \dot{\varepsilon} + 3\frac{\dot{a}}{a}(\varepsilon + P) &= 0 \\
    \dot{\varepsilon} + 3\frac{\dot{a}}{a}[\varepsilon + (w \varepsilon)] &= 0 \\
    \dot{\varepsilon} + 3\frac{\dot{a}}{a}\varepsilon(1 + w) &= 0 \\
    \dot{\varepsilon} &= - 3\frac{\dot{a}}{a}\varepsilon(1 + w) \,.
\end{align*}$$ By expressing the dotted terms in $d/dt$, we can found
that we can eliminate $dt$ from both sides, $$\begin{align*}
    \frac{d\varepsilon}{dt} &= - 3\frac{1}{a}\frac{da}{dt}\varepsilon(1 + w) \\
    \frac{d\varepsilon}{\varepsilon} &= - 3\frac{da}{a}(1 + w) \,.
\end{align*}$$ Integrating this from initial energy density
($\varepsilon_0$) and scale factor ($a_0=1$) to the final one
($\varepsilon$ and $a$), $$\begin{align*}
    \int_{\varepsilon_0}^{\varepsilon} \frac{d\varepsilon'}{\varepsilon'} &= -3 (1+w)\int_{1}^a \frac{da'}{a'} \\
    \ln{(\varepsilon)} - \ln{(\varepsilon_0)} &=-3(1+w) \ln{(a)} \\
    \ln{\left(\frac{\varepsilon}{\varepsilon_0}\right)} &= \ln{(a)^{-3(1+w)}} \,.
\end{align*}$$ Writing both sides' expression as exponential factor and
using logarithm property we get $$\begin{align*}
    e^{\ln{(\varepsilon / \varepsilon_0)}} &= e^{\ln{(a)^{-3(1+w)}}} \\
    \frac{\varepsilon}{\varepsilon_0} &= a^{-3(1+w)}
\end{align*}$$ $$\boxed{\varepsilon=\varepsilon_0 a^{-3(1+w)}}$$ which
is our desired equation.

By instead inserting equation of state that contains more than one type
of components, $$P=w_i \varepsilon_i$$ (for example universe with
radiation and dark energy would have
$P=\frac{1}{3}\varepsilon_r + (-1) \varepsilon_\Lambda$), we get the
familiar looking relation for each energy density component
$$\varepsilon_i = \varepsilon_{i,0} a^{-3(1+w_i)}\,.$$
