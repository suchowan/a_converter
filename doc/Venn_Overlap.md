# How Narrow Is the Overlap?

*Part of the [Universal Unit System / Harmonic System](../README.md).*

<p align="center">
  <a href="https://suchowan.seesaa.net/article/202602article_6_1.html"><img src="pic/VennUGE.png"
     title="The Overlap That Creates the Harmonic System (click to open blog post)"/></a>
</p>

The Harmonic System lies where three independently built systems overlap: the Universal Unit System (atomic constants), the Gravitic System (*G*) and the Earth Local System (the calendar).
The blog post [The Overlap That Creates the Harmonic System](https://suchowan.seesaa.net/article/202602article_6_1.html) explains the three circles, which are drawn in [revised.pdf](revised.pdf) §E.
This page estimates how narrow the overlap is, and which of the circles could be moved to make it happen.

In short: the calendar falls into a window only 1/720 of a dozenal digit wide, with almost nothing that could have been adjusted. That is the surprising part; the rest is less so.

## The window

The blue circle is the range between two ways of fixing the units, one by the Rydberg constant *R*<sub>∞</sub> and one by the Bohr radius *a*<sub>B</sub>.
When *R*<sub>∞</sub> fixes them, 12<sup>9</sup> *a*<sub>B</sub> = 1.003 458 008 53 universal meters ([converter](https://suchowan.github.io/a_converter/js/index.html?m=102f0&d=0&fu=8&fq=1.0000000000&fe=9&fr=12&fp=0&fl=0&tu=0&tr=10&tp=0&tl=0&fm=off&tm=off&c=Convert)), so the two ends are only 0.346 % apart.

Units are compared here up to powers of 12, so the whole range available is one dozenal digit, a factor of 12.
Since log 12 / log 1.003 458 = 719.8, the window takes up about **1/720** of it.

## Where the systems fall

The position in the window runs from 0 (*R*<sub>∞</sub>) to 1 (*a*<sub>B</sub>).

| System | Fixed by | Position |
|--------|----------|----------|
| GCD | the [nodus](glossary.md#13-calendar-time-units), day/2<sup>7</sup>, the greatest common divisor of the year and the half-day in Eq.α | 0.265 |
| Harmonic | *R*<sub>∞</sub> with the factor 1,0017; (= 20755.), chosen to follow the GCD system | 0.265 |
| Gravitic | 35*G* | 0.286 |

- The GCD and Gravitic systems differ by 7.3 × 10<sup>−5</sup>: 12<sup>−7</sup> GCD gram = 1.000 073 15 gravitic gram ([converter](https://suchowan.github.io/a_converter/js/index.html?m=103f0&d=3&fu=0&fq=1.0000000&fe=-7&fr=12&fp=0&fl=0&tu=7&tr=10&tp=0&tl=0&fm=off&tm=off&c=Convert)).
- The Harmonic and GCD systems differ by 2.9 × 10<sup>−7</sup>, about 9 seconds per year: 12<sup>3</sup> nic = 1.000 000 29 solar nodus ([converter](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=2&fu=0&fq=1.0000000&fe=3&fr=12&fp=0&fl=0&tu=6&tr=10&tp=0&tl=0&fm=off&tm=off&c=Convert)).

## Step by step

The odds below are rough guides. They assume that, without any reason for agreement, positions would be spread evenly on a logarithmic scale.

| Step | What holds | What could be adjusted | Rough odds |
|------|------------|------------------------|------------|
| 1 | the calendar falls into the window | almost nothing (only the form of Eq.α) | 1/720 ≈ 0.14 % |
| 2 | some multiple of *G* falls into the window | the integer *n*, in *nG* or 4π*nG* | 70/720 ≈ 10 % |
| 3 | inside the window, the Gravitic system is within 7.3 × 10<sup>−5</sup> of the GCD system | nothing | 2 × 7.3 × 10<sup>−5</sup> / 0.346 % ≈ 4 % |
| 4 | rounding the factor to 1,0017; costs only 2.9 × 10<sup>−7</sup> | nothing | 2.9 × 10<sup>−7</sup> / (½ × 1/20755) ≈ 1.2 % |

- **Step 1** is the one that stands out. The rotation of the Earth and the atomic constants have no physical connection, yet they meet within 1/720 of a dozenal digit. This is where [revised.pdf](revised.pdf) §3.1 puts its exclamation mark.
- **Step 2** is not remarkable, because *n* was picked to make it hold. Up to *n* = 35 the two series offer 70 candidates, and 35*G* is the only one that falls into the window. The next ones are 5031*G* and 4π × 401 *G*, and both are in effect 35*G* again, two dozenal digits up (12<sup>2</sup> × 35 = 5040), so among small integers there was no second choice.
- **Step 3** is measured against the width of the window, since *n* was chosen to land inside it but not where.
- **Step 4** is measured against half a unit in the last digit of the factor.

## Why 12 does not weaken the estimate

It may seem that the base was one more thing to adjust. It was not:

- **Atomic constants.** 1/(*R*<sub>∞</sub>*a*<sub>B</sub>) = 4π/α = 1722.05 is 0.34 % below 12<sup>3</sup>. Among the bases from 2 to 20, only 12 has a power within 2 % of it.
- **Calendar.** In Eq.α the least common multiple of the year and the half-day is 2,992,064 times their greatest common divisor, 0.20 % above 12<sup>6</sup>. Again, only 12 has a power within 2 %.

Either one alone would settle the base. That both point to 12 is a further coincidence, outside the four steps.

Nor was 12 brought in for this system. The year holds 12.37 lunar months, and solar calendars already use 12 months; 12-tone equal temperament, built on the fifth, gives a usable major third as well (see [Calendar design, and what comes beyond it](../Entrypoints.md#calendar-design-and-what-comes-beyond-it)).

## What this page does not claim

- The odds should not be multiplied into a single probability. The agreements were noticed first and estimated afterwards, and that selection is not accounted for.
- The 1/720 of step 1 has to be discounted by whatever freedom there was in the form of Eq.α, whose last term 2<sup>−6</sup> gives the nodus.
- No cause is suggested. These are coincidences that the system puts to use.

## See also

- [Design and Chance](https://suchowan.github.io/a_converter/doc/Design_and_Chance_en.pdf): this page and its background in 14 slides (also in [Japanese](https://suchowan.github.io/a_converter/doc/Design_and_Chance_ja.pdf)).
- [Coincidences by Chance and the Fields They Serve](Coincidences.md): agreements in other fields that nobody aimed at.
- [The Narrow Window for the Emergence of 128 as a Denominator](https://suchowan.seesaa.net/article/202612article_30_1.html): the red calendar circle can arise independently of the other two only while 31/128 is a convergent of the year's fraction of a day, a span of about a millennium that includes the present.
- [Natural Time Scale](pic/NaturalTimeScale.png): the calendar and the atomic constants on one time axis.
