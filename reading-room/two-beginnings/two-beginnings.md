# Two beginnings, almost alike

Three equations, no chance anywhere in them, and yet nobody can say what they will do in a minute. Edward Lorenz found this in 1961, when he typed in a number again and left out its last digits.

## Three numbers for the air

A layer of air is heated from below. In a drastic simplification its motion is three numbers: how fast it turns, $X$, and two that say how the warmth is spread, $Y$ and $Z$. How strongly it is heated is $\rho = 28$ {0..32}.

$$
\begin{aligned}
\dot{X} &= 10 (Y - X), & X(0) &= 1 \\
\dot{Y} &= X (\rho - Z) - Y, & Y(0) &= 3 \\
\dot{Z} &= X Y - \frac{8}{3} Z, & Z(0) &= 18
\end{aligned}
$$

::: figure {x=0..25 y=-22..22}
$X(t), 0 \le t \le 25$ {red}
How fast the air turns, and which way.
:::

::: when $\rho < 1$

[Nothing is heated enough to move.](ockmere:when \rho > 0)[There is no heat at all.](ockmere:otherwise) Whatever the air does at the beginning, it comes to rest.

::: or when $1 < \rho < 13.926$

The air begins to turn, and it soon turns evenly. It could as well turn the other way: there are two such states, at $X = \pm \sqrt{\frac{8}{3} (\rho - 1)}$, which is $\sqrt{\frac{8}{3} (\rho - 1)} =$.

::: or when $13.926 \le \rho \le 24.06$

It still comes to an even turning, but it can wander about for a long time before. Which of the two ways it chooses can no longer be seen at once.

::: or when $\rho > 24.74$

The even turning is still a solution, but every disturbance of it grows. The air turns one way for a while, then the other way, and no two stretches are alike.

::: otherwise

This is the border between two kinds of behavior. Which one comes can depend on the beginning, and it can take very long.

:::

Try [little heat](ockmere:\rho=0.5), [some](ockmere:\rho=10), [more](ockmere:\rho=20) and [much](ockmere:\rho=28).

## A second beginning

Now the same air once more. It begins at $X = 1 + d$, where $d = 10^{-m}$ and $m = 3$ {1..8} is the number of digits that are right.

$$
\begin{aligned}
\dot{U} &= 10 (V - U), & U(0) &= 1 + 10^{-m} \\
\dot{V} &= U (\rho - W) - V, & V(0) &= 3 \\
\dot{W} &= U V - \frac{8}{3} W, & W(0) &= 18
\end{aligned}
$$

::: figure {x=0..25 y=-22..22}
$X(t), 0 \le t \le 25$ {red}
$U(t), 0 \le t \le 25$ {blue}
Red begins at $1$, blue almost there.
:::

::: question Red and blue agree for some time and then part. With three more digits, so with a beginning that is known a thousand times better, how much longer do they agree?

- [ ] A thousand times longer.
- [ ] About twice as long.
- [x] A few units of time longer, and always the same amount for each digit.

::: hint

Set $m$ to $2$, then to $4$, and see how far the place moves where the curves part.

::: right

Each digit buys something like two and a half units of time. This is the whole trouble with weather forecasts.

::: wrong

Look at the next figure: it shows the difference itself.

:::

How far apart they are, counted in all three numbers, is

$$
D(t) = \sqrt{(U(t) - X(t))^2 + (V(t) - Y(t))^2 + (W(t) - Z(t))^2}
$$

::: figure {x=0..25 y=1e-9..1000 logy}
$D(t), 0 \le t \le 25$ {plum}
$10^{-m} e^{0.9 t}, 0 \le t \le 25$ {quiet dashed ""}
The distance between both, in powers of ten. The dashed line grows as $e^{0.9 t}$.
:::

::: explain Why digits buy so little

::: step A small distance grows in proportion to itself

While it is small, twice the distance grows twice as fast. On the average that gives

$$
\delta(t) \approx \delta_0 e^{\Lambda t}
$$

::: step When is it as large as the thing itself?

It takes until $\delta_0 e^{\Lambda t} \approx 10$, so

$$
t \approx \frac{1}{\Lambda} \ln \frac{10}{\delta_0}
$$

::: step One digit more

Divide $\delta_0$ by ten, and the time becomes longer by $\frac{\ln 10}{\Lambda}$, no matter how many digits there are already. With $\Lambda \approx 0.9$ this is $\frac{\ln 10}{0.9} =$.

:::

The number $0.9$ is not derived here. It is measured on computed solutions, and it is an average: the plum curve climbs beside the dashed line, now slower and now faster, until it is as large as the motion itself and can grow no further. The argument about the digits holds for any $\Lambda > 0$.

## What can be trusted

Every curve on this page was computed twice, with different accuracy. Where the two results part, the curve goes on dashed: from there on nobody knows it, and the figure says since when. For chaotic motion this place always comes. It is a property of the motion, and a better computer only moves it a little.

::: question If nothing can be computed for long, is everything about this air unknown?

- [ ] Yes. Whatever is chaotic cannot be described.
- [x] No. What it does on the average can be known, though not when.

::: hint

Compare both curves of the second figure after they have parted. Do they still look like the same kind of motion?

::: right

Both keep within the same limits, and both change their direction equally often in the long run. That is the difference between weather and climate.

::: wrong

Red and blue differ at every moment, and still nobody could tell which is which.

:::

::: ways Two pictures of the same motion

::: way In time

::: figure {x=0..18 y=0..50}
$Z(t), 0 \le t \le 18$ {green}
One of the numbers against time. The peaks have no order that could be seen.
:::

::: way In space

::: figure {x=-22..22 y=-28..28 z=0..50}
$(X(t), Y(t), Z(t)), 0 \le t \le 18$ {violet}
All three at once. Now there is an order: two wings, and the motion goes from one to the other.
:::

:::
