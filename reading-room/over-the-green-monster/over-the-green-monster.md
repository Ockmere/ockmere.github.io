# Over the Green Monster

The left field wall at Fenway Park is $310$ feet from home plate and $37$ feet high. Bostonians call it the Green Monster. It turns home runs into doubles and lazy fly balls into souvenirs. How hard do you have to hit a baseball to get it over?

The ball leaves the bat at $v = 100$ {60..120} miles an hour and at an angle of $\alpha = 30^\circ$ {5..70}. Pull either number.

::: figure {x=0..420 y=0..150 equal}
$(x(t), y(t)), 0 \le t \le 6$ {red}
$(u(t), h(t)), 0 \le t \le 6$ {quiet dashed}
$W = (310, 0)$ {fixed hidden}
$V = (310, 37)$ {fixed hidden}
$\overline{WV}$ {green thick "the wall"}
A fly ball to left field, in feet. The dashed curve is the same hit on a day without any air.
:::

## A day without air

Without air only gravity pulls, $g = 32.2$ feet per second every second, and the path is the parabola of the textbooks. A mile an hour is $\frac{22}{15}$ feet per second, so the ball starts with $w = \frac{22}{15} v$.

$$
u(t) = w t \cos \alpha, \quad h(t) = 3 + w t \sin \alpha - \frac{g}{2} t^2
$$

## The air pushes back

At this speed the air is no small matter. It pushes against the ball with the square of its speed. For a baseball the brake is about $b = 0.0016$ {0..0.003} for every foot.

$$
\begin{aligned}
\ddot{x} &= -b \dot{x} \sqrt{\dot{x}^2 + \dot{y}^2}, & x(0) &= 0, & \dot{x}(0) &= w \cos \alpha \\
\ddot{y} &= -g - b \dot{y} \sqrt{\dot{x}^2 + \dot{y}^2}, & y(0) &= 3, & \dot{y}(0) &= w \sin \alpha
\end{aligned}
$$

There is no formula for this path. The curve above is computed step by step, and computed again whenever you pull a number.

::: question Without air the best angle for distance is close to $45^\circ$. What happens to the best angle when the air is there?

- [ ] It stays at $45^\circ$.
- [x] It is lower.
- [ ] It is higher.

::: hint

A high ball stays in the air longer. What does the air do to it all that time?

::: right

The longer the ball flies, the longer it is held back. The best hits leave the bat at $25$ to $35$ degrees.

::: wrong

Set $v$ to $110$ and pull the angle slowly from $30^\circ$ to $50^\circ$. Watch where the red curve comes down.

:::

## What the page leaves out

A real fly ball has backspin, and the spin lifts it. That is worth twenty or thirty feet, and it is why a real hit of $100$ miles an hour at $30$ degrees clears the wall more easily than this one. The wind over the wall does the rest, and nobody has an equation for that.
