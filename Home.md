# pySEB Documentation

**pySEB** is the Python interface to the Scattering Equation Builder (SEB), a
C++ library for constructing composite structures from reusable subunits and
deriving their small-angle-scattering expressions.

The library supports a portable C++ symbolic backend, optional GiNaC support,
and conversion to native SymPy expressions in Python.

## Start here

| I want to... | Go to |
| --- | --- |
| Build my first two-subunit model | [Getting Started](Getting-Started) |
| Follow task-based model tutorials | [Tutorial Overview](Tutorials) |
| Understand worlds, graphs, subunits, and parameters | [Core Concepts](Core-Concepts) |
| Save, share, or inspect a complete world | [World Import and Export](World-Import-and-Export) |
| Learn names, tags, paths, and reference-point syntax | [Naming and Linking](Naming-and-Linking) |
| Understand form factors, amplitudes, and phase factors | [Scattering Quantities](Scattering-Quantities) |
| Install or build pySEB | [Build Guides](Build-Guides) |
| Find working Python programs | [Python Examples](Python-Examples) |
| Find working C++ programs | [C++ Examples](Cpp-Examples) |
| Contribute code or documentation | [Contributing](Contributing) |
| Add or validate a subunit | [Adding a Subunit](Adding-a-Subunit) |
| Cite SEB or read the theory | [Publications and Citation](Publications-and-Citation) |
| Review current development priorities | [Project Status and Roadmap](Project-Status-and-Roadmap) |
| Diagnose a problem | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |

## Install with pip

Create and activate a Python environment on Linux or macOS:

```bash
python3 -m venv .venv-pyseb
source .venv-pyseb/bin/activate
python -m pip install --upgrade pip
python -m pip install pyseb
```

On Windows PowerShell:

```powershell
py -3 -m venv .venv-pyseb
.venv-pyseb\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pyseb
```

Confirm the installation from the activated environment:

```python
import pyseb

world = pyseb.World()
print("pySEB is ready:", type(world).__name__)
print("Available backends:", pyseb.available_backends())
```

Expected output includes `World` and the `portable` and `sympy` backends.
For C++, GiNaC, editable Python installations, and development builds, use the
[Build Guides](Build-Guides).

## What pySEB can model

- Polymers, rods, circles, disks, spheres, cylinders, and spherical shells.
- Structures assembled by connecting named or distributed reference points.
- Reusable and nested substructures such as stars, micelles, and dendrimers.
- Symbolic form factors, amplitudes, phase factors, and size quantities.
- Numerical Debye sphere clouds and PDB-derived atom clouds.

## Build and examples

- [Build overview](Build-Guides)
- [Linux build guide](Building-on-Linux)
- [macOS build guide](Building-on-macOS)
- [Windows build guide](Building-on-Windows)
- [Task-based tutorials](Tutorials)
- [Python examples](Python-Examples)
- [C++ examples](Cpp-Examples)

## Project and support

- [Source repository](https://github.com/Tobionecenobi/pySEB)
- [Issue tracker](https://github.com/Tobionecenobi/pySEB/issues)
- [Python documentation in the repository](https://github.com/Tobionecenobi/pySEB/blob/main/docs/python.md)
- [Symbolic backend design](https://github.com/Tobionecenobi/pySEB/blob/main/docs/symbolic-backends.md)
- [Repository architecture](Repository-Architecture)
- [Project status and roadmap](Project-Status-and-Roadmap)
- [Theory overview](Theory-Overview)

pySEB is under active development. Bug reports, questions, documentation
improvements, and validated new subunits are welcome.
