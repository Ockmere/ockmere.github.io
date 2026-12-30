# Crystals

## Copper

The atoms of copper sit at the corners of a cube and in the middle of its faces. In this order the balls are packed as closely as balls can be packed.

::: figure {space plain x=-0.4..1.4 y=-0.4..1.4 z=-0.4..1.4 view=-28,20}
$\operatorname{box}((0, 0, 0), (1, 1, 1))$ {clear}
$\{(0, 0, 0), (1, 0, 0), (0, 1, 0), (1, 1, 0), (0, 0, 1), (1, 0, 1), (0, 1, 1), (1, 1, 1)\}$ {amber}
$\{(0.5, 0.5, 0), (0.5, 0.5, 1), (0.5, 0, 0.5), (0.5, 1, 0.5), (0, 0.5, 0.5), (1, 0.5, 0.5)\}$ {red}
$\operatorname{polygon}((1, 0, 0), (0, 1, 0), (0, 0, 1))$ {blue}
$\overrightarrow{(0, 0, 0) (1.25, 1.25, 1.25)}$ {thin "$[111]$"}
:::

The blue plane cuts off a corner. It is called $(111)$, after the direction that stands at a right angle to it. In this plane the atoms lie closest, so copper gives way along it when it is bent.

## Graphite

In graphite the atoms lie in sheets, each one a net of hexagons. Within a sheet they hold fast, but the sheets slide on each other. Pull $s$.

$s = 0.6$ {-1.5..1.5}

::: figure {space plain x=-3..4 y=-3..3 z=-0.5..2.5 view=-68,24}
$H = \operatorname{regular}((0, 0, 0), (1, 0, 0), 6)$ {quiet ""}
$\operatorname{translate}(H, (1.5, 0.866, 0))$ {quiet}
$\operatorname{translate}(H, (1.5, -0.866, 0))$ {quiet}
$\operatorname{translate}(H, (-1.5, 0.866, 0))$ {quiet}
$\operatorname{translate}(H, (-1.5, -0.866, 0))$ {quiet}
$\operatorname{translate}(H, (0, 1.732, 0))$ {quiet}
$\operatorname{translate}(H, (0, -1.732, 0))$ {quiet}
$\operatorname{translate}(H, (s, 0, 2))$ {blue}
$\operatorname{translate}(H, (s + 1.5, 0.866, 2))$ {blue}
$\operatorname{translate}(H, (s + 1.5, -0.866, 2))$ {blue}
$\operatorname{translate}(H, (s - 1.5, 0.866, 2))$ {blue}
$\operatorname{translate}(H, (s - 1.5, -0.866, 2))$ {blue}
$\operatorname{translate}(H, (s, 1.732, 2))$ {blue}
$\operatorname{translate}(H, (s, -1.732, 2))$ {blue}
:::

## From the cube to the octahedron

Fluorspar grows in cubes and breaks into octahedra. Pull $k$: the corners are cut off more and more, and the cube turns into an octahedron.

$k = 2.2$ {1..3}

::: figure {space plain x=-1..1 y=-1..1 z=-1..1 view=-62,20}
$|x| \le 1, |y| \le 1, |z| \le 1, |x| + |y| + |z| \le k$ {violet}
:::
