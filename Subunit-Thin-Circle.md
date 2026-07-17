# Thin Circle

## 1. Purpose and geometry

`ThinCircle` models scattering from an infinitesimally thin circular contour.

## 2. API names

Python class and C++ class/type string: `ThinCircle`.

## 3. Parameters

`R_<name-or-tag>` is the circle radius; visible circles also use beta.

## 4. Reference points

Specific: `center`. Distributed: `contour`.

## 5. Scattering and size quantities

Provides form factor, center and contour amplitudes, phase factors, radius of
gyration, and reference mean-square distances.

## 6. Variables and equations

The natural variable is `x = q R`; the form factor uses Bessel and Struve
functions.

## 7. Python example

```python
graph = world.Add("ThinCircle", "ring")
world.Add(graph, "single_ring")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("ThinCircle", "ring");
world.Add(graph, "single_ring");
```

## 9. Validation

The common backend special-function tests cover the expression primitives used
by this model.

## 10. Literature and examples

See the
[ThinCircle implementation](https://github.com/Tobionecenobi/pySEB/blob/main/seb/Subunits/ThinCircle.hpp)
for the documented analytic expression and derivation references.
