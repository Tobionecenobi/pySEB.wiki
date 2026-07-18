# Core Concepts

pySEB represents a composite scattering object as a graph of connected
subunits. The same model can be constructed through the Python bindings or the
C++ API.

## World

`World` is the main user interface. It stores subunits, named structures,
connections, parameters, and the graph traversal used to derive scattering
expressions.

```python
world = pyseb.World("experiment")
```

```cpp
World world("experiment");
```

## Subunits

A subunit supplies its own normalized form factor, form-factor amplitudes,
phase factors, structural parameters, and reference points. Analytic examples
include `GaussianPolymer`, `ThinRod`, and `SolidSphere`. Numerical subunits
supply the same quantities through callbacks or coordinate data.

## GraphID and structures

Adding the first subunit creates a connected graph and returns a `GraphID`:

```python
graph = world.Add("GaussianPolymer", "A")
```

Further `Link` operations extend that graph. Giving the graph a structure name
makes it reusable:

```python
world.Add(graph, "diblock")
```

A named structure can be inserted and linked again, allowing stars, chains,
dendrimers, micelles, and other nested models to be assembled hierarchically.

## Graph topology

The composition graph is connected and acyclic. `Link` adds a new subunit or a
new instance of a reusable structure to an existing graph; it does not connect
two already-present nodes to close a cycle. This tree-like topology makes the
path between two reference points unique, which is required by the recursive
scattering construction.

This restriction concerns links between subunits. A subunit may itself
represent a closed geometry, such as `GaussianLoop` or `ThinCircle`, because
its internal scattering is supplied by that subunit.

## Names and tags

Every subunit has a unique name used in paths such as `poly1.end2`. An optional
tag controls parameter sharing. Subunits with the same tag use the same
physical parameter symbols, which is useful for repeated identical arms or
particles.

## Reference points

Connections occur through reference points. A specific reference is a fixed
geometric point such as a sphere's `center` or a polymer's `end1`. A
distributed reference is an average over a set such as a sphere's `surface` or
a polymer's `contour`.

## Parameters

Structural parameters describe geometry, for example `Rg_poly1`, `R_sphere`,
or `L_rod`. Each scattering subunit also contributes an excess scattering
length such as `beta_poly1`. The global `q` is supplied during evaluation.

Use `world.getParams()` after deriving an expression to inspect the expected
parameter names.

## Symbolic and numerical evaluation

Symbolic methods such as `FormFactor` return an `Expression`. Python can
convert it to a native SymPy expression. Numeric methods substitute a parameter
map and evaluate at one or more `q` values.

Numerical subunits participate in the same graph traversal but provide their
scattering functions directly from coordinates or callbacks.

## Reuse and nesting

The typical workflow is:

```text
create subunits -> link graph -> name structure -> reuse structure -> derive result
```

Names inside nested structures use colon-separated paths. See
[Naming and Linking](Naming-and-Linking) for the complete syntax.

## Next steps

- [Getting Started](Getting-Started)
- [Naming and Linking](Naming-and-Linking)
- [Scattering Quantities](Scattering-Quantities)
- [Inspecting Structures](Inspecting-Structures)
