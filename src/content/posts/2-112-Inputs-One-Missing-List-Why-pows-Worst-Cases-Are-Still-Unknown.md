---
title: "2^112 Inputs, One Missing List: Why pow's Worst Cases Are Still Unknown"
author: ntysdd
pubDatetime: 2026-12-15T15:42:00Z
modDatetime: 2026-12-15T16:06:00Z
description: |
 CORE-MATH's pow is correctly rounded unless it prints an error message, because the general worst
 cases for x^y are still unknown. Every function still on the exception list takes two variables,
 and the search space is about 2^112 pairs.
tags:
  - Floating-Point
  - C
---

The CORE-MATH project keeps a [page of worst cases](https://core-math.gitlabpages.inria.fr/worst.html).
Next to each function's source sits a file `xxx.wc` listing the inputs that are hardest to round
correctly, and the page tells you how complete each list is. For binary64, the answer is
reassuring: every function's worst cases cover the full range. Then come the exceptions, quoted
verbatim:

> - for pow(x,y), worst cases are mainly computed for exponents y such that x^y might be exact or midpoint;
> - for atan2(y,x), only a restricted set of worst cases has been computed;
> - for hypot(x,y), only a restricted set of worst cases has been computed;
> - for atan2pi(y,x), only a restricted set of worst cases has been computed.

Read that list again. pow, atan2, hypot, atan2pi. Every exception is a function of *two* variables.
Every function of one variable is done. That is not a coincidence, and this post is about why the
two-variable case, pow in particular, is the one that still resists.

I should say up front what the page says: "worst cases are mainly computed for exponents y such that
x^y might be exact or midpoint". It is not a minor caveat. It means the list of hardest inputs for
the general power function is, as a matter of public record, incomplete. The ARITH 2023 paper that
describes CORE-MATH's binary64 pow says so in its abstract: the algorithms are correct "modulo the
knowledge of hardest-to-round cases." This post explains what that phrase leaves open.

I came to this list while porting CORE-MATH to Java; [that port](https://github.com/ntysdd/core-math-java/)
is open source now, and the `.wc` files are the part of the library I keep coming back to.

## What a worst case is

Correct rounding means returning the floating-point number you would get if you computed the exact,
infinitely precise result and then rounded it once. For `sqrt` and the four arithmetic operations
IEEE 754 requires this. For `exp`, `log`, `sin`, `pow` and friends it only recommends it, which is
why your libc's `pow` is allowed to be a little bit wrong.

The obstacle is the [Table Maker's Dilemma](https://perso.ens-lyon.fr/jean-michel.muller/Intro-to-TMD.htm).
You cannot compute `f(x)` exactly, so you compute an approximation `y*` with, say, `m` bits of
accuracy and round that. This agrees with rounding the exact value unless the exact value sits
extremely close to a rounding boundary: a representable number, or a midpoint between two
consecutive ones. A *worst case* is an input where `f(x)` lands closest to such a boundary. Find the
worst case and you know how large `m` must be to guarantee correct rounding for every input. This is
Ziv's strategy: compute cheaply, and if the result is too close to a boundary to decide, recompute
with more precision, repeat. The worst cases tell you where the ladder can stop.

How close can it get? Lefèvre and Muller's [search page](https://perso.ens-lyon.fr/jean-michel.muller/Intro-to-TMD.htm)
exhibits a worst case for `log` on `[e^4, e^8]` whose binary expansion contains a run of 60
consecutive identical bits (115 significant bits in all before the deciding bit). So a correctly
rounded `log` there needs about 115 bits of intermediate precision, not 53. That number, 115, is the
kind of thing a worst-case search produces. For pow, the corresponding number for the *full* input
domain is what nobody has.

## What CORE-MATH's pow actually does

The [ARITH 2023 paper](https://arith2023.arithsymposium.org/papers/Towards%20a%20Correctly-Rounded%20and%20Fast%20Power%20Function%20in%20Binary64%20Arithmetic.pdf)
by Hubrecht, Jeannerod and Zimmermann builds pow as three phases of increasing precision: about 63
correct bits (double-double arithmetic), then about 113 bits (128-bit), then about 240 bits (256-bit).
Each phase ends with a rounding test; if it can decide the answer, it returns. The first phase
settles the vast majority of inputs; the paper puts the chance of needing the second phase at
roughly one in a thousand when the base is outside (1/√2, √2).

The third phase is where the missing list shows up. Because the worst cases for general pow are not
known, the third phase cannot simply promise to terminate. Instead it keeps a final rounding test,
and if even 240 bits are not enough to decide, it prints an error message together with the offending
`x` and `y`. The paper is explicit about the guarantee this gives: whenever the function does *not*
print that error, the returned value is correctly rounded. The error path is a trapdoor that, if it
ever fires, "will enrich the knowledge of hard-to-round cases." In other words, the implementation is
correctly rounded *unless it tells you it isn't*, and the reason it might tell you is precisely that
the worst-case list is incomplete. If the list were complete, you could hard-code the few exceptional
inputs and delete the trapdoor.

So the worst cases that *are* known for pow are not the general ones. The paper computes them for an
explicit structured set of exponents, and the `pow.wc` file reflects exactly that. To see why those
particular exponents are special, we have to look at what makes pow different from exp.

## pow lands on boundaries; exp never does

One contrast here is easy to miss. For `exp(x)` with `x` a nonzero binary64 number,
`exp(x)` is transcendental (Lindemann–Weierstrass, since every binary64 number is algebraic).
A transcendental number is never exactly a floating-point value and never exactly a midpoint, because
both are rational. So `exp` has *no* exact or midpoint cases at all (away from the trivial `x = 0`).
The same holds for `log` and the trig functions at algebraic arguments, away from their trivial
zeros. Ziv's ladder always terminates
for them, because the exact result is never precisely on a boundary.

pow is different. Both inputs are rational, so `x^y` is algebraic, and for structured pairs it lands
*exactly* on the grid. Two examples you can check with Python's `fractions`, no library needed:

```python
from fractions import Fraction
Fraction(3, 2) ** 3       # 27/8  -> 3.375, exactly a binary64 value
Fraction(5, 4) ** 23      # 11920928955078125 / 70368744177664
                            # numerator is an odd 54-bit integer -> exactly a midpoint
```

`pow(1.5, 3)` is exactly representable; `pow(1.25, 23)` is exactly halfway between two doubles. The
exponent 23 is the first one for which 5^n needs 54 bits (5^22 still fits in 52), which is what makes
the result a midpoint instead of another exact value. On inputs like these, Ziv's strategy never
terminates: more precision just confirms you are on the boundary, forever. They have to be detected
and handled separately. Christoph Lauter's 2006 report
[Exact and mid-point rounding cases of power(x,y)](https://ens-lyon.hal.science/ensl-00117433/) puts
the number of exact-case arguments at *at least 2^35*, and notes that simple tests on `x` and `y` do
not suffice to find them. Lauter and Lefèvre's [rounding boundary test](https://ieeexplore.ieee.org/document/4663059)
(IEEE TC, 2009) is the efficient filter CORE-MATH uses; it shows all exact and midpoint cases fall
inside a small explicit set of exponent shapes: integer exponents from 2 to 35, and dyadic exponents
`n / 2^k` with odd `n` between 3 and 35 and `k` between 1 and 5, over odd-integer bases. CORE-MATH has
computed worst cases for all pairs in that set. That is the "mainly computed for exponents y such
that x^y might be exact or midpoint" of the web page. The structured cases are tamed. The general
case is not.

The two difficulties are independent. Filtering exact/midpoint cases makes Ziv's ladder
terminate; it does nothing to tell you how close a *non*-boundary result can get. That second question
is the worst-case search, and it is the one that is open.

## This is not hypothetical

The struggle is documented in the libraries people actually shipped. GNU libc used to carry MathLib's
correctly rounded pow, but the slow paths were gradually removed after release 2.27; the commit that
pulled them out, in February 2018, cites "ridiculous slowdowns of up to 100000x" when the
highest-precision path triggered. Correct rounding was traded away for speed. Sun's LIBMCR went the
other way and kept the ladder; the ARITH 2023 paper reports that on its set of roughly a million test
pairs, LIBMCR's `pow` fails to terminate for 15 of them, among them
`pow(2.5548540160781026, 2.0224743345857012)`. CRlibm's pow is marked experimental, and on one
hard-to-round case the same paper records it returning `-5` instead of a number. Three libraries,
three different ways of failing to give a provably correctly rounded pow. CORE-MATH's trapdoor is
the honest version of the same problem: it would rather print an error than guess.

## The counting wall

A one-variable binary64 function has on the order of 2^64 inputs. pow has two. The ARITH 2023 paper,
citing Lauter's thesis, estimates about **2^112 pairs (x, y) for which x^y lies in the binary64
range**. That is the search space.

There is a useful random model for how hard the hardest input should be. If you sample `M` inputs and
the distances to the nearest boundary behave roughly uniformly, the smallest distance is about `1/M`
of an ulp, so the hardest result agrees with a boundary for about `53 + log2(M)` bits. For a
one-variable function, `M ~ 2^64` gives about 117 bits, comfortably consistent with the 115-bit log
worst case above. For pow, `M ~ 2^112` gives about **165 bits**. (This is a heuristic, not a theorem;
the distances are not literally uniform. But it is the right order of magnitude, and it is why the
third phase reaches for 240 bits: roughly 75 bits of margin over the expected hardest case, making an
unknown case that defeats it astronomically unlikely, but "astronomically unlikely" is exactly the
phrase correct rounding is not allowed to settle for.)

The search itself is the harder half. Exhaustive search over 2^112 inputs is out of the question.
The clever algorithms do not rescue it, because they are one-variable algorithms.

## No symmetry to fold the domain

One might hope to shrink those 2^112 pairs with an identity. For univariate functions the usual
suspects do not do that. `sin` and `cos` are periodic and `exp(x + k ln 2) = 2^k exp(x)` preserves
the significand, but neither shift maps a binary64 number to a binary64 number, because `π/2` and
`ln 2` are not representable. Lefèvre and Muller, reporting the search for `exp` and `log`, put it
plainly: there is "no known way of deducing the worst cases in a domain from the worst cases in
another domain", and the whole domain had to be covered, one exponent range at a time. Where the
shift is exact, the reduction does work: for `exp2` the shift is the integer 1, so `exp2(x + 1)`
is exactly `2 exp2(x)` and one binade tells you the rest.

pow has no such symmetry. Scaling the base gives `pow(2^k x, y) = 2^{ky} pow(x, y)`, and for
non-integer `y` the factor `2^{ky}` is *not* a power of two: it changes the significand, so it does
not preserve rounding boundaries. Shifting the exponent gives `pow(x, y + k) = x^k pow(x, y)`, and
`x^k` is not a power of two either. There is no periodicity and no mantissa-preserving scaling to
collapse the domain. You are stuck with the full 2^112 pairs. (This paragraph is reasoning, not a
citation; it is the structural reason a two-variable search cannot borrow a shortcut from the
one-variable case.)

## The algorithms are one-variable

The two workhorses of worst-case search both take a single variable. Lefèvre's algorithm (the
"L-algorithm", from the [1998 Table Maker's Dilemma paper](https://hal-lara.archives-ouvertes.fr/hal-02101765/document)
of Lefèvre, Muller and Tisserand) searches a binade of `N` inputs in about `O(N^{2/3})` by approximating
the function with line segments and bounding how close a segment can pass to a lattice point. The
[SLZ algorithm](https://ieeexplore.ieee.org/document/1388198) of Stehlé, Lefèvre and Zimmermann
(IEEE TC, 2005) reduces the problem to Coppersmith's method for finding small values of polynomials
via lattice reduction, reaching `O(N^{(d+1)/(2d+1)+ε})` for a degree-`d` approximation, with a
detailed analysis for `d = 2` bringing that to `O(N^{4/7+ε})` (against the `O(N^{2/3+ε})` of
Lefèvre's algorithm); for larger `d` it can also certify the *absence* of worst cases closer than
`N^{-k}` in `O(N^{1/2+ε})`. These are genuinely sublinear, and they are how the one-variable lists got
finished. The CORE-MATH lists are mostly computed with Zimmermann's [BaCSeL](https://gitlab.inria.fr/zimmerma/bacsel)
tool, and the partial pow search itself ran on computer resources from CERN and Grid 5000.

But SLZ is a one-variable algorithm; the title says so. You could fix `y` and search `x^y` as a
function of `x`, but there are astronomically many relevant exponents, each needing its own search;
the product is still hopeless. The ARITH 2023 paper states the conclusion plainly: a full
search for hardest-to-round cases "is not possible, even with clever algorithms like SLZ." What
stands in for a bivariate SLZ is not much: the [CORE-MATH paper from
2022](https://doi.org/10.1109/arith54963.2022.00014) says that no clever algorithm exists for the
search for hard-to-round cases of bivariate functions, that Stehlé sketched an extension of SLZ in
his thesis and that it was never implemented, and notes some progress by Brisebarre and Hanrot that
might apply to bivariate functions. That is the research gap.

## A hard case you can verify

To make "hard" concrete, here is a genuine hard-to-round case from Hubrecht's
[CIRM 2024 slides](https://www.cirm-math.fr/RepOrga/3047/Slides/Hubrecht.pdf):

```
pow(0.5233183843029624, 0.3125) ≈ (7357057369810935 + 2^-53.14...) · 2^-53
```

The exact result sits about `2^-53.14` ulp above the binary64 value `7357057369810935 · 2^-53`. That
is roughly 53 extra agreeing bits on top of the 53 you started with, about 106 bits before the
deciding bit. You can check it in a few lines of `mpmath`, using the exact binary64 value of the
decimal (not the decimal itself, which differs by a fraction of an ulp and changes the answer):

```python
import mpmath as mp
mp.mp.prec = 300
x = mp.mpf(float("0.5233183843029624"))   # the exact double, 0x1.0bf06323f41cfp-1
v = x ** mp.mpf("0.3125")
m = v / mp.mpf(2) ** (-1 - 52)             # significand on the 53-bit grid
print(mp.nstr(m - mp.floor(m), 20))        # 1.0097e-16  ≈ 2^-53.14
```

The exponent `0.3125 = 5/16` is dyadic with odd numerator 5 and `k = 4`, so it lies in the structured
set S. This is exactly the kind of case CORE-MATH's list covers. The cases nobody has bounded are the
ones with general `y`, where no such structure is available.

## The one-variable frontier is closing

The one-variable completion is recent. At ARITH 2026, Lefèvre, Ly and
Zimmermann presented [Computing hard-to-round cases of sin, cos, tan in double precision](https://inria.hal.science/hal-05593313):
a brute-force *linear* search, made feasible by a reduction that splits each binade into arithmetic
progressions on which `sin` is nearly constant, plus multi-threading and SIMD, that produced the
full set of hard-to-round cases for the binary64 trigonometric functions. Their conclusion: "the
Table Maker's Dilemma is now fully solved for the most common univariate binary64 functions." Note
the method: not a sublinear algorithm but raw exhaustive search, affordable because the input count
is 2^64, not 2^112.

The one-variable functions fell to a combination of sublinear search and, in the end, brute force.
The two-variable functions (pow, atan2, hypot, atan2pi) are the ones still on the exception list,
because neither lever reaches 2^112.

## What I take away

The `pow` in CORE-MATH is correctly rounded unless it prints an error. That is an honest, useful,
conditional guarantee, and it is the best anyone can currently prove for general binary64 pow. The
condition is not an implementation defect; it is a missing mathematical fact: the list of hardest
inputs for the general power function does not exist yet. Until someone produces it, "fast and
almost always correctly rounded" and "provably always correctly rounded" remain two different
products, and pow is the place where the gap is widest.

The gap is wide because pow is two variables deep. Two variables multiply the input count (about
2^112 pairs land in range), put both the sublinear searches and the exhaustive scans out of reach,
and introduce a dense family of exact and midpoint cases that a one-variable transcendental function
does not have. The algorithms that finished exp and sin are one-variable algorithms. The exception
list on the CORE-MATH page is, function for function, the list of problems those algorithms cannot
yet reach.

## Postscript

While this post was being written, I ran a scan that found a hard-to-round case for `pow` one bit
deeper than the record in `pow.wc`: 118 identical bits after the round bit, against 117 for the
previous one. I have submitted it to CORE-MATH; if it checks out, the exact inputs will be in
`pow.wc` when that file is updated, and `pow.wc` is the place to look for them.

## References

- CORE-MATH, [worst cases](https://core-math.gitlabpages.inria.fr/worst.html) and [project page](https://core-math.gitlabpages.inria.fr/).
- A. Sibidanov, P. Zimmermann, S. Glondu, [The CORE-MATH Project](https://doi.org/10.1109/arith54963.2022.00014), ARITH 2022.
- T. Hubrecht, C.-P. Jeannerod, P. Zimmermann, [Towards a correctly-rounded and fast power function in binary64 arithmetic](https://arith2023.arithsymposium.org/papers/Towards%20a%20Correctly-Rounded%20and%20Fast%20Power%20Function%20in%20Binary64%20Arithmetic.pdf), ARITH 2023. Extended version: [hal-04159652](https://inria.hal.science/hal-04159652).
- T. Hubrecht, [Towards a correctly rounded x^y in double precision](https://www.cirm-math.fr/RepOrga/3047/Slides/Hubrecht.pdf), CIRM slides, March 2024.
- C. Q. Lauter, V. Lefèvre, [An Efficient Rounding Boundary Test for pow(x, y) in Double Precision](https://ieeexplore.ieee.org/document/4663059), IEEE Trans. Computers 58(2), 2009.
- C. Q. Lauter, [Exact and mid-point rounding cases of power(x,y)](https://ens-lyon.hal.science/ensl-00117433/), research report, 2006.
- V. Lefèvre, J.-M. Muller, A. Tisserand, [The Table Maker's Dilemma](https://hal-lara.archives-ouvertes.fr/hal-02101765/document), IEEE Trans. Computers 47(11), 1998.
- V. Lefèvre, J.-M. Muller, [Worst cases for correct rounding of the elementary functions in double precision](https://inria.hal.science/inria-00072594v1/document), ARITH 15, 2001.
- D. Stehlé, V. Lefèvre, P. Zimmermann, [Searching worst cases of a one-variable function using lattice reduction](https://ieeexplore.ieee.org/document/1388198), IEEE Trans. Computers 54(3), 2005.
- V. Lefèvre, T. Ly, P. Zimmermann, [Computing hard-to-round cases of sin, cos, tan in double precision](https://inria.hal.science/hal-05593313), ARITH 2026.
- J.-M. Muller, [Introduction to the Table Maker's Dilemma](https://perso.ens-lyon.fr/jean-michel.muller/Intro-to-TMD.htm) (search page and log worst case).
- P. Zimmermann, [BaCSeL](https://gitlab.inria.fr/zimmerma/bacsel) (worst-case search tool).

