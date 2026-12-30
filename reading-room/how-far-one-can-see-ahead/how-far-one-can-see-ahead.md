# How far one can see ahead

## A pendulum that is no clock

A weight on a rod of length $\ell = 1$ {0.2..2} is let go at $\alpha = 100^\circ$ {5..179}. The law, and what is left of it when one writes $\varphi$ instead of $\sin \varphi$:

$$
\ddot{\theta} = -\frac{g}{\ell} \sin \theta, \quad \theta(0) = \alpha, \quad \dot{\theta}(0) = 0
$$

$$
\ddot{\varphi} = -\frac{g}{\ell} \varphi, \quad \varphi(0) = \alpha, \quad \dot{\varphi}(0) = 0
$$

Here $g = 9.81$, and the time is $t = 0$ {0..10}.

::: figure {plain x=-2.2..2.2 y=-1.3..1.3}
$O = (0, 0)$ {fixed quiet ""}
$P = \ell (\sin \theta(t), -\cos \theta(t))$ {red trace=0.6s ""}
$Q = \ell (\sin \varphi(t), -\cos \varphi(t))$ {blue ""}
$\overline{O P}$ {red}
$\overline{O Q}$ {blue thin}
1. $t \to 10$ {10s steady}
Red obeys the law. Blue obeys the shortened one.
:::

::: figure {x=0..10 y=-2.5..2.5}
$\theta(t)$ {red}
$\varphi(t)$ {blue}
$(t, \theta(t))$ {red}
$(t, \varphi(t))$ {blue}
:::

The swing takes longer the farther out it begins. How long is measured on the solution: a quarter of it has passed when the rod hangs straight down for the first time, $\theta(a) = 0, a \approx 0.5$. Beside it stands what an old integral says about the same time.

| $\alpha$ | $T = 4 a$ / s | $J = 4 \sqrt{\frac{\ell}{g}} \int_0^{\frac{\pi}{2}} \frac{1}{\sqrt{1 - \sin^2 \frac{\alpha}{2} \sin^2 u}} \, du$ / s |
| ---: | ---: | ---: |
| 10° |  |  |
| 45° |  |  |
| 90° |  |  |
| 135° |  |  |
| 170° |  |  |
| 179° |  |  |

The shortened law gives $2 \pi \sqrt{\frac{\ell}{g}} =$ for all of them.

## Two rods

Now a second weight hangs on the first. Nobody has to work out the angles: the two bodies fall, and the rods keep their length.

$$
\begin{aligned}
\ddot{A} &= (0, -g), & |O A| &= 1, & A(0) &= (1, 0), & \dot{A}(0) &= (0, 0) \\
\ddot{B} &= (0, -g), & |A B| &= 1, & B(0) &= (1, 1), & \dot{B}(0) &= (0, 0) \\
\ddot{C} &= (0, -g), & |O C| &= 1, & C(0) &= (1, 0), & \dot{C}(0) &= (0, 0) \\
\ddot{D} &= (0, -g), & |C D| &= 1, & D(0) &= (1, 1), & \dot{D}(0) &= (10^{-n}, 0)
\end{aligned}
$$

The second pair begins like the first, except for a push of $10^{-n}$ meters a second with $n = 6$ {1..12}. The time is $s = 0$ {0..20}.

::: figure {plain x=-3.6..3.6 y=-2.1..2.1}
$O = (0, 0)$ {fixed quiet ""}
$K = A(s)$ {blue ""}
$L = B(s)$ {blue "" trace=1s}
$M = C(s)$ {red ""}
$N = D(s)$ {red "" trace=1s}
$\overline{O K}$ {blue}
$\overline{K L}$ {blue}
$\overline{O M}$ {red}
$\overline{M N}$ {red}
1. $s \to 20$ {20s steady}
:::

::: figure {x=0..20 y=1e-13..10 logy}
$|B(t) - D(t)|$ {violet}
$10^{-n}$ {quiet}
$x = s$ {quiet}
How far apart they are. On this scale a straight line upwards means: ten times as much in every equal span of time.
:::

Where the figure says that a solution cannot be predicted any further, that is meant literally. The calculation is carried to about sixteen figures, and every second eats some of them. Beginning a thousand times more exactly buys a few seconds, not more.
