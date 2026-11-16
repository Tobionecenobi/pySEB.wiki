# Repository Architecture

pySEB separates the stable scattering model, symbolic representation, optional
backend integrations, Python bindings, examples, and tests.

## Major components

```text
seb/                    C++ graph, World API, subunits, PDB and numerical core
seb-symbolic/           Portable expression abstraction and backend registry
seb-symbolic-ginac/     Optional GiNaC implementation
pyseb/                  Python package, pybind11 bindings, and adapters
Examples/               C++ examples, Python examples in python/, and validation data
Tests/                  C++ GoogleTest/CTest suites and Python unittest suite in python/
docs/                   Website, guides, and derivations in derivations/
```

`models/` contains executable model definitions. Their mathematical derivations
and Mathematica notebooks/PDFs live in `docs/derivations/`. Sampling validation
programs live in `Tests/sampling/`, with existing curves in `Tests/data/sampling/`.

## `seb`

`World` owns graphs, subunits, structures, links, traversal, symbolic assembly,
and numerical evaluation. `SubUnit` is the analytic model base. The `Subunits`
folder contains concrete geometries, the numerical callback base, the Debye
cloud, and type-string construction.

The structure I/O layer parses PDB records, resolves atom parameters, and
builds numerical clouds.

## `seb-symbolic`

The symbolic layer defines the stable `Expression` interface, capability
queries, factory/registry behavior, special-function wrappers, and the portable
expression-tree implementation. The C++ core depends on this abstraction rather
than directly on GiNaC.

## `seb-symbolic-ginac`

This optional library implements the symbolic interface using GiNaC and CLN.
CMake adds it when `SEB_ENABLE_GINAC_BACKEND=ON`; portable remains available in
the same build.

## `pyseb`

pybind11 exposes `World`, expressions, subunits, numerical callbacks, and PDB
classes. `symbolic.py` converts portable exports to native SymPy expressions,
and `utils.py` supplies NumPy-oriented evaluation helpers.

## Build boundaries

- `seb-symbolic` links GSL for numerical special functions.
- `seb` links `seb-symbolic` and GSL.
- GiNaC sources are added only to a GiNaC-enabled `seb-symbolic` build.
- `_pyseb` links the C++ libraries when `BUILD_PYTHON=ON`.
- Tests link a GiNaC-enabled core plus GTest, GSL, GiNaC, and CLN.

## Extension points

- Add analytic geometry through a `SubUnit` implementation and registration.
- Add callback-based behavior with `NumericalSubunit`.
- Add coordinate models by deriving from the numerical interface.
- Add symbolic backends as peer implementations registered with the symbolic
  factory.

## Next steps

- [Adding a Subunit](Adding-a-Subunit)
- [Testing and Validation](Testing-and-Validation)
- [Symbolic Backends](Symbolic-Backends)
