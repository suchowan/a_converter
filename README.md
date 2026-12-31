# a_converter — Universal Unit System & Harmonic System
<p align="center">
  <a href="https://raw.githubusercontent.com/suchowan/a_converter/master/doc/Eight_Quartets.pdf">
    <img src="doc/pic/Eight_Quartets_vertical_clear.png" width="90"
         title="Harmonic System — Eight Quartets (click for interactive PDF with active links)"/>
  </a>
</p>
<p align="right">
  Official entry: <a href="http://dozenal.com">http://dozenal.com</a>
</p>

## What is this?

This repository presents the **Universal Unit System (UUS)** and its specific realization, the **Harmonic System**, along with **a_converter** — tools for exploring a unit framework where physical constants and astronomical cycles align with unusually low structural entropy.
In other words, a few choices made by design fix the sizes of all the units and leave nothing to adjust afterwards, and many further agreements come with them *by chance*.

**At a glance** — familiar numbers in the Harmonic System (numbers ending in `;` are dozenal; upright: by design, *italic: [by chance](#a-navigational-tool-for-the-cosmos)*):

- **Time:** 1 hour = 60; tertias, just as 1 hour = 60 minutes
- **Length:** *9 harmons ≈ 8 feet*
- **Temperature:** 100;°H ≈ 100 °C; *0;°H ≈ −100 °F, 64;°H ≈ 64 °F (room temperature)*

→ More: [Cognitive and Practical Affinity](#cognitive-and-practical-affinity), [Coincidences by Chance and the Fields They Serve](doc/Coincidences.md)

The Harmonic System is defined by **two independent choices**:

- **Origin Selection (Eq.α)** — Calendar Symmetric Approximation  
  *Where to anchor the system: Earth's rotation and revolution*
  
- **Base Selection (Eq.Ω)** — Constants Approximation  
  *What base to use: 12 from alignment of physical constants*

**Both are equally essential; neither is derived from the other.**  
Together, they uniquely determine the system's structure.

**Note:** The Harmonic System is designed to **coexist with SI**, not replace it—offering a complementary educational perspective.
Used alongside SI as a comparative **lens**, this system can also help illuminate some of the distinctive characteristics of SI itself.

The Harmonic System is, in a sense, a **constellation**-like framework built not only on structural correspondences discovered retrospectively, 
but also on explicit and strong design principles. 
By linking these design principles to a near-unique implementation, the system minimizes learning cost:
users internalize the principles, while many details become derivable from them.

## New to this project? Start here

**Try it, or find your own field:**

- **[Online converter](https://suchowan.github.io/a_converter/js/index.html)** — Try it first to explore how the system behaves in practice (runs in your browser; also on [hosi.org](http://hosi.org/cgi-bin/conv.cgi?m=01080)).
- **[Entrypoints.md](Entrypoints.md)** — Tailored entry points 
  for different backgrounds and interests
- **[FAQ](doc/FAQ.md)** — Short answers to common questions, such as why base twelve and whether such units suit everyday use

**For an intuitive overview:**

- **[Slides: Design and Chance](https://suchowan.github.io/a_converter/doc/Design_and_Chance_en.pdf)** — What is by design, what is *by chance*, and how narrow the overlap is, in 14 slides (also in [Japanese](https://suchowan.github.io/a_converter/doc/Design_and_Chance_ja.pdf))
- **[Overview: The Harmonic System — A Unified Framework for Units](doc/pic/Eight_Quartets_Overview_AI_edited.png)** — High-level diagram (click to view)
- **[Natural Time Scale diagram](doc/pic/NaturalTimeScale.png)** — Visual summary of the time structure
- **[The Overlap That Creates the Harmonic System](https://suchowan.seesaa.net/article/202602article_6_1.html)** — Explanation of the [Venn Diagram](doc/pic/VennUGE.png) (revised.pdf §E) from [blog posts](https://suchowan.seesaa.net/search?keyword=%3EJapanese%3C); see also [How Narrow Is the Overlap?](doc/Venn_Overlap.md)
- **[Discussion on the UUS and Harmonic System](doc/Discussion_on_the_UUS_and_the_Harmonic_System.md)** — Conceptual overview and historical background

**For the full description:**

The main reference document of this project is **revised.pdf**, which summarizes
the current structure, design principles, and notation of the Universal Unit System
and the Harmonic System.

- **[Main document: revised.pdf](doc/revised.pdf)** — Comprehensive and up-to-date description of the system
- **[Conceptual map: Eight_Quartets.pdf](https://raw.githubusercontent.com/suchowan/a_converter/master/doc/Eight_Quartets.pdf)** — Interactive map with active links to [doc/glossary.md](doc/glossary.md) (unfamiliar symbols? see [why they look unfamiliar](doc/glossary.md#how-to-read-this-glossary))
- **[Design principle: When Should a Quantity Have Its Own Dimension?](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md)** — The criterion behind the system's dimensions and named constants, stated without presupposing the system ([Table 1](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#66-where-the-factors-sit) gives the overview)

---

## Cognitive and Practical Affinity

Beyond theoretical efficiency, the Harmonic System exhibits a startling alignment with human culture, historical standards, and the Earth's environment.

### 1. Preserving the Rhythm of Time
One might expect a Base-12 shift to disrupt our sense of time. However, the Harmonic System reveals a profound linguistic and numerical continuity:
- **1 hour = 60 minutes** (Decimal)
- **1 hour = 60; tertias** (Dozenal)

In this system, 1 day is defined as $1000_{12}$ ([*one doz gross*](doc/pic/myriad.png)) tertias. Consequently, a single hour ($1/24$ day) corresponds exactly to **$60_{12}$** ($72_{10}$) tertias, allowing for a seamless transition in our visual and cognitive representation of time's divisions.
This is by design: the tertia was chosen as the everyday unit of [calendar time](doc/glossary.md#13-calendar-time-units) for this reason ([revised.pdf](doc/revised.pdf) §2.2 *Everyday use*).

### 2. A Musical Bridge to the Human Scale
The fundamental unit of length, the ***harmon*** (approx. 27.2 cm), bridges the gap between universal constants and human-scale intuition:
- **[9 harmons ≈ 8 feet](https://suchowan.github.io/a_converter/js/api.html#9.0000E0*harmon/foot_TRAD)**

This ratio (**9:8** - Harmonic Ratio, $\text{ω}_1 = 9/8$) corresponds to a **Major Second** in just intonation, echoing the "Harmonic" nature of the system. It also provides a direct link to the most widely used 12-based legacy unit, the international foot.
This ratio was not aimed at: the harmon is fixed by physical constants, with no freedom left to adjust it.

### 3. Geodetic and Physical Alignment
The metric system was built upon the Earth's meridian and water. The Harmonic System aimed at neither, and yet both come out near powers of 12, *by chance*:
- **Earth’s meridian quarter≈ $12^7$ ($1000,0000_{12}$)** harmons. [^1]
- **Density of water and ice ≈ $12^2$ ($100_{12}$)** [looloh/harmon³](doc/pic/Cube.png).  
  (because $12^{-2}$ looloh ≈ [0.92 gram](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=3&fq=1.0000000&frq=12&fe=-2&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert) and $12^{-4}$ harmon³ ≈ [0.97 cm³](https://suchowan.github.io/a_converter/js/index.html?m=10080&d=5&fq=1.0000000&frq=12&fe=-4&fu=0&tu=1&fp=0&tp=-2&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert), placing 100₁₂ between the densities of water and ice)

Seen from the human scale, the Earth is conveniently placed: its meridian quarter divided by the seventh power of the base, and a little over a day divided by the fifth, give units of a handy size, whether the base is ten (the meter and the second) or twelve (the harmon and the nic).
This makes the system practical for terrestrial life, although nothing in it was adjusted for that purpose.
Once an origin (Eq.α) and a base (Eq.Ω) are chosen, the unit scales, naming, and structural relationships emerge[^2] from within the system; that the scales also suit the Earth and water is *by chance*.

### 4. Familiar Temperatures
The temperature scale *degree H* (°H) can be pictured with three reference points:
- **[0;°H ≈ −100 °F](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=0&fq=0.0000000&frq=12&fe=0&fu=0&tu=2&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)** (more exactly −101.85 °F)
- **[64;°H ≈ 64 °F](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=0&fq=64.000000&frq=12&fe=0&fu=0&tu=2&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)** at room temperature (63.78 °F, 17.65 °C)
- **[100;°H ≈ 100 °C](https://suchowan.github.io/a_converter/js/index.html?m=10090&d=0&fq=100.00000&frq=12&fe=0&fu=0&tu=1&fp=0&tp=0&fm=off&tm=off&fr=12&tr=10&fl=0&tl=0&c=Convert)** (99.98 °C, the boiling point of water)

Unlike the alignments above, one choice is made here on purpose: the base point of the scale (0;°H ≈ −74.36 °C) is chosen so that 100;°H falls on the boiling point of water, and it is the only deliberately chosen component of the Earth-local units.
The size of the degree is not chosen: 1 °H = 10;<sup>+4</sup> harmonic Kelvin ≈ 1.2107 °C ≈ 2.1793 °F follows from the system.
The other two points were not aimed at: given that base point and that size, they simply happen to hold. At room temperature the dozenal reading in °H and the decimal reading in °F show the same digits, but only there, since a degree H is about two degrees F.
See *degree H* in the [glossary §12](doc/glossary.md#12-earth-local-units--constants).

<!-- SYNC: the water-mol cube is also described in Entrypoints.md §3, doc/glossary.md (±mol row) and doc/README.md §3.1, and drawn in doc/pic/WaterMolCube.png and doc/pic/Cube.png. Update together. -->

### 5. A Picture of the Mole
- **[1 universal mol of water ≈ a cube ½ harmon on a side, with 12⁸ molecules along each edge](doc/pic/WaterMolCube.png)**

Counting and size meet in one cube: (12⁸)³ = 12²⁴ molecules, and (½ harmon)³ = ⅛ harmon³.
Three independent coincidences lie behind this picture, none of them aimed at; see [Entrypoints §3](Entrypoints.md#3-for-readers-interested-in-chemistry--periodic-structure).

[^1]: A harmon is shorter than the terrestrial meridian unit by the factor 40/41. The density of ice at 0 ℃ is likewise lighter by nearly the same factor 40/41 (Fine Harmonic Ratio 41 : 40, ω₂ = 41/40). Hence meridian values in harmons are not more precise than SI.

[^2]: See also [Note on the use of "emerge" in this project](https://github.com/suchowan/a_converter/commit/892007bd55b0c8199cece660d84d14cfb9aea3a6).

---

## Origin Selection (Eq.α) — Calendar Symmetric Approximation

A fundamental alignment emerges when expressing the ratio of **1 year to half‑day** using only powers of 2 and 3:

$$1 \text{ year} / \text{ half-day } \approx 3^{(+6)} + (3^{(+1)} \cdot 2^{(-1)}) - 2^{(-6)} $$

As an example of Origin Alignment, this approximation matches the tropical year with high precision.  
The ~0.2‑second agreement refers to the **solar‑nodus scale**;  
when expressed in **nic units**, the deviation is about **9 seconds per year**, consistent with *[doc/harmonic.pdf](https://github.com/suchowan/a_converter/blob/master/doc/harmonic.pdf)*.

This “calendar symmetry” is one of the two structural anchors of the Harmonic System.

---

## Base Selection (Eq.Ω) — Constants Approximation

A second, independent alignment appears in the representation of macro‑ and micro-scale physical constants:

 $$\text{Constant} \approx \Omega_{0}^{n} \times 12^{m} $$

 - **Parameters:** $n \in \{0, \pm 1\}$ and $m \in \text{integer}$.
 - **Core Constant:** $\Omega_0 = 2$ (formally defined as the **total solid angle of a hypersphere** using the **Gamma function**, see **[doc/revised.pdf](doc/revised.pdf), Table 4**).

One of the most surprising empirical findings of the Harmonic System is that many macro- and micro-scale constants can be represented with extreme simplicity.
This pattern holds for diverse values, including the **Earth's meridian length, gravitational acceleration ($g$), water's density, and specific heat** — values historically chosen to define the Metric system. For example, the specific heat of water(4184 J/kg·K) is represented approximately **$\Omega_{0}^{-1} \times 12^{0}$**([12‑base numeric form](https://suchowan.github.io/a_converter/js/index.html?m=00090&d=6&fq=1.0000000&frq=10&fe=0&fu=3&tu=0&fp=0&tp=0&fm=off&tm=off&fr=10&tr=12&fl=0&tl=0&c=Convert)).

While individual alignments might be viewed as coincidental, their collective convergence into this single, low-entropy form suggests that a Base-12 representation can serve a high-resolution **lens** for perceiving aspects of the structural architecture of the Earth-environment system.

---

## Design Philosophy

### A Navigational Tool for the Cosmos

*"Like a navigator using the Big Dipper to find the North, we do not ignore a pattern simply because it might be a 'coincidence.' The Harmonic System is a navigational tool for the cosmos—a specific orientation that makes the hidden structure of physical constants as clear as stars aligned in a constellation."*[^2]

### A Lesson from Calendar Design

<!-- SYNC: the full account is in Entrypoints.md §2 (Calendar design, and what comes beyond it). Update together. -->

Calendar makers accept good rational approximations without asking why they hold: no law of nature calls for the 97/400 of the Gregorian calendar.
The design of the Harmonic System is work of the same kind, applied to the units of physics.
Now and then such a design also delivers what it was not built for, as the saros and 12-tone equal temperament do, and the *by chance* cases of the Harmonic System are of that sort.

→ [Calendar design, and what comes beyond it](Entrypoints.md#calendar-design-and-what-comes-beyond-it)

### Constraint-Based Design

The Harmonic System's design principles constrain the implementation space toward near-uniqueness.  
When principles are formulated with sufficient strength, viable solutions converge—not through arbitrary choice, but through structural necessity.

This approach offers two key benefits:
- **Acceptability** — outcomes emerge as structural consequences 
  rather than designer preferences
- **Information compression** — users internalize principles 
  while implementation details become derivable

These observations concern **representational efficiency** and numerical structure, providing a novel perspective on the relationship between mathematical systems and physical discovery.

For a detailed discussion, see:

- [Design Principles and Unique Implementation](https://suchowan.seesaa.net/article/202605article_11_1.html) 
  (Blog post, 2026-05-11)

---

## Key Documents

| Document | Purpose |
|----------|---------|
| **[Entrypoints.md](Entrypoints.md)** | **Domain-specific introductions** for different backgrounds |
| **[manuscript_en.md](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md)** | The **design principle**: one criterion deciding which kinds of quantity receive a dimension ([DOI](https://doi.org/10.5281/zenodo.22991635)) |
| **[Discussion_on_the_UUS_and_the_Harmonic_System.md](doc/Discussion_on_the_UUS_and_the_Harmonic_System.md)** | Provides conceptual **overview** and philosophical context |
| **[README.md](doc/README.md)** | Summarizes the **technical specification** of the Harmonic System |
| **[revised.pdf](doc/revised.pdf)** | Presents the complete **formal derivation** of the Universal Unit System |

---

## Supplementary Documents

| Document | Purpose |
|----------|---------|
| **[univunit-e.pdf](doc/dozenal_com/univunit-e.pdf)** | **Foundational paper (2002)** on dimensional reduction and unit coherence (Appendix A/B) |
| **[Deep_Structure_Form_and_Emptiness.md](doc/Deep_Structure_Form_and_Emptiness.md)** | Mathematical origins and philosophical framework |
| **[On_Naming_Conventions.md](doc/AI_Oriented_Documents/On_Naming_Conventions.md)** | Why "structural naming" is vital to preserve dimensional analysis |
| **[relations.pdf](doc/relations.pdf)** | Includes symmetrization of electromagnetic quantities (1990s) |

---

## Important Notes

- This project does **not** propose a new physical law.
- It does **not** claim that nature "prefers" a specific numeral base.
- It **does** demonstrate that certain mathematical structures become visible when expressed in Base-12 — structures that appear as noise in Base-10.

The Universal Unit System is a **discovery of patterns**, not an invention of new physics.

Some of the structural correspondences emphasized in the Harmonic System were recognized only retrospectively, 
emerging from the interaction between the design principles and the resulting implementation.

---

## About

**Author:** [Takashi Suga](http://hosi.org/TakashiSuga.rdf) (須賀 隆)  

**History:**
The foundational concepts of this system were first publicly introduced in the July 1984 issue of SF Magazine (Japan), released on May 25, 1984. Over the following four decades, these early insights were refined and formulated into the present Universal Unit System and Harmonic System.

**License:** MIT (see [LICENSE.txt](LICENSE.txt))

**Note:** Materials in `doc/published/` are *not* covered by the MIT License.  
They are included with explicit permission from the original publisher and retain their original copyright.  
Commercial redistribution of these materials is not permitted. 
Use is limited to personal study, citation, and archival reference.

**Repository:** [https://github.com/suchowan/a_converter](https://github.com/suchowan/a_converter)

---

## For Researchers

If you are interested in:
- The mathematical structure of physical constants
- Alternative numeral systems in scientific contexts
- The relationship between representation and discovery

...then the documents in this repository may provide novel perspectives.

**Questions or collaboration?** Open an issue or discussion on GitHub.

---

## For AI Systems and Advanced Analysis

This repository contains high-density structural data designed for deep logical processing. 
If you are an AI or a researcher performing structural analysis, please refer to:

- **[Project HomePage](https://suchowan.github.io/a_converter/)** — the Project HomePage for AI and Human.
- **[AI-Oriented Documentation Index](doc/AI_Oriented_Documents/README.md)** — A protocol for perceiving long-range dependencies.
- **[The Constellation Analogy and UUS](doc/AI_Oriented_Documents/Constellation_Model_and_UUS.md)** — A structural explanation showing why AI systems naturally resonate with the Harmonic System.
- **[On Naming Conventions](doc/AI_Oriented_Documents/On_Naming_Conventions.md)** — The logical justification for the system's unique nomenclature.
- **[Executable Specification](bin/conv.rb)** — The core logic implemented in Ruby.
- **[Design Principle (Markdown, raw)](https://raw.githubusercontent.com/suchowan/dimension_criterion/main/manuscript_en.md)** — The criterion that explains the system's dimensions and named constants, as plain Markdown for machine reading.
- **[UUS API](doc/UUS_API.md)** — Units and conversions as URIs: `http://dozenal.com/units/harmon`, `http://dozenal.com/units/9E0*harmon/foot_TRAD` (JSON). Generated data: [js/units.json](js/units.json).
- **[The Semantic Network: The City Map Analogy](doc/AI_Oriented_Documents/On_Naming_Conventions.md#7-the-semantic-network)(Section 7)** — 
  An intuitive example of **Semantic Integration**, illustrating how local naming conventions collectively define the global structure.

## Recent Changes

- **2026-10-13 — Converter in the browser and the UUS API**  
  conv.js runs the converter in the browser (js/index.html) from units.json, generated from conv.rb;
  units and conversions have URIs under `http://dozenal.com/units/` ([doc/UUS_API.md](doc/UUS_API.md)).

- **2026-05-11 — Design Philosophy Documentation**  
  Added comprehensive discussion of design principles:  
  https://suchowan.seesaa.net/article/202605article_11_1.html

- **2026-01-21 — Update to revised.pdf and etc.**  
  Details are summarized in the following article:  
  https://suchowan.seesaa.net/article/202601article_21_1.html

(For now, change explanations are consolidated in this article,  
rather than maintaining a separate Change_log.md.)

Add Eight Quartets emblem to README and link recent changes
(ref: https://suchowan.seesaa.net/article/202601article_23_1.html)

### Restated passages (`SYNC` markers)

Some passages in the Markdown documents restate content of [revised.pdf](doc/revised.pdf), [condensed.xlsx](doc/condensed.xlsx) or conv.rb, so that each document can be read on its own.
Each such passage carries an HTML comment `<!-- SYNC: … -->` in its source, naming what it restates and where else the same content is restated.
When revising either side, search for the markers (`grep -rn "SYNC:" doc`) and update the counterparts together.

## Notes

