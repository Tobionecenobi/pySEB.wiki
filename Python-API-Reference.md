# Python API Reference

This reference covers the public workflow API exposed by `pyseb`. It omits
internal graph traversal and parser helpers.

## Module-level symbolic API

| Name | Purpose |
| --- | --- |
| `available_backends()` | Return registered C++ backends plus the Python `sympy` adapter. |
| `get_backend()` | Return the active underlying C++ backend. |
| `set_backend(name)` | Select `portable`, `ginac`, or the `sympy` adapter. |
| `symbol`, `constant`, `pi`, `e`, `i` | Construct symbolic atoms. |
| `sin`, `cos`, `tan`, `exp`, `log`, `sqrt`, `abs`, `pow` | Construct symbolic operations. |
| `to_sympy(expr)` | Convert a pySEB expression to `sympy.Expr`. |
| `to_latex`, `to_python` | Export through the Python symbolic adapter. |
| `evaluate_expression(...)` | Substitute parameters and evaluate an expression over q. |

## Module-level world I/O

| Function | Purpose |
| --- | --- |
| `load_world(path, model_files=[])` | Load, validate, and construct a `.pyseb-world.yaml` file. |
| `save_world(world, path)` | Save a representable world to a `.pyseb-world.yaml` file. |
| `world_from_yaml(yaml, model_files=[])` | Validate and construct a world from a YAML string. |
| `world_to_yaml(world)` | Return the canonical YAML representation of a world. |

See [World Import and Export](World-Import-and-Export) for the versioned schema,
external model registration, CLI, and serialization limits.

## `World`

```python
world = pyseb.World(id="World")
```

### Construction

| Method | Purpose |
| --- | --- |
| `Add(subunit_type)` | Add a subunit using its type as its name. |
| `Add(subunit_type, name, tag="")` | Add an analytic subunit by type string. |
| `Add(subunit, name, tag="")` | Add an exposed subunit object. |
| `Add(gid, name)` | Name or instantiate an existing graph as a structure. |
| `Link(subunit_type, newr, oldr, tag="")` | Add and link an analytic subunit. |
| `Link(subunit, newr, oldr, tag="")` | Add and link a subunit object. |
| `Link(gid, r1, r2)` | Add and link a reusable structure. |

All construction methods return a `GraphID`.

### Symbolic quantities

| Method | Result |
| --- | --- |
| `FormFactor(name, depth=..., varForm=...)` | Normalized symbolic form factor. |
| `FormFactor_Unnormalized(name, ...)` | Beta-weighted form factor. |
| `FormFactorGeneric(name, depth=...)` | Generic-variable form. |
| `FormFactorAmplitude(reference, ...)` | Symbolic amplitude relative to a reference. |
| `PhaseFactor(reference1, reference2, ...)` | Symbolic phase factor. |
| `RadiusOfGyration2(name)` | Symbolic squared radius of gyration. |
| `SMSD_ref2scat(reference)` | Reference-to-scatterer mean-square distance. |
| `SMSD_ref2ref(reference1, reference2)` | Reference-to-reference mean-square distance. |
| `SMSD_scat2scat()` | Scatterer-to-scatterer mean-square distance. |

### Numeric quantities

`EvaluateFormFactor`, `EvaluateFormFactorUnnormalized`,
`EvaluateFormFactorAmplitude`, `EvaluateFormFactorAmplitudeUnnormalized`, and
`EvaluatePhaseFactor` accept a parameter dictionary plus scalar or vector `q`.

`EvaluateRadiusOfGyration2`, `EvaluateSMSDRef2Scat`, and
`EvaluateSMSDRef2Ref` accept the corresponding name or references and a
parameter dictionary.

### Parameter helpers

| Method | Purpose |
| --- | --- |
| `getParams()` | Parameters collected by the last symbolic query. |
| `getParamsq()` | Collected parameters including q. |
| `getq(value=0)` / `q(value=0)` | Create a q parameter list. |

### Import and export

| Method | Purpose |
| --- | --- |
| `save(path)` | Save this world to a `.pyseb-world.yaml` file. |
| `to_yaml()` | Return this world's canonical YAML representation. |

## `Expression`

Expressions support arithmetic, powers, unary negation, substitution, numeric
evaluation, numeric checks, and output through `to_string`, `to_latex`,
`to_python`, and `to_cform`. Methods also expose elementary functions, error
functions, Bessel J0/J1, and Dawson's function.

## Analytic subunit classes

All analytic catalogue models are YAML definitions selected by type string,
for example `World.Add("ThinRod", ...)`. This includes the integral-backed
`ThinDisk` and `SolidCylinder`; analytic catalogue models do not expose direct
Python constructors. Discover them with `world.list_subunit_models()`.

## Numerical classes

| Class | Purpose |
| --- | --- |
| `NumericalSubunit` | Callback-based numerical scattering model. |
| `NormalizationMode` | Select normalized or unnormalized callback conventions. |
| `CartesianPoint3D` | Three-dimensional reference coordinate. |
| `SphereScatterer` | Position, radius, and beta for a finite sphere. |
| `DebyeSphereCloud` | Debye scattering from a collection of spheres. |

`NumericalSubunit` exposes providers for total beta, form factor, amplitudes,
phase factors, radius of gyration, and mean-square distances, plus
`ValidateNumerically`.

## PDB and atom-cloud classes

`PDBParser`, `StructureParseOptions`, `AlternateLocationPolicy`, `AtomRecord`,
`AtomParameterProfile`, `AtomScattererParameters`, `AtomCloudBuildOptions`,
`AtomCloudBuilder`, and `StructureCloudLoader` form the PDB-to-cloud pipeline.

## Related pages

- [Python User Guide](Python-User-Guide)
- [World Import and Export](World-Import-and-Export)
- [Symbolic Backends](Symbolic-Backends)
- [Python Examples](Python-Examples)
