# Adding a Subunit

There are two ways to add an analytic model. A standalone file-defined model
needs only one `.pyseb.yaml` file. A model contributed to pySEB's bundled
catalogue needs some additional integration work if it should provide the same
C++ and Python convenience classes as Point and GaussianPolymer.

Start from `models/GaussianPolymer.pyseb.yaml` or the complete
[File-Defined Subunits](File-Defined-Subunits) reference. A model file defines
its parameters, dimensionless variables, fixed and distributed references,
scattering expressions, size expressions, literature metadata, and optional
reference validation cases.

## Standalone file-defined model

Use this workflow for a model maintained outside the pySEB repository or one
that does not need a dedicated class such as `pyseb.MyModel`.

1. Choose a namespaced model ID such as `my-lab/BranchedPolymer` and a model
   version.
2. List structural parameters and every public reference name.
3. Supply the normalized form factor, an amplitude for every reference, and
   every required unordered phase pair.
4. Supply radius-of-gyration squared, every reference-to-scatterer size, and
   every required reference-pair size.
5. Add numerical reference cases derived independently from the formulas.
6. Validate and load the file:

```bash
pyseb-subunit validate BranchedPolymer.pyseb.yaml
```

```python
world = pyseb.World()
world.add_subunit_file("BranchedPolymer.pyseb.yaml", "polymer")
```

Directory registration is explicit and non-recursive:

```python
world.register_subunit_directory("lab-models")
world.Add("my-lab/BranchedPolymer", "polymer")
```

This workflow does not require a C++ header, enum, factory branch, or Python
binding. The model is loaded directly from its file or registered directory.

## Bundled catalogue model

Putting a YAML file in `models/` is not, by itself, sufficient in the current
implementation. To ship a model with pySEB and give it dedicated convenience
classes—for example `GaussianPolymer` in C++ and `pyseb.GaussianPolymer()` in
Python—complete these steps:

1. Add `models/MyModel.pyseb.yaml`, including metadata and independent
   validation cases.
2. Add a thin compatibility wrapper in `seb/Subunits/MyModel.hpp`. The wrapper
   should derive from `FileDefinedSubunit` and load the embedded definition;
   scattering formulas must remain in YAML rather than being duplicated in
   the header.
3. Add the model type to `seb/Subunits/Constants.hpp`, include the wrapper from
   `seb/Subunits/Subunits.hpp`, and add its legacy short name to
   `seb/Subunits/CreateSubunit.hpp`.
4. Add the YAML file to the embedded-model generation and installation rules
   in `CMakeLists.txt` and expose it from
   `seb/SubunitIO/BundledModels.cpp.in`.
5. Add the C++ convenience class to `pyseb/bindings/bindings.cpp`, then export
   its Python wrapper through `pyseb/subunits.py` and `pyseb/__init__.py` so
   editors can discover `pyseb.MyModel`.
6. Add C++ and Python equivalence tests covering the canonical model ID, legacy
   short name, direct file loading, q=0, small positive q, representative q
   values, and Guinier sizes.
7. Check that the source distribution, wheel, installed C++ data directory,
   and generated embedded catalogue all contain the YAML definition.

The model-specific `.hpp` file is therefore required for the current
convenience-class workflow. It is not required for direct file loading or
per-World registration. The compatibility wrapper should contain no analytic
model equations; the YAML file remains the canonical source.

## Acceptance checklist

- The schema and safe expression parser accept the file.
- Every declared reference has amplitude and size expressions.
- Every required phase and reference-distance pair is defined exactly once.
- Normalization at q=0 and Guinier sizes are correct.
- Reference cases cover q=0, small q, and representative q values.
- The model evaluates through both portable and GiNaC backends.
- Citations and parameter/reference descriptions are included.

## When declarative expressions are not enough

Use a C++ class for numerical integration, specialized optimized behavior, or
a new primitive unavailable in the portable expression backend. Use
`NumericalSubunit`, `IntegratedSubunit`, or `DebyeSphereCloud` for callbacks
and coordinate data. These are explicit trusted-code APIs and are not loaded
from declarative model files.

Models that require numerical integration, specialized optimized behavior, or
new primitives unavailable in the portable expression backend need a real
`SubUnit` implementation rather than the thin file-defined compatibility
wrapper described above. Such implementations also require an enum, master
include, factory branch, Python binding when needed, tests, validation data,
and documentation.

## Related pages

- [File-Defined Subunits](File-Defined-Subunits)
- [Subunit Catalogue](Subunit-Catalogue)
- [Testing and Validation](Testing-and-Validation)
- [Numerical Subunits](Numerical-Subunits)
