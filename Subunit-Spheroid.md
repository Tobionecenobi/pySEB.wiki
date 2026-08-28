# Spheroid

The `Spheroid` model describes a homogeneous axial spheroid with equatorial
semi-axis `a` and polar semi-axis `c`. Set `a = c` for the sphere limit; `c > a`
is prolate and `a > c` is oblate.

| Parameter | Meaning |
| --- | --- |
| `a` | Equatorial semi-axis |
| `c` | Polar semi-axis |

The model provides the specific references `center`, `north`, and `south`, plus
the `surface` reference distributed uniformly in the angular parameters
`theta` and `phi`. The legacy `pole` reference is an alias of `north`. Its
surface amplitude uses a 2D ordered iterated integral, and its
surface-to-surface phase uses a 3D ordered iterated integral. These are
recursive QAG/CQUAD evaluations rather than general cubature.

The homogeneous volume radius of gyration is

$$
R_g^2 = \frac{2a^2 + c^2}{5}.
$$

Use either the canonical ID or API name:

```python
world.Add("pyseb/Spheroid", "spheroid")
world.Add("Spheroid", "spheroid")
```
