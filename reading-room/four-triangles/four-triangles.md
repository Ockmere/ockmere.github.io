# Four triangles and two pictures

In a triangle with a right angle, the squares on the two short sides are together as large as the square on the long one. More than three hundred proofs of this are known. This one consists of moving three tiles, and then of asking whether moving tiles may count as a proof at all.

## The tiles

Take four copies of one triangle. Its short sides are $a = 3$ {1..4} and $b = 1.6$ {1..4}, and its long side is $c = \sqrt{a^2 + b^2}$. Lay them into the corners of a square whose side is $a + b$. The numbers $p = 0$ {0..1}, $q = 0$ {0..1} and $r = 0$ {0..1} say how far three of them have been pushed.

::: figure {plain}
$\operatorname{polygon}((0, 0), (a + b, 0), (a + b, a + b), (0, a + b))$
$\operatorname{polygon}((0, 0), (a, 0), (0, b))$ {red}
$\operatorname{polygon}((a + b - p b, a + b - p a), (b - p b, a + b - p a), (a + b - p b, a - p a))$ {blue}
$\operatorname{polygon}((a + b, q b), (a + b, a + q b), (a, q b))$ {green}
$\operatorname{polygon}((r a, a + b), (r a, b), (b + r a, a + b))$ {amber}
Four equal triangles in a square. What they leave free is what counts.
:::

::: explain The proof

The outer square never changes, and neither do the triangles. So the free part stays equally large, however they lie.

::: step What is free now $p \to 0$, $q \to 0$, $r \to 0$ {1s}

The free part in the middle has four sides, and each is the long side $c$ of a triangle. At each of its corners, the two sharp angles of the triangle and the angle of the free part make a straight line together. The sharp angles sum to $90^\circ$, so $90^\circ$ remain. The free part is a square, and its area is

$$
c^2
$$

::: step Push the first tile $p \to 1$ {2s}

The blue triangle goes to the red one. Together they are a rectangle with the sides $a$ and $b$.

::: step Push the other two $q \to 1$, $r \to 1$ {2s}

The green and the amber one make the same rectangle, standing.

::: step What is free now

Two squares are free, one with the side $a$ and one with the side $b$. Nothing was added and nothing taken away:

$$
c^2 = a^2 + b^2
$$

:::

Pull $a$ and $b$ while the tiles lie in either way. Nothing in the argument has used what they are, and this is what makes it a proof.

## Does the picture prove it?

What you have just seen is an illustration of the proof. The proof itself is in the words: *equal sides*, *the angles sum to a straight line*, *the tiles fit without a gap*. A picture can say *they fit*, and be wrong.

Here is one that is wrong. A square of $8 \times 8$ is cut into four pieces, and they are laid out again as a rectangle of $5 \times 13$. The square has the area $64$, and the rectangle $65$.

::: figure {x=-0.3..13.3 y=-0.3..5.3 plain}
$\operatorname{polygon}((0, 0), (8, 0), (8, 3))$ {red}
$\operatorname{polygon}((8, 0), (13, 0), (13, 5), (8, 3))$ {blue}
$\operatorname{polygon}((13, 5), (5, 5), (5, 2))$ {green}
$\operatorname{polygon}((5, 5), (0, 5), (0, 0), (5, 2))$ {amber}
Four pieces of a square of the area 64, laid out as a rectangle of the area 65. Cut out of paper, hardly anybody notices anything.
:::

::: question Where does the additional unit come from?

- [ ] The area of a figure can change when it is cut.
- [x] The pieces do not fit: along the diagonal a thin gap is left.
- [ ] The pieces overlap.

::: hint

Is the diagonal a straight line? Compare how steeply the red triangle rises with how steeply the amber piece does.

::: right

The one rises by $\frac{3}{8} =$, the other by $\frac{2}{5} =$. The diagonal has a bend, and the gap in it is a parallelogram with an area of exactly one.

::: wrong

Compare two slopes: $3$ in $8$, and $2$ in $5$.

::: solution

The slopes $\frac{3}{8}$ and $\frac{2}{5}$ differ, so what looks like a diagonal is a very thin parallelogram. Its area is $|5 \cdot 3 - 2 \cdot 8| = 1$.

:::

So the step *they fit without a gap* has to be justified, and in the proof above it was: with angles, and not with the eye.

## Three kinds of being sure

::: ways One statement, looked at in three ways

::: way A proof

Two ways to count the same square, and nothing but algebra:

$$
(a + b)^2 = c^2 + 4 \cdot \frac{a b}{2}
$$

$$
a^2 + 2 a b + b^2 = c^2 + 2 a b
$$

$$
a^2 + b^2 = c^2
$$

It holds for all $a$ and $b$, also for those that nobody has tried.

::: way A trial

For the numbers that you have set, $a^2 + b^2 =$ and $c^2 =$. That is one case. More cases make an error less likely, and no number of them would make a proof. Of an identity with free letters, Ockmere says the same: $(u + w)^2 = u^2 + 2 u w + w^2 ?$

A single exception settles the matter the other way: $(u + w)^2 = u^2 + w^2 ?$

::: way A look

The tiles fit, as far as the eye can tell. The eye is good enough for having the idea, and it was not good enough for the rectangle of $65$.

:::

## When the angle is not a right one

The theorem needs its assumption. Let the angle between the short sides be $\varphi = 90^\circ$ {30..150}.

::: figure {plain}
$C = (0, 0)$ {fixed}
$A = (a, 0)$ {fixed}
$B = b (\cos \varphi, \sin \varphi)$ {fixed}
$\triangle A B C$
$\angle A C B$
The angle at C can be anything now.
:::

The square on the third side is $d = a^2 + b^2 - 2 a b \cos \varphi$, now $d =$, against $a^2 + b^2 =$.

::: when $\varphi < 90^\circ$

The angle is sharp. The third side is shorter than the theorem says, and the difference is $2 a b \cos \varphi =$.

::: or when $\varphi = 90^\circ$

The angle is a right one, the cosine vanishes, and the law of cosines becomes the theorem.

::: otherwise

The angle is blunt. The third side is longer than the theorem says, and the difference is $-2 a b \cos \varphi =$.

:::

::: question Two sides are $5$ and $12$ long, with a right angle between them. How long is the third?

::: answer $\sqrt{5^2 + 12^2}$

::: hint

Square both, add, and take the root.

::: right

It is $13$. That whole numbers come out is an exception, and people have collected such triples for almost four thousand years.

::: wrong

It must be longer than $12$ and shorter than $17$.

:::
