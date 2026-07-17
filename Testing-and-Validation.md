# Testing and Validation

SEB validates graph behavior, symbolic backends, analytic scattering models,
numerical subunits, PDB parsing, and Python bindings.

## Test layers

| Layer | Purpose |
| --- | --- |
| Utility and structure tests | Names, paths, graphs, links, structures, and exceptions |
| Symbolic tests | Backend availability, capabilities, substitution, functions, and parity |
| Analytic validation | Compare subunit expressions with independently sampled reference data |
| Numerical-subunit tests | Callbacks, normalization, Debye sums, sizes, and mixed graphs |
| PDB tests | Parsing options, atom parameters, references, and cloud construction |
| Python smoke tests | Bindings, SymPy conversion, evaluation, numerical models, and PDB workflow |

## Build and run C++ tests

```bash
make tests
```

The explicit equivalent is:

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON
cmake --build build-ninja-ginac
cmake -S Tests -B Tests/build-ninja -G Ninja \
  -DSEB_BUILD_DIR="$PWD/build-ninja-ginac"
cmake --build Tests/build-ninja
ctest --test-dir Tests/build-ninja --output-on-failure
```

## Run Python tests

```bash
make python
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -m unittest discover -s pyseb/tests/python
```

## Sampling validation

For analytic geometries, independently sample scatterer and reference-point
distances. Average `sinc(qr)` terms numerically and compare them with the
analytic form factor, amplitudes, and phase factors over a q grid.

Store stable reference data under `Examples/Validation/`. Validation code must
state geometry, units, sampling assumptions, and tolerance.

## q=0 and Guinier checks

Normalized form factors and amplitudes approach one at q=0. Phase factors do
the same. Small-q coefficients must agree with radius-of-gyration and
mean-square-distance expressions. GiNaC series checks can provide an additional
analytic comparison where supported.

## Backend parity

Portable, GiNaC, and SymPy conversion share a tested subset of arithmetic,
elementary functions, constants, error functions, Bessel J0/J1, and Dawson's
function. Compare finite values after identical substitution rather than
requiring identical printed expressions.

## Numerical validation

Call `ValidateNumerically(parameters, tolerance)` for custom numerical
subunits. Also compare against a direct independent implementation and test
missing callbacks, invalid references, non-finite values, and normalization.

## Acceptance tolerances

- Use exact equality for graph identities and zero-distance definitions.
- Use the tolerance already established by the relevant test or validation
  dataset for floating-point comparisons.
- Default custom numerical consistency checks to `1e-8` unless the documented
  numerical method requires a looser threshold.
- Never loosen a tolerance without recording the numerical reason.

## Related pages

- [Adding a Subunit](Adding-a-Subunit)
- [Subunit Catalogue](Subunit-Catalogue)
- [Repository Architecture](Repository-Architecture)
