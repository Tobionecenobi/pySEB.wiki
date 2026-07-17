# Adding a Subunit

A new analytic subunit must define its geometry, symbols, scattering
expressions, reference points, size quantities, registration, bindings, and
validation evidence.

## 1. Choose a model and template

Start from the closest implementation in `seb/Subunits/`. Write down the
physical parameters, specific references, distributed reference types,
normalization, and literature source before coding.

## 2. Implement the class

Create a header deriving from `SubUnit`. In the constructor, assign the subunit
type and public name. In `Init`, call the base initializer before defining
references and symbols.

## 3. Define parameters and variables

Create global `q`, tagged structural symbols, and any dimensionless variables
through `SymbolInterface`. Register structural parameters and mappings such as
`x = q R` or `x = (q Rg)^2`.

## 4. Register reference points

Use `setReferencePointName` for fixed geometric points and
`setDistReferencePointType` for distributed selections. Reference strings are
public API and must remain stable after release.

## 5. Implement scattering quantities

Supply:

- normalized form factor;
- amplitude for every reference type;
- phase factor for every required reference pair;
- squared radius of gyration;
- reference-to-scatterer mean-square distances;
- reference-to-reference mean-square distances.

Expressions must have finite analytic q→0 limits consistent with their
normalization.

## 6. Register construction

- Add the enum value to the subunit constants.
- Include the header from `Subunits.hpp`.
- Add the public type-string branch to `CreateSubunit.hpp`.
- Use the same spelling for enum, class, type string, bindings, and wiki page.

## 7. Expose Python when appropriate

Add the class to the pybind11 subunit registrations. Plain analytic models need
a constructor; custom numerical models should expose their user-facing
configuration methods and lifetime policy.

## 8. Add validation

Provide independently sampled or derived reference values in `Examples/Validation`
and a validation program or GoogleTest. Cover form factor, every amplitude,
every nontrivial phase pair, radius of gyration, and mean-square distances.

Test q=0, small q, representative intermediate q, and large q where applicable.
Compare portable and GiNaC evaluation for their common function subset.

## 9. Build all configurations

```bash
make core
make ginac
make tests
make python
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -m unittest discover -s pyseb/tests/python
```

## 10. Document the model

Add a row to [Subunit Catalogue](Subunit-Catalogue) and an individual page using
the existing ten-section template. Link validation data, literature, Python,
and C++ examples.

## Acceptance checklist

- Type-string construction succeeds in C++ and Python.
- All declared references can be queried and linked.
- q=0 normalization and size expansions are correct.
- Sampled validation stays within a documented tolerance.
- Portable, GiNaC, and Python tests pass.
- The catalogue, API references, and examples link to the new model.

## Related pages

- [Repository Architecture](Repository-Architecture)
- [Testing and Validation](Testing-and-Validation)
- [Numerical Subunits](Numerical-Subunits)
