# Glossary — Universal Unit System (UUS) / Harmonic System

<p align="center">
  <a href="https://suchowan.seesaa.net/article/202602article_6_1.html">
    <img src="pic/VennUGE.png" width="90"
         title="The Overlap That Creates the Harmonic System (click to open blog post)"/>
  </a>
</p>

A reference glossary of units, prefixes, constants, and structural terms used
across [`revised.pdf`](revised.pdf), [`units.pdf`](units.pdf),
[`harmonic.pdf`](harmonic.pdf)(the *units* and *Clock_by_Rydberg* sheet of [`condensed.xlsx`](condensed.xlsx)), and the [`Eight Quartets`](Eight_Quartets.pdf) diagram.

**Notation:** A semicolon `;` is the duodecimal radix point; `↊` = ten, `↋` = eleven. 
A following `′` or `″` shifts the duodecimal radix point one or two dozenal places (1<font color='royalblue'>;′<sub>±</sub>h</font> = 10;⁻¹ harmon); 
see [myriad.pdf](myriad.pdf) for the general shift notation (`′ ″ ‴ , _` for 1, 2, 3, 4, 8 places). 
Decimal (SI) values use a period `.` as the radix point. 
The identifier of a Harmonic System unit is the **prefix** `±` (formerly the suffix `h`); it is rendered here as <font color='royalblue'><sub>±</sub></font> to keep it subscripted. 
SI equivalents are taken from `harmonic.pdf`. 

---

## How to Read This Glossary

- **Harmonic System** — The most important implementation of the Universal Unit System (UUS):  
  the layer designed so that key physical and astronomical constants approximate multiples/submultiples of integer powers of twelve.
- **Coexistence with SI** — UUS is designed to coexist with SI, not replace
  it. Since the 2019 SI redefinition, the SI conversion factors of the Harmonic System
  have been stable: CODATA adjustments affect them only through the Rydberg constant and,
  for electromagnetic units, the fine-structure constant, so far by less than one part in 10⁹.
- **Quartet structure** — the system organizes units into universal,
  Earth local, and alias quartets ([*Eight Quartets diagram*](https://raw.githubusercontent.com/suchowan/a_converter/master/doc/Eight_Quartets.pdf)). See also [Three‑Dimensional Arrangement of the Quartets](https://suchowan.seesaa.net/article/202601article_23_1.html).
- **Why the symbols look unfamiliar** — for two reasons, both of them deliberate.  
  (1) *Coexistence:* UUS symbols must stay distinguishable from SI symbols when both
  appear in the same formula, table or database, so they carry their own markers
  (<font color='royalblue'><sub>±</sub></font> for the Harmonic System, <font color='royalblue'><sub>♮</sub></font> for natural units, e.g. <font color='royalblue'><sub>♮</sub>mol</font>, <font color='royalblue'><sub>♮</sub>Ω</font>)
  instead of reusing SI letters with another meaning.  
  (2) *Composition:* a symbol is built from modifiers placed before the unit, in the
  same order as the English name, so its meaning can be read off the symbol
  (e.g. "6; di-cosmic nic" is written 6;<font color='royalblue'><sub>2+</sub>n</font>, see [§11](#11-power-prefixes)).  
  Once these two rules are known, the symbols in the [*Eight Quartets diagram*](https://raw.githubusercontent.com/suchowan/a_converter/master/doc/Eight_Quartets.pdf) can be parsed rather than memorized.
- **Names are conveniences, not boundaries** — a table entry with a special name 
  (e.g. <font color='royalblue'><sub>±</sub>N</font>) marks a combination the system found useful enough to name.  
  Any other combination of base/derived units remains valid (especially [§3](#3-derived-units--geometrical), e.g. <font color='royalblue'>rad/<sub>±</sub>n</font>); 
  absence of a name is not absence of permission.  
See also [The Semantic Network](AI_Oriented_Documents/On_Naming_Conventions.md#7-the-semantic-network) and [Constellation Model and UUS](AI_Oriented_Documents/Constellation_Model_and_UUS.md).

---

## Related Resources

- [README.md](../README.md) — a concise introduction to UUS / the Harmonic System for first-time readers.
- [doc/README.md](README.md) — a summary of `revised.pdf`, told as a human-readable story with abundant diagrams.
- [doc/Discussion on the UUS and the Harmonic System](Discussion_on_the_UUS_and_the_Harmonic_System.md) — a discursive overview of the system's design principles, structure, historical development, and relationship to SI, TGM, and Planck units.
- [When Should a Quantity Have Its Own Dimension?](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md) — the design principle behind the system's choices: which kinds of quantity receive a dimension, which reference is elected as unit, and which candidates remain as named constants. [Table 1 (§6.6)](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#66-where-the-factors-sit) gives the overview. Also as [PDF](https://github.com/suchowan/dimension_criterion/blob/main/manuscript.pdf) ([DOI](https://doi.org/10.5281/zenodo.22991635)).
- Blog — English posts (those paired with a Japanese version): [suchowan.seesaa.net](https://suchowan.seesaa.net/search?keyword=%3EJapanese%3C) — design rationale and topical essays.

---

## 1. Base Units (natural)

<p align="center"><em>Universal, Coherent, Base Category</em></p>

| Symbol | Name | Quantity | Definition | SI equivalent | Notes | Wikipedia |
|--------|------|----------|------------|---------------|-------|-----------|
| <font color='royalblue'>rad</font> | [radian](https://suchowan.github.io/a_converter/js/index.html?c=d&m=100f0&d=86&tu=1&tr=10&tm=off&tp=0&tl=0&fu=0&fr=12&fm=off&fp=0&fl=0&fq=1.0000000&fe=0&c=Convert)| plane angle | (2/π) arc sin(1) | same as SI | See [univunit-e.pdf](dozenal_com/univunit-e.pdf) pp.16-19 A.2,A.3.<br/>`Ω₁`(cycle) = 2π `rad`,<br/>`Ω₂`(turn) = 4π `sr` = 4π `rad²` |  [radian](https://en.wikipedia.org/wiki/Radian) |
| <font color='royalblue'>neper</font> | [neper](https://suchowan.github.io/a_converter/js/index.html?c=fu&m=100f0&d=59&tu=1&tr=10&tm=off&tp=0&tl=0&fu=2&fr=12&fm=off&fp=0&fl=0&fq=1.0000000&fe=0&c=Convert) | information and logarithmic quantity | logarithm of Napier's constant | not part of SI | See the note for rad above.<br/>In the context of particle decay:<br/>- mean lifetime = physical time / neper<br/>- half-life = physical time / [bit](#7-supplementary-constants)<br/>These are two expressions of a **single** concept: the slowness of decay.| [neper](https://en.wikipedia.org/wiki/Neper) |
| <font color='royalblue'><sub>♮</sub>mol</font> | [natural mol](https://suchowan.github.io/a_converter/js/index.html?m=100c0&d=0&fq=1.0000000&frq=12&fe=0&fu=4&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | count (amount of substance and events) | reciprocal Avogadro constant (<font color='royalblue'>*N*<sub>A</sub>⁻¹</font>) | mol / 6.02214076×10<sup>23</sup> (exact) | When combined with `mol`, `♮` ≡ `3-`; substance must be specified.<br/>As a pure count of entities, it **also** measures events: e.g. activity (SI becquerel:[Bq](https://suchowan.github.io/a_converter/js/index.html?m=100e0&d=0&fq=1.0000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)) corresponds to <font color='royalblue'><sub>♮</sub>mol/<sub>±</sub>n</font> (decays per nic). | [Avogadro constant](https://en.wikipedia.org/wiki/Avogadro_constant) ⁻¹ |
| <font color='royalblue'><sub>♮</sub>Ω</font> (<font color='royalblue'>Z<sub>P</sub></font>) | [nohm](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=10&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | impedance | natural unit of impedance | 29.9792458 Ω (measured in SI as *α*) | vacuum impedance; <font color='royalblue'>*αℏ*/*e*<sup>2</sup></font> | [Fine-structure constant](https://en.wikipedia.org/wiki/Fine-structure_constant)(*α*), [Impedance of free space](https://en.wikipedia.org/wiki/Impedance_of_free_space) × [`rad²`](#5-derived-units--electromagnetic) |

*Design principle:* why these are natural units — and why rad and neper are elected while Ω₁ and log 2 remain as constants — see [§3 (natural mol)](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#3-a-case-of-uniqueness-amount-of-substance), [§4.1 (rad)](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#41-two-candidates-two-structures), [§5 (neper)](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#5-a-third-test-case-logarithmic-quantities) and [§6.5 (nohm)](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#65-a-symmetric-arrangement-of-electromagnetic-quantities) of the dimension criterion paper.

## 2. Base Units (not natural)

<p align="center"><em>Universal, Coherent, Base Category</em></p>

| Symbol | Name | Quantity | Definition | SI equivalent |
|--------|------|----------|------------|---------------|
| <font color='royalblue'><sub>±</sub>h</font> | [harmon](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=0&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | length | 100,1700; <font color='royalblue'>Ω<sub>1</sub> / *R*<sub>∞</sub> </font> | 0.27235220594 m (272.352 mm, ≈ 8 / 9 foot) |
| <font color='royalblue'><sub>±</sub>n</font> | [nic](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=2&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | physical time | 10;<sup>+8</sup> <font color='royalblue'><sub>±</sub>h / *c*<sub>0</sub></font> | 0.39062511513 s (390.625 ms, ≈ 25. / 64. s) |
| <font color='royalblue'><sub>±</sub>J</font> | [harmonic Joule](https://suchowan.github.io/a_converter/js/index.html?m=100a0&d=2&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | energy | 10;<sup>+26;</sup> <font color='royalblue'>ℏ / <sub>±</sub>n</font> | 64.084556 mJ — overline <font color='royalblue'><sub>±</sub>J̅</font> : equivalent dose (effective Joule) |
| <font color='royalblue'><sub>±</sub>K</font> | [harmonic Kelvin](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=0&fq=1.0000000&frq=12&fe=0&fu=8&tu=9&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | thermo-dynamic temperature | 10;<sup>-20;</sup> <font color='royalblue'><sub>±</sub>J / *k*<sub>B</sub></font> | 58.387542 μK (= <font color='royalblue'>10;⁻⁴ [°H](#12-earth-local-units--constants)</font>) |

By successively applying the [defining constants](#6-defining-constants), these base units are defined sequentially in the order <font color='royalblue'><sub>±</sub>h</font> → <font color='royalblue'><sub>±</sub>n</font> → <font color='royalblue'><sub>±</sub>J</font> → <font color='royalblue'><sub>±</sub>K</font>.  
See also [relations.pdf](relations.pdf), a one-page diagram of the relationships between all units with special names, with exponents written on the arrows. It has three connected parts: the defining constants and the base units, with arrows showing how each base unit is generated from the one before it and the next defining constant, starting from <font color='royalblue'>Ω<sub>1</sub></font> (top); the dynamical and electromagnetic derived units, where dashed arrows mark the effective units <font color='royalblue'><sub>±</sub>W̅</font>, <font color='royalblue'><sub>±</sub>J̅</font>, <font color='royalblue'><sub>±</sub>P̅</font> weighted by human sensitivity (middle); and the paired electromagnetic quantities obtained through <font color='royalblue'><sub>♮</sub>Ω</font> and <font color='royalblue'>Ω<sub>2</sub></font>, together with luminous intensity (bottom).

## 3. Derived Units — Geometrical

<p align="center"><em>Universal, Derived Category</em></p>

| Prefix | Name | Quantity | Definition | SI equivalent | Notes |
|--------|------|----------|------------|---------------|-------|
| - | [*steradian*](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=85&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | solid angle | <font color='royalblue'>rad<sup>2</sup></font> | 1 sr | derived from `rad` (See [univunit-e.pdf](dozenal_com/univunit-e.pdf) p.11 eq.(19)) |
| - | [*cycle / nic*](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=24&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | frequency and revolution | <font color='royalblue'>Ω<sub>1</sub>/<sub>±</sub>n</font> | 2.56000 Hz | not coherent |
| <font color='royalblue'><sub>±</sub>q</font> | [*harmonic square*](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=4&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-2&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | area | square harmon (<font color='royalblue'><sub>±</sub>h<sup>2</sup></font>) | 741.757241 cm²| `q` from Latin *quadrata* |
| <font color='royalblue'><sub>±</sub>c</font> | [*harmonic cube*](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=5&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-1&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | volume | cubic harmon ( <font color='royalblue'><sub>±</sub>h<sup>3</sup></font>) | 20.2019221 dm³ | ≈ 16/3 gallon (since 2/3 gallon ≈ <font color='royalblue'>(½ <sub>±</sub>h)³</font>);<br/>`c` from Latin *cubus* |

*Note on Prefix:* In <font color='royalblue'><sub>±</sub>c</font> or <font color='royalblue'><sub>±</sub>q</font>, the "c" (cubic) and "q" (quadrata) function as dimensional prefixes modifying the base harmon unit, rather than standalone unit symbols.

The order of “square/cube,” “[minor/major](#10-minor--major-prefixes),” and “[power prefixes](#11-power-prefixes)” determines the exponent of the units. Example : <font color='royalblue'>sub cube</font>(<font color='royalblue'><sub>♭</sub>c</font>) ≈ [0.97 cm³](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=5&fq=1.0000000&frq=12&fe=-4&fu=0&tu=1&fp=0&tp=-2&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)

---

## 4. Derived Units — Dynamical

<p align="center"><em>Universal, Coherent, Derived Category</em></p>

| Symbol | Name | Quantity | Definition | SI equivalent | Notes |
|--------|------|----------|------------|---------------|-------|
| <font color='royalblue'><sub>±</sub>l</font> (<font color='royalblue'><sub>±</sub>ℓ</font>) | [looloh](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=3&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | mass | <font color='royalblue'><sub>±</sub>J /(<sub>±</sub>h/<sub>±</sub>n)<sup>2</sup></font> | 131.829289 g | ≈ 100;<sup>10;</sup> atomic mass unit ― see also the atomic mass table in [atomic.pdf](atomic.pdf).<br/>For water and ice, see also the [universal mol](#7-supplementary-constants) in §7.<br/>Adding 1 <font color='royalblue'><sub>±</sub>J</font> of heat to 1 <font color='royalblue'><sub>±</sub>l</font> of water raises its temperature by 2 <font color='royalblue'><sub>±</sub>K</font> ([specific heat of water](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=6&fq=1.0000000&frq=10&fe=0&fu=4&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) ≈ 0;6045 <font color='royalblue'><sub>±</sub>J/<sub>±</sub>l<sub>±</sub>K</font>, `revised.pdf` Note 54; cf. the [thermodynamic calorie](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=6&fq=1.0000000&frq=10&fe=0&fu=4&tu=1&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert)) |
| <font color='royalblue'><sub>±</sub>W</font> | [harmonic Watt](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=10&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | power | <font color='royalblue'><sub>±</sub>J /<sub>±</sub>n</font> | 164.056415 mW | overline <font color='royalblue'><sub>±</sub>W̅</font> ≈115.667212 lumen : luminous flux (effective Watt) |
| <font color='royalblue'><sub>±</sub>N</font> | [harmonic Newton](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=11&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | force | <font color='royalblue'><sub>±</sub>J /<sub>±</sub>h</font> | 235.300301 mN | In practice, gram-force is sometimes used as a force unit instead of the Newton. In parallel, Earth's gravitational force corresponding to one looloh of mass can be expressed as the looloh [gee](#12-earth-local-units--constants) (of Earth) ― <font color='royalblue'><sub>±</sub>l g<sub>E</sub></font>.<br/>Two examples of ["atomic"/"cosmic" prefixes](#10-minor--major-prefixes) in force:<br/>- the [Coulomb repulsion](pic/Force-comparison-2.png) between two 1 <font color='royalblue'><sub>±</sub>C</font> charges 1 <font color='royalblue'><sub>±</sub>h</font> apart is exactly 1 <font color='royalblue'><sub>+</sub>N</font> (cosmic Newton);<br/>- the [gravitational attraction](pic/Force-comparison-1.png) between 7 <font color='royalblue'><sub>±</sub>l</font> and 5 <font color='royalblue'><sub>±</sub>l</font> masses 1 <font color='royalblue'><sub>±</sub>h</font> apart is approximately 1 <font color='royalblue'><sub>-</sub>N</font> (atomic Newton). |
| <font color='royalblue'><sub>±</sub>P</font> | [harmonic Pascal](https://suchowan.github.io/a_converter/js/index.html?m=100a0&d=6&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | pressure | <font color='royalblue'><sub>±</sub>N /<sub>±</sub>h<sup>2</sup></font> | 3.172201 Pa | overline <font color='royalblue'><sub>±</sub>P̅</font> : effective Pascal — not used alone, but combined with `°` as the counterpart of the phon (loudness level): `°`<font color='royalblue'><sub>±</sub>P̅<sup>2</sup></font>, just as `°`<font color='royalblue'><sub>±</sub>P<sup>2</sup></font> corresponds to the sound pressure level in dB (with the square, one graduation of the omitted left operand <font color='royalblue'>℧<sub>1</sub></font> is a doubling of the power; see [binary_operator.md](binary_operator.md))<br/>At the thermodynamic temperature of the triple point of water (273.16 K), the pressure at which the ideal-gas molar volume becomes exactly 100;<font color='royalblue'><sub>±</sub>h<sup>3</sup>/<sub>±</sub>mol</font> is 1;6975 <font color='royalblue'><sub>♯</sub>P</font> (103061.2 Pa, 47./30. <font color='royalblue'><sub>♯</sub>P</font>), `revised.pdf` Note 53 |

<!-- SYNC: the effective-Watt note restates condensed.xlsx (Clock_by_Rydberg K58, R23) and conv.rb (Lmnh); the SI equivalents come from js/units.json. Update together. -->

The following units do not have special names, 
but they are listed here to explicitly indicate their SI equivalents — photometric quantities on the left, radiological ones on the right.  
The overline marks an *effective* (weighted) quantity: <font color='royalblue'><sub>±</sub>W̅</font> (effective Watt) is power weighted by the spectral sensitivity of the eye — 1 <font color='royalblue'><sub>2-</sub>W̅</font> (di-atomic effective Watt) is exactly the luminous flux of one 540 THz photon per nic. Since the energy of that photon is 1.032277 <font color='royalblue'><sub>2-</sub>J</font>, the weighting function at its peak (540 THz) is not 100 % but 1/1.032277 ≈ 96.87 %: 1 <font color='royalblue'><sub>±</sub>W</font> of 540 THz radiation is 0.968732 <font color='royalblue'><sub>±</sub>W̅</font>, corresponding to the SI value *K*<sub>cd</sub> = 683 lm/W, and therefore the unit <font color='royalblue'><sub>±</sub>W̅/<sub>±</sub>W</font> in the table below is 705.045346 lm/W rather than 683 lm/W (*Clock_by_Rydberg* sheet of [`condensed.xlsx`](condensed.xlsx), cells K58 and R23). Likewise, <font color='royalblue'><sub>±</sub>J̅</font> (effective Joule) is energy weighted for biological effect. The photometric and radiological quantities are composed from them together with the geometrical units (area, time, solid angle).

| Name | Quantity | Definition | SI equivalent | Name | Quantity | Definition | SI equivalent |
|------|----------|------------|---------------|------|----------|------------|---------------|
| [*effective Watt*](https://suchowan.github.io/a_converter/js/index.html?m=100d0&d=2&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | luminous flux | <font color='royalblue'><sub>±</sub>W̅</font> | 115.667212 lm | [*natural mol / nic*](https://suchowan.github.io/a_converter/js/index.html?m=100e0&d=0&fq=1.0000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | activity | <font color='royalblue'><sub>♮</sub>mol/<sub>±</sub>n</font> | 2.559999 Bq |
| [*effective Watt / steradian*](https://suchowan.github.io/a_converter/js/index.html?m=100d0&d=0&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | luminous intensity | <font color='royalblue'><sub>±</sub>W̅/rad<sup>2</sup></font> | 115.667212 cd | [*harmonic Coulomb / looloh*](https://suchowan.github.io/a_converter/js/index.html?m=100e0&d=1&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | exposure | <font color='royalblue'><sub>±</sub>C/<sub>±</sub>l</font> | 219.196951 mC/kg |
| [*effective Watt / harmonic square*](https://suchowan.github.io/a_converter/js/index.html?m=100d0&d=3&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | illuminance | <font color='royalblue'><sub>±</sub>W̅/<sub>±</sub>q</font> | 1559.367480 lx | [*harmonic Joule / looloh*](https://suchowan.github.io/a_converter/js/index.html?m=100e0&d=2&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | absorbed dose | <font color='royalblue'><sub>±</sub>J/<sub>±</sub>l</font> | 486.117739 mGy |
| [*effective Watt / harmonic Watt*](https://suchowan.github.io/a_converter/js/index.html?m=100d0&d=7&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | luminous efficacy | <font color='royalblue'><sub>±</sub>W̅/<sub>±</sub>W</font> | 705.045346 lm/W | [*effective Joule / looloh*](https://suchowan.github.io/a_converter/js/index.html?m=100e0&d=3&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | equivalent dose | <font color='royalblue'><sub>±</sub>J̅/<sub>±</sub>l</font> | 486.117739 mSv |

## 5. Derived Units — Electromagnetic

<p align="center"><em>Universal, Coherent, Derived Category</em></p>

| Symbol | Name | Quantity | Definition | SI equivalent | Notes |
|--------|------|----------|------------|---------------|-------|
| <font color='royalblue'><sub>±</sub>C</font> | [harmonic / universal Coulomb](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=0&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | electric charge | <font color='royalblue'>(<sub>±</sub>J <sub>±</sub>n / <sub>♮</sub>Ω)<sup>1/2</sup></font> | 28.896578 mC | The prefix `harmonic` (`±`) may be called `universal`, since the universal unit equals the harmonic unit |
| <font color='royalblue'><sub>±</sub>A</font> | [harmonic Ampere](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=3&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | electric current | <font color='royalblue'><sub>±</sub>C /<sub>±</sub>n</font> | 73.975219 mA | electric potential : <font color='royalblue'><sub>♮</sub>Ω<sub>±</sub>A</font>, read "nohm Ampere" (voltage)<br/> magnetic potential : <font color='royalblue'>Ω<sub>2・±</sub>A</font>[,](#10-minor--major-prefixes) read "turn Ampere" |
| <font color='royalblue'><sub>±</sub>E</font> | [harmonic Ørsted](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=6&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | field strength | <font color='royalblue'><sub>±</sub>A /<sub>±</sub>h</font> | 271.616 mA/m | electric field strength : <font color='royalblue'><sub>♮</sub>Ω<sub>±</sub>E</font><br/>magnetic field strength : <font color='royalblue'>Ω<sub>2・±</sub>E</font> |
| <font color='royalblue'><sub>±</sub>T</font> | [harmonic Tesla](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=9&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | flux density | <font color='royalblue'><sub>±</sub>C /<sub>±</sub>h<sup>2</sup></font> | 11.678991 T / Z<sub>P</sub> | magnetic flux density : <font color='royalblue'><sub>♮</sub>Ω<sub>±</sub>T</font><br/>electric flux density : <font color='royalblue'>Ω<sub>2・±</sub>T</font> |

<p align="center">
  <a href="https://gist.github.com/suchowan/5c2f1ca3cfb79b3abb8ae40bbf3a2a5f#3-figure-1--symmetric-placement-of-electromagnetic-quantities">
    <img src="https://raw.githubusercontent.com/suchowan/dimension_criterion/refs/heads/main/fig/Figure_1.png" width="400"
         title="Relationships among the dimensions of electromagnetic quantities"/>
  </a><br/>
  <i>Figure 1.</i> Relationships among the dimensions of electromagnetic quantities
</p>

How the electromagnetic quantities relate through ×impedance
(<font color='royalblue'><sub>♮</sub>Ω</font>), ×solid angle(`Ω₂`), ×area, ×time, and ×length. The four named derived units
<font color='royalblue'><sub>±</sub>C</font>,
<font color='royalblue'><sub>±</sub>A</font>,
<font color='royalblue'><sub>±</sub>E</font>,
<font color='royalblue'><sub>±</sub>T</font> occupy four center nodes of this lattice;
every other quantity follows by these operations. 

*Design principle:* the symmetric arrangement, and the impedance and the field-strength ratio as quantities differing by the dimension of solid angle, are discussed in [§6.5](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#65-a-symmetric-arrangement-of-electromagnetic-quantities) of the dimension criterion paper.

When context makes the Harmonic System clear, `±` need not be pronounced.

The following units do not have special names, 
but they are listed here to explicitly indicate their SI equivalents.  
The <font color='royalblue'><sub>♮</sub>Ω</font>-<font color='royalblue'>Ω<sub>2</sub></font> pair eliminates the need to give special names to these quantities.

| Name | Quantity | Definition | SI equivalent | Name | Quantity | Definition | SI equivalent |
|------|----------|------------|---------------|------|----------|------------|---------------|
| [*nohm Ampere*](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=5&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | electric potential(voltage) | <font color='royalblue'><sub>♮</sub>Ω<sub>±</sub>A</font> | 2.217721 V | [*nic / nohm*](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=12&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | capacitance | <font color='royalblue'><sub>±</sub>n/<sub>♮</sub>Ω</font> | 13.029851 mF |
| [*nohm Ørsted*](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=5&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | electric field strength | <font color='royalblue'><sub>♮</sub>Ω<sub>±</sub>E</font> | 8.142843 V/m | [*nic nohm*](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=14&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | inductance | <font color='royalblue'><sub>±</sub>n<sub>♮</sub>Ω</font> | 11.710646 H |

## 6. Defining Constants

<p align="center"><em>Universal Category</em></p>

| Symbol | Name | Quantity | SI equivalent | Constant | Wikipedia |
|--------|------|----------|---------------|----------|-----------|
| <font color='royalblue'>*R*<sub>∞</sub></font> | [Rydberg](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=87&fq=1.0000000000000&frq=10&fe=0&fu=5&tu=1&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert) | wave number | 10,973,731.568157 Ω₁/m | the Rydberg constant | [Rydberg constant](https://en.wikipedia.org/wiki/Rydberg_constant) |
| <font color='royalblue'><sub>♮</sub>γ</font> (<font color='royalblue'>*c*₀</font>) | [light](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=6&fq=1.00000000&frq=10&fe=0&fu=4&tu=1&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert) | velocity | 299,792,458 m/s (exact) | speed of light in vacuum | [Speed of light](https://en.wikipedia.org/wiki/Speed_of_light) |
| <font color='royalblue'>*ħ*</font> | [quantum](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=25&fq=1.000000000000&frq=10&fe=0&fu=4&tu=1&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert) | action | 6.62607015×10<sup>−34</sup> J⋅s / 2π (exact) | quantum of action (reduced Planck constant) | [Planck constant](https://en.wikipedia.org/wiki/Planck_constant) |
| <font color='royalblue'>*k*<sub>B</sub></font> | [Boltzmann](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=5&fq=1.0000000&frq=10&fe=0&fu=4&tu=1&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert) | entropy | 1.380649×10<sup>−23</sup> J/K (exact) | the Boltzmann constant | [Boltzmann constant](https://en.wikipedia.org/wiki/Boltzmann_constant) |

In the Harmonic System, the values of the Bohr radius (*a*<sub>B</sub>), the charge (*e*) and mass (*m*<sub>e</sub>) of the electron can be determined by measuring only the fine-structure constant ([*α*](#8-structural-constants)). In contrast to the SI system, <font color='royalblue'><sub>♮</sub>Ω</font> is the defined quantity, while *e* is the measured quantity.
- *a*<sub>B</sub> = *α*<font color='royalblue'>Ω<sub>1</sub></font> / 4π<font color='royalblue'>*R*<sub>∞</sub></font> (factor ≈ 12.<sup>-3</sup>) ≈ <font color='royalblue'>1;′<sub>-</sub>h</font>
- *e* = (*α*<font color='royalblue'>*ℏ*/<sub>♮</sub>Ω</font>)<sup>1/2</sup> (factor ≈ 12.<sup>-1</sup>) ≈ <font color='royalblue'>1;<sub>2-</sub>C</font>
- *m*<sub>e</sub> = 4π<font color='royalblue'>*R*<sub>∞</sub>*ℏ*</font> / *α*<sup>2</sup><font color='royalblue'>Ω<sub>1</sub>*c*<sub>0</sub></font> (factor ≈ 12.<sup>-5</sup>) ≈ <font color='royalblue'>1;‴<sub>3-</sub>l</font>

*Design principle:* why <font color='royalblue'><sub>♮</sub>Ω</font> rather than *e* is taken as the unit — a choice of where √*α* is recorded — see [§6.5](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#65-a-symmetric-arrangement-of-electromagnetic-quantities) of the dimension criterion paper.

## 7. Supplementary Constants

<!-- SYNC: the water-mol cube in the ±mol row is also described in README.md (Cognitive and Practical Affinity §5), Entrypoints.md §3 and doc/README.md §3.1, and drawn in pic/WaterMolCube.png and pic/Cube.png. Update together. -->

<p align="center"><em>Universal Category</em></p>

| Symbol | Name | SI equivalent | Constant | Wikipedia |
|--------|------|---------------|----------|-----------|
| <font color='royalblue'>*e*</font> | [electron](https://suchowan.github.io/a_converter/js/index.html?m=100b0&d=0&fq=1.0000000&frq=10&fe=0&fu=6&tu=1&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert) | 1.602176634×10<sup>−19</sup> C (exact) | elementary electric charge | [Elementary charge](https://en.wikipedia.org/wiki/Elementary_charge) |
| <font color='royalblue'><sub>±</sub>mol</font><sub>substance</sub> | [harmonic / universal mol](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=7&fq=1.0000000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | 132.00762 mol | with substance name (ex. <font color='royalblue'><sub>±</sub>mol</font><sub>CO₂</sub>)<br/>1 <font color='royalblue'><sub>±</sub>mol</font> = 12.<sup>24.</sup> entities, so that a ter-atomic looloh ≈ *u* ([revised.pdf](revised.pdf) Eq. (17;)).<br/>Water or ice H<sub>2</sub>O filling a cube of <font color='royalblue'>(½ harmon)³</font> ≈ 1 <font color='royalblue'><sub>±</sub>mol</font> - approximately 100; <font color='royalblue'><sub>±</sub>l</font> / 2<sup>3</sup> (molecular weight of water 18 = 100; / 2<sup>3</sup>), with 12.<sup>8.</sup> molecules along each edge; see [1 universal mol of water as a cube](pic/WaterMolCube.png) and [its explanation](../Entrypoints.md#3-for-readers-interested-in-chemistry--periodic-structure)<br/>Counterpart of [pH](https://suchowan.github.io/a_converter/js/index.html?m=100c0&d=9&fq=6.99827&frq=10&fe=0&fu=1&tu=0&fp=3&tp=0&fm=off&tm=off&fr=10&tr=12&fl=-1&tl=-1&c=Convert): <font color='royalblue'>℧<sub>−z</sub>°<sub>±</sub>mol</font><sub>H⁺</sub><font color='royalblue'>/<sub>±</sub>c</font> — one duodecimal digit per graduation, counted downward. The left operand cannot be omitted here, since an omitted one is <font color='royalblue'>℧<sub>1</sub></font> ([binary_operator.md](binary_operator.md)) | [Mole (unit)](https://en.wikipedia.org/wiki/Mole_(unit)) |
| <font color='royalblue'>Ω<sub>k</sub></font> | [total solid angle of a hypersphere](#details-on-the-total-solid-angle-of-a-hypersphere) | — | <font color='royalblue'>Ω<sub>k-1</sub></font> = (2π<sup>k/2</sup> / Γ(k/2)) <font color='royalblue'>rad<sup>k-1</sup></font> | [Unit sphere](https://en.wikipedia.org/wiki/Unit_sphere#Volume_and_area) |
| <font color='royalblue'>℧<sub>k</sub></font> (<font color='royalblue'>f<sub>k</sub></font>) | figure | — | logarithm of an integer<br/><font color='royalblue'>℧<sub>k</sub></font> = log (2<sup>k</sup>) = k · log 2;<br/><font color='royalblue'>℧₁</font>=[bit](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=59&fq=1.0000000&frq=10&fe=0&fu=4&tu=3&fp=0&tp=0&fm=off&tm=off&fr=10&tr=10&fl=0&tl=0&c=Convert) ≈ 3 dB, <font color='royalblue'>℧<sub>4</sub></font>=nibble, <font color='royalblue'>℧<sub>8</sub></font>=byte,<br/><font color='royalblue'>℧<sub>z</sub></font>=[figure](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=59&fq=1.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) (z = log12./log 2).<br/>Alias `f` where <font color='royalblue'>℧</font> unavailable | — |

℧ (without subscript) denotes ℧<sub>1</sub> = log 2 (bit) — the working unit elected for the baseless logarithm ([univunit-e.pdf](dozenal_com/univunit-e.pdf) App. A.2), the suffix '1' being the omitted default, as is customary elsewhere in this notation. Since ℧<sub>k</sub> = k · log 2 is linear in k, subscripts compose algebraically with the exponent of 2: e.g. the base-3 digit is ℧<sub>z-2</sub> (z = log 12./log 2, as above), because subscript arithmetic and the arithmetic of the baseless logarithm's exponent coincide.

*Design principle:* Ω₁, Ω₂ and ℧₁ (bit) are the candidates displaced when rad, sr and the neper are elected — the (C2b) verdict; see [§4.1](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#41-two-candidates-two-structures), [§4.4](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#44-the-solid-angle) and [§5](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#5-a-third-test-case-logarithmic-quantities) of the dimension criterion paper.

See also the physical, material, and astronomical constants in [tables.pdf](tables.pdf).

### Fundamental Forces

<!-- SYNC: restates revised.pdf §3.2 (force plate), App. C Eqs. (6)–(9) and notes 41, 43; also Deep_Structure_Form_and_Emptiness.md §1.1. Update together. -->

The leftmost quartet of [Eight_Quartets.pdf](Eight_Quartets.pdf), *Fundamental Forces*, holds the constants of the four fundamental forces: <font color='royalblue'><sub>♮</sub>Ω</font>, <font color='royalblue'>*e*</font>, <font color='royalblue'>θ<sub>W</sub></font> and <font color='royalblue'>*F*<sub>P</sub></font> ([revised.pdf](revised.pdf) note 41).
It is not a separate block. It forms a 2×2 "force plate" [[<font color='royalblue'><sub>♮</sub>Ω</font>, <font color='royalblue'>*e*</font>], [<font color='royalblue'>*F*<sub>P</sub></font>, <font color='royalblue'>θ<sub>W</sub></font>]] whose upper edge [<font color='royalblue'><sub>♮</sub>Ω</font>, <font color='royalblue'>*e*</font>] it shares with the rectangular solid of the Harmonic System, so that the plate pierces the solid at an angle ([revised.pdf](revised.pdf) §3.2):

| Symbol | Name | Position | Wikipedia |
|--------|------|----------|-----------|
| <font color='royalblue'><sub>♮</sub>Ω</font> (<font color='royalblue'>Z<sub>P</sub></font>) | [nohm](#1-base-units-natural) (Planck impedance) | inside — shared with the natural base units (§1) | [Impedance of free space](https://en.wikipedia.org/wiki/Impedance_of_free_space) |
| <font color='royalblue'>*e*</font> | [elementary charge](#7-supplementary-constants) | inside — shared with the supplementary constants (above) | [Elementary charge](https://en.wikipedia.org/wiki/Elementary_charge) |
| <font color='royalblue'>*F*<sub>P</sub></font> | Planck force, <font color='royalblue'>*c*<sub>0</sub><sup>4</sup>/*G*</font> | on the surface | [Planck units](https://en.wikipedia.org/wiki/Planck_units) |
| <font color='royalblue'>θ<sub>W</sub></font> | weak mixing (Weinberg) angle | outside | [Weinberg angle](https://en.wikipedia.org/wiki/Weinberg_angle) |

<font color='royalblue'>*F*<sub>P</sub></font> plays in gravitation the role that <font color='royalblue'><sub>♮</sub>Ω</font> plays in electromagnetism. It is the bridging constant that maps the mass *m* of a celestial body to a length, its gravitational radius (half the Schwarzschild radius):
<font color='royalblue'>*r*<sub>*m*</sub> = *G m* / *c*<sub>0</sub><sup>2</sup> = *m c*<sub>0</sub><sup>2</sup> / *F*<sub>P</sub></font>.
The UUS expresses the mass of a celestial body by this length rather than by the mass itself: *G* is known to only a few digits, whereas the gravitational radius can be measured to about ten (e.g. the [gravitational radius of the Sun](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=0&fq=1.0000000&frq=12&fe=0&fu=15&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert); for the Earth, see <font color='royalblue'>*r*<sub>E</sub></font> in [§12](#12-earth-local-units--constants)).
With <font color='royalblue'>*F*<sub>P</sub></font>, the gravitational acceleration <font color='royalblue'>*g* = *c*<sub>0</sub><sup>2</sup> *r*<sub>*m*</sub> / *r*<sup>2</sup></font> and the field equation <font color='royalblue'>*T*<sub>*ik*</sub> / *F*<sub>P</sub> = (*R*<sub>*ik*</sub> − ½ *R g*<sub>*ik*</sub> + Λ *g*<sub>*ik*</sub>) / 2Ω<sub>2</sub></font> become geometrical, with no mass dimension — which is why <font color='royalblue'>*F*<sub>P</sub></font> lies on the surface of the solid rather than inside it ([revised.pdf](revised.pdf) Eqs. (6)–(9) and note 43).

---

## 8. Structural Constants

### Structural Constants Characterizing UUS / Harmonic System

These are all pure numbers characterizing UUS / Harmonic System.

| Symbol | Name | Value / role |
|--------|------|--------------|
| `ω₀` | *Trivial Harmonic Ratio* | `1/1` — too trivial to have a use, but paradoxically, it could be said to appear throughout UUS / Harmonic System; a **perfect unison**  (`revised.pdf` Note 21) |
| `ω₁` | *(Primary) Harmonic Ratio* | `9/8` (= 90/80). Ratio between the [international foot](../README.md#2-a-musical-bridge-to-the-human-scale) and 1 <font color='royalblue'><sub>±</sub>h</font> ; links 10;<sup>5</sup><font color='royalblue'><sub>±</sub>n</font> ↔ day ; a **major second**  — the origin of the name "Harmonic System" |
| `ω₂` | *Fine Harmonic Ratio* | `41/40` (= 82/80). Elementary charge / impedance-derived charge unit (12*α*<sup>1/2</sup>=41.00378/40.);<br/>appears in [Earth's meridian and ice density](../README.md#notes); one comma-pair in [53-TET](https://en.wikipedia.org/wiki/53_equal_temperament) (`revised.pdf` Note 51) |
| <font color='royalblue'>*α*</font> | [*Fine Structure Constant*](https://en.wikipedia.org/wiki/Fine-structure_constant) | <font color='royalblue'><sub>♮</sub>Ω*e*<sup>2</sup>/*ℏ*</font> =  0.0072973525643 ≈ 1/137.035999177 (measured in both SI and Harmonic System) |

`(ω₁−1)/(ω₂−1) = 5` — corresponds to two black-key sub-division (5 commas) of
the 53-tone equal-tempered keyboard.  

### Details on the total solid angle of a hypersphere

From the [Supplementary Constants](#7-supplementary-constants) section, broken down by prefix k.

| Symbol | Name | Quantity | Value / role |
|--------|------|----------|--------------|
| `Ω₀` | — | pure number | total solid angle of a hypersphere, `Ω₀ = 2`; fermi component of the [Eq.Ω](../README.md#base-selection-eq%CF%89--constants-approximation) (in `2^n × 12^m`, the `2` is `Ω₀`)<br/>See also [essay: why AI resonates with Ω₀ = 2](AI_Oriented_Documents/AI_Resonance_with_Omega0_An_Essay.md). |
| `Ω₁` | [*cycle*](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=86&fq=1.0000000&frq=12&fe=0&fu=3&tu=7&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | plane angle | `Ω₁` = 2π `rad` ― a full rotation in 2D |
| `Ω₂` | [*turn*](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=85&fq=1.0000000&frq=12&fe=0&fu=3&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | solid angle | `Ω₂` = 4π `sr` = 4π `rad²` ― a full rotation in 3D ([sweeping all 3D directions](https://gist.github.com/suchowan/5c2f1ca3cfb79b3abb8ae40bbf3a2a5f#4-figure-2--geometric-interpretation-of-magnetic-potential))<br/>pairs with <font color='royalblue'><sub>♮</sub>Ω</font> as `⟨♮Ω, Ω₂⟩` dual structure in the electromagnetic quantities;<br/>appears as the common coefficient 1/2`Ω₂` of the electromagnetic energy density and of the Einstein field equation, the Ricci curvature carrying the dimension [solid angle/length²] |

## 9. Scaling & Hierarchy

The scaling factor **U = 12⁸**(10;<sup>8</sup>) is not chosen for human convenience; it
**emerges** as a dimensionless ratio `u / M = 1;0009060↋ × 10;⁸` ( `revised.pdf`, p.23 Eq.(17;)) 
between the nucleon rest energy and a typical chemical energy. At this scale:

| Scale | Quantity |
|-------|----------|
| [<font color='royalblue'>U<sup>+2</sup></font>](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=2&fq=0.501002&frq=10&fe=0&fu=25&tu=0&fp=0&tp=0&fm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) | half the age of the solar system |
| [<font color='royalblue'>U<sup>+1</sup></font>](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=0&fq=3.0000000&frq=12&fe=0&fu=13&tu=0&fp=0&tp=0&fm=off&tm=off&fr=12&tr=12&fl=0&tl=0&c=Convert) | [Light](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=6&fq=1.0000000&frq=10&fe=0&fu=4&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) travels 3 times meridian length of the Earth in 1 nic |
| <font color='royalblue'>U<sup>0</sup></font> |human scale |
| <font color='royalblue'>U<sup>-1</sup></font> | rest energy of 1 nucleon (*E* = *m* *c*₀²) |
| [<font color='royalblue'>U<sup>-2</sup></font>](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=9&fq=1.0000000&frq=10&fe=0&fu=15&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) | typical chemical energy (= energy of 1 photon at peak visual sensitivity, 540 THz); also matches the [electron charge](https://suchowan.github.io/a_converter/js/index.html?m=110b0&d=0&fq=1.0000000&frq=10&fe=0&fu=6&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) in this scale's units |
| [<font color='royalblue'>U<sup>-3</sup></font>](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=3&fq=1.0000000&frq=10&fe=0&fu=6&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) | rest mass of 1 nucleon |
| [<font color='royalblue'>U<sup>-4</sup></font>](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=0&fq=0.5000000&frq=10&fe=0&fu=6&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) | half the Planck length |
| [<font color='royalblue'>U<sup>-5</sup></font>](https://suchowan.github.io/a_converter/js/index.html?m=11080&d=2&fq=0.5000000&frq=10&fe=0&fu=28&tu=0&fp=0&tp=0&fm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) | half the Planck time |

See also Wikipedia Talk '[Planck_units](https://en.wikipedia.org/wiki/Talk:Planck_units/Archive_3#Other_possible_normalizations)'([archive](https://web.archive.org/web/20250128231044/https://en.wikipedia.org/wiki/Talk:Planck_units/Archive_3#Other_possible_normalizations)) and blog post '[The Scaling Factor U (= 12^8)](https://suchowan.seesaa.net/article/202605article_29_1.html)'.

## 10. Minor / Major Prefixes

When several prefixes combine, they are read — and written as a subscript — in the order 
`(cosmic | atomic)` then `(hyper | dirac | sub)`, optionally preceded by a [power prefix](#11-power-prefixes). 
The subscript mirrors this reading order.

Example from `revised.pdf` Table 7:  
- Tera Byte : cosmic hyper bit ( 1;<sub>+♯</sub>℧<sub>1</sub> ), because 2<sup>43.</sup> ≈ 12.<sup>12.</sup>

| Prefix | Symbol | Power | Notes |
|--------|--------|-------|-------|
| cosmic | `+` | 10;⁺⁸ | `±` omitted when `cosmic` is present |
| hyper | `♯` | 10;⁺⁴ | `±` omitted when `hyper` is present |
| *dirac* | `∜♯` | 10;⁺¹ | only for [Gravitic System](gravitic.pdf), see also [dirac.md](dirac.md) |
| sub | `♭` | 10;⁻⁴ | `±` omitted when `sub` is present |
| atomic | `-` | 10;⁻⁸ | `±` omitted when `atomic` is present |

See also blog post '[The Day Musical Symbols Fell Naturally into Place](https://suchowan.seesaa.net/article/202601article_10_1.html)'.

The interpunct '・' may be inserted at any junction where subscript boundaries could blur 
(e.g. [Ω<sub>2・±</sub>A](#5-derived-units--electromagnetic), or between a numeral and a prefixed unit); 
it carries only its ordinary multiplicative meaning and is never required; when both neighbors are subscripts, 
the interpunct is set as a subscript as well (a separator shares the typographic level of what it separates).

## 11. Power Prefixes

Power prefixes, which represent powers of 12<sup>8</sup>(=[U](#9-scaling--hierarchy)), are used in combination with terms such as “atomic” and “cosmic.”

Example from `revised.pdf` Table 7:  
- the age of the universe : 6; di-cosmic nic ( 6;<sub>2+</sub>n )
- the Planck length : 2; tetra-atomic harmon ( 2;<sub>4-</sub>h )

|  Power | Prefix |
|--------|--------|
| 0th | do not use 'cosmic/atomic' itself |
| 1st | omit the prefix and use 'cosmic/atomic' on its own |
| 2nd | di- (`2`) |
| 3rd | ter- (`3`) |
| 4th | tetra- (`4`) |
| 5th | penta- (`5`) |
| 6th | hexa- (`6`) |
| 7th | hepta- (`7`) |

The following diagram summarizes the duodecimal myriad naming system used for pure numbers.

<p align="center">
    <img src="pic/myriad.png" width="600"
         title="the duodecimal myriad system for pure numbers"/>
</p>

 See also blog post '[Design Principles and Unique Implementation](https://suchowan.seesaa.net/article/202605article_11_1.html)'.

---

## 12. Earth Local Units & Constants

The Earth-local constants *m*<sub>E</sub>, *s*<sub>E</sub>, *g*<sub>E</sub> and *T*<sub>E</sub> form a quartet of bridging constants: each relates a locally salient quantity to a universal kind — length per Earth angle, physical time per calendar angle, Earth weight per mass, and everyday temperature against thermodynamic temperature. Together they record the local conditions of the Earth as the place where everyday measurement is done: its size, its rotation, its gravity and its climate.

*Design principle:* bridging constants as a category of their own — see [§6.1](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#61-per-angle-quantities-the-bridging-constants) and [§7.2](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#72-the-earth-local-extension-and-the-calendar-units) of the dimension criterion paper.

<p align="center"><em>Earth Local Category</em></p>

| Symbol | Name | Definition |
|--------|------|------------|
| <font color='royalblue'>*m*<sub>E</sub></font> | Earth meridian ([meridian](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=0&fq=1.0000000&frq=12&fe=0&fu=13&tu=1&fp=0&tp=3&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)) | the length of the Earth's meridian circle per full circular angle (≑ (ω₂/3) <font color='royalblue'><sub>+</sub>h / Ω₁</font>);<br/><font color='royalblue'>*m*<sub>E</sub></font> · rad ≈ 6 367.45 km, the rectifying radius (the radius of the sphere whose meridian has the same length);<br/>Since one sub cycle (<font color='royalblue'><sub>♭</sub>Ω<sub>1</sub></font>) is 150/144 minutes (plane angle), 1 [meridian sub cycle](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=0&fq=1.0000000&frq=12&fe=0&fu=13&tu=30&fp=-4&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) (<font color='royalblue'>m<sub>E♭</sub>Ω<sub>1</sub></font>) ≈ 1.041 nautical mile — see also [Case Study](Deep_Structure_Form_and_Emptiness.md#53-case-study-bridging-angular-and-linear-measure) |
| <font color='royalblue'>*s*<sub>E</sub></font> | Earth solar ([solar](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=2&fq=1.0000000&frq=12&fe=0&fu=14&tu=1&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)) | rotation period of the Earth (24×60×60 s / <font color='royalblue'>Ω₁</font> at the SI-second epoch: start of 1900);<br/>Multiplying the units in “[Calendar Time Units](#13-calendar-time-units)” (unit dimension: plane angle ) by <font color='royalblue'>*s*<sub>E</sub></font> (unit dimension: physical time / plane angle ) yields the corresponding physical time  — see also [Case Study](Deep_Structure_Form_and_Emptiness.md#54-case-study-light-solar-tertia) |
| <font color='royalblue'>*g*<sub>E</sub></font> | gee of Earth ([gee](https://suchowan.github.io/a_converter/js/index.html?m=100f0&d=18&fq=1.0000000&frq=12&fe=0&fu=5&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)) | gravitational acceleration of the Earth;<br/>Earth's gravitational force corresponding to one looloh of mass can be expressed as the [looloh](#4-derived-units--dynamical) gee (of Earth) ― <font color='royalblue'><sub>±</sub>l g<sub>E</sub></font>, see also [Case Study](Deep_Structure_Form_and_Emptiness.md#52-case-study-looloh-gee) |
| <font color='royalblue'>*T*<sub>E</sub></font> | base point of degree H | base Hyper Kelvin of the Earth;<br/>Earth-local temperature scale = <font color='royalblue'>118;2354 <sub>♯</sub>K</font> (≈ −74.36 °C, −101.85 °F); the only deliberately chosen component |
| `°H` | [*degree H*](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=0&fq=0.0000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | difference of thermodynamic temperature from the base point; `0;°H` ↔ <font color='royalblue'>118;2354 <sub>♯</sub>K</font> (<font color='royalblue'>*T*<sub>E</sub></font>), chosen so that `100;°H` matches the boiling point of water, and approximately `61;°H` ↔ 14.°C, `78;°H` ↔ 37.°C, an interval of 1 `°H` = 1 <font color='royalblue'><sub>♯</sub>K</font> = 10;<sup>+4</sup><font color='royalblue'><sub>±</sub>K</font> ≈ 1.210724 °C ≈ 2.179303 °F, see also [binary_operator.md](binary_operator.md).<br/>- value of °C ≈ value of `°H` ×(1↋;/17;) - 62;44<br/>- value of `°H` ≈ value of °C ×(17;/1↋;) + 51;50<br/>Example (near room temperature): 18. °C ≈ 64. °F ≈ 64; `°H` (more strictly: [18.000 °C](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=0&fq=18.0000000&frq=10&fe=0&fu=1&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert) = 64.400 °F ≈ 64;351 `°H`) |

The gravitational radius of the Earth, <font color='royalblue'>*r*<sub>E</sub></font>, is not an independent constant; rather, <font color='royalblue'>*r*<sub>E</sub> = *g*<sub>E</sub> (*m*<sub>E</sub> rad / *c*<sub>0</sub>)<sup>2</sup></font>.

## 13. Calendar Time Units

<p align="center"><em>Earth Local Category</em></p>

The symmetrical equation [Eq.α](../README.md#origin-selection-eq%CE%B1--calendar-symmetric-approximation) (year / half-day ≈ 3⁺⁶ + 3⁺¹×2⁻¹ − 2⁻⁶) 
yields the GCD and LCM of the year and the half-day as nodus and hexon respectively.  
The Earth-Local Calendar Time System is built from these units.

*Design principle:* calendrical time as a plane angle, separated from physical time through *s*<sub>E</sub> — see [§6.4](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#64-calendrical-and-physical-time) of the dimension criterion paper.

| Symbol | Name | Definition | Notes | Figure |
|--------|------|------------|-------|--------|
| `⌬̃` | [hexon](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=2&fq=1.0000000&frq=12&fe=0&fu=24&tu=23&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | 2⁺⁶ years | [LCM](https://en.wikipedia.org/wiki/Least_common_multiple) of year and half-day<br/> ≈ 10;<sup>+6</sup> nodus | |
| `☼̃` | [year](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=2&fq=1.00000000&frq=12&fe=0&fu=23&tu=13&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | 365. 31./128. days | 365. days 5 h 48. m 45. s | |
| `☽̃` | └*month* | 10;⁻¹ year | |  |
| `°̃` | day | 1 <font color='royalblue'>Ω₁</font> | | [The calendar time unit structure around day (hexon-ternon)](pic/calendar_time_structure_nodus.png) |
| `′̃` | ├*unitia* | 10;⁻¹ day | | [27-hour clock (unitia notation)](27-hours.pdf) |
| `″̃` | ├*ditia* | 10;⁻² day | |  |
| `‴̃` | └[*tertia*](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=2&fq=1.0000000&frq=12&fe=0&fu=8&tu=1&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | 10;⁻³ day | short for the tertiary dozenal division of the day, just as *second* comes from Latin *pars minuta secunda*, the secondary minúte (=small) division of the hour, *minute* being the first | |
| `▽̃` | ┌[*ternon*](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=2&fq=1.0000000&frq=12&fe=0&fu=7&tu=1&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | 10;⁻³ nodus | also 2⁻⁷ (1/128.) tertia<br/>If [coordinated](https://en.wikipedia.org/wiki/Coordinated_Universal_Time), 1 solar ternon = 1 nic |  |
| `☆̃` | [nodus](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=2&fq=1.0000000&frq=12&fe=0&fu=6&tu=1&fp=0&tp=0&fm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) | 2⁻⁷ (1/128.) day | [GCD](https://en.wikipedia.org/wiki/Greatest_common_divisor) of year and half-day | [The natural time scale ladder(the age of the universe - the Planck time)](pic/NaturalTimeScale.png) - see also [blog post](https://suchowan.seesaa.net/article/202501article_17_3.html)|

The four units listed in [`Eight_Quartets.pdf`](Eight_Quartets.pdf) — with the Name in roman — were chosen so that no two share a ratio that is a power of 12 (cf. **Calendar Time**: nodus, day, year, hexon).  
See also Chinese-character aliases for East Asian communities proposed in [this post](https://suchowan.seesaa.net/article/202501article_25.html).

## 14. Social Aliases

| Symbol / Notation | Name | Definition |
|--------|------|------------|
| <font color='royalblue'>mon<sub>country</sub></font> | mon | least-valued currency unit of a country/economic group (ex. 1$ = 84; <font color='royalblue'>mon<sub>us</sub></font>, 84<sub>12</sub>=100<sub>10</sub>) |
| ;′<font color='royalblue'><sub>±</sub>h</font> | unínoh | 10;⁻¹ harmon = [2.2696 cm](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=0&fq=0%3B10000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=-2&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) = [0.89354 inch](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=0&fq=0%3B10000000&frq=12&fe=0&fu=0&tu=25&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) (≈ 8/9 inch) |
| ;″<font color='royalblue'><sub>±</sub>l</font> | dinól | 10;⁻² looloh = [0.03229 ounce](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=3&fq=0%3B010000000&frq=12&fe=0&fu=0&tu=10&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) = [0.91548 gram](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=3&fq=0%3B010000000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)  (≈ 11/12 gram) |
| <font color='royalblue'><sub>-</sub>γ</font> | atol | 10;⁻⁸ *c*₀ = 1 harmon / nic = [2.51000 km/h](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=6&fq=1.0000000&frq=12&fe=0&fu=0&tu=12&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) = [1.55964 mile/h](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=6&fq=1.0000000&frq=12&fe=0&fu=0&tu=22&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert), 100; atol =  [100.400 m/s](https://suchowan.github.io/a_converter/js/index.html?m=01080&d=6&fq=1.0000000&frq=12&fe=2&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)|

Aliases are *interfaces*, not weaknesses. Several social aliases, introduced
independently, necessarily derive their final letter from the corresponding
base unit name (−h from harmon, −l from looloh, −n from nodus) — a convergence
reflecting the system's structural constraints. The optional diacritical mark
“ ́” on unínoh/dinól indicates word stress.

See also the relationship between other legacy units and Harmonic System units in [legacy_units.pdf](legacy_units.pdf).

## 15. Alternative Muse & Goddess Names

Alternative proposal replacing unit names with the names of a dozen Muses or Goddesses that share the same initials (`revised.pdf` Note 48).

| Unit | Alternate | Unit | Alternate | Unit | Alternate | Unit | Alternate |
|------|-----------|------|-----------|------|-----------|------|-----------|
| [Ampere](#5-derived-units--electromagnetic) | → [Aoide](https://en.wikipedia.org/wiki/Aoide) | [*Boltzmann*](#6-defining-constants) | → [Bia](https://en.wikipedia.org/wiki/Bia_(mythology)) | [Coulomb](#5-derived-units--electromagnetic) | → [Clio](https://en.wikipedia.org/wiki/Clio) | [*dirac*](#10-minor--major-prefixes) | → [diana](https://en.wikipedia.org/wiki/Diana_(mythology)) |
| [Ørsted](#5-derived-units--electromagnetic) | → [Erato](https://en.wikipedia.org/wiki/Erato) | [Joule](#2-base-units-not-natural) | → [Juno](https://en.wikipedia.org/wiki/Juno_(mythology)) | [Kelvin](#2-base-units-not-natural) | → [Kalliope](https://en.wikipedia.org/wiki/Calliope) | [*neper*](#1-base-units-natural) | → [nephe](https://en.wikipedia.org/wiki/Nephele) |
| [Newton](#4-derived-units--dynamical) | → [Nete](https://en.wikipedia.org/wiki/Nete_(mythology)) | [Pascal](#4-derived-units--dynamical) | → [Polym](https://en.wikipedia.org/wiki/Polyhymnia) | [Tesla](#5-derived-units--electromagnetic) | → [Thalia](https://en.wikipedia.org/wiki/Thalia_(Muse)) | [Watt](#4-derived-units--dynamical) | → [Walku](https://en.wikipedia.org/wiki/Valkyrie) |

*Italics*: Terms that are **not** adapted from existing metric unit names

---

*Generated from the text layers of `revised.pdf`, `units.pdf`, and `harmonic.pdf`.
SI equivalents come from `harmonic.pdf`. Because the unit values are regenerated on demand, 
the source `units.pdf` deliberately omits them to reduce maintenance after CODATA revisions. 
Cell-level deep links into specific PDF pages remain a target for future refinement.*

---

<p align="center">
  Official entry: <a href="http://dozenal.com">http://dozenal.com</a>
</p>

