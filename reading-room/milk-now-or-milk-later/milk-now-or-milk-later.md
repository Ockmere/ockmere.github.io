# Milk Now or Milk Later?

You pour a cup of coffee, and the phone rings. The call will take ten minutes. You want the coffee as hot as it can be when you come back. Do you add the cold milk now, or do you wait until you hang up?

::: question Make a guess before you read on.

- [x] Now.
- [ ] After the call.
- [ ] It makes no difference.

::: right

Good guess. The rest of this page shows why, and by how many degrees.

::: wrong

Many people say so. Keep your guess in mind, and watch where the red curve ends.

:::

## How a cup cools

A hot cup gives its warmth to the room, and it does so faster the hotter it is. That is Newton's law of cooling. The coffee starts at $C = 185$ {150..205} degrees Fahrenheit, the kitchen is at $K = 70$ degrees, and every minute the cup loses a small part $k = 0.05$ {0.01..0.12} of what separates them. After $t$ minutes the coffee is at

$$
B(t) = K + (C - K) e^{-k t}
$$

## Pour whenever you like

The milk comes from the refrigerator at $40$ degrees and makes up one sixth of the cup. You pour it after $p = 0$ {0..10} minutes. Pull the number, and watch where the red curve arrives.

$$
M = \frac{5 B(p) + 40}{6}
$$

::: figure {t=0..14 y=60..190}
$B(t), 0 \le t \le p$ {red}
$K + (M - K) e^{-k (t - p)}, p \le t \le 14$ {red}
$B(t)$ {quiet dashed}
$t = 10$ {quiet dotted}
$y = K$ {quiet "the kitchen"}
The coffee you drink, in red. The gray line is coffee that never sees any milk.
:::

When you hang up, it is at $K + (M - K) e^{-k (10 - p)} =$ degrees.

| You pour the milk | Your coffee after ten minutes, in °F |
| --- | ---: |
| [right away](ockmere:p=0) | $K + \left(\frac{5 B(0) + 40}{6} - K\right) e^{-10 k} =$ |
| [halfway through the call](ockmere:p=5) | $K + \left(\frac{5 B(5) + 40}{6} - K\right) e^{-5 k} =$ |
| [when you are back](ockmere:p=10) | $\frac{5 B(10) + 40}{6} =$ |

## Why now is better

The milk does the same amount of harm whenever it comes. But the black coffee is hotter while it waits, and what is hotter loses faster. Early milk hides the heat from the room.

::: more How large the difference can be

Write $w = \frac{1}{6}$ for the part that is milk. The two ends of the table differ by

$$
w (K - 40) (1 - e^{-10 k})
$$

degrees. The temperature of the coffee is not in it at all. What counts is how much colder than the kitchen the milk is. With milk that has stood on the counter the answer to the question would be: it makes no difference.

:::

It comes to a little less than two degrees. If you can taste that, you should be working for a coffee company.
