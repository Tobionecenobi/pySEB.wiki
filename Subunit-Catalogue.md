# Subunit Catalogue

Subunits provide the scattering building blocks used by `World`. Analytic
subunits can be constructed by type string in Python or C++. Numerical objects
are constructed directly and added to a world.

![Overview of the original analytic SEB subunits and their reference points](assets/seb-subunits.png)

The figure shows the original analytic geometry set. The table below is the
current catalogue and additionally includes numerical coordinate-cloud
models.

| Model | Structural parameters | Specific references | Distributed references | Implementation |
| --- | --- | --- | --- | --- |
| [GaussianPolymer](Subunit-Gaussian-Polymer) | `Rg` | `end1`, `middle`, `end2` | `contour` | Analytic |
| [GaussianLoop](Subunit-Gaussian-Loop) | `Rg` | — | `contour` | Analytic |
| [ThinRod](Subunit-Thin-Rod) | `L` | `end1`, `middle`, `end2` | `contour` | Analytic |
| [ThinCircle](Subunit-Thin-Circle) | `R` | `center` | `contour` | Analytic |
| [ThinDisk](Subunit-Thin-Disk) | `R` | `center` | `surface`, `rim` | Analytic |
| [ThinSphericalShell](Subunit-Thin-Spherical-Shell) | `R` | `center` | `surface` | Analytic |
| [SolidSphere](Subunit-Solid-Sphere) | `R` | `center` | `surface` | Analytic |
| [Spheroid](Subunit-Spheroid) | `a`, `c` | `center`, `pole`/`north`, `south` | `surface` | Analytic |
| [SolidCylinder](Subunit-Solid-Cylinder) | `R`, `L` | `center`, `top`, `bottom` | `hull`, `ends`, `surface` | Analytic |
| [SolidSphericalShell](Subunit-Solid-Spherical-Shell) | `Ri`, `Ro` | `center` | `surfacei`, `surfaceo`, `surface` | Analytic |
| [Point](Subunit-Point) | — | `point` | — | Analytic point scatterer |
| [InvisiblePoint](Subunit-Invisible-Point) | — | `point` | — | Analytic, invisible connector |
| [DebyeSphereCloud](Subunit-Debye-Sphere-Cloud) | Coordinates, radii, beta values | `center` and user-defined names | — | Numerical object |

The factory also exposes `SymbolicSubunit` as an extension base rather than a
concrete geometry. User-defined symbolic and numerical models are documented
with the advanced subunit interfaces.

## Parameter naming

Visible analytic subunits contribute `beta_<tag-or-name>` and their structural
parameters, for example `Rg_chain`, `R_core`, or `L_rod`. Tags allow repeated
subunits to share parameter symbols.

## Reference-point naming

Use `subunit.reference` for a specific reference. Distributed references may
use an anchor suffix such as `sphere.surface#arm1`. See
[Naming and Linking](Naming-and-Linking).

## Common quantities

Analytic models are bundled YAML definitions. They supply a normalized form
factor, amplitudes for their reference types, phase factors between references,
radius of gyration, and mean-square distances. ThinDisk and SolidCylinder use
safe named one-dimensional integrals inside the same format.
`DebyeSphereCloud` computes equivalent quantities numerically from its
coordinates.

## Next steps

- Select a model above for equations and examples.
- [Scattering Quantities](Scattering-Quantities)
- [Python User Guide](Python-User-Guide)
- [C++ User Guide](Cpp-User-Guide)
