# Frequently Asked Questions

*Part of the [Universal Unit System / Harmonic System](../README.md).*

<!-- SYNC: the first four questions are also in ../index.html (the fourth one shortened). Update together. -->

Numbers ending in `;` are dozenal. Where it matters, upright text marks what is by design and *italic* what is [*by chance*](../README.md#a-navigational-tool-for-the-cosmos).

**Getting started**

- [Where should I start reading?](#where-should-i-start-reading)
- [What is the Harmonic System?](#what-is-the-harmonic-system)
- [How does it relate to SI?](#how-does-it-relate-to-si)

**On units built from physical constants**

- [Are units based on physical constants convenient for everyday use?](#are-units-based-on-physical-constants-convenient-for-everyday-use)
- [Could such a system have been made before the physical constants were known?](#could-such-a-system-have-been-made-before-the-physical-constants-were-known)

**On the design**

- [Why base twelve?](#why-base-twelve)
- [Do the units change when the CODATA values are revised?](#do-the-units-change-when-the-codata-values-are-revised)
- [How do the constants lead to units of human size?](#how-do-the-constants-lead-to-units-of-human-size)
- [Would other constants have led to a different system?](#would-other-constants-have-led-to-a-different-system)

---

## Where should I start reading?

Find the entry that matches your interests in [Entrypoints.md](../Entrypoints.md) — metrology, physics, astronomy and calendars, chemistry, representation, or the overall structure.

## What is the Harmonic System?

The most important implementation of the Universal Unit System (UUS): a layer designed so that key physical and astronomical constants approximate multiples or submultiples of integer powers of twelve.

## How does it relate to SI?

UUS is designed to coexist with SI, not replace it. Since the 2019 SI redefinition, the SI conversion factors of the Harmonic System have been stable: CODATA adjustments affect them only through the Rydberg constant and, for electromagnetic units, the fine-structure constant, so far by less than one part in 10⁹.

## Are units based on physical constants convenient for everyday use?

In general there is no reason to expect it. In the Harmonic System it happens:

- 1 hour = 60; tertias (50 seconds each), just as 1 hour = 60 minutes
- *9 harmons ≈ 8 feet*
- 100;°H ≈ 100 °C, and *0;°H ≈ −100 °F*

The tertia was hardly a choice: counting the day, one full rotation relative to the Sun, in twelves leads to 12⁻³ day, and what was left to decide was to give it the name "tertia". The base point of °H was chosen, by the boiling point of water. The harmon and the size of the degree follow from the physical constants and the calendar, and were not fitted to feet or to familiar degrees.

See [Cognitive and Practical Affinity](../README.md#cognitive-and-practical-affinity) for more such cases, and [Coincidences by Chance and the Fields They Serve](Coincidences.md) for their counterparts in the sciences.

## Could such a system have been made before the physical constants were known?

The exact definitions would have differed, but units of nearly these sizes were within reach.

- **Time.** The calendar is enough. The year and the half-day have a greatest common divisor, the nodus of 1/128 day, and 12⁻³ nodus is the nic. Chapter 2 of [revised.pdf](revised.pdf) builds the calendar units without any physical constant.
- **Length.** The metric system started from the Earth's meridian. With base twelve, 12⁻⁷ of the meridian quarter is a length 2.5 % longer than the harmon.
- **Mass.** A cube of water on that length, divided by 12², is about 15 % heavier than the looloh; a cube of ice, about 5 %.

For everyday use these are close: 2.5 % of a harmon is 7 mm, and 5 % of a looloh is 7 g. The old French foot was 6.6 % longer than the English one, and both were called a foot.

The time unit agrees closely because the Harmonic System was matched to the calendar by design. Before that step, the Rydberg constant alone gives a time unit within 0.1 % of it, and that is *by chance*. So are the agreements in length and mass.

What is by chance on one route could have been the design on another. The exact size would then have been settled in some other way: by the meridian, as the meter first was, or by a simple ratio to a unit already in use. Exactly 8/9 foot, for instance, is only 0.5 % shorter than the harmon.

Such an exchange is possible because units and constants are tied to one another by multiplication, division and square roots. Fix the harmon, and the speed of light, at 12⁸ harmons per nic, gives the nic; the quantum of action then gives the looloh. Fix the nic instead, and the harmon follows from it. Whichever is fixed first is by design, and what the others happen to match is by chance. The number of coincidences stays the same; only the starting point moves.

<!-- SYNC: the figures are from Venn_Overlap.md, "Why 12 does not weaken the estimate". Update together. -->

## Why base twelve?

Not for its many divisors, the usual argument for it, but because two unrelated numbers point to it. Among the bases from 2 to 20, only 12 has a power within 2 % of either:

- **Atomic constants.** 4π/α = 1722.05 is 0.34 % below 12³. It ties the Rydberg constant to the Bohr radius, so in base twelve both can come out near a power of the base. In base ten they cannot: the nearest power, 10³, is off by a factor of 1.72.
- **Calendar.** The least common multiple of the year and the half-day is 2,992,064 times their greatest common divisor, 0.20 % above 12⁶.

Neither shows up in decimal notation, which may be one reason why such a system was not noticed earlier.

See [How Narrow Is the Overlap?](Venn_Overlap.md#why-12-does-not-weaken-the-estimate)

## Do the units change when the CODATA values are revised?

No. The units are defined by assigning exact values to physical constants (the speed of light, the quantum of action, the Boltzmann constant and the Rydberg constant). A new measurement does not move the units; it only improves the factors that convert them to SI. See [revised.pdf](revised.pdf) §3.2.

## How do the constants lead to units of human size?

By steps of 12⁸, not of 12. The speed of light is exactly 12⁸ harmons per nic, and the atomic, the everyday and the cosmic scale of the system lie 12⁸ (about 430 million) apart. With steps that wide, only one scale is of human size, so asking for human size leaves nothing more to choose.

See also a [2014 blog post](https://suchowan.seesaa.net/article/201410article_11_1.html) on why TGM is not based on fundamental constants, which answers this and two related objections.

## Would other constants have led to a different system?

Not by much. With the speed of light and the quantum of action fixed, one more constant sets the size of the units. *Several candidates give nearly the same length*:

| Third constant | Length unit compared with the harmon |
|---|---|
| Rydberg constant | −0.09 % |
| unified atomic mass unit | −0.14 % |
| Bohr radius | +0.25 % |
| half the Planck length | +1.4 % |

The Rydberg constant and the Bohr radius are related through the fine-structure constant, so they do not count as independent.
For gravitation, the factor 35 in 35 *G* brings the difference down to 0.007 %, but that factor was picked to fit; see [How Narrow Is the Overlap?](Venn_Overlap.md).
