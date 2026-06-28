# From Reading to Writing the Genome

**Generative Models and the Closing of Biology's Design Loop**
Daniel Ray Edgar

A research paper arguing that molecular biology is inverting from a *reading* science
(sequence, image, annotate what nature wrote) into a *writing* science (an engineering
discipline where generative models propose biological designs, automated foundries build
and test them, and the results feed back to improve the next proposal).

The central thesis is that the binding constraint on biological design was never our
ability to *read* biology; it was our inability to *search* its astronomically large
design space, and that this is exactly the constraint that modern generative models relax.

The argument is built on one accounting quantity and one structural fact:

- **Cost per validated design**, `CVD = (c_design + c_build + c_test) / p`, where `p` is the
  experimental hit rate. Because `p` sits in the denominator, raising it acts
  multiplicatively on the whole cost of a validated design.
- **The compounding effect.** The design hit rate, DNA synthesis cost, and test cost are
  all improving at once and largely independently, so their gains multiply rather than add,
  the same multiplicative structure that produced the sequencing cost curve.

Around these the paper assembles the current evidence (AlphaFold and ESMFold for reading;
RFdiffusion and ProteinMPNN for writing; Evo and Evo 2 for generation at genome scale;
CRISPR, base and prime editing for installation), and is then deliberate about the ceiling:
**we can increasingly design molecules, but we cannot design organisms.** It closes with
six falsifiable predictions, including a negative one that pins the ceiling, and with the
dual-use governance problem a general-purpose design tool for life creates.

## Build

Requires a LaTeX distribution with `pgfplots`, `natbib`, and `microtype`.

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Output: `main.pdf`.

## Contents

- `main.tex` — the paper
- `refs.bib` — bibliography (verified references with resolving DOIs)
- `main.pdf` — compiled output

## Structure

1. Introduction — the reading-to-writing inversion, and the discipline of separating
   demonstrated results from aspiration
2. The unit of analysis — the Design-Build-Test-Learn cycle and the cost per validated design
3. Search was always the bottleneck — sequence-space combinatorics; where AI applies leverage
4. What actually works today — reading, writing, generating, and installation
5. Why the gains compound — the multiplicative cost curve
6. The ceiling — we can design molecules, not organisms
7. Counterarguments — including the de-extinction hype as a cautionary case
8. Falsifiable predictions (six, one of them negative)
9. Governance and dual use
10. Conclusion
