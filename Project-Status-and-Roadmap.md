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
- Added maintained interactive galleries and end-to-end tutorials, including
  custom YAML models, mixed structures, nested structures, and the Figure 13
  star-chain hierarchy.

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

- Explore a `SASAssembly` workflow layer inside the existing Python package
  (proposed API: `from pyseb.sas import SASAssembly`). Compose a pySEB particle
  model with size distributions, optional interparticle structure factors,
  instrumental resolution, scale, background, and fitting. Preserve both mean
  amplitude and mean squared amplitude for polydisperse interaction models;
  apply resolution to the complete predicted scattering. Keep these optional
  operations separate from subunit definitions and the C++ scattering core.
  Let the workflow configure or fit hydration and solvent parameters, while
  the pySEB particle model evaluates atomic scattering, excluded solvent, and
  hydration contributions at the amplitude level. Include these contributions
  before calculating interference with linked analytical subunits, preserving
  cross terms in hybrid models. Support hydrated and unhydrated comparisons;
  do not add hydration as a correction to the final intensity.
  Use the real-SANS AOT tutorial to validate reusable components and their
  zero-dispersity, no-interaction, and zero-resolution limits before promoting
  its tutorial-specific implementation into a public API. This is a future
  idea, not an implemented capability or a prerequisite for the tutorial.
  The intended responsibilities are:
  - **pySEB:** construct connected particle structures, evaluate their
    scattering expressions and solvent-dependent amplitudes, and export
    representative OpenUSD scenes.
  - **SASAssembly:** manage experimental q, intensity, uncertainties, units,
    fit ranges, and measured resolution; associate contrast conditions with
    a shared structure; define shared and dataset-specific parameters,
    constraints, scales, and backgrounds; compose population averaging,
    interactions, and resolution; and run fitting with curve, residual,
    bound, and convergence diagnostics. Save reproducible analysis
    configurations containing model and data references, assumptions,
    parameter values, and fitting settings. Add parameter uncertainty and
    correlation analysis after the basic workflow is reliable.
  Keep this a separation of responsibilities within one installable package,
  not a requirement for two libraries. It lets the same particle model serve
  multiple experiments without embedding measurement assumptions in subunits,
  keeps fitting dependencies optional, and allows each numerical stage to be
  validated independently. Start with the AOT tutorial's datasets, contrast
  conditions, shared parameters, size averaging, optional interactions and
  resolution, and fit diagnostics before expanding the workflow.
  Before implementing overlapping infrastructure, evaluate integration with
  existing tools: SasView's sasmodels/Bumps stack already provides model/data
  experiments, fitting, polydispersity, structure factors, and resolution
  handling; SASfit also supports analytical models and simultaneous fitting.
  Assess whether pySEB can expose its connected analytical and atomic models
  through an adapter, with SASAssembly providing a thin workflow interface.
  Check amplitude-moment access, hybrid-model cross terms, normalization,
  parameter sharing, optional dependencies, and licensing before choosing
  reuse or new implementations. This is an integration investigation, not a
  claim that those tools already accept pySEB models. References:
  [SasView's Bumps interface](https://www.sasview.org/docs/dev/sasmodels-api/bumps_model.html)
  and the [SASfit paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC4603274/).
- Move the reusable tutorial `show_structure` and OpenUSD-to-Plotly adapter
  into an optional `pyseb.visualization` module. Provide a `structure_figure`
  API accepting a world, structure name, parameters, and export options, and
  returning a Plotly figure for customization and display. Keep `plotly` and
  `usd-core` behind a `pyseb[visualization]` installation extra with lazy
  imports and actionable missing-dependency errors, so ordinary imports and
  scattering calculations do not require them. Keep sample-specific colors,
  structure names, and layout choices in tutorials; migrate existing display
  helpers to the shared API and test both installed and absent optional
  dependencies.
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
