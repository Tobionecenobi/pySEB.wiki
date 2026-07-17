# C++ API Reference

This page summarizes the public C++ workflow API. Internal path parsing,
traversal, and expression-generation helpers are intentionally excluded.

## Backend functions

| Function | Purpose |
| --- | --- |
| `sebsym::initialize()` | Register compiled symbolic backends. |
| `sebsym::available_backends()` | Return registered backend names. |
| `sebsym::set_backend(name)` | Select a backend and report success. |
| `sebsym::active_backend()` | Return the active backend name. |
| `sebsym::active_capabilities()` | Query optional backend features. |

## `World`

```cpp
World world("World");
```

### Graph construction

| Method family | Purpose |
| --- | --- |
| `Add(SubUnit*, name, tag)` | Add an owned subunit object. |
| `Add(type, name, tag)` | Create an analytic subunit by type string. |
| `Add(GraphID, name)` | Name or instantiate a reusable graph. |
| `Link(SubUnit*, newRef, oldRef, tag)` | Add and connect a subunit object. |
| `Link(type, newRef, oldRef, tag)` | Create and connect an analytic subunit. |
| `Link(GraphID, ref1, ref2)` | Instantiate and connect a reusable graph. |

### Symbolic scattering

| Method | Purpose |
| --- | --- |
| `FormFactor` / `FormFactor_Unnormalized` | Normalized or beta-weighted form factor. |
| `FormFactorGeneric` / `FormFactorX` | Generic or dimensionless-variable representation. |
| `FormFactorAmplitude` and variants | Amplitude relative to a reference point. |
| `PhaseFactor` and variants | Phase between two references. |
| `RadiusOfGyration2` | Squared radius of gyration. |
| `SMSD_ref2scat`, `SMSD_ref2ref`, `SMSD_scat2scat` | Symbolic mean-square distances. |

### Evaluation

`Evaluate(Expression, ParameterList)` evaluates a fully substituted expression.
Scalar- and vector-q overloads supply q during evaluation. File-output overloads
write evaluated q/value pairs.

Direct numerical traversal is available through `EvaluateFormFactor`,
`EvaluateFormFactorUnnormalized`, `EvaluateFormFactorAmplitude`,
`EvaluateFormFactorAmplitudeUnnormalized`, `EvaluatePhaseFactor`,
`EvaluateRadiusOfGyration2`, `EvaluateSMSDRef2Scat`, and `EvaluateSMSDRef2Ref`.

### Parameters and grids

| Method | Purpose |
| --- | --- |
| `getParams()` / `getParamsq()` | Return collected physical parameters. |
| `setParameter(list, name, value)` | Insert or replace a parameter. |
| `getq(value)` / `q(value)` | Construct a q parameter list. |
| `linspace` / `logspace` | Construct linear or logarithmic q grids. |

## `sebsym::Expression`

`Expression` supports arithmetic, substitution, numeric evaluation, elementary
and scattering special functions, and string export. Use `to_string`,
`to_latex`, `to_python`, and `to_cform` where supported by the active backend.

## Subunit interfaces

`SubUnit` is the analytic base. `SymbolicSubunit` represents user-supplied
symbolic models. `NumericalSubunit` accepts numeric callbacks for each
scattering and size quantity. `DebyeSphereCloud` is the provided coordinate
model.

## Exceptions

User input failures raise `SEBException` with context. Backend selection and
unsupported operations may raise standard exceptions. Catch exceptions around
model construction, derivation, and evaluation boundaries.

## Related pages

- [C++ User Guide](Cpp-User-Guide)
- [Symbolic Backends](Symbolic-Backends)
- [C++ Examples](Cpp-Examples)
