---
title: "Three Gaps at Most: the Theorem Behind Fibonacci Hashing"
author: ntysdd
pubDatetime: 2026-12-18T14:35:00Z
modDatetime: 2026-12-18T14:35:00Z
description: |
 Points {kα} cut the circle into arcs of at most three lengths, with the longest the sum of the
 other two. The theorem explains why Fibonacci hashing uses the golden-ratio multiplier, and what
 that guarantee does and does not cover.
tags:
  - Math
  - Algorithms
---

Take an irrational number, say `α = √2 − 1 = 0.4142135623730950...`, and drop points on a circle of
circumference 1: the first point at `α`, the second at `2α`, then `3α`, always keeping only the
fractional part. The step size is `α`: each point is the previous one moved `α` around the circle.
After 100 points the circle is cut into 100 arcs. Counting the 100 arcs by length gives:

```plaintext
0.005050633883  30 times
0.007142674936  1 time
0.012193308820  69 times
```

A hundred arcs, and only three distinct lengths. The lengths are not independent either. With a few
more digits, `0.0050506338833465838 + 0.0071426749364098314 = 0.0121933088197564152`, which is the
third value: the longest arc is exactly the sum of the other two.

The measurement is a dozen lines of Python, no library:

```python
import math

alpha = math.sqrt(2) - 1
n = 100
pts = sorted((k * alpha) % 1.0 for k in range(1, n + 1))
gaps = [(pts[(i + 1) % n] - pts[i]) % 1.0 for i in range(n)]

count = {}
for g in gaps:
    count[round(g, 12)] = count.get(round(g, 12), 0) + 1
for g in sorted(count):
    c = count[g]
    print(f"{g:.12f}  {c} time{'s' if c != 1 else ''}")
```

The three lengths differ in the third decimal, so double precision is in no danger of mixing them
up.

What the measurement shows is the [three-gap theorem](https://en.wikipedia.org/wiki/Three-gap_theorem):
for *every* irrational `α` and *every* `n`, the points `{α}, {2α}, ..., {nα}` cut the circle into
arcs of at most three distinct lengths, and when there are three, the longest is the sum of the
other two. Steinhaus conjectured it in the 1950s; Vera Sós, Stanisław Świerczkowski and Jenő Surányi
published independent proofs in 1958. Irrationality matters here: with `α = 22/7`, the hundred points
occupy only seven distinct positions, and 93 of the "arcs" have length zero. Below, a *gap* means
one of these arcs between consecutive points.

## How the gaps change as `n` grows

The arcs do not even out gradually the way points dropped at random would. At every step the new
point lands inside one existing arc and splits it in two; the other arcs are untouched. The pieces
of the split arc are forced too: one piece is the current *shortest* arc, and the other is *longest
minus shortest*. Here are the first seven steps for `α = √2 − 1`:

![Seven circles showing the points {kα} for n = 2 through 8, with arcs coloured by whether they are the shortest, middle, or longest length present at that step.](/images/posts/three-gaps-at-most/steps.svg)

*Each dot is a point `{kα}`; the red dot is the newest point. Arcs are coloured by their rank among
the lengths present at that step.*

The rule holds with zero exceptions up to `n = 300` for `α = √2 − 1`, `1/φ`, `√3 − 1`, `e − 2` and
`π − 3`: **the new point always lands in one of the longest arcs, and the two pieces are always the
current shortest length and (longest − shortest).** No other length can ever be produced, which is
why there are never more than three. For `α = √2 − 1` the values of `n` where only two lengths
remain come in two families: `n = 2, 5, 12, 29, 70, 169, ...`, the denominators of the fractions
obtained by truncating the continued fraction `√2 − 1 = [0; 2, 2, 2, ...]`, and
`n = 3, 7, 17, 41, 99, 239, ...`, the sums of consecutive denominators. At `n = 100` the three lengths are `99 − 70√2`, `99√2 − 140`, and
`29√2 − 41`.

Why the count never passes three. Before a split the lengths are either two values `S < L` or
three values `S < M < L` with `M = L − S`. Splitting one `L` replaces it by `S` and `L − S` and
removes one copy of `L`. In the three-value case `L − S = M`, so no new value appears and the list
merely loses a copy of `L` until it is gone. In the two-value case the split creates `L − S`; if
copies of `L` remain, the lengths become `S`, `L − S`, and `L`, with `L = S + (L − S)`, and if that
was the last copy the set of lengths drops back to two. Either way there are at most three values,
and a new value appears only once.

## The golden ratio spaces the circle most evenly

For any irrational step size `α`, there are at most three lengths. How far apart those lengths are
depends on the choice of `α`. Measured over every `n` from 2 to 100, the worst ratio of longest arc
to shortest arc:

| step size `α` | worst (longest / shortest) over `2 ≤ n ≤ 100` | attained at |
| --- | --- | --- |
| `1/φ = 0.6180339887...` | **2.6180339887** | `n = 62` |
| `√2 − 1 = 0.4142135624...` | 3.4142135624 | `n = 90` |
| `√3 − 1 = 0.7320508076...` | 3.7320508076 | `n = 25` |
| `e − 2 = 0.7182818285...` | 7.5277079302 | `n = 98` |
| `π − 3 = 0.1415926536...` | 15.9965944067 | `n = 8` |

`2.6180339887...` is `φ²`. This is not an artifact of the sampling range: for `α = 1/φ`, the arc
lengths are always a geometric progression with ratio exactly `φ`. At `n = 100` they are
`0.00502499874064149021` (11 copies), `0.00813061875578334875` (45 copies), and
`0.01315561749642483896` (44 copies), each exactly `φ` times the previous one. So the worst ratio is
`φ²`, reached whenever all three lengths are present; at `n = 2, 3, 5, 8, 13, ..., 144` there are
only two lengths, exactly `φ` apart.

The reason is the continued fraction of `1/φ = [0; 1, 1, 1, ...]`, whose truncations have denominators
equal to the Fibonacci numbers `F_k`. With `F_0 = 0, F_1 = 1`, the identity
`F_k φ − F_{k+1} = (−1)^k φ^{−k}` gives `F_k α = F_{k−1} + (−1)^k φ^{−k}`, so `||F_k α|| = φ^{−k}`.
For `F_k < n < F_{k+1}` the three gap lengths are consecutive powers of `φ`, namely `φ^{−k}`,
`φ^{−(k−1)}`, `φ^{−(k−2)}`, so their ratio is at most `φ²`; at `n = F_k` the smallest of these,
`φ^{−k}`, has not appeared yet and only `φ^{−(k−1)}` and `φ^{−(k−2)}` remain. Because every entry
in the continued fraction of `1/φ` is 1, `φ` is the irrational that is hardest to approximate by
fractions (Hurwitz's theorem), so no irrational step size has a worst ratio below `φ²`.

What this means in practice: for any `n`, the smallest arc is no longer than the average `1/n`, so
the largest arc is at most `φ²/n`, about `2.62/n`. No empty arc is more than 2.62 times the
average spacing, and a new point always goes into one of the longest arcs. For other step sizes
the worst ratio is larger, so at some `n` there is a wider hole relative to the average spacing.
This is what a hash table wants: the spacing stays bounded for every number of keys inserted so
far, not just on average.

One comparison at a fixed `n` can mislead: at `n = 100` exactly, `√2 − 1` shows a ratio of `2.414`,
below `φ`'s `2.618` at the same instant, because `√2 − 1` reached its own worst, `3.414`, at
`n = 90` and has come back down since. A table that keeps receiving keys cares about the worst ratio
over the whole range, and there `φ` wins.

## Why the hash table wants `φ`

Multiplicative hashing multiplies the key by a constant and takes part of the product as the index.
With a `w`-bit word and a table of `2^b` slots, the product is kept modulo `2^w` (the low `w` bits)
and the top `b` bits of that value are the slot number, so the index is
`(k * C mod 2^w) >> (w − b)`. Throwing away the high bits of the product is what wraps the
sequence onto the circle: the low `w` bits divided by `2^w` are exactly `{k·C / 2^w}`. The index
itself is `floor(2^b * {k·C / 2^w})`, so the positions of consecutive keys are the point sequence
`{kα}` above, rounded down to the `2^b` slot boundaries, with `α = C / 2^w`. The theorem covers
consecutive integer keys; any other key order gets no guarantee from this argument.

The constants in widest use are chosen so that the step size approximates `1/φ`:

```plaintext
0x9E3779B9          = 2654435769           = floor(2^32 / φ)
0x9E3779B97F4A7C15  = 11400714819323198485 = floor(2^64 / φ)
```

Both are odd, hence coprime to `2^w`, so the values `k·C mod 2^w` run through all `2^w`
possibilities before repeating. The 32-bit one is the constant `boost::hash_combine` adds into every
combined hash; the 64-bit one is the increment `splitmix64` steps its state by. The recommendation
itself is Knuth's, in TAOCP vol. 3, §6.4: pick the multiplier in golden ratio to the word size.

The three-gap theorem explains why the recommendation works. Before the top bits are taken, the positions `{kα}` have at most three distinct spacings at any moment, and for
`α = 1/φ` the ratio of longest to shortest gap never exceeds `φ²`, no matter how many points have
arrived. The hash-table constants are rational approximations to `1/φ`: `C / 2^w` follows the
golden-ratio rotation for a long stretch of keys, but not forever. With the 32-bit constant the gap
ratio before rounding to slots is already slightly above `φ²` at `n = 6` (`2.618034003`), reaches
`2.61825` at `n = 611` and `3.22` by `n = 28658`; the 64-bit constant agrees with `1/φ` for far
longer, and its continued fraction still eventually stops matching `1/φ`. Rounding positions down to
slot numbers is a second approximation: distinct point gaps can round into the same slot spacing,
so the slot spacings of a real table need not be limited to three values.

A different irrational keeps the three-gap guarantee but pays a larger ratio: 3.41 for `√2 − 1`,
7.53 for `e − 2`, 16.0 for `π − 3`, measured over the first hundred arrivals. No irrational step
does better than the golden ratio here: its worst ratio over all `n`, between the longest and
shortest gaps before rounding to slots, is `φ² ≈ 2.62`. The hex constant that looks like
numerology in a source file is that step scaled to the word size and rounded down.
