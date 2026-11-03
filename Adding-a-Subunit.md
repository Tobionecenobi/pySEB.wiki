# Adding a Subunit

An analytic model is contributed to pySEB by adding one `.pyseb.yaml` file.
Immediate `models/*.pyseb.yaml` files are automatically embedded, installed,
validated, and registered; no model-specific C++ header or Python class is
required.

Start from `models/GaussianPolymer.pyseb.yaml` or the complete
[File-Defined Subunits](File-Defined-Subunits) reference. A model file defines
its parameters, dimensionless variables, fixed and distributed references,
scattering expressions, size expressions, literature metadata, and optional
reference validation cases.

## Standalone file-defined model

Use this workflow for a model maintained outside the pySEB repository or one
that does not need a dedicated class such as `pyseb.MyModel`.

1. Choose a namespaced model ID such as `my-lab/BranchedPolymer`, a short
   `api_name` such as `BranchedPolymer`, and a model version. The API name must
   start with a letter and contain only letters and digits.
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
world.Add("BranchedPolymer", "secondpolymer")
```

This workflow does not require a C++ header, enum, factory branch, or Python
binding. The model is loaded directly from its file or registered directory.

## Bundled catalogue model

To ship a model in the built-in catalogue:

1. Add `models/MyModel.pyseb.yaml`, including a unique canonical `id`, a unique
   `api_name`, metadata, and independent validation cases.
2. Run `pyseb-subunit validate models/MyModel.pyseb.yaml`.
3. Run the C++ and Python test suites. Their catalogue completeness tests
   enumerate the model directory, validate every definition, and construct
   every model through both names.

That YAML file is the entire model contribution. The sorted, non-recursive
CMake discovery rule automatically embeds it in the library and installs it in
the Python package and C++ data directory. The source manifest already includes
all model YAML files recursively. Do not add a model header, enum, factory
branch, binding, Python wrapper, manifest entry, or CMake filename entry.

Python model discovery is deliberately registry-based:

```python
for model in world.list_subunit_models():
    print(model.id, model.api_name, model.model_version)
```

`Point` and `GaussianPolymer` are YAML catalogue models. Their former direct
constructors (`pyseb.Point()`, `pyseb.GaussianPolymer()`, `new Point()`, and
`new GaussianPolymer()`) were removed. `GaussianLoop`, `ThinCircle`, `ThinRod`,
`ThinSphericalShell`, `SolidSphere`, `SolidSphericalShell`, `ThinDisk`, and
`SolidCylinder` were migrated the same way; their direct constructors were
removed too. Migrate direct
construction to `World.Add("InvisiblePoint", ...)` for an old invisible junction,
or `World.Add("Point", ...)` for a scattering site, and
`World.Add("GaussianPolymer", ...)`,
or the corresponding canonical IDs. Existing executable, callback, integrated,
and coordinate-cloud model classes remain available.

## Acceptance checklist

- The schema and safe expression parser accept the file.
- Every declared reference has amplitude and size expressions.
- Every required phase and reference-distance pair is defined exactly once.
- Normalization at q=0 and Guinier sizes are correct.
- Reference cases cover q=0, small q, and representative q values.
- The model evaluates through both portable and GiNaC backends.
- Citations and parameter/reference descriptions are included.

## When declarative expressions are not enough

Finite iterated integrals can be declared directly in YAML. Use the
named `integrals` blocks documented in [File-Defined Subunits](File-Defined-Subunits),
and prefer `sinc` and `jinc` for removable endpoint singularities. Keep the
legacy scalar fields for one dimension; use the ordered `variables` sequence
for two or more dimensions. `ThinDisk`, `SolidCylinder`, and `Spheroid` are
catalogue examples.

YAML integrals use recursive scalar QAG/CQUAD, not general cubature. Use a
trusted C++ or Python callback for improper, data-driven, specialized, or true
cubature integration, or when a required primitive is not portable.
`NumericalSubunit`, `IntegratedSubunit`, and `DebyeSphereCloud` remain
available for those cases.

## Related pages

- [File-Defined Subunits](File-Defined-Subunits)
- [Subunit Catalogue](Subunit-Catalogue)
- [Testing and Validation](Testing-and-Validation)
- [Numerical Subunits](Numerical-Subunits)
