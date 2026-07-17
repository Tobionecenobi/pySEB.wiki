# Scattering Quantities

SEB assembles the scattering of a composite structure from normalized subunit
form factors, form-factor amplitudes, and phase factors. This page describes
the quantities exposed through both Python and C++.

## Scattering-vector magnitude

`q` is the magnitude of the scattering vector. Structural lengths and `q` must
use reciprocal units, for example ångström and inverse ångström.

## Excess scattering length

Each visible subunit has a total excess scattering length `beta`. Names and
tags qualify it, for example `beta_core` or `beta_polymer`. Contrast changes
can therefore be represented without rebuilding the structure.

## Form factor

The normalized form factor `F(q)` describes scattering between all pairs of
scatterers inside a subunit or structure. It approaches one at `q = 0` for a
nonzero normalized object.

```python
expression = world.FormFactor("structure")
values = world.EvaluateFormFactor("structure", parameters, q_values)
```

`FormFactor_Unnormalized` and `EvaluateFormFactorUnnormalized` retain the
total excess-scattering-length scale instead of dividing by total beta squared.

## Form-factor amplitude

The amplitude `A(q)` relative to a reference point describes interference
between all scatterers and that reference:

```python
amplitude = world.FormFactorAmplitude("structure:subunit.reference")
```

Numeric evaluation is available through `EvaluateFormFactorAmplitude`, with an
unnormalized counterpart when the beta scale must be retained.

## Phase factor

The phase factor describes interference between two reference points:

```python
phase = world.PhaseFactor(reference1, reference2)
values = world.EvaluatePhaseFactor(
    reference1, reference2, parameters, q_values
)
```

SEB multiplies amplitudes and phase factors while traversing paths between
subunits in a composite graph.

## Radius of gyration

`RadiusOfGyration2` returns the symbolic squared radius of gyration. Numerical
models use `EvaluateRadiusOfGyration2`.

## Mean-square distances

Size expansions use mean-square distances between:

- a reference point and all scatterers (`SMSD_ref2scat`);
- two reference points (`SMSD_ref2ref`);
- all scatterers (`SMSD_scat2scat`).

Corresponding numerical evaluation methods use the `EvaluateSMSD...` names.

## Parameters and normalization

After deriving a symbolic expression, call `getParams()` to see required
physical parameters. `getParamsq()` also includes `q`. Numeric calls accept a
single `q` or a vector, depending on the overload.

Normalized quantities are convenient for comparing shape. Unnormalized
quantities preserve absolute beta weighting and are useful for contrast and
intensity calculations.

## Symbolic backends

The portable and GiNaC backends represent these quantities in C++. Python can
convert exported expressions into native SymPy objects for simplification,
substitution, plotting, and code generation.

## Next steps

- [Getting Started](Getting-Started)
- [Core Concepts](Core-Concepts)
- [Build Guides](Build-Guides)
