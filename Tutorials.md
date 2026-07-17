# Tutorials

These tutorials turn the API reference into complete modelling workflows. Each
one starts with a physical model, constructs it in Python and C++, evaluates a
scattering quantity, and explains how the names and links map to the structure.

## Prerequisites

- Complete the [build guide for your platform](Build-Guides).
- Read [Core Concepts](Core-Concepts) if `World`, `GraphID`, structures, and
  reference points are new to you.
- Use C++14 for the C++ versions and Python 3.9–3.12 for the Python versions.

## Recommended learning path

| Tutorial | What you will learn | Level |
| --- | --- | --- |
| [Diblock copolymer](Tutorial-Diblock-Copolymer) | Add, link, name, evaluate, and plot a two-subunit model | Beginner |
| [Sphere–polymer micelle](Tutorial-Micelle) | Distributed surface references and shared tags | Intermediate |
| [Reusable nested structures](Tutorial-Nested-Structures) | Build a model once, instantiate it, and address nested paths | Intermediate |
| [Parameter sweeps](Tutorial-Parameter-Sweeps) | Compare parameter sets over a logarithmic q grid | Intermediate |
| [PDB cloud with an attached polymer](Tutorial-PDB-Polymer) | Parse coordinates and combine numerical and analytic scattering | Advanced |

## How to run the Python code

Activate the environment in which pySEB is installed, save a tutorial block as
`tutorial.py`, and run:

```bash
python tutorial.py
```

The plotting tutorial also uses Matplotlib, which is part of the standard
Python installation described in the build guides.

## How to build the C++ code

Save a C++ block as `tutorial.cpp` and link it to an installed pySEB build:

```cmake
cmake_minimum_required(VERSION 3.18)
project(pyseb_tutorial LANGUAGES CXX)

find_package(SEBSymbolic CONFIG REQUIRED)
add_executable(tutorial tutorial.cpp)
target_compile_features(tutorial PRIVATE cxx_std_14)
target_link_libraries(tutorial PRIVATE SEB::seb SEB::symbolic)
```

Then configure and run the small consumer project:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/pyseb/install
cmake --build build
./build/tutorial
```

## Reading the results

Normalized form factors approach one as `q` approaches zero. Parameter names
are generated from a physical symbol and the subunit name or tag, such as
`Rg_blockA` or `beta_arm`. Distances and q must use reciprocal units.

## Related pages

- [Python User Guide](Python-User-Guide)
- [C++ User Guide](Cpp-User-Guide)
- [Scattering Quantities](Scattering-Quantities)
- [Subunit Catalogue](Subunit-Catalogue)
- [Examples](Python-Examples)
