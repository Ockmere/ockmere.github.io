# A book in the air

Throw a book into the air so that it spins. About its longest and its shortest axis that goes well. About the middle one it never does: after half a turn or two the book flips over, however carefully it was thrown.

## The law

A body that nothing acts on keeps its spin, but the axis moves inside the body. Along the three axes of the book the spins are $p$, $q$ and $r$, and Euler's equations say how each of them is changed by the two others:

$$
\begin{aligned}
I_1 \dot{p} &= (I_2 - I_3) q r, & p(0) &= p_0 \\
I_2 \dot{q} &= (I_3 - I_1) r p, & q(0) &= q_0 \\
I_3 \dot{r} &= (I_1 - I_2) p q, & r(0) &= r_0
\end{aligned}
$$

The book has the edges $\ell_1 = 3$ {0.5..4}, $\ell_2 = 2$ {0.5..4} and $\ell_3 = 0.6$ {0.1..4}, and for each unit of its mass

$$
I_1 = \frac{\ell_2^2 + \ell_3^2}{12} =
$$

$$
I_2 = \frac{\ell_1^2 + \ell_3^2}{12} =
$$

$$
I_3 = \frac{\ell_1^2 + \ell_2^2}{12} =
$$

It is thrown with a spin of $q_0 = 6$ {-8..8} about the middle axis, and a very little about the two others, $p_0 = 0.05$ {-8..8} and $r_0 = 0$ {-8..8}.

## What it does

Three arrows $A$, $B$ and $C$ are fixed to the book along its axes. They turn with it, and that is all the calculation needs to know of its position:

$$
\begin{aligned}
\dot{A} &= r(t) B - q(t) C, & A(0) &= (1, 0, 0) \\
\dot{B} &= p(t) C - r(t) A, & B(0) &= (0, 1, 0) \\
\dot{C} &= q(t) A - p(t) B, & C(0) &= (0, 0, 1)
\end{aligned}
$$

The time is $t = 0$ {0..12}.

::: figure {space x=-2..2 y=-2..2 z=-2..2 plain}
$U = -\frac{\ell_1}{2} A(t) - \frac{\ell_2}{2} B(t) - \frac{\ell_3}{2} C(t)$ {hidden}
$\operatorname{box}(U, U + \ell_1 A(t), U + \ell_2 B(t), U + \ell_3 C(t))$ {blue ""}
$N = 1.8 B(t)$ {red trace=3s ""}
$\overline{(0, 0, 0) N}$ {red ""}
1. $t \to 12$ {24s steady}
At half speed. The red pin is the middle axis of the book.
:::

::: figure {x=0..12 y=-8..8}
$p(t)$ {amber}
$q(t)$ {red}
$r(t)$ {blue}
$x = t$ {quiet}
The spin about the three axes of the book. The middle one changes its sign again and again.
:::

Give the greatest spin to another axis, with only a little for the middle one, and the book turns quietly for ever.

## What stays

Two quantities never change: the energy and the amount of spin as it is seen from outside.

$$
E(t) = \frac{I_1 p(t)^2 + I_2 q(t)^2 + I_3 r(t)^2}{2}
$$

$$
L(t) = I_1 p(t) A(t) + I_2 q(t) B(t) + I_3 r(t) C(t)
$$

| $t_1$ | $E_1 = E(t_1)$ | $L_1 = \lvert L(t_1) \rvert$ | $\delta = \lvert L(t_1) - L(0) \rvert$ | $\epsilon = \lvert A(t_1) \rvert - 1$ |
| ---: | ---: | ---: | ---: | ---: |
| 0 |  |  |  |  |
| 4 |  |  |  |  |
| 12 |  |  |  |  |
| 40 |  |  |  |  |

Nobody told the calculation about them. What is left in the last two columns is the error it has made.

The spins move on the line that has both the right energy and the right amount of spin. Around the first and the third axis these lines are small closed loops: a small error stays small. Through the middle axis runs a crossing, and from there every line leads far away.

::: figure {space x=-9..9 y=-9..9 z=-9..9}
$\frac{I_1 x^2 + I_2 y^2 + I_3 z^2}{2} = E(0)$ {quiet clear ""}
$(p(u), q(u), r(u)), 0 \le u \le 12$ {red thick ""}
$(p(t), q(t), r(t))$ {blue ""}
All spins of the same energy, and among them the way of this one.
:::
