# Point

`Point` is an ideal zero-size scatterer with an adjustable excess scattering
length `beta`. Its normalized form factor and attachment amplitude are one,
its self phase factor is one, and all internal mean-square distances are zero.
It counts as one scattering subunit. Its unnormalized intensity is `beta²`;
its unnormalized attachment amplitude is `beta`.

```python
world.Add("Point", "site")
parameters = {"beta_site": 2.0}
world.EvaluateFormFactorUnnormalized("site", parameters, 0.5)  # 4.0
```

The Python and C++ type strings are `Point` and `pyseb/Point`. The only
attachment reference is `point`; there are no structural parameters.

## Migration from the invisible Point

Previously, `Point` meant a non-scattering connector. That behavior is now named
[`InvisiblePoint`](Subunit-Invisible-Point). Update old scripts that use a
point only as a junction to `World.Add("InvisiblePoint", ...)` or
`World.Link("InvisiblePoint", ...)`. The `.point` reference name stays the same.

In existing world YAML files, replace `model: pyseb/Point` with
`model: pyseb/InvisiblePoint` for those connectors. World files do not record
the model version, so the old model ID cannot distinguish the old behavior
automatically. Merely changing the installed catalogue can otherwise change
the meaning of that ID. The scattering Point uses model version `1.0.0`.

Use `Point` when a site should contribute scattering, and supply its `beta`
just as for other scattering subunits. Setting beta to zero removes its
scattering contribution, but it still counts as a scattering subunit; use
`InvisiblePoint` when the junction should also be excluded from counts.

Validation covers a single point, signed scattering lengths, two-point
interference, agreement with a zero-radius cloud, and the pyPRISM chain example.
