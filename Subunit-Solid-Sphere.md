# Solid Sphere

## 1. Purpose and geometry

`SolidSphere` models a homogeneous solid sphere.

## 2. API names

Python class and C++ class/type string: `SolidSphere`.

## 3. Parameters

`R_<name-or-tag>` is the sphere radius; visible spheres also use beta.

## 4. Reference points

Specific: `center`. Distributed: `surface`.

## 5. Scattering and size quantities

Provides form factor, center/surface amplitudes, phase factors, radius of
gyration, and mean-square distances.

## 6. Variables and equations

With `x = q R`, the center amplitude is `3(sin(x)-x cos(x))/x^3`; the form
factor is the squared amplitude.

## 7. Python example

```python
graph = world.Add("SolidSphere", "core")
world.Link("GaussianPolymer", "arm.end1", "core.surface#site")
world.Add(graph, "micelle_unit")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("SolidSphere", "core");
world.Link("GaussianPolymer", "arm.end1", "core.surface#site");
world.Add(graph, "micelle_unit");
```

## 9. Validation

[Solid-sphere validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/SolidSphere_R1)
cover the form factor, amplitudes, and phase factors.

## 10. Literature and examples

The implementation cites Rayleigh's sphere amplitude. See the
[micelle Python example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/micelle_evaluation.py).
