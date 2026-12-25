
## Entry Points into the Harmonic System  
*This document lists several natural starting points for readers who prefer to begin with a familiar domain before exploring the full harmonic system.*

*If any term or symbol is unfamiliar, [glossary.md](doc/glossary.md) provides
definitions, SI equivalents, and cross-references for all of them.*

---

## 0. For readers interested in **units and dimensions / metrology**  
### **One criterion behind the design choices**  
Why does the Harmonic System give the plane angle a dimension, keep Ω₁ = 2π rad and ℧₁ = log 2 as named constants, and take *N*<sub>A</sub>⁻¹ and *Z*<sub>P</sub> as natural units?  
These choices follow one criterion: a kind of quantity needs its own dimension when it lacks a unique natural unit.  
The paper below states the criterion without presupposing the Harmonic System, tests it on the amount of substance, the plane and solid angles and logarithmic quantities, and uses the system as an existence proof.

**Relevant:**  
- [manuscript_en.md](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md) → §2 (the criterion), [§6.6 Table 1](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_en.md#66-where-the-factors-sit) (where each choice is recorded)  
- [manuscript.pdf](https://github.com/suchowan/dimension_criterion/blob/main/manuscript.pdf) ([DOI](https://doi.org/10.5281/zenodo.22991635)) → the same paper as PDF; [manuscript_ja.md](https://github.com/suchowan/dimension_criterion/blob/main/manuscript_ja.md) → Japanese edition

---

## 1. For readers interested in **physics / atomic constants**  
### **Eq.Ω — Base‑12 compatibility of $e$, $\hbar$, $R_\infty$, $a_B$, $m_e$**  
Historically, the first clue was that the fine‑structure constant satisfies  

  $\alpha \approx 12^{-2}$ .
 
This allows the elementary charge $e$ and the action quantum $\hbar$ to coexist naturally in a dozenal unit system (*1).  
Independently, the Rydberg constant $R_\infty$ and the Bohr radius $a_B$ also fit the same system (*2).  
Because (*1) and (*2) do not interfere dimensionally, the coincidence becomes structurally meaningful, aligning five atomic constants within a common dozenal scaling.

**Relevant:**  
- [doc/revised.pdf](doc/revised.pdf) → p.23, equation (15;)  
- [doc/published/parity1997.pdf](doc/published) → dimensional analysis background
- [doc/harmonic.pdf](doc/harmonic.pdf) → “Dozenal” column (dozenalized physical constants)

---

## 2. For readers interested in **astronomy / calendars**  
### **Eq.α — Calendar Symmetric Approximation**  
The ratio of the tropical year to the half‑day is extremely close to  

  $3^{+6} + 3^{+1} 2^{-1} - 2^{-6}$ .
 
The deviation is about 9 seconds per year, consistent with *doc/harmonic.pdf*.  
This approximation is the simplest numerical doorway into the system.

**Relevant:**  
- [README.md](README.md#origin-selection-eq%CE%B1--calendar-symmetric-approximation) → “Origin selection (Eq.α)”  
- [doc/harmonic.pdf](doc/harmonic.pdf) → Orange column of the item “Time” (calendar symmetry)
- [doc/pic/NaturalTimeScale.png](doc/pic/NaturalTimeScale.png) → Natural time scale from Planck time to the universe age

### **Calendar design, and what comes beyond it**

<!-- SYNC: summarized in README.md (Design Philosophy, A Lesson from Calendar Design). Update together. -->

Calendar makers have always worked with periods that stand in no integer ratio, the year, the month and the day, and have accepted good rational approximations without asking why they hold.
The Gregorian calendar takes the year as 365 + 97/400 days. No law of nature calls for 97/400, yet no one rejects the calendar for that.
A lunisolar calendar must tie three periods at once: the Yuanjia calendar of 5th-century China set 304 years = 3,760 months = 111,035 days, and the skill of its design shows in how small these integers are for the precision they reach.

Continued fractions guarantee that any ratio has good rational approximations, so finding one for the quantity aimed at is no surprise in itself; what is judged is the precision reached with small integers.
The design of the Harmonic System is work of this kind, and nothing in it is unusual: it applies to the units of physics the method that calendar makers and tuners have used for centuries.
Eq.α approximates the year in powers of 2 and 3, and the factor 35 in 35*G* was picked so that the gravitational scale falls into the narrow window left by the atomic constants, as a calendar maker picks the integers of a cycle.
These are *by design*.
That both can be met at once is not: the gravitic gram, fixed by 35*G* alone, and the gram of the GCD variant, whose time unit comes from the [nodus](doc/glossary.md#13-calendar-time-units) of Eq.α, differ by only 7.3 × 10<sup>−5</sup> ([converter](https://suchowan.github.io/a_converter/js/index.html?m=103f0&d=3&fu=0&fq=1.0000000&fe=-7&fr=12&fp=0&fl=0&tu=7&tr=10&tp=0&tl=0&fm=off&tm=off&c=Convert)).

Now and then such a design delivers more than it was built for:

| Design | Aimed at | Also holds, not aimed at |
|--------|----------|--------------------------|
| 12-tone equal temperament | the fifth 3:2, from the cycle of fifths closing after 12 steps (2<sup>7/12</sup> is 0.11 % flat) | the major third 5:4, within 0.8 % (2<sup>4/12</sup>) |
| saros, 223 synodic months | the return of eclipses: 223 synodic months ≈ 38 half eclipse years (6,585.32 and 6,585.78 days) | ≈ 239 anomalistic months (within 0.22 days) and ≈ 18 anomalistic years (within 11 days), so that the distances of the Moon and the Sun nearly repeat and successive eclipses stay of one kind, total or annular; and 6,585⅓ days (within 17 minutes), so that three saroses return the eclipse to nearly the same longitude |

Background, in Japanese: [equal temperament](https://suchowan.seesaa.net/article/201209article_4.html) and [eclipse periods](https://suchowan.seesaa.net/article/201209article_26.html) (blog posts, 2012).

The *by chance* cases of the Harmonic System are of this sort too: quantities nobody aimed at that come out simple as well.
The only difference is one of reach: they turn up in fields far from those that fixed the units, such as chemistry, optics, thermodynamics and meteorology.
See [Coincidences by Chance and the Fields They Serve](doc/Coincidences.md).

---

## 3. For readers interested in **chemistry / periodic structure**  
### **Universal mol and nucleon alignment**  
Using equation (16;) in *revised.pdf*, nucleon masses fall into a dozenal framework independently of $\alpha$.  
As shown in *atomic.pdf*, the ter‑atomic looloh treats
the atomic masses of all elements as effectively “atomic‑mass‑unit sized” quantities
with sufficient precision for structural use.

Under this combined assumption, the universal mol can be defined exactly as

  $100_{12}{}^{10_{12}} N_{\text{A}}^{-1}$

in dozenal form.

The agreement between the natural distribution of atomic masses and this dozenal
structure is close: judged as a p-value, an agreement this close would arise by chance only rarely.
This measures how tight the agreement is; it does not claim a cause behind it.
Like the other alignments of the system, it is used because it holds.

**Relevant:**  
- [doc/revised.pdf](doc/revised.pdf) → equations (15;) and (16;)  
- [doc/published/parity1997.pdf](doc/published) → Table 6 ( [univunit‑e.pdf](doc/dozenal_com/univunit-e.pdf) )
- [doc/atomic.pdf](doc/atomic.pdf)  → mean and typical atomic weights

### **A picture of the mol: 1 universal mol of water**  

<!-- SYNC: also in README.md (Cognitive and Practical Affinity §5), doc/glossary.md (±mol row) and doc/README.md §3.1, and drawn in doc/pic/WaterMolCube.png and doc/pic/Cube.png. Update together. -->

<p align="center">
  <a href="doc/pic/WaterMolCube.png"><img src="doc/pic/WaterMolCube.png" width="640"
     title="1 universal mol of water: a cube half a harmon on a side, with 12^8 molecules along each edge"/></a>
</p>

Since 1 universal mol is 12²⁴ = (12⁸)³ entities, it can be pictured as a cube with 12⁸ entities along each edge.
For water this cube has a convenient size:

| Quantity | Value |
|----------|-------|
| molecules | 12²⁴ = (12⁸)³, i.e. 12⁸ along each edge |
| mass | ≈ 18 looloh (2.38 kg): 12²⁴ molecules of ≈ 18 ter-atomic looloh each |
| volume | ≈ 18 / 12² = ⅛ harmon³, i.e. a cube ½ harmon (≈ 13.4 cm) on a side |
| spacing of the molecules | ≈ 3.1 Å ≈ ½ atomic harmon |

The edge is 0.491 harmon for liquid water and 0.504 harmon for ice, so the half harmon lies between them.

Three independent coincidences meet here, none of them aimed at:

1. *u* ≈ 12⁻²⁴ looloh (the ter-atomic looloh), from *u*/*M* ≈ 12⁸ ([revised.pdf](doc/revised.pdf) Eq. (17;)) — atomic physics;
2. the density of water ≈ 12² looloh/harmon³ ([README](README.md#3-geodetic-and-physical-alignment)) — a property of a terrestrial substance;
3. the molecular weight of water, 18 = 12²/2³ — chemistry.

In SI, 1 mol of water is a cube 2.62 cm on a side with about 8.44 × 10⁷ molecules along each edge, since *N*<sub>A</sub> is not a cube of a round number.
The picture is an idealized model: molecules in liquid water do not form a lattice, and the spacing is an average.
Its value lies less in daily use than in presenting a model of the mol: counting (a dozen extended by 2 × 12 steps) and filling space (3 × 8 steps, 8 being the exponent of *U*) are seen in one cube.

---

## 4. For readers interested in **representation / efficiency**  
### **Parity‑based operators (Ω₂)**  
The *parity1997* approach expresses electromagnetic quantities without $\epsilon_0$, using operators such as  

  $e = \sqrt{\alpha \hbar / Z_{\text{P}}}$ .

These operators make the dimensional structure explicit and reduce reliance on conventional electromagnetic constants.  
See [operator table](doc/pic/Em-eq.png) (older notation: Ωn corresponds to the current ♮Ω).

**Relevant:**  
- [doc/published/parity1997.pdf](doc/published) → operator formulation  
- [doc/revised.pdf](doc/revised.pdf)→ structural summary

---

## 5. For readers interested in **the overall structure**  
### **harmonic.pdf**  
The [doc/harmonic.pdf](doc/harmonic.pdf) is a compact overview of how the dozenal framework connects calendar time, atomic constants, and chemical structure.  
This is the recommended “map” once one of the entry points above has been encountered.

---

# Notes  
- (*1) Compatibility of $e$ and $\hbar$ in dozenal units  
- (*2) Compatibility of $R_\infty$ and $a_B$ in dozenal units  
- These two compatibilities are independent; their coexistence is non‑trivial and leads to the inclusion of $m_e$.

