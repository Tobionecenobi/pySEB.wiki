# Gaussian Polymer

## 1. Purpose and geometry

`GaussianPolymer` models a linear chain with Gaussian statistics at all scales.

## 2. API names

Python class and C++ class/type string: `GaussianPolymer`.

## 3. Parameters

`Rg_<name-or-tag>` is the radius of gyration; visible chains also use
`beta_<name-or-tag>`.

## 4. Reference points

Specific: `end1`, `middle`, `end2`. Distributed: `contour`.

## 5. Scattering and size quantities

Provides form factor, amplitudes at all four reference types, phase factors,
radius of gyration, and reference mean-square distances.

## 6. Variables and equations

The natural variable is `x = (q Rg)^2`. The form factor is the Debye-chain form.

## 7. Python example

```python
graph = world.Add("GaussianPolymer", "chain")
world.Add(graph, "single_chain")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("GaussianPolymer", "chain");
world.Add(graph, "single_chain");
```

## 9. Validation

[Gaussian-polymer validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/GaussianPolymer)
cover the form factor, amplitudes, and phase factors.

## 10. Literature and examples

The implementation cites Debye's chain form factor and Hammouda's amplitude.
See [diblock evaluation](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/diblock_evaluation.py).
