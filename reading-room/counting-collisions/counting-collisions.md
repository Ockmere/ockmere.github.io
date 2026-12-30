# Counting collisions

## Two blocks and a wall

A small block stands before a wall. A large one, $M = 100$ {1..10000} times as heavy, slides toward it, and nothing rubs. How often does it clack until both slide away forever?

The law is as short as a law can be. Between two collisions nothing happens at all, and $c$ only counts:

$$
\begin{aligned}
\ddot{x} &= 0, \quad x(0) = 1, \quad \dot{x}(0) = 0 \\
\ddot{y} &= 0, \quad y(0) = 2, \quad \dot{y}(0) = -1 \\
\dot{c} &= 0, \quad c(0) = 0 \\
x &= 0 \Rightarrow \dot{x} \to -\dot{x}, \quad c \to c + 1 \\
y - x &= 0 \Rightarrow \dot{x} \to 2 V - \dot{x}, \quad \dot{y} \to 2 V - \dot{y}, \quad c \to c + 1 \\
V &= \frac{\dot{x} + M \dot{y}}{1 + M}
\end{aligned}
$$

The fourth line is the wall: the small block turns round. The fifth is the impact of the two blocks. Seen by someone who goes along with their common center of mass, at the speed $V$, both simply turn round. So their momentum and their energy together are the same before and after it. The time is $t = 0$ {0..12}.

::: figure {plain x=-0.3..9 y=-0.2..1.4}
$x = 0$ {thick ""}
$y = 0$ {thick ""}
$\operatorname{polygon}((x(t), 0), (x(t) - 0.3, 0), (x(t) - 0.3, 0.3), (x(t), 0.3))$ {red fill ""}
$\operatorname{polygon}((y(t), 0), (y(t) + 1, 0), (y(t) + 1, 1), (y(t), 1))$ {blue fill ""}
1. $t \to 12$ {12s steady}
:::

So far it clacked $c(t) =$ times, and all in all $c(100) =$ times.

## What stays and what goes to and fro

Seen over the time, the small block runs between the wall and the large one, faster and faster, until the large one has turned:

::: figure {x=0..6 y=0..4}
$x(t)$ {red "small"}
$y(t)$ {blue "large"}
$(t, y(t))$ {blue ""}
$(t, x(t))$ {red ""}
:::

Every impact moves energy from one block to the other. The sum does not notice:

$$
\begin{aligned}
K(t) &= \frac{\dot{x}(t)^2}{2} \\
L(t) &= \frac{M \dot{y}(t)^2}{2}
\end{aligned}
$$

At the beginning $K(0) + L(0) =$, and after all is over $K(100) + L(100) =$.

::: figure {x=0..6 y=0..60}
$K(t)$ {red "small"}
$L(t)$ {blue "large"}
$K(t) + L(t)$ {quiet dashed "both"}
:::

## The surprise

Now count for other blocks. Let $N(M) = c(100)$ be the number of clacks for the mass $M$.

| $m$ | $n = N(m)$ | $z = \frac{n}{\sqrt{m}}$ |
| ---: | ---: | ---: |
| 1 |  |  |
| 100 |  |  |
| 10000 |  |  |

$3$, $31$, $314$: blocks that slide without friction count the digits of $\pi =$. The reason is a circle. If one draws $\sqrt{M} \dot{y}$ against $\dot{x}$, the energy keeps the point on a circle, and every pair of clacks turns it by the same angle, $2 \arctan \frac{1}{\sqrt{M}}$. The clacking ends when the circle is used up.

::: figure {equal x=-11..11 y=-11..11}
$u^2 + v^2 = M$ {quiet dashed ""}
$(\dot{x}(t), \sqrt{M} \dot{y}(t)), 0 \le t \le 12$ {blue thick ""}
$(\dot{x}(t), \sqrt{M} \dot{y}(t))$ {red ""}
:::
