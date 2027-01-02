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
- [Why is the scaling factor the eighth power of twelve, not the twelfth?](#why-is-the-scaling-factor-the-eighth-power-of-twelve-not-the-twelfth)
- [Would other constants have led to a different system?](#would-other-constants-have-led-to-a-different-system)
- [Why is the acceleration of gravity not set to 1?](#why-is-the-acceleration-of-gravity-not-set-to-1)

**On the names of numbers**

- [Why is there "unino" but no "union"?](#why-is-there-unino-but-no-union)
- [Why "ter-" and not "tri-"?](#why-ter--and-not-tri-)
- [Doesn't "myriad" mean 10,000?](#doesnt-myriad-mean-10000)
- [Why both "doz" and "dozen"?](#why-both-doz-and-dozen)
- [How do the number names relate to Systematic Dozenal Nomenclature (SDN)?](#how-do-the-number-names-relate-to-systematic-dozenal-nomenclature-sdn)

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

- **Time.** The calendar is enough. The year and the half-day have a greatest common divisor, the nodus of 1/128 day. 12⁻³ nodus is the ternon, whose solar realization, the "solar ternon", is very nearly one nic. Chapter 2 of [revised.pdf](revised.pdf) builds the calendar units without any physical constant.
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

<!-- SYNC: the values are from Coincidences.md. Update together. -->

## Why is the scaling factor the eighth power of twelve, not the twelfth?

Because a step of that size is found in nature, whatever units are used. The rest energy of a nucleon is about 12⁸ times a typical chemical energy: with the unified atomic mass unit *u* for the one, and for the other the natural mass *M* formed from the quantum of action, the speed of light and the Rydberg constant,

*u*/*M* = 1.0004 × 12⁸.

This is a ratio of physical constants, so no choice of units enters into it. See Eq. (17;) of [revised.pdf](revised.pdf) §F and the blog post [The Scaling Factor U (= 12^8)](https://suchowan.seesaa.net/article/202605article_29_1.html).

Once the units are placed at human size, other constants turn out to keep the same step:

| Quantity | Value | Power of 12 |
|---|---|---|
| elementary charge | 1.025 di-atomic Coulomb | 12⁻¹⁶ |
| energy of a photon at 540 THz | 1.032 di-atomic Joule | 12⁻¹⁶ |
| unified atomic mass unit | 1.001 ter-atomic looloh | 12⁻²⁴ |
| half the Planck length | 1.014 tetra-atomic harmon | 12⁻³² |

With steps of 12¹², only the atomic mass unit would fall on a step. The prefixes follow the steps of 12⁸: atomic is 12⁻⁸, di-atomic 12⁻¹⁶, and so on. See [Scaling & Hierarchy](glossary.md#9-scaling--hierarchy).

The names of large numbers fit the same step. They are built on classical roots that English has not already taken, and these run out at "oct-"; steps of 12¹² would need more of them.

Not every constant falls on a step. The Bohr radius is 1.0025 × 12⁻⁹ harmon, one power of 12 below the atomic step, and can be read as about one "atomic uninoh", where ["unino"](#why-is-there-unino-but-no-union) stands for 12⁻¹. See also [Social Aliases](glossary.md#14-social-aliases). The ångström, 0.1 nanometer, fills the same kind of gap in the metric system.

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

## Why is the acceleration of gravity not set to 1?

Because it belongs to the Earth, not to nature in general. Systems such as TGM set it to 1 so that weight and mass can be handled with the same numbers. The Harmonic System gets the same convenience from a separate constant, the gee: the weight of 5 loolohs is simply 5 looloh gee. On another planet, only the gee changes.

The gee needs a number only when a force is wanted in harmonic Newtons, and that can wait until the last step. Its value is close to E;/2 harmon/nic², where E is the digit eleven, so the conversion can be done in the head:

- **Roughly:** shift by one digit, then halve. The result is about 9 % too large.
- **More closely:** shift by one digit, subtract the original number, then halve. The result is within 0.2 %.

For 5 looloh gee, 50; − 5; = 47;, and half of that is 23;6 harmonic Newtons.

See [Case Study: "looloh gee"](Deep_Structure_Form_and_Emptiness.md#52-case-study-looloh-gee) and, for the value, Table 5 of [revised.pdf](revised.pdf).

## Why is there "unino" but no "union"?

Names of powers of 12 come in pairs, ending in -on for the large ones and in -no for the small ones: 12⁸ is one unillion and 12⁻⁸ one unillino. The model is the pair "neutron" and "neutrino", where the diminutive -ino marks the small one; the -on is also that of "million".

Yet the pair seems to fail at the very first step. The partner of "unino" (12⁻¹) would be "uni-on" (12), and "union" is an ordinary English word with another meaning.

It does no harm, because 12 already has a name. The positive powers below 12⁸ keep the existing words dozen, gross and myriad, so that even first-time readers can infer the meaning from context. "Uni-on" is simply never needed.

That is just as well. "Uni-on" and "uni-no" look alike, stand only two powers of 12 apart, and would often appear in the same context. Unillion and unillino are sixteen powers apart, so a mix-up is easy to notice.

Because the two sides of the scale are read so differently, everyday quantities may fall on either side of 1, and the units themselves can be of everyday size.

See [revised.pdf](revised.pdf) §A.2 and the blog post [Design Principles and Unique Implementation](https://suchowan.seesaa.net/article/202605article_11_1.html).

## Why "ter-" and not "tri-"?

Because the rule behind the other roots gives no answer for three. The rule is to take, of the Latin and the Greek root, the one that English number names have not used. English took the Latin ones for billion, quadrillion, quintillion, sextillion and septillion, so the Greek ones are free: dillion, tetrallion, pentallion, hexallion and heptallion. For three, however, Latin and Greek share the same root, "tri-", and English has used it. With "tri-", 12²⁴ would be read as "trillion", which already means 10¹².

"Ter-" was at hand in the system itself. The "tertia" is short for the tertiary dozenal division of the day (see [Calendar Time Units](glossary.md#13-calendar-time-units)), and "tertiary" is a word that English readers already know. So 12²⁴, the number of entities in one [universal mol](glossary.md#7-supplementary-constants), is read as one terllion, and 12⁻³ as one terno.

## Doesn't "myriad" mean 10,000?

In Greek it did, but in today's English "myriad" usually means "countless" and is hardly ever used for the number 10⁴. There is little risk, then, that a reader takes 12⁴ for 10⁴.

What has to be avoided is the vague sense. This is why the leading "one" should not be omitted when a number is read: "one myriad" is a definite number, 12⁴, while "a myriad" may be just a great many. See [revised.pdf](revised.pdf) §A.2.

## Why both "doz" and "dozen"?

Both mean twelve, but they mark different digits. Within a group of four digits, "doz" is used for the first digit and "dozen" for the third: 2345; is read as "two doz three gross four dozen five". A listener can tell at once which of the two is meant.

"Doz" is always followed by "gross", or by a single digit and "gross", so even first-time readers can guess what it stands for. "Zen", the other possible short form, would be harder to guess.

## How do the number names relate to Systematic Dozenal Nomenclature (SDN)?

They have different jobs. The [duodecimal myriad system](myriad.pdf) is a naming scheme for pure numbers. [SDN](https://dozenal.org/article-volan-systematic-dozenal-nomenclature.html) also supplies prefixes for units, and the units of the Harmonic System can take them.

| | SDN | duodecimal myriad system |
|---|---|---|
| Large powers | every power of 12 is named by its exponent: unqua, biqua, triqua, … | every eighth power gets a new name: unillion, dillion, terllion, …; those below 12⁸ are read with dozen, gross and myriad |
| Small powers | uncia, bicia, tricia, … | unino, dino, terno, …, then unillino, dillino, … |
| Use | pure numbers and prefixes for units | pure numbers only; the units have prefixes of their own, such as atomic and cosmic |

When SDN prefixes are put on Harmonic units, only powers divisible by 4, and −1, −2 and −3, should be used; dozen, gross and doz gross stand in for the powers 1, 2 and 3. See [Number counting](README.md#5-number-counting).
