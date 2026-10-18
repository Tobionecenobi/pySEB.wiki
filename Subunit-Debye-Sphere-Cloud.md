# Debye Sphere Cloud

## 1. Purpose and geometry

`DebyeSphereCloud` evaluates numerical Debye scattering from finite spheres at
Cartesian coordinates.

Radius zero gives a point scatterer. Coordinates and fixed beta values do not
automatically include atomic X-ray factors or hydration. See
[Point Clouds and Hydration](Point-Clouds-and-Hydration) for those choices and
the distinction between scatterers and reference points.

## 2. API names

Python and C++ class: `DebyeSphereCloud`. Construct an object and pass it to
`World.Add`; it is not an analytic type-string factory entry.

## 3. Parameters

Each `SphereScatterer` stores `x`, `y`, `z`, radius, and beta. Values are fixed
in the object rather than named symbolic parameters.

## 4. Reference points

The cloud provides a centroid `center`; users may add named Cartesian reference
points.

## 5. Scattering and size quantities

Computes form factor, amplitudes, phase factors, total beta, radius of gyration,
and reference mean-square distances numerically.

## 6. Variables and equations

Debye pair sums use distances `r_ij`, contrast products `beta_i beta_j`, and
`sin(q r_ij)/(q r_ij)`, with finite-sphere amplitudes from each radius.

## 7. Python example

```python
cloud = pyseb.DebyeSphereCloud([
    pyseb.SphereScatterer(0, 0, 0, 1.5, 1.0),
    pyseb.SphereScatterer(4, 0, 0, 1.0, 0.7),
])
cloud.addReferencePoint("left", 0, 0, 0)
world.Add(cloud, "cloud")
values = world.EvaluateFormFactor("cloud", {}, [0.01, 0.1])
```

## 8. C++ example

```cpp
auto* cloud = new DebyeSphereCloud({
    SphereScatterer(0, 0, 0, 1.5, 1.0),
    SphereScatterer(4, 0, 0, 1.0, 0.7)
});
cloud->addReferencePoint("left", 0, 0, 0);
world.Add(cloud, "cloud");
```

## 9. Validation

The Python smoke tests compare cloud quantities with direct Debye calculations.

## 10. Literature and examples

See the [Debye cloud example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/debye_sphere_cloud.py)
and the PDB-based Crambin examples.
