# Theory Overview

SEB implements a compositional formalism for deriving small-angle-scattering
expressions from connected asymmetric subunits.

## Composite structures in practice

| Linear chains | Dendrimers |
| --- | --- |
| ![Linear chains assembled from different subunits](https://raw.githubusercontent.com/Tobionecenobi/pySEB/main/docs/images/paper-figures/fig10.png) | ![Recursively assembled dendrimers](https://raw.githubusercontent.com/Tobionecenobi/pySEB/main/docs/images/paper-figures/fig11.png) |
| Surface-linked structures | Diblock-star chain |
| ![Rods and polymers attached to geometric surfaces](https://raw.githubusercontent.com/Tobionecenobi/pySEB/main/docs/images/paper-figures/fig12.png) | ![Five linked diblock-copolymer stars](https://raw.githubusercontent.com/Tobionecenobi/pySEB/main/docs/images/paper-figures/fig13.png) |

These examples illustrate the same compositional rules at increasing levels of
complexity: linking subunits, using distributed surface references, reusing
nested structures, and varying contrast without changing topology.

## A structure as connected subunits

Each subunit knows its internal scattering and the statistics of distances from
its scatterers to named reference points. A composite structure is a graph in
which subunits or reusable structures meet at those references.

## Form factor

The normalized form factor describes interference between every pair of
scatterers in an object. For a nonzero object, `F(0)=1`. An unnormalized form
retains the square of the total excess scattering length.

## Form-factor amplitude

An amplitude describes interference between all scatterers in a subunit and a
chosen reference point. It connects the internal scattering of one subunit to
paths through the rest of the graph.

## Phase factor

A phase factor describes interference between two references. When two
subunits are separated by a path, SEB combines endpoint amplitudes with the
phase factors along that path.

## Specific and distributed references

A specific reference is a fixed point such as an end, center, or midpoint. A
distributed reference represents a statistical selection over a contour,
surface, hull, rim, or other set. Distributed references allow attachment to
random positions while preserving analytic averaging.

## Recursive composition

Once a connected graph is named, SEB treats it as a reusable structure with
paths into its contained references. This makes the same formalism applicable
to linear chains, stars, micelles, dendrimers, and nested assemblies.

## Contrast and parameters

Each visible subunit carries a total excess scattering length beta and
geometric parameters. Tags allow repeated identical subunits to share symbols.
Changing beta values performs contrast variation without changing topology.

## Size quantities

The small-q expansion connects form factors to the squared radius of gyration
and connects amplitudes or phase factors to mean-square distances. SEB exposes
these quantities alongside the full q-dependent expressions.

## Analytic and numerical models

Analytic subunits provide closed symbolic expressions. Numerical subunits
provide equivalent quantities through callbacks or coordinates. Because both
implement the same scattering interface, they can be mixed within one graph.

## Further reading

The full derivations and distributed-reference formalism are in the papers on
[Publications and Citation](Publications-and-Citation).

## Related pages

- [Scattering Quantities](Scattering-Quantities)
- [Core Concepts](Core-Concepts)
- [Subunit Catalogue](Subunit-Catalogue)
