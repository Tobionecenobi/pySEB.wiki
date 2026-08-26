# Solid Spherical Shell

## 1. Purpose and geometry

`SolidSphericalShell` models a homogeneous layer between inner radius `Ri` and
outer radius `Ro`.

## 2. API names

Python class and C++ class/type string: `SolidSphericalShell`.

## 3. Parameters

`Ri_<name-or-tag>` and `Ro_<name-or-tag>`; visible shells also use beta.

## 4. Reference points

Specific: `center`. Distributed: `surfacei`, `surfaceo`, `surface`.

## 5. Scattering and size quantities

Provides shell form factor, amplitudes for inner/outer/combined surfaces,
phase factors, radius of gyration, and mean-square distances.

## 6. Variables and equations

The dimensionless variables are `xi = q Ri` and `xo = q Ro`. The amplitude is
the volume-weighted difference between the two solid-sphere amplitudes.

## 7. Python example

```python
graph = world.Add("SolidSphericalShell", "shell")
world.Link("GaussianPolymer", "chain.end1", "shell.surfaceo#site")
world.Add(graph, "coated_particle")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("SolidSphericalShell", "shell");
world.Link("GaussianPolymer", "chain.end1", "shell.surfaceo#site");
world.Add(graph, "coated_particle");
```

## 9. Validation

[Spherical-shell validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/SolidSphericalShell_Ri2.33_Ro3.44)
cover amplitudes and phase factors.

## 10. Literature and examples

See the
[SolidSphericalShell model](https://github.com/Tobionecenobi/pySEB/blob/main/models/SolidSphericalShell.pyseb.yaml)
for the complete analytic definitions.
