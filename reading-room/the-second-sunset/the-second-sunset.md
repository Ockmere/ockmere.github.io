# The Second Sunset

You need a clear evening, a beach that looks west, and a towel.

Lie down with your eyes close to the sand and watch the sun go. The moment its last edge is gone, stand up. It is back. You will see it set again, and it takes about ten seconds.

Stand higher and you gain more. From $h = 6$ {0..2000} feet above the water, the second sunset comes $t(h) =$ seconds after the first. Pull the height up to [a lighthouse](ockmere:h=101), or to [the roof of the Empire State Building](ockmere:h=1250).

## The edge of the sea goes down

The Earth is a ball with a radius of about $R = 20903520$ feet, so the sea bends away from you. When you climb, the edge that you can see moves farther out, and it sinks below the level line. The angle by which it sinks follows from one right triangle:

$$
\delta(h) = \arccos \frac{R}{R + h}
$$

In the picture the eye is far too high, $s = 0.8$ {0.1..2.5}, because at the true scale you would see nothing at all.

::: figure {plain x=-4..4 y=-0.4..5.6}
$O = (0, 0)$ {fixed}
$c = \operatorname{circle}(O, 3)$ {quiet ""}
$E = (0, 3 + s)$ {red "you"}
$H = (3 \sqrt{1 - \left(\frac{3}{3 + s}\right)^2}, \frac{9}{3 + s})$ {"the edge"}
$L = (4, 3 + s)$ {hidden}
$\overline{E L}$ {quiet dashed "level"}
$\overline{E H}$ {red}
$\overline{O H}$ {quiet}
$\overline{O E}$ {quiet}
$\angle O H E$
$\angle H E L$ {red}
The red angle is how far the edge of the sea lies below the level line. Pull the eye up.
:::

The sky turns once in $86400$ seconds. The sun needs this much of that time to follow the edge down:

$$
t(h) = 86400 \cdot \frac{\delta(h)}{2 \pi}
$$

::: figure {h=0..2000 y=0..200}
$t(h)$
$(h, t(h))$ {red}
Seconds between the two sunsets, by the height of your eyes in feet.
:::

The curve begins steeply. The first six feet are worth ten seconds, and the next six feet only about four.

## Two minutes on the eightieth floor

In Dubai this is a rule of daily life. During Ramadan the fast ends when the sun has set, and in 2011 the city’s religious authority asked people on the high floors of Burj Khalifa to wait: two minutes longer from the 80th floor up, and three minutes from the 150th.[^dubai] By the formula above, two minutes belong to a height of $796$ feet and three minutes to $1791$. The tower is 2,717 feet tall.

| Where you stand | Feet above the water | Seconds of extra sun |
| --- | ---: | ---: |
| On the beach | 6 | $t(6) =$ |
| In the lantern of Portland Head Light | 101 | $t(101) =$ |
| On the roof of the Empire State Building | 1250 | $t(1250) =$ |

## Measure the Earth from a towel

Now turn it around. You know how tall you are, and a stopwatch tells you how long the second sunset kept you waiting. Say your eyes are $a = 5.5$ {4..6.5} feet up and you measured $T = 10$ {5..20} seconds. Then the radius of the Earth, in miles, is

$$
r = \frac{2 a}{5280} \left( \frac{86400}{2 \pi T} \right)^2 =
$$

The true value is about 3,959 miles. The idea was published in 1979, under the title “Doubling your sunsets.”[^rawlins]

Pull $T$ by a single second and see what a slow thumb costs you.

## What is left out

The sun drops straight down only near the equator. Elsewhere it goes down at a slant, and the second sunset takes longer. The air bends the light as well, so that the edge of the sea lies a little higher than the triangle says. And a wave of one foot matters when your eye is only six feet up.

[^dubai]: Reported by Gulf News and The National in August 2011.
[^rawlins]: Dennis Rawlins, “Doubling your sunsets or how anyone can measure the earth’s size with wristwatch and meterstick,” *American Journal of Physics* 47 (1979), 126–128.
