# Numerical Subunits

`NumericalSubunit` lets a coordinate model, simulation, multidimensional or
specialized integral, or external solver participate in the same `World`
graph as analytic subunits. Safe finite one-dimensional analytic integrals can
instead be written directly in `.pyseb.yaml`; see
[File-Defined Subunits](File-Defined-Subunits).

## Prerequisites

Build the Python extension or C++ library and understand the quantities in
[Scattering Quantities](Scattering-Quantities).

## Normalization modes

```python
normalized = pyseb.NumericalSubunit(
    pyseb.NormalizationMode.Normalized
)
unnormalized = pyseb.NumericalSubunit(
    pyseb.NormalizationMode.Unnormalized
)
```

In normalized mode, callbacks return quantities normalized to one at `q=0`.
In unnormalized mode, callbacks retain beta factors. Declare the convention
once and use it consistently for all callbacks.

## References

```python
model.addReferencePoint("origin")
model.addDistributedReferencePointType("surface")
```

Every registered reference needs the amplitude, phase, and size information
required by the quantities that will be evaluated.

## Total beta

Use a constant:

```python
model.setTotalBeta(2.5)
```

or a provider receiving the parameter dictionary:

```python
model.setTotalBetaProvider(lambda parameters: parameters["beta_model"])
```

## Scattering callbacks

q-dependent callbacks receive `(q, parameters)`:

```python
model.setFormFactorFunction(lambda q, p: 1.0)
model.setFormFactorAmplitudeFunction(
    "origin", lambda q, p: 1.0
)
model.setPhaseFactorFunction(
    "origin", "surface", lambda q, p: 1.0
)
```

Register phase factors for distinct reference pairs. An identical specific
reference has phase one by definition.

## Size providers

```python
model.setRadiusOfGyration2(25.0)
model.setSigmaMSDRef2Scat("origin", 25.0)
model.setSigmaMSDRef2Ref("origin", "surface", 10.0)
```

Each constant also has a provider form accepting the parameter dictionary.

## Validation

```python
model.ValidateNumerically(parameters={}, tolerance=1e-8)
```

Validation checks finite values, q=0 normalization, and consistency between
registered scattering and size information. Run it before inserting a custom
model into a composite structure.

## Add to a world

```python
world = pyseb.World()
world.Add(model, "numeric_model")
values = world.EvaluateFormFactor(
    "numeric_model", parameters, q_values
)
```

The object must remain alive for the lifetime of the world in Python. C++
callers pass ownership according to the normal `World.Add(SubUnit*)` workflow.

## Provided implementation

`DebyeSphereCloud` supplies all required callbacks from finite-sphere
coordinates. It is the recommended example for implementing a complete
numerical model.

## Expected result

A valid numerical subunit returns finite values, has consistent q=0 limits,
and can be linked to analytic subunits through its named references.

## Next steps

- [Debye Sphere Cloud](Subunit-Debye-Sphere-Cloud)
- [PDB Structures](PDB-Structures)
- [Python Examples](Python-Examples)
- [Python API Reference](Python-API-Reference)
