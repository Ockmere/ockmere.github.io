# Moved, and proved

## Pythagoras

Four equal right triangles lie in a square. Their short sides are $a = 3$ {1..4} and $b = 2$ {1..4}, and between them is left a square on the long side $c$.

::: figure {plain x=-0.6..7.4 y=-0.6..7.4}
$u = 0$ {0..1}
$v = 0$ {0..1}
$k = a + b$
$\operatorname{polygon}((0, 0), (k, 0), (k, k), (0, k))$
$\operatorname{polygon}((0, 0), (a, 0), (0, b))$ {blue fill}
$\operatorname{polygon}((k, 0), (k, a), (a, 0))$ {amber fill}
$\operatorname{polygon}((k - b u, k - a u), (b - b u, k - a u), (k - b u, a - a u))$ {blue fill}
$\operatorname{polygon}((a v, k - b v), (a v, b - b v), (b + a v, k - b v))$ {amber fill}
$(\frac{k}{2}, \frac{k}{2})$ {text "$c^2$" until=1}
$(\frac{a}{2}, b + \frac{a}{2})$ {text "$a^2$" from=4}
$(a + \frac{b}{2}, a + \frac{b}{2})$ {text "$b^2$" from=4}
1. What they leave free is the square on $c$. {1s}
2. One triangle slides down to its partner. $u \to 1$ {2.5s}
3. So does the other. $v \to 1$ {2.5s}
4. The four take up as much room as before. What they leave free now are two squares, on $a$ and on $b$. {1s}
Pull $a$ and $b$: it holds for every right triangle.
:::

So $a^2 + b^2 = c^2$: here $a^2 + b^2 =$, and the long side is $\sqrt{a^2 + b^2} =$.

## The line of Euler

Every triangle has a center of gravity $S$, a point $U$ that is equally far from the corners, and a point $H$ where the heights meet.

::: figure {plain x=-4..4 y=-3..4.5}
$A = (-3, -2)$
$B = (3, -2)$
$C = (-1.5, 2.5)$
$\triangle ABC$
$U = \operatorname{circumcenter}(A, B, C)$ {amber}
$S = \operatorname{centroid}(A, B, C)$ {green}
$H = \operatorname{orthocenter}(A, B, C)$ {red trace}
$\operatorname{circumcircle}(A, B, C)$ {quiet from=2}
$\overleftrightarrow{UH}$ {dashed from=1}
1. The corner $C$ goes across. The three points move, and never leave their common line. $C \to (2, 2.5)$ {4s}
2. On the circle through the corners $U$ stays, and $H$ goes round on a circle too. $C \to (2.6, 1.6) \to (0, 3.2)$ {4s}
$S$ always divides $UH$ in the ratio 1 to 2.
:::

Now $\frac{|SH|}{|US|} =$.
