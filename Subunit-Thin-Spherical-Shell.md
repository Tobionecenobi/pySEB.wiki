# Thin Spherical Shell

## 1. Purpose and geometry

`ThinSphericalShell` models an infinitesimally thin spherical surface.

## 2. API names

Python class and C++ class/type string: `ThinSphericalShell`.

## 3. Parameters

`R_<name-or-tag>` is the shell radius; visible shells also use beta.

## 4. Reference points

Specific: `center`. Distributed: `surface`.

## 5. Scattering and size quantities

Provides form factor, center/surface amplitudes, phase factors, radius of
gyration, and reference mean-square distances.

## 6. Variables and equations

With `x = q R`, the center amplitude is `sin(x)/x` and the form factor is its
square.

## 7. Python example

```python
graph = world.Add("ThinSphericalShell", "shell")
world.Add(graph, "single_shell")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("ThinSphericalShell", "shell");
world.Add(graph, "single_shell");
```

## 9. Validation

The repository includes
[a thin-shell validation program](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Validation_ThinSphericalShell.cpp).

## 10. Literature and examples

See the
[ThinSphericalShell model](https://github.com/Tobionecenobi/pySEB/blob/main/models/ThinSphericalShell.pyseb.yaml)
for the full analytic quantities.
