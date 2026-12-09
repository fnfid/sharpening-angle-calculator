# How SharpAngle calculates – step by step

[Deutsch](calculation.de.md) · **English** · [Back to the description](https://github.com/fnfid/sharpening-angle-calculator/blob/main/README.en.md)

This page explains how SharpAngle turns your inputs into the bar setting, and where the formula comes from. All you need is a little school maths: Pythagoras' theorem, plus sine and cosine. What those two mean is explained along the way.

## Contents

1. [The question](#1-the-question)
2. [Simplifying the picture](#2-simplifying-the-picture)
3. [What exactly is the grinding angle?](#3-what-exactly-is-the-grinding-angle)
4. [Where is the centre of the bar?](#4-where-is-the-centre-of-the-bar)
5. [The bar centre in a coordinate system](#5-the-bar-centre-in-a-coordinate-system)
6. [The distance d by Pythagoras](#6-the-distance-d-by-pythagoras)
7. [Why only d matters](#7-why-only-d-matters)
8. [From d to the measurement: Topbar, Radial, Frontbar](#8-from-d-to-the-measurement-topbar-radial-frontbar)
9. [A complete worked example](#9-a-complete-worked-example)
10. [The reverse check: from distance to angle](#10-the-reverse-check-from-distance-to-angle)
11. [How sensitive is the result?](#11-how-sensitive-is-the-result)
12. [What the calculation assumes](#12-what-the-calculation-assumes)

## 1. The question

The workpiece sits in a holder, the holder rests on the bar, and the cutting edge touches the grinding wheel. The further the bar is from the wheel, the steeper the workpiece stands and the larger the grinding angle.

So the question is: **how far away must the bar be to get exactly the angle you want?**

## 2. Simplifying the picture

For the calculation we only need a few points and lengths:

![The model: wheel, workpiece, bar](calc/fig1-model.png)

| Symbol | Meaning |
| --- | --- |
| **O** | centre of the grinding wheel |
| **R** | wheel radius, half the diameter: R = D / 2 |
| **E** | the cutting edge, where the workpiece touches the wheel |
| **B** | centre of the bar |
| **r** | bar radius (half the bar diameter) |
| **L** | length from the inside edge of the hook to the cutting edge |
| **α** | the grinding angle |
| **d** | distance from the wheel centre O to the bar centre B |

The wheel is a circle, the workpiece a straight line and the bar a small circle. That is all it takes.

## 3. What exactly is the grinding angle?

Imagine a line that just touches the wheel at point E without cutting into it. That is the **tangent**. It always stands exactly at a right angle (90°) to the line from the wheel centre O to E.

![Tangent and grinding angle](calc/fig2-tangent.png)

The **grinding angle α** is the angle between this tangent and the workpiece. More precisely, between the tangent and the holder's resting face, because that face decides how the piece lies.

An everyday comparison: a ruler leaned against a ball makes a certain angle with the ball's surface. Lift the far end and the angle gets steeper. That is exactly what the bar does with the workpiece.

## 4. Where is the centre of the bar?

The holder rests with its underside **on top of the bar** and its right-angled hook reaches **behind the bar**. So the bar touches the holder in two places, the two orange dots in the picture.

![Hook on the bar](calc/fig3-hook.png)

This gives two simple shifts:

- **Along the holder:** the inside edge of the hook touches the bar, so the bar centre is one bar radius r **in front of** the hook's inside edge. Since L is measured to the inside of the hook, the distance from the edge to the bar centre, measured along the workpiece, is **L′ = L − r**.
- **Across the holder:** the resting face touches the top of the bar, so the bar centre is r **below** the resting face. The cutting edge, however, often sits higher than the resting face, for example because the knife lies on a holder. The app calls this height difference the **transverse offset Δq**. In total, the bar centre is **h = r + Δq** below the line through the cutting edge.

The "extra longitudinal offset" Δl from the settings is simply added to L′: L′ = L − r + Δl. It is normally 0.

## 5. The bar centre in a coordinate system

Now we set up a coordinate system: the wheel centre O is the origin, x points right and y points up. We turn the picture so that the cutting edge E sits exactly on top of the wheel. Then E has the coordinates **(0 | R)**, and the tangent is horizontal.

![The bar centre in a coordinate system](calc/fig4-coordinates.png)

*(Not to scale; h is exaggerated for clarity.)*

From E you reach the bar centre B in two steps:

1. **Blue arrow:** L′ along the workpiece, i.e. up and to the right at angle α.
2. **Orange arrow:** h at right angles to it, towards the wheel.

How far a slanted arrow takes you to the right and upwards is what **cosine** and **sine** tell you:

- An arrow of length L′ at angle α goes **L′ · cos α to the right** and **L′ · sin α up**.
- At 15°, cos α ≈ 0.966 and sin α ≈ 0.259. So a 134 mm arrow goes almost 130 mm right and almost 35 mm up.

The second arrow (length h) is at right angles to the first and points down to the right. It goes **h · sin α to the right** and **h · cos α down**.

Adding it all up, B is at:

```math
x = L' \cos\alpha + h \sin\alpha
```
```math
y = R + L' \sin\alpha - h \cos\alpha
```

The R in the second line is there because we start at E, which already sits at height R.

## 6. The distance d by Pythagoras

The path from O to B, the distance x to the right and the distance y upwards form a right-angled triangle. By **Pythagoras**:

```math
d = \sqrt{x^2 + y^2}
```

Putting x and y in gives the formula used in the app:

```math
d = \sqrt{\left(L'\cos\alpha + h\sin\alpha\right)^2 + \left(R + L'\sin\alpha - h\cos\alpha\right)^2}
```

**Small special case:** if h were 0, with the bar centre exactly on the line through the edge, the formula would shrink to d² = R² + L′² + 2·R·L′·sin α. That is the law of cosines for the triangle O–E–B.

## 7. Why only d matters

So far we put the cutting edge on top of the wheel. On a real machine, though, the bar can be anywhere: above, at a slant or to the side.

If you rotate the whole picture around the wheel centre O, no angle and no length changes, because the wheel is round. The grinding angle therefore depends **only on the distance d** between wheel centre and bar centre. Every bar position on the dashed circle of radius d gives the same angle:

![Same distance d, same angle](calc/fig5-rotation.png)

That is why the three measuring methods Topbar, Radial and Frontbar all give the same grind. They only differ in where the bar sits and how you measure it.

## 8. From d to the measurement: Topbar, Radial, Frontbar

The centre-to-centre distance d is hard to measure on the machine. So the app converts it into a distance you can take with a caliper or a ruler:

![The three measuring methods](calc/fig6-measuring.png)

**Topbar:** the bar sits vertically above a fixed reference point P, which is x<sub>P</sub> = 50 mm right of and y<sub>P</sub> = 20 mm above the wheel centre. So the bar centre is at x = x<sub>P</sub>. How high it is follows from Pythagoras, because d is the slanted side of the triangle made of x<sub>P</sub> and the height we want: height = √(d² − x<sub>P</sub>²). You measure vertically from P to the top edge of the bar, so the bar radius r is added and the height of the reference point y<sub>P</sub> is subtracted:

```math
T = \sqrt{d^2 - x_P^2} + r - y_P
```

**Radial:** measured along the line from the wheel centre to the bar, from the wheel surface to the top of the bar. From O to the surface is R, to the top of the bar d + r. So:

```math
A = d + r - R
```

**Frontbar:** the bar sits horizontally to the right of a reference point that is x<sub>F</sub> = 65 mm right of and y<sub>F</sub> = 30 mm above the wheel centre. This time the height is known (y<sub>F</sub>) and the distance to the right is wanted: √(d² − y<sub>F</sub>²). You measure horizontally to the right outer edge of the bar:

```math
F = \sqrt{d^2 - y_F^2} + r - x_F
```

The reference points belong to the machine and can be adjusted under **Settings** → **Machine** in the app. The defaults are the values for the Tormek T-4.

## 9. A complete worked example

**Inputs:** wheel Ø 200 mm, L = 140 mm, α = 15°, bar Ø 12 mm, knife holder with Δq = 6 mm, method Topbar.

| Step | Calculation | Result |
| --- | --- | --- |
| Wheel radius | R = 200 / 2 | 100 mm |
| Bar radius | r = 12 / 2 | 6 mm |
| Length to bar centre | L′ = 140 − 6 | 134 mm |
| Transverse distance | h = 6 + 6 | 12 mm |
| Sine, cosine | sin 15° · cos 15° | 0.2588 · 0.9659 |
| x | 134 · 0.9659 + 12 · 0.2588 = 129.43 + 3.11 | 132.54 mm |
| y | 100 + 134 · 0.2588 − 12 · 0.9659 = 100 + 34.68 − 11.59 | 123.09 mm |
| d | √(132.54² + 123.09²) = √(17,567 + 15,151) = √32,718 | 180.88 mm |
| Height of bar centre above O | √(180.88² − 50²) = √(32,718 − 2,500) | 173.83 mm |
| **Topbar** | T = 173.83 + 6 − 20 | **159.8 mm** |

For comparison, with the same inputs: **Radial** A = 180.88 + 6 − 100 = 86.9 mm, **Frontbar** F = √(180.88² − 30²) + 6 − 65 = 178.38 − 59 = 119.4 mm.

These are exactly the values the app shows for these inputs.

## 10. The reverse check: from distance to angle

Under "More" you can enter a measured distance and get the angle. The formula cannot simply be turned around, so the app does it like a guessing game:

1. It tries the angle in the middle of the possible range (0–89°) and calculates the distance for it.
2. If that distance is too large, the angle must be smaller, so the upper half is dropped. If it is too small, the lower half is dropped.
3. It repeats this 60 times. By then the range is so small that the angle is far more precise than anyone needs.

This works because the distance always grows as the angle grows, so each distance belongs to exactly one angle.

## 11. How sensitive is the result?

For the example above (Topbar, Ø 200, L 140, 15°, bar Ø 12, Δq 6 mm):

| If this changes … | … the Topbar value T changes by about |
| --- | --- |
| angle + 1° | + 1.3 mm |
| length L + 1 mm | + 0.9 mm |
| wheel Ø − 1 mm (wear) | − 0.35 mm |

With Topbar, T gets smaller when the wheel gets smaller. The reference point P is fixed relative to the wheel centre, but a smaller wheel needs the bar closer to the centre. So enter the new diameter after dressing.

And the other way round:

- A **0.5 mm measuring error** at the bar is about **0.4°**.
- A **1 mm error in the transverse offset** is also about **0.4°**. Rule of thumb: angle error ≈ offset error ÷ L × 57°.
- One **decimal place** in the result (0.1 mm ≈ 0.08°) is therefore precise enough. A second one would only suggest false precision.

## 12. What the calculation assumes

- The wheel is round and its diameter is freshly measured.
- The bar is round, and the holder rests flat on it and hooks behind it.
- The cutting edge touches the wheel at one point, and the angle is taken there. A round wheel grinds the bevel slightly hollow, but that does not change the angle at the edge.
- α is taken against the holder's resting face, per side.
- L and Δq are measured as the app describes: L from the inside of the hook to the cutting edge, Δq as the height of the edge above the resting face.

If one of these assumptions does not hold, the marker-pen test in the app shows at once whether the angle is right.

---

[Back to the description](https://github.com/fnfid/sharpening-angle-calculator/blob/main/README.en.md)
