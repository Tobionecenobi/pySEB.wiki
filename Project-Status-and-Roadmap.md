# Project Status and Roadmap

This page records pySEB's current direction and maintenance priorities. User
workflows belong in the Pages tutorials, while stable concepts, APIs, build
instructions, and development procedures belong in this wiki.

## Available now

- Python installation through `pip install pyseb` in an isolated environment.
- A portable C++14 symbolic backend requiring no GiNaC dependency.
- Optional GiNaC support for native C++ symbolic algebra.
- Native SymPy conversion in Python.
- Direct scalar and vector evaluation of composite scattering structures.
- A YAML-only analytic subunit catalogue, including safe finite ordered
  iterated integrals, plus callback-defined numerical subunits, Debye sphere
  clouds, and PDB-derived atom clouds.
- Linux, macOS, and Windows build paths.
- Executable Python tutorials and compiled C++ tutorial programs on GitHub
  Pages.

## Current direction

- Keep Python installation straightforward for users with a standard Python 3
  environment.
- Give Python and C++ equal documentation coverage.
- Keep the portable, GiNaC, and SymPy workflows aligned where their
  capabilities overlap.
- Maintain tested wheels and source-build instructions for supported desktop
  platforms.
- Keep examples, bindings, public headers, and documentation synchronized.

## Planned capabilities

- Import and export complete `World` structures so models can be saved,
  exchanged, and reconstructed.
- Expand the executable recipe and validation galleries.
- Expand the declarative expression primitives and validation gallery for new
  YAML-only subunits.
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
