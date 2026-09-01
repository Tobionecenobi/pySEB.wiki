# Solid Cylinder

## 1. Purpose and geometry

`SolidCylinder` models a homogeneous cylinder with radius `R` and length `L`.

## 2. API names

Registry API name: `SolidCylinder`. Canonical model ID:
`pyseb/SolidCylinder`. Construct it with `World.Add()` or `World.Link()`;
there is no direct model class.

## 3. Parameters

`R_<name-or-tag>` and `L_<name-or-tag>`; visible cylinders also use beta.

## 4. Reference points

Specific: `center`, `top`, `bottom`. The `top` and `bottom` references are the
fixed centers of the end-cap disks at `(0, 0, L/2)` and `(0, 0, -L/2)`.
Distributed: `hull`, `ends`, `surface`.

## 5. Scattering and size quantities

Provides orientationally averaged form factor, amplitudes for all reference
types, phase factors, radius of gyration, and mean-square distances.

## 6. Variables and equations

The dimensionless variables are `x = q R` and `y = q L`. Form factors,
amplitudes, and phases are named CQUAD orientational integrals using stable
`sinc` and `jinc` primitives.

## 7. Python example

```python
graph = world.Add("SolidCylinder", "cylinder")
world.Link("GaussianPolymer", "chain.end1", "cylinder.top")
world.Add(graph, "end_grafted_cylinder")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("SolidCylinder", "cylinder");
world.Link("GaussianPolymer", "chain.end1", "cylinder.top");
world.Add(graph, "end_grafted_cylinder");
```

## 9. Validation

[Cylinder validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/SolidCylinder_R1_L1.5)
cover multiple amplitudes and phase-factor pairs.

## 10. Literature and examples

See the
[symbolic-integral example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/symbolic_integral.py)
and
[`models/SolidCylinder.pyseb.yaml`](https://github.com/Tobionecenobi/pySEB/blob/main/models/SolidCylinder.pyseb.yaml).
