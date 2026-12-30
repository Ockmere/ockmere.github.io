# What a surface says about its function

Every figure here can be turned: hold it anywhere and drag. Colored numbers can be pulled.

## A tangent plane

Near a point, a smooth surface is almost its tangent plane. Pull $P$ over the paraboloid; the plane goes with it, and its normal $\vec n$ stands upright on the surface.

::: figure {space x=-2.5..2.5 y=-2.5..2.5 z=-1..4}
$f(x, y) = 3 - \frac{x^2}{2} - \frac{y^2}{4}$
$a = 0.9$ {-2..2}
$b = -1$ {-2..2}
$P = (a, b, f(a, b))$
$\operatorname{tangent}(f, a, b)$ {blue}
$\vec{n} = \operatorname{normal}(f, a, b)$ {blue thick}
:::

## A saddle, and its lines of equal height

At the origin the slope of $g(x, y) = x^2 - y^2$ is nought in every direction, and yet it is neither the highest place nor the lowest.

::: figure {space x=-2..2 y=-2..2}
$z = x^2 - y^2, x^2 + y^2 \le 4$ {levels}
$O = (0, 0, 0)$
$(t, 0, t^2), -2 \le t \le 2$ {red thick}
$(0, t, -t^2), -2 \le t \le 2$ {blue thick}
:::

## The highest place under a condition

Where is $h(x, y) = 4 - x^2 - \frac{y^2}{2} + \frac{x y}{2}$ greatest if one may only walk above the circle $x^2 + y^2 = 2.25$? The path over the circle rises and falls. At its top, the tangent of the path is level: $\nabla h$ and the gradient of the condition are parallel there.

::: figure {space x=-2..2 y=-2..2 z=0..4.5}
$h(x, y) = 4 - x^2 - \frac{y^2}{2} + \frac{x y}{2}$ {quiet}
$(1.5 \cos t, 1.5 \sin t, 0), 0 \le t \le 2\pi$ {dashed}
$W(t) = (1.5 \cos t, 1.5 \sin t, h(1.5 \cos t, 1.5 \sin t)), 0 \le t \le 2\pi$ {red thick}
$s = 1.18$ {0..6.28}
$Q = W(s)$ {red}
$F_1 = (1.5 \cos s, 1.5 \sin s, 0)$ {hidden}
$\overline{F_1 Q}$ {dotted}
$\operatorname{tangent}(W, s)$ {red thin}
$z_Q$
:::

## A limit that does not exist

The function $\frac{x y}{x^2 + y^2}$ has a value everywhere except at the origin. Along each straight line through the origin it is constant, but on every line it is another number. So it cannot be given a value there.

::: figure {space x=-1..1 y=-1..1 z=-0.6..0.6}
$z = \frac{x y}{x^2 + y^2}$
$m = 0.6$ {-3..3}
$(t, m t, \frac{m}{1 + m^2}), -1 \le t \le 1$ {red thick}
:::
