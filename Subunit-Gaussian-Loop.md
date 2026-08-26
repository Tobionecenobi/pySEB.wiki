# Gaussian Loop

## 1. Purpose and geometry

`GaussianLoop` models a closed random-walk loop with Gaussian internal chain
statistics.

## 2. API names

Python class and C++ class/type string: `GaussianLoop`.

## 3. Parameters

`Rg_<name-or-tag>` is the loop radius of gyration; visible loops also use beta.

## 4. Reference points

There are no fixed references. Distributed reference: `contour`.

## 5. Scattering and size quantities

Provides loop form factor, contour amplitude and phase, radius of gyration, and
contour mean-square distances.

## 6. Variables and equations

The natural variable is `x = q Rg / sqrt(2)` and the form factor is expressed
with Dawson's function.

## 7. Python example

```python
graph = world.Add("GaussianLoop", "loop")
world.Add(graph, "single_loop")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("GaussianLoop", "loop");
world.Add(graph, "single_loop");
```

## 9. Validation

[Gaussian-loop validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/GaussianLoop)
provide sampled form-factor comparisons.

## 10. Literature and examples

The
[GaussianLoop model](https://github.com/Tobionecenobi/pySEB/blob/main/models/GaussianLoop.pyseb.yaml)
documents the Gaussian-loop statistics and its derivation notebook references.
