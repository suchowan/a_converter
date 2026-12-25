# Coincidences by Chance and the Fields They Serve

*Part of the [Universal Unit System / Harmonic System](../README.md).*

<!-- SYNC: the values and categories here restate the "Coincidences" sheet of condensed.xlsx, which computes them from the Clock_by_Rydberg sheet. Update together. -->

The README marks some correspondences of the Harmonic System as *by chance*: they were not aimed at, since the sizes of the units are fixed by physical constants and leave no freedom to adjust them.
Several of these chance coincidences make a representative quantity of some field come out near 1 (or a simple fraction) in Harmonic units, so that a specialist can use a familiar quantity as a foothold.
This page collects such cases, field by field.
The values are computed in the *Coincidences* sheet of [condensed.xlsx](condensed.xlsx).

Two remarks on what this page is not:

- **It is not exhaustive.** It collects the cases noticed so far, and more may be found.
- **It is not a proposal to change notation.** Quantity symbols and established units such as *e*, *a*<sub>B</sub>, *u* or the electron volt keep their place. The relations below are aids to intuition: they only make the sizes of those quantities easy to picture when they are expressed in Harmonic units.

A coincidence is counted only if it meets three conditions:

1. nothing in the system was adjusted to produce it;
2. its deviation is stated as a number;
3. the quantities on its two sides come from independent sources.

| Field | Relation | Ratio | Deviation | Category |
|-------|----------|-------|-----------|----------|
| Chemistry | unified atomic mass unit *u* ≈ 1 ter-atomic looloh (<sub>3-</sub>l) | 1.0013527 | +0.135 % | independent coincidence |
| Optics | photon energy at 540 THz ≈ 1 di-atomic Joule (<sub>2-</sub>J) | 1.0322772 | +3.228 % | independent coincidence |
| Thermodynamics | specific heat of water ≈ ½ <sub>±</sub>J/(<sub>±</sub>l <sub>±</sub>K) | 1.0050795 | +0.508 % | independent coincidence |
| Electromagnetism | elementary charge *e* ≈ 1 di-atomic Coulomb (<sub>2-</sub>C) | 1.0250945 | +2.509 % | independent coincidence |
| Electrochemistry | elementary charge per natural mol ≈ 1 cosmic Coulomb / universal mol (<sub>+</sub>C/<sub>±</sub>mol) | 1.0250945 | +2.509 % | derived from another row |
| Atomic physics | Bohr radius ≈ 12<sup>−9</sup> harmon | 1.0025394 | +0.254 % | structural |
| Meteorology, engineering | molar volume of an ideal gas at the standard atmosphere and the triple point of water ≈ 100; <sub>±</sub>c per universal mol | 1.0171348 | +1.713 % | independent coincidence |

**Notes**

- **Chemistry.** From Eq. (17;) of [revised.pdf](revised.pdf), *U* ≈ *u*/*M* = 12<sup>8</sup>; see also the [universal mol](glossary.md#7-supplementary-constants) and its [picture as a cube](pic/WaterMolCube.png). The deviation reflects the free parameter in defining *u* (1/12 of carbon-12).
- **Optics.** 540 THz is the CIPM's rounding of the peak of the luminous efficiency (near 555 nm). This is why the weighting of the [effective Watt](glossary.md#4-derived-units--dynamical) peaks at 1/1.032277 ≈ 96.87 % rather than 100 %.
- **Thermodynamics.** Computed with 4184 J/(kg K).
- **Electromagnetism.** *e* = ω<sub>2</sub> × <sub>2-</sub>C with ω<sub>2</sub> = 12√α, so the deviation is ω<sub>2</sub> − 1, a structural constant; the coincidence itself is α<sup>−1</sup> ≈ 12<sup>2</sup> (137 ≈ 144). Particle energies can therefore be pictured without a separate unit such as the electron volt, which may of course still be used.
- **Electrochemistry.** The Faraday constant *F* = *e*/<sub>♮</sub>mol: the electromagnetism row divided by 1 [natural mol](glossary.md#1-base-units-natural) = 12<sup>−24</sup> universal mol (<sub>2-</sub>C × 12<sup>24</sup> = <sub>+</sub>C), with the same deviation. It is no further coincidence, but it serves one more field.
- **Atomic physics.** *a*<sub>B</sub> = α/(4π*R*<sub>∞</sub>), and the harmon is set by *R*<sub>∞</sub>; only α<sup>−1</sup> × 4π ≈ 12<sup>3</sup> is a coincidence (the blue window of the Venn diagram in [revised.pdf](revised.pdf) §E).
- **Meteorology, engineering.** The converter's "atmosphere (recommend for UUS)" is defined by this relation (103,061 Pa = 1.0171 atm). The standard atmosphere itself is 1.54 × 12<sup>4</sup> <sub>±</sub>P, not a round value.

## Two ways of counting

- **Independent coincidences: 5** (chemistry, optics, thermodynamics, electromagnetism, meteorology). When the question is how improbable the whole is, rows derived from others are left out.
- **Fields whose cognitive load is reduced: 7** (all the rows above). When the question is how far the benefit reaches, one coincidence that serves several fields counts in each.

## Not counted

The ratio *c* / tropical year ÷ *g*<sub>E</sub> = 0.9687358 agrees with the peak weighting 1/1.032277 = 0.9687320 of the effective Watt to 4 × 10<sup>−6</sup>, and both lie within 2 × 10<sup>−5</sup> of 31/32 = 0.96875.
But 540 THz is a human rounding, so this is no agreement of nature with nature, and many pairs were compared before it was found.
It fails the first condition and is kept here only as a curiosity.

## See also

- [Natural Time Scale](pic/NaturalTimeScale.png): another set of coincidences, along the time axis, from the Planck time to the age of the universe. It shares only the Bohr radius with this page, which is the structural row here; the other coincidences of the two are independent of each other.
- Force comparisons, in [§3.3 Mass](README.md#33-mass) and [§3.4 Impedance](README.md#34-impedance) of the detailed description: two masses of 5 and 7 loolohs one harmon apart attract each other with 1 atomic Newton (to 1.5 × 10<sup>−4</sup>), and two universal Coulombs one harmon apart repel each other with 1 cosmic Newton. These are by design and not counted here, but they serve the same end: each law becomes a product of small integers, and the harmonic Newton sits midway between the two, 12<sup>8</sup> from each.
- [How Narrow Is the Overlap?](Venn_Overlap.md): the coincidence behind the system itself, where the atomic constants, gravitation and the calendar meet.
- [README](../README.md): an overview of the system, where *At a glance* marks what is by design and what is by chance.
