# Thin Disk

## 1. Purpose and geometry

`ThinDisk` models an infinitesimally thin circular disk.

## 2. API names

Registry API name: `ThinDisk`. Canonical model ID: `pyseb/ThinDisk`.
Construct it with `World.Add()` or `World.Link()`; there is no direct model
class.

## 3. Parameters

`R_<name-or-tag>` is the disk radius; visible disks also use beta.

## 4. Reference points

Specific: `center`. Distributed: `surface`, `rim`.

## 5. Scattering and size quantities

Provides form factor, amplitudes at center/surface/rim, phase factors, radius
of gyration, and mean-square distances.

## 6. Variables and equations

The natural variable is `x = q R`. Center and rim amplitudes use safe named
QAG integrals over the orientation angle, with stable `jinc` evaluation at the
endpoints.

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

See
[`models/ThinDisk.pyseb.yaml`](https://github.com/Tobionecenobi/pySEB/blob/main/models/ThinDisk.pyseb.yaml)
for the complete declarative definition.
