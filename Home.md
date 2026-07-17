# Welcome to the pySEB Wiki

**pySEB** is the Python interface to the Scattering Equation Builder (SEB), a
library for constructing complex structures from reusable subunits and deriving
their small-angle scattering expressions symbolically.

## What pySEB does

- Builds composite structures from polymers, rods, spheres, cylinders, shells,
  disks, and other supported subunits.
- Links subunits through named reference points.
- Derives symbolic form factors, amplitudes, and related scattering quantities.
- Exposes results as native SymPy expressions for symbolic manipulation and
  numerical evaluation in Python.
- Retains an optional GiNaC backend for established C++ workflows.

## Quick start from source

pySEB is currently under active development. To install the latest source in an
editable Python environment:

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Confirm the installation:

```python
import pyseb

world = pyseb.World()
print("pySEB is ready:", type(world).__name__)
```

## Examples

- [Python examples](Python-Examples) — SymPy export, numerical evaluation,
  nested structures, micelles, Debye sphere clouds, and PDB-based models.
- [C++ examples](Cpp-Examples) — structure construction, expression handling,
  output formats, exception handling, and validation programs.

## Documentation

- [Build guides: portable, GiNaC, and SymPy](Build-Guides)
- [Python usage and packaging](https://github.com/Tobionecenobi/pySEB/blob/main/docs/python.md)
- [Symbolic backend architecture](https://github.com/Tobionecenobi/pySEB/blob/main/docs/symbolic-backends.md)
- [Symbolic abstraction design](https://github.com/Tobionecenobi/pySEB/blob/main/docs/design/symbolic-abstraction.md)
- [Project README](https://github.com/Tobionecenobi/pySEB#readme)

## Contributing and support

Bug reports, questions, and suggestions are welcome in the
[issue tracker](https://github.com/Tobionecenobi/pySEB/issues). Before proposing
a change, please check the existing issues and current development notes in the
[repository](https://github.com/Tobionecenobi/pySEB).
