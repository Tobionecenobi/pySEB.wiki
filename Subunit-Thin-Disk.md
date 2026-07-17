# Thin Disk

## 1. Purpose and geometry

`ThinDisk` models an infinitesimally thin circular disk.

## 2. API names

Python class and C++ class/type string: `ThinDisk`.

## 3. Parameters

`R_<name-or-tag>` is the disk radius; visible disks also use beta.

## 4. Reference points

Specific: `center`. Distributed: `surface`, `rim`.

## 5. Scattering and size quantities

Provides form factor, amplitudes at center/surface/rim, phase factors, radius
of gyration, and mean-square distances.

## 6. Variables and equations

The natural variable is `x = q R`; orientational amplitudes include Bessel
integrals.

## 7. Python example

```python
graph = world.Add("ThinDisk", "disk")
world.Link("GaussianPolymer", "chain.end1", "disk.rim#site")
world.Add(graph, "decorated_disk")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("ThinDisk", "disk");
world.Link("GaussianPolymer", "chain.end1", "disk.rim#site");
world.Add(graph, "decorated_disk");
```

## 9. Validation

[Thin-disk validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/ThinDisk_R1)
cover the implemented scattering functions.

## 10. Literature and examples

See the
[ThinDisk implementation](https://github.com/Tobionecenobi/pySEB/blob/main/seb/Subunits/ThinDisk.hpp)
for the analytic definitions.
