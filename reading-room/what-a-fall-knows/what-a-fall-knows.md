# What a fall knows about the air

A light ball falls from a window, and a camera notes how far it has come. Can one tell from ten numbers that there is air?

## Ten numbers

| $t$ / s | $s$ / m | $\hat{s}$ / m | $r = s - \hat{s}$ / m |
| ---: | ---: | ---: | ---: |
| 0.2 | 0.16 |  |  |
| 0.4 | 0.74 |  |  |
| 0.6 | 1.76 |  |  |
| 0.8 | 2.98 |  |  |
| 1.0 | 4.68 |  |  |
| 1.2 | 6.55 |  |  |
| 1.4 | 8.84 |  |  |
| 1.6 | 11.24 |  |  |
| 1.8 | 13.91 |  |  |
| 2.0 | 16.65 |  |  |

These numbers were made for this lesson, with a scatter of three centimeters. Type your own over them, and everything below follows.

## The first model: no air

Without air, a fall from rest goes as the square of the time, with one number to be found:

$$
s \approx \frac{1}{2} a t^2
$$

The best value is $a =$ m/s².

::: figure {x=0..2.2 y=0..20}
$(t, s)$ {red}
$\frac{1}{2} a t^2$ {blue}
Measured, and computed without air.
:::

::: question The curve passes close to all the points. Is the model right?

- [ ] Yes, it fits.
- [ ] No, a model with one number never fits.
- [x] That cannot be told from this figure.

::: hint

The figure is twenty meters high. How large is a scatter of three centimeters in it?

::: right

Even the largest difference is hardly larger than the points that are drawn. One has to look at the differences themselves.

::: wrong

The figure is twenty meters high. What would an error of twenty centimeters look like in it?

:::

::: figure {x=0..2.2 y=-0.7..0.5}
$(t, r)$ {red}
$y = 0$ {quiet}
What the first model leaves over.
:::

A right model would leave a scatter without any order. This rest has an order: first the ball has come farther than computed, in the end less far. And $a =$ is not the $9.81$ that every other experiment gives.

## The second model: air that brakes

Let the air brake with the square of the velocity, with an unknown strength $k$. The gravity is now taken as known, $g = 9.81$.

$$
\ddot{q} = g - k \dot{q}^2, \quad q(0) = 0, \quad \dot{q}(0) = 0
$$

No formula for $q$ is needed. The table is compared with the solution of the equation itself:

$$
s \approx q(t), \quad k \approx 0.05
$$

It gives $k =$ per meter.

::: figure {x=0..2.2 y=-0.7..0.5}
$(t, s - q(t))$ {green}
$(t, r)$ {quiet}
$y = 0$ {quiet}
Green: what the second model leaves over. Small: what the first one left.
:::

::: explain How to compare both fairly

::: step The size of the rest

The mean error was $\sqrt{\operatorname{mean}(r^2)} =$ m without air, and it is $\sqrt{\operatorname{mean}((s - q(t))^2)} =$ m with it.

::: step Count the numbers that were free

Each model had *one* number to choose: the first $a$, the second $k$. So neither had an advantage. Had the second one more, a smaller rest alone would prove nothing, for more freedom always fits better.

::: step Compare with the scatter

The camera errs by about three centimeters. The second rest is of this size. The first is larger, and it has an order.

::: step What follows

The numbers speak against a fall without air. They do not prove that the air brakes with exactly the square of the velocity: a law that differs a little would fit as well. Data can refute a model. They cannot prove one.

:::

## The two part

Within the measured two seconds both models look alike. Ask them about $T = 2$ {0.5..6} seconds:

| Model | way after $T$ |
| --- | ---: |
| no air | $\frac{1}{2} a T^2 =$ m |
| air | $q(T) =$ m |

::: when $T \le 2$

This lies within what was measured. The models were made to agree there.

::: otherwise

Nothing was measured here. The numbers differ by $\frac{1}{2} a T^2 - q(T) =$ m, and only the reasons for a model can say which one to believe. That a curve fits is no reason to follow it beyond the last point.

:::

::: figure {x=0..6 y=0..120}
$(t, s)$ {red}
$\frac{1}{2} a x^2$ {blue}
$q(x)$ {green}
$x = T$ {quiet dashed ""}
Both models, beyond the last measurement.
:::

::: question How fast does the ball become in the end, if the second model is right? (in m/s)

::: answer $\sqrt{\frac{g}{k}}$ {±3%}

::: hint

In the end nothing accelerates any more: $\ddot{q} = 0$.

::: hint

Then $g = k v^2$.

::: right

Nobody has measured this velocity. It is a prediction, and a way to put the model to a test: let the ball fall from a tower.

::: wrong

Put $\ddot{q} = 0$ into the equation, and solve for the velocity.

:::
