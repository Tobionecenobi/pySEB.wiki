# Point

## 1. Purpose and geometry

`Point` is an invisible zero-size connector useful as the center of a star or
as a structural junction.

## 2. API names

Python class and C++ class/type string: `Point`.

## 3. Parameters

Point has no structural parameters and is assigned zero excess scattering
length.

## 4. Reference points

Specific: `point`. There are no distributed reference types.

## 5. Scattering and size quantities

Its form factor and amplitude are zero, its self phase factor is one, and all
size quantities are zero. Points are omitted from subunit and pair counts.

## 6. Variables and equations

`F(q)=0`, `A(q)=0`, and `Psi(q)=1`; a point introduces no distance or scattering.

## 7. Python example

```python
graph = world.Add("Point", "core")
world.Link("GaussianPolymer", "arm1.end1", "core.point", "arm")
world.Link("GaussianPolymer", "arm2.end1", "core.point", "arm")
world.Add(graph, "two_arm_star")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("Point", "core");
world.Link("GaussianPolymer", "arm1.end1", "core.point", "arm");
world.Add(graph, "star");
```

## 9. Validation

Point behavior is exercised by star construction examples and the core test
suite.

## 10. Literature and examples

See the [star C++ example](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Star.cpp).
