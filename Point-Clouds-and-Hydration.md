# Point Clouds and Hydration

A point cloud represents a subunit by scatterers at stored coordinates. Each
scatterer also needs a scattering weight. Coordinates alone do not determine
the scattering curve.

## What the points mean

Points can represent atoms, coarse beads, or samples of a continuous density.
They need not represent individual particles. A reference point is different:
it marks an attachment or an origin for an amplitude and adds no scattering
of its own.

The orientation-averaged intensity uses distances between scatterers. For
real scattering weights, its Debye sum is

$$I(q)=\sum_i\sum_j b_i(q)b_j(q)\,\operatorname{sinc}(q r_{ij}),$$

where `sinc(x) = sin(x)/x` and `sinc(0) = 1`. The diagonal terms are included.
An amplitude uses scatterer-to-reference distances; a phase factor uses
reference-to-reference distances. See [Scattering Quantities](Scattering-Quantities).

The normalized form factor divides this intensity by the squared total
forward scattering weight when that total is nonzero. Use unnormalized
quantities when retaining the absolute scattering scale or handling contrast
cancellation.

## Choose a cloud model

- [DebyeSphereCloud](Subunit-Debye-Sphere-Cloud) assigns each scatterer a
  position, radius, and fixed excess scattering length `beta`. Its weight
  includes the finite-sphere amplitude; radius zero gives a point scatterer.
- `AtomicSAXSCloud` uses q-dependent atomic X-ray scattering factors and
  optional displaced-solvent and hydration contributions. Its solvent model
  is specific to SAXS; it is not automatically a neutron contrast model.

Both describe stored geometries. Orientation averaging does not make a cloud
flex internally. For an ensemble, calculate each conformation's scattering
and average the resulting curves with the intended probabilities. Combining
all conformations into one cloud would introduce pairs between conformations
that never coexist.

## Solvent and hydration

For an atomic model in solution, distinguish three contributions:

1. **Atoms:** the atomic scattering, including any implicit-hydrogen convention.
2. **Displaced solvent:** subtract the bulk solvent that would otherwise
   occupy the molecule's excluded volume.
3. **Hydration contrast:** optionally add the difference between water near
   the surface and bulk water.

These contributions interfere. Calculate them together at the amplitude
level before forming the intensity. Adding their separate intensities misses
the cross terms. A constant background cannot replace hydration scattering.

Hydration contrast is an excess density relative to bulk solvent, not the
full density of water. Its sign and magnitude are model parameters.

## Hydration choices in AtomicSAXSCloud

In Python, `AtomicSAXSOptions.include_hydration` defaults to `False`
(`includeHydration` in C++). Enabling hydration
also requires a meaningful contrast and the geometry appropriate to the
selected model.

- `AtomicSAXSHydrationModel.AtomCentered` places hydration contributions at
  atom positions using solvent accessibility and an exposed-group volume.
- `AtomicSAXSHydrationModel.SpatialShell` uses additional sampling points in
  a shell around the molecule. Construct the shell with the cloud builder;
  selecting this model without shell points is rejected.

Spatial shell points are quadrature samples of a density model, not explicit
water molecules. Shell construction, grid spacing, water form factor, and
weighting convention affect the result. Check grid convergence. In particular,
the Pepsi 3 convention uses effective weights with a bulk-density prefactor;
do not interpret those weights as literal water voxel volumes or transfer
contrast parameters between conventions without checking their definitions.

Changing contrast can reuse the stored shell geometry. Changing the shell
geometry or grid requires rebuilding the cloud.

## Connections do not update hydration

Cloud geometry and hydration are calculated for the cloud being built.
Connecting it to another subunit does not remove buried surface contributions,
exclude the other subunit's volume, or merge overlapping hydration shells.
Subunits retain the usual noninteracting, ghost-like behavior.

If hydration must depend on a particular assembly, build a cloud for that
assembly and calculate its solvent geometry together. For several assembly
conformations, rebuild as needed and average their scattering. This does not
add solvent-mediated interactions or a water simulation.

## Worked examples

- [Scattering from a point cloud](https://tobionecenobi.github.io/pySEB/tutorials/scattering-quantities.html): direct sums and reference distances.
- [PDB Structures](PDB-Structures): parse coordinates and assign cloud weights.
- [Test Atomic Scattering and Hydration](https://tobionecenobi.github.io/pySEB/tutorials/titin-hydration.html): explicit atomic, displaced-solvent, and spatial-hydration controls, including parameter conventions and fit limitations.
