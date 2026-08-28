# Python User Guide

The `pyseb` package exposes structure construction, analytic and numerical
scattering, symbolic expressions, and conversion to SymPy.

## Prerequisites

Complete the [Python/SymPy section for your platform](Build-Guides), activate
its virtual environment, and confirm that `import pyseb` succeeds.

## Import and select a backend

```python
import pyseb

print(pyseb.available_backends())
pyseb.set_backend("sympy")
```

`sympy` selects the portable C++ backend and enables conversion to native SymPy
objects. `portable` returns the underlying C++ expression directly. A
GiNaC-enabled extension can also select `ginac`.

## Construct a structure

```python
world = pyseb.World("example")
graph = world.Add("GaussianPolymer", "A")
world.Link("GaussianPolymer", "B.end1", "A.end2")
world.Add(graph, "diblock")
```

`Add` starts a graph. `Link` inserts another subunit and connects it through
two references. Naming the `GraphID` creates a reusable structure.

## Reuse nested structures

```python
star = world.Add(graph, "arm1")
world.Link(graph, "arm2:A.end1", "arm1:A.end1")
world.Link(graph, "arm3:A.end1", "arm1:A.end1")
world.Add(star, "three_arm_star")
```

Nested paths use colons. See [Naming and Linking](Naming-and-Linking).

## Save and load a world

Save the complete analytic topology to a versioned world file and reconstruct
it later:

```python
world.save("model.pyseb-world.yaml")
loaded = pyseb.load_world("model.pyseb-world.yaml")

yaml_text = world.to_yaml()
loaded_from_text = pyseb.world_from_yaml(yaml_text)
```

World files preserve subunits, tags, reusable graphs, structures, links, and
roots. Evaluation parameter values remain separate. External file-defined
models are supplied with the `model_files` argument when loading. See
[World Import and Export](World-Import-and-Export) for the schema, command-line
tools, canonical output, and current serialization scope.

## Obtain symbolic quantities

```python
form_factor = world.FormFactor("diblock")
unnormalized = world.FormFactor_Unnormalized("diblock")
amplitude = world.FormFactorAmplitude("diblock:A.end1")
phase = world.PhaseFactor("diblock:A.end1", "diblock:B.end2")
rg2 = world.RadiusOfGyration2("diblock")
```

These calls return pySEB expressions. Convert one to SymPy:

```python
import sympy

expr = pyseb.to_sympy(form_factor)
print(sympy.simplify(expr))
print(sympy.latex(expr))
print(sympy.pycode(expr))
print(sympy.ccode(expr))
```

## Inspect and supply parameters

```python
print(world.getParams())

parameters = {
    "beta_A": 1.0,
    "beta_B": 0.8,
    "Rg_A": 5.0,
    "Rg_B": 8.0,
}
```

Names or tags qualify the base symbols. The global `q` is passed separately to
numeric evaluation calls.

## Evaluate at scalar or vector q

Direct numeric traversal accepts either a scalar or a sequence:

```python
scalar = world.EvaluateFormFactor("diblock", parameters, 0.1)
vector = world.EvaluateFormFactor(
    "diblock", parameters, [0.01, 0.05, 0.1, 0.2]
)
```

To evaluate an already-derived symbolic expression with NumPy:

```python
import numpy as np

q = np.logspace(-3, 0, 200)
intensity = pyseb.evaluate_expression(world, form_factor, parameters, q)
```

## Plot a result

```python
import matplotlib.pyplot as plt

plt.loglog(q, intensity)
plt.xlabel(r"$q$")
plt.ylabel(r"$F(q)$")
plt.tight_layout()
plt.show()
```

## Numerical and PDB models

`NumericalSubunit` accepts Python callbacks for scattering quantities.
`DebyeSphereCloud` calculates scattering from finite spheres, and the PDB
pipeline converts atom coordinates into a cloud. These objects are inserted
with the same `World.Add` workflow as analytic subunits.

## Expected result

A successful workflow produces a symbolic expression containing the model's
parameter names and a finite scalar or array for numeric evaluation.

## Next steps

- [Python API Reference](Python-API-Reference)
- [World Import and Export](World-Import-and-Export)
- [Symbolic Backends](Symbolic-Backends)
- [Python Examples](Python-Examples)
- [Getting Started](Getting-Started)
