---
title: 'Why is $a \propto t^{\frac{2}{3(1+w)}}$?'
plain_title: "Why is a propotional to t^(2/3(1+w))?"
date: 2026-12-21
tags: ["cosmology", "derivation", "[why]"]
---
**Alternative Title** : Scale factor evolution of single-component
universe

**Series** : [Why is it like that?](https://imadcosmo.github.io/posts/why-is-it-like-that/)

Not restricting on what the content of our universe is called, we can
find scale factor solution for general equation of state parameter $w$.
We consider Friedmann equation for single-component universe taking the
form of
$$\left(\frac{\dot{a}}{a}\right)^2=\frac{8 \pi G}{3c^2}\varepsilon (a)\,.$$
Using
[$\varepsilon (a) = \varepsilon_0 a^{-3(1+w)}$](https://imadcosmo.github.io/posts/energy-density-evolution-with-scale-factor-and-equation-of-state-parameter/),
$$\begin{align*}
    \left(\frac{\dot{a}}{a}\right)^2 &=\frac{8 \pi G}{3 c^2} \varepsilon_0 a^{-3-3w} \\
    \dot{a}^2 &= \frac{8 \pi G}{3c^2} a^{-1-3w} \,. \tag{1}
\end{align*}$$ We save above equation in our pocket and step aside for a
bit.

Now, we start again by making a guess that $a$ is related to $t$ by some
power $q$, $$a \propto t^q. \tag{2}$$ For example, [$q$ is equals to
$1/2$](https://imadcosmo.github.io/posts/scale-factor-evolution-of-radiation-dominated-universe/)
if this component filling out the whole universe is radiation, and [$q$
equals to
$2/3$](https://imadcosmo.github.io/posts/scale-factor-evolution-of-matter-dominated-universe/)
if it is heavy matter. Now let's try to find the general value for this
$q$. We can take derivation of the above expression with respect to
time, $$\dot{a} = q t^{q-1}$$ and then squaring both sides to get
$$\dot{a}^2=q^2 t^{2q-2}\,. \tag{3}$$ We should realize that this is
equals to equation (1), they are describing the same thing.

Meanwhile, inserting our definition in (2) into the $a$ term in equation
(1), we get the expression $$(t^q)^{-1-3w}$$ $$t^{q(-1-3w)} \,.\tag{4}$$
We are now allowed to match the power in (4) with the ones we found
previously in (3), which gives us $$\begin{align*}
    q(-1-3w) &= 2q-2 \\
    q(-1-3w-2) &= -2 \\
    q(-3 - 3w) &= -2 \\
    -q \cdot 3(1 + w) &= -2 \\
    q &= \frac{2}{3(1 + w)} \,.\tag{5}
\end{align*}$$ Great! We have found the value of our $q$ hypothesis.
From our guess then we can conclude that
$$\boxed{a \propto t^{\frac{2}{3(1+w)}}}$$ Some examples of $w$ to try
to insert here are $w=0$ for matter and $w=1/3$ for radiation, it should
results in the power value mentioned earlier. But now we can also know the evolution of $a$ if instead the universe is made up of component with $w=-1/3$, or $w=1/9$, or any other $w$ value really.

For the quest to find the corresponding (general) Hubble time, we can
start by writing
$$\frac{a}{a_0} = \left(\frac{t}{t_0}\right)^{\frac{2}{3(1+w)}} .$$ To
make differentiation easier, we can set $n=\frac{2}{3(1+w)}$. And since
the present scale factor, $a_0$, is 1, we can rewrite as
$$a = \left(\frac{t}{t_0}\right)^n . \tag{6}$$ By differentiating this
we get
$$\dot{a} = \frac{n}{t_0} \left(\frac{t}{t_0}\right)^{n-1}\,, \tag{7}$$
and dividing (7) by (6), we get the below expression
$$\frac{\dot{a}}{a} = \frac{n}{t_0} \left(\frac{t}{t_0}\right)^{-1} = \frac{n}{t}\,.$$
But $\dot{a}/a$ is no other than the Hubble parameter, $H$. Substituting
back $n$ as well, our equation becomes $$\begin{equation*}
    H(t) = \frac{2}{3(1+w)t} ,
\end{equation*}$$ and for our present universe, $$\begin{align*}
    H_0 &= \frac{2}{3(1+w)t_0} \\
    t_0 &= \frac{2}{3(1+w)H_0} \,.
\end{align*}$$ This last expression is the Hubble time for
single-component universe with a general $w$ and known Hubble constant
$H_0$
