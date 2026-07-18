# Inspecting Structures in C++

Large nested models can be inspected before deriving a scattering expression.
The C++ `World` interface exposes name, graph, link, reference-point, and tree
diagnostics for this purpose.

These helpers currently belong to the C++ interface; they are not exposed as
equivalent Python methods.

## Prerequisites

Complete a [portable or GiNaC C++ build](Build-Guides) and include `SEB.hpp`
and `Symbolic.hpp`.

## Construct a small nested model

```cpp
World world("inspection");

GraphID diblock = world.Add("GaussianPolymer", "A");
world.Link("GaussianPolymer", "B.end1", "A.end2");

GraphID pair = world.Add(diblock, "left");
world.Link(diblock, "right:A.end1", "left:A.end1");
world.Add(pair, "pair");
```

The resulting hierarchy is:

```text
pair
|-- left
|   |-- A
|   `-- B
`-- right
    |-- A
    `-- B
```

## Query names and graph IDs

| Method | Purpose |
| --- | --- |
| `hasName(name)` | Test whether any known subunit or structure has the name. |
| `isSubunit(name)` | Test whether a known name is a subunit. |
| `isStructure(name)` | Test whether a known name is a structure. |
| `getGraphID(name)` | Return the connected graph containing a top-level name. |
| `getSubunit(name)` | Return the named `SubUnit*`. |
| `getStructure(name)` | Return the named `Structure*`. |

`isSubunit` and `isStructure` expect a known name and throw for an unknown one.
Use `hasName` first when handling user-provided input.

## Inspect links

```cpp
world.printLinks();
bool connected = world.isLinked("left:A.end1", "right:A.end1");
```

`isLinked(reference1, reference2)` tests a direct link. Reference-point names
for each subunit are documented in the [Subunit Catalogue](Subunit-Catalogue).

## Print graph and hierarchy views

```cpp
world.printGraphIDs();
world.folderprint("pair");
```

- `printGraphIDs` groups names by connected graph.
- `printLinks` shows the reference pairs supplied to `Link`.
- `folderprint` recursively prints the contents of a named structure.

The compiled
[C++ modelling tutorials](https://tobionecenobi.github.io/pySEB/tutorials/cpp_tutorials.html)
contain the complete maintained program and captured output.

## When to inspect

Inspect a model when a nested path is rejected, a reused structure appears at
the wrong level, or parameter sharing does not match the intended topology.
The diagnostics describe construction state; they do not change the model.

## Related pages

- [Core Concepts](Core-Concepts)
- [Naming and Linking](Naming-and-Linking)
- [C++ API Reference](Cpp-API-Reference)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
