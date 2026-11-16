# Spheroid

The `Spheroid` model describes a homogeneous axial spheroid with equatorial
semi-axis `a` and polar semi-axis `c`. Set `a = c` for the sphere limit; `c > a`
is prolate and `a > c` is oblate.

| Parameter | Meaning |
| --- | --- |
| `a` | Equatorial semi-axis |
| `c` | Polar semi-axis |

The model provides the specific references `center`, `north`, and `south`, plus
the `surface` reference distributed uniformly over physical surface area.
The normalized surface weight is proportional to
`a sin(theta) sqrt(c^2 sin(theta)^2 + a^2 cos(theta)^2)`.
The legacy `pole` reference is an alias of `north`. Its
surface amplitude uses a 2D ordered iterated integral, and its
surface-to-surface phase uses a 3D ordered iterated integral. These are
recursive QAG/CQUAD evaluations rather than general cubature.

The homogeneous volume radius of gyration is

$$
R_g^2 = \frac{2a^2 + c^2}{5}.
$$

Let `Ms` be the surface-area average of the squared distance to the center.
The surface-to-scatterer mean squared distance is `Rg^2 + Ms`; center-to-surface,
pole-to-surface and surface-to-surface moments are `Ms`, `c^2 + Ms` and `2 Ms`.
The center-to-surface phase averages `sinc(q r)` over surface points and contains
no volume amplitude. Geometry-only integrals provide the normalization and `Ms`.

Use either the canonical ID or API name:

```python
world.Add("pyseb/Spheroid", "spheroid")
world.Add("Spheroid", "spheroid")
```

## Derivation

The [worked SymPy derivation](https://github.com/Tobionecenobi/pySEB/blob/main/docs/derivations/spheroid/spheroid.qmd)
covers the volume and surface scattering terms and small-q moments.
See the [reference-name mapping](https://github.com/Tobionecenobi/pySEB/blob/main/docs/derivations/spheroid/README.md)
for the subset exposed by the current YAML model.
