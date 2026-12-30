# How Far Is the Horizon?

Stand at the edge of the water on Popham Beach in Maine and look out. The line where the ocean meets the sky feels as if it belonged to another country. It is closer than the grocery store.

If your eyes are $h = 5.5$ {0..120} feet above the sand, the horizon is $d(h) =$ miles away. Pull the red number up. That is you on the lifeguard's chair, and then on the dunes, and then at the top of a lighthouse.

## One triangle is enough

The Earth is a ball with a radius of about $R = 3959$ miles. Your line of sight just touches it, and a line that touches a circle meets the radius at a right angle. In the picture the eye is much too high, $s = 0.8$ {0.1..2.5}, because at the true scale you would not see it at all.

::: figure {plain}
$O = (0, 0)$ {fixed}
$c = \operatorname{circle}(O, 3)$ {""}
$E = (0, 3 + s)$ {red "you"}
$H = (3 \sqrt{1 - \left(\frac{3}{3 + s}\right)^2}, \frac{9}{3 + s})$ {"horizon"}
$\overline{EH}$ {red thick}
$\overline{OH}$ {quiet dashed "$R$"}
$\overline{OE}$ {quiet dashed}
$\angle OHE$
The eye, the horizon and the center of the Earth.
:::

So the oldest theorem in the book gives the answer. With the height in feet, and $5280$ feet in a mile:

$$
d(h) = \sqrt{2 R \frac{h}{5280}}
$$

::: more Where this comes from

Pythagoras says $R^2 + d^2 = (R + h)^2$, all of it in miles. Multiply out the right side and take $R^2$ away:

$$
d^2 = 2 R h + h^2
$$

Next to the size of the Earth your height is nothing, and its square is even less. Leaving out $h^2$ moves the horizon by about an inch, and that is from the top of a lighthouse.

:::

::: figure {h=0..120}
$d(h)$ {blue}
$(h, d(h))$ {red}
Miles to the horizon, by the height of your eyes in feet.
:::

## Climbing pays less and less

::: question You climb until your eyes are twice as high as before. How much farther can you see?

- [ ] Twice as far.
- [x] About one and a half times as far.
- [ ] Four times as far.

::: hint

Look at the curve above. Does it go on rising as steeply as it begins?

::: right

It is the square root of two, about $1.41$. To see twice as far you must climb four times as high.

::: wrong

Try it: read the distance at $30$ feet, and then at $60$.

:::

| Where you stand | Height of your eyes in feet | Miles to the horizon |
| --- | ---: | ---: |
| A child at the water | 3.5 | $d(3.5) =$ |
| A lifeguard's chair | 10 | $d(10) =$ |
| The lantern of Portland Head Light | 101 | $d(101) =$ |
| The top of Cadillac Mountain | 1530 | $d(1530) =$ |

## The boat behind the edge

A boat does not vanish all at once. First the hull goes, then the sail, and last the tip of the mast. The tip has a horizon of its own, and you see it as long as the two horizons overlap. A mast of $m = 45$ {5..150} feet stays in sight for $d(h) + d(m) =$ miles.

Old sailors knew this without the square root. When they wanted to find land, they sent somebody up the mast.
