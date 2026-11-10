# Project Status and Roadmap

This page records pySEB's current direction and maintenance priorities. User
workflows belong in the Pages tutorials, while stable concepts, APIs, build
instructions, and development procedures belong in this wiki.

The current stable release is `v0.3.0`. The capabilities below also reflect
the tested documentation and visualization improvements on `main` after that
release.

## Available now

- Python installation through `pip install pyseb` in an isolated environment.
- A portable C++14 symbolic backend requiring no GiNaC dependency.
- Optional GiNaC support for native C++ symbolic algebra.
- Native SymPy conversion in Python.
- Direct scalar and vector evaluation of composite scattering structures.
- A YAML-only analytic subunit catalogue, including safe finite ordered
  iterated integrals, plus callback-defined numerical subunits, Debye sphere
  clouds, and PDB-derived atom clouds.
- Versioned YAML import and export of complete analytic `World` structures,
  including reusable nested structures, parameter-sharing tags, graph links,
  canonical serialization, and external model registration.
- Python and C++ world file APIs plus `pyseb-world validate` and
  `pyseb-world inspect` command-line workflows.
- Deterministic OpenUSD export of complete nested structures, with YAML-defined
  curves, surfaces, random walks, fixed and distributed visualization
  references, seeded layouts, and a readability-optimized layout mode.
- One-call interactive 3D display with `pyseb.visualize`, customizable Plotly
  figures with `pyseb.structure_figure`, and a shared OpenUSD adapter in
  `pyseb.visualization`. Install viewer dependencies with `pyseb[visualization]`;
  ordinary imports and scattering calculations do not require them.
- In-frame viewer controls for nested groups and individual subunits, model
  and unfolded views, scattering-based opacity, and alternating colors along
  actual subunit connections. Controls also work in standalone HTML exports.
- Linux, macOS, and Windows build paths.
- Tested source distributions and Linux, macOS, and Windows wheels.
- Executable Python tutorials, compiled C++ tutorial programs, and interactive
  structure visualizations on GitHub Pages.

## Completed milestones

### Declarative analytic subunits

- Added schema-validated `.pyseb.yaml` analytic models with automatic bundled
  catalogue discovery and registration by canonical ID or short API name.
- Migrated the bundled analytic catalogue to YAML where a portable declarative
  definition is suitable.
- Added reusable expressions, stable `sinc` and `jinc` primitives, Bessel,
  Struve, Dawson, and related special functions.
- Added safe named finite QAG/CQUAD integrals and ordered multidimensional
  iterated integrals with portable, GiNaC, and SymPy symbolic representations.
- Added schema, numerical, regression, normalization, and bundled-model
  validation coverage.

### World persistence and interchange

- Added schema-versioned `.pyseb-world.yaml` serialization and reconstruction
  for subunits, reusable structures, graph membership, links, roots, and
  parameter-sharing tags.
- Added canonical in-memory and file round trips in Python and C++, including
  loading worlds that reference external YAML subunit models.
- Added validation and inspection commands with actionable diagnostics.
- Added tests and user documentation for schema validation, deep nesting,
  canonical output, external models, and round-trip stability.

### Structure visualization and executable documentation

- Added deterministic OpenUSD export for analytic subunits, numerical clouds,
  and complete nested structure hierarchies.
- Added YAML visualization metadata for parametric curves and surfaces,
  representative random walks, distributed-reference variants, styling, and
  visual-only envelopes.
- Added random and readability-optimized layouts that preserve linked
  junctions while producing representative three-dimensional realizations.
- Added hierarchical visibility, color, and opacity controls for complete
  structures, nested groups, and individual subunits, plus reference-point
  visibility and camera and style resets.
- Added switching between prepared model and unfolded views while preserving
  the camera and styling. The unfolded view reduces overlap for readability;
  it does not introduce excluded-volume physics or change the scattering model.
- Added optional opacity weighting by normalized absolute scattering length
  `|β|` or contrast density `|β| / V`, using supported geometric material volumes
  or explicitly supplied volumes. Subunits without the required data retain
  their manual opacity.
- Added two customizable alternating colors based on actual subunit links to
  distinguish neighboring blocks along chains and branches. Turning the option
  off restores manual colors; two colors cannot distinguish every neighbor in
  an odd connection cycle.
- Added interactive controls in standalone HTML exports, including prepared
  realization switching without a running Python kernel or server.
- Added maintained interactive galleries and end-to-end tutorials, including
  custom YAML models, mixed structures, nested structures, and the Figure 13
  star-chain hierarchy.

### Atomic clouds and Python fitting integration

- Added atomic SAXS clouds with excluded-solvent and optional hydration
  contributions, including interference with linked analytical subunits.
- Added the optional `pyseb.sasmodels` adapter and `pyseb[sasmodels]` extra.
  Runtime evaluation supports analytical structures, numerical clouds, and
  hybrids through the C++ engine; supported analytical expressions can also
  use generated kernels.
- Reused sasmodels for declared parameter distributions, resolution, and
  explicitly enabled hard-sphere decoupling. Absolute scaling and interaction
  support require the corresponding volume and amplitude information.
- Added experimental AOT SANS fitting and a synthetic hydrated-hybrid fitting
  example using SciPy. Keep model construction and particle scattering in
  pySEB, measurement operations in sasmodels, and optimization and shared
  parameter handling in fitting scripts. No SASAssembly layer or SasView GUI
  integration is required for these workflows.

## Current direction

- Keep Python installation straightforward for users with a standard Python 3
  environment.
- Give Python and C++ equal documentation coverage.
- Keep the portable, GiNaC, and SymPy workflows aligned where their
  capabilities overlap.
- Maintain tested wheels and source-build instructions for supported desktop
  platforms.
- Keep examples, bindings, public headers, and documentation synchronized.
- Keep persisted worlds and their external model definitions portable and
  diagnosable across Python and C++ workflows.
- Keep visualization deterministic, representative of structure topology, and
  explicitly separate from the orientationally averaged scattering model.

## Planned capabilities

- Explore an optional pyPRISM adapter so SEB molecular architectures can supply
  intramolecular site correlations for calculations of intermolecular
  correlations and finite-concentration scattering. An initial prototype in
  `Examples/pyprism_seb.py` uses existing SEB functionality to supply discrete
  freely jointed chain correlations and validates the solved result against
  pyPRISM's built-in chain model and the dilute limit. Run instructions are in
  `Examples/pyprism_seb.md`. A second prototype, `Examples/pyprism_diblock.py`,
  extracts AA, AB, and BB correlations from two connected Gaussian polymers
  for a continuous-chain calculation with soft repulsion. Its tests cover
  partial normalization, contrast recombination, the dilute limit, and grid
  refinement. A general adapter remains proposed work; establish any actual
  API gaps before changing the C++ core.
  Treat site definitions,
  normalization, and the conversion from continuous scattering models to
  discrete interaction sites as explicit modeling choices.
- Explore a three-dimensional density-grid numerical subunit for continuous,
  spatially varying scattering contrast. Start with constructed voxel models
  with explicitly defined density, solvent reference, and units, such as an
  irregular core with a graded corona or nonuniform hydration. Possible later
  inputs include simulation-derived material or solvent density grids and
  experimental maps such as cryo-EM volumes from EMDB. Require a justified
  conversion of experimental map values to SAXS or SANS contrast; arbitrary
  map intensities are not automatically scattering-length densities. Account
  for voxel volumes and finite voxel extent, and provide attachment-relative
  amplitudes and inter-reference phase factors for use in connected hybrids.
  Distinguish scattering from an averaged density map from scattering averaged
  over simulation frames: the former generally loses fluctuation contributions.
  Reuse the ensemble-subunit approach when the latter is required. Validate
  grid-spacing convergence, normalization, contrast matching, and attachment
  functions against analytical shapes and direct cloud calculations. This is
  a proposed representation, not yet implemented.
- Explore a rigid coordinate assembly as one numerical subunit: place
  components using explicit translations and rotations, preserve their
  relative orientations and all internal cross terms, and orientationally
  average the complete assembly. Allow named attachment points so the rigid
  assembly can participate in larger SEB structures under the usual
  connection assumptions. Begin with transformed point or atomic clouds;
  surface meshes are a possible additional input, not a prerequisite. For
  mesh-derived scatterers, use area-weighted surface quadrature for an
  infinitesimally thin scattering surface. A filled solid instead requires
  volume-weighted interior sampling or a validated boundary-integral
  formulation; surface points alone do not represent its uniform interior.
  Finite-thickness shells likewise need their thickness and contrast accounted
  for explicitly. Investigate reuse of numerical callbacks and cloud
  machinery before adding a separate public API. Validate rigid-transform
  invariance, interference between components, attachment functions, and
  sampling convergence against simple analytical shapes and direct cloud
  calculations. This is a proposed capability, not yet implemented.
- Explore an ensemble numerical subunit in the C++ scattering core, exposed
  through Python, for alternative conformations with normalized, non-negative
  probabilities. Average each conformation's intensity, amplitudes relative
  to attachment points, and phase factors between attachment points
  independently. In particular, the averaged intensity is not generally the
  square of an averaged amplitude. Do not merge mutually exclusive
  conformations into one coordinate cloud: that introduces interference
  between conformations that never coexist. Preserve hydration and internal
  cross terms within each conformation before averaging. Support connecting
  the ensemble to analytical or numerical subunits under SEB's existing
  assumptions of independent conformational statistics and valid attachment
  references. When motion is correlated across a connection, average the
  complete coupled structure or represent the coupled parts together as one
  numerical subunit rather than averaging them independently. Validate a
  one-conformation limit and small weighted ensembles against explicit
  complete-structure averages, including connected-model interference and
  attachment phase factors. Keep conformational averaging in pySEB distinct
  from population distributions, resolution, and fitting supplied by
  sasmodels and user scripts. This is a proposed capability, not yet
  implemented.
- Investigate pair-distance histograms as an internal acceleration method for
  numerical clouds and conformational ensembles, rather than requiring users
  to construct a separate histogram subunit. Bin distances once and reuse
  their weighted counts during repeated q-vector evaluations; averaging
  per-conformation histograms can also reduce storage for simulation-derived
  ensembles. Start with identical point scatterers or fixed, q-independent
  scattering weights. Preserve self-scattering and pair-count normalization;
  validate bin-width convergence against direct Debye sums over the intended
  q range, and benchmark construction cost, memory, and repeated evaluation
  before selecting an automatic acceleration path. A single geometric
  histogram is insufficient for heterogeneous atomic form factors, excluded
  solvent, and hydration: investigate separate component-pair histograms
  only where their q-dependent weights can be factored correctly. Retain or
  separately calculate attachment-relative amplitudes and inter-reference
  phase factors for connected hybrids; an internal pair histogram alone
  cannot supply their interference terms. Invalidate affected caches when
  geometry or scattering assignments change, and retain direct evaluation
  as a reference and fallback. This is a proposed optimization, not an
  implemented capability.
- Expand the executable recipe, structure visualization, and numerical
  validation galleries with additional scientifically useful examples and
  reference datasets.
- Add declarative expression primitives and bundled YAML-only subunits when
  they can be implemented portably and supported by analytic or numerical
  validation.
- Extend the YAML visualization schema with shape-independent material
  semantics for infinitely thin surfaces, filled solids, and finite-thickness
  shells. Add named preview variants and material-aware cutaways so the same
  mechanism can expose interiors and wall thicknesses for spheres, cylinders,
  cones, ellipsoids, tubes, and future closed shapes. Have the OpenUSD exporter
  clip supported geometry against preview planes and generate the exposed cut
  faces or caps. Allow explicit YAML preview geometry when a complex shape
  cannot be clipped and capped robustly, while keeping visualization-only
  choices separate from scattering calculations and reference sampling.
- Add optional evaluation-time integration overrides in the C++ and Python
  APIs while retaining read-only model metadata and definition settings as
  defaults. Allow callers to select QAG/CQUAD and adjust absolute and relative
  tolerances, workspace size, and QAG rule, with per-integral overrides where
  needed. Define precedence between definition defaults, per-integral settings,
  and evaluation overrides; apply overrides only to the requested evaluation
  without mutating the loaded definition. Invalidate or distinguish affected
  cached results when effective settings change, validate unsupported options,
  and make effective settings inspectable for reproducibility. Add tests for
  override scope and cache correctness, plus a worked tutorial comparing
  methods, tolerance refinement, convergence, and fitting cost without editing
  or reloading model files.
- Evaluate an optional multidimensional cubature backend for suitable
  fixed-domain integrals. Use the Spheroid's 2D surface-amplitude and 3D
  surface-to-surface integrals as initial benchmarks, then consider future
  non-axisymmetric ellipsoids, curved or toroidal shells, and heterogeneous or
  rough surfaces where coupled multidimensional domains may make nested scalar
  quadrature costly. Include dependency and build integration, clear bounds
  semantics, backend selection, and benchmark coverage.
- Continue clarifying boundaries between the C++ scattering core, symbolic
  backends, Python bindings, and optional components.

## Maintenance priorities

### Testing and release quality

- Keep C++ tests, Python smoke tests, backend parity checks, and documentation
  examples in release workflows.
- Maintain validation against reference datasets and Guinier limits.
- Keep packaging and documentation deployments reproducible.

### Build system

- Treat CMake as the canonical build system.
- Keep convenience commands thin and aligned with the underlying CMake
  configurations.
- Document portable, GiNaC, and Python build directories separately to avoid
  cache conflicts.

### Architecture

- Keep `seb` focused on scattering structures and evaluation.
- Keep symbolic implementations behind `seb-symbolic` interfaces.
- Keep `pyseb` as the Python binding and package layer over the public C++ API.
- Reduce compatibility code as legacy paths are migrated to the public
  backend interfaces.

### Documentation

- Use GitHub Pages for executable, task-oriented learning material.
- Use the wiki for build guides, concepts, APIs, subunit references, theory,
  validation, and project procedures.
- Keep the repository README short and direct readers to the appropriate
  maintained documentation.

## Contributing

Useful contribution paths include:

- adding or validating a subunit;
- improving Python or C++ examples;
- testing a platform build;
- comparing symbolic backend behavior;
- improving documentation and troubleshooting entries;
- reporting reproducible API or numerical issues.

Before contributing implementation changes, read:

- [Contributing](Contributing)
- [Repository Architecture](Repository-Architecture)
- [Adding a Subunit](Adding-a-Subunit)
- [Testing and Validation](Testing-and-Validation)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## Project links

- [Executable documentation](https://tobionecenobi.github.io/pySEB/)
- [Source repository](https://github.com/Tobionecenobi/pySEB)
- [Issue tracker](https://github.com/Tobionecenobi/pySEB/issues)
- [Publications and Citation](Publications-and-Citation)
