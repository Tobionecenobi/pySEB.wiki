# Naming and Linking

Names and reference paths identify exactly where new subunits or structures are
connected. Python and C++ use the same string syntax.

## Subunit names

The second argument to `Add` is the unique subunit name:

```python
graph = world.Add("GaussianPolymer", "poly1")
```

The name becomes part of parameter symbols (`Rg_poly1`, `beta_poly1`) and
reference paths (`poly1.end1`).

## Reference paths

Use a period between a subunit name and a reference point:

```text
poly1.end1
sphere.center
cylinder.surface
```

`Link` receives the new subunit's reference first and an existing graph
reference second:

```python
world.Link("GaussianPolymer", "poly2.end1", "poly1.end2")
```

The same call in C++ is:

```cpp
world.Link("GaussianPolymer", "poly2.end1", "poly1.end2");
```

## Specific references

Specific reference points denote fixed locations. Examples include:

- `GaussianPolymer.end1`, `end2`, and `middle`
- `ThinRod.end1`, `end2`, and `middle`
- geometric `center` references
- `Point.point` or `InvisiblePoint.point`

A specific reference can be linked directly without an anchor suffix.

## Distributed references and anchors

Distributed reference-point types average over a contour, surface, rim, hull,
or set of ends. Add `#anchor` to identify one independently sampled connection:

```python
world.Link(
    "GaussianPolymer",
    "chain0.end1",
    "core.surface#anchor0",
    "chain",
)
```

Use a different suffix for independent points, for example `surface#anchor1`.
Reuse the same complete anchored path when two connections must refer to the
same selected point.

## Tags and shared parameters

The optional fourth `Link` argument or third `Add` argument is a tag:

```python
world.Link(
    "GaussianPolymer",
    "arm2.end1",
    "core.point",
    "arm",
)
```

Repeated subunits tagged `arm` share symbols such as `Rg_arm` and `beta_arm`
while retaining unique graph names such as `arm1` and `arm2`.

## Named structures and nested paths

Name a complete graph with `Add(GraphID, name)`:

```python
world.Add(graph, "diblock")
```

When a structure is reused, a colon descends into its contents:

```text
star1:diblock2:polyA.end1
```

Read the path from left to right: structure instance `star1`, nested structure
`diblock2`, subunit `polyA`, reference `end1`.

## Linking reusable structures

A named structure is linked by its `GraphID` and two paths:

```python
chain = world.Add(star, "star1")
world.Link(
    star,
    "star2:diblock1:polyB.end2",
    "star1:diblock2:polyB.end2",
)
```

## Common syntax problems

- Every subunit name must be unique within its graph.
- A reference path must contain a period.
- Nested paths use colons before the final `name.reference` component.
- Distributed reference anchors follow `#` and cannot be empty.
- Reference-point spelling is defined by the selected subunit type.

## Next steps

- [Core Concepts](Core-Concepts)
- [Getting Started](Getting-Started)
- [Python Examples](Python-Examples)
- [C++ Examples](Cpp-Examples)
