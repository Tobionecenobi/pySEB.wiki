# Build Guides

pySEB has three user-facing symbolic paths. Choose the backend and operating
system that match your workflow.

## Install the Python package

For the standard Python interface, create an isolated environment and install
the package from PyPI. On Linux or macOS:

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

Verify the installation:

```bash
python -c "import pyseb; print(type(pyseb.World()).__name__); print(pyseb.available_backends())"
```

The output includes `World` and a backend list containing `portable` and
`sympy`. Keep the environment activated while running the Python tutorials and
examples. The source-build sections below are for C++, GiNaC, editable Python
installations, and development work.

## Backend comparison

| Path | Language | Use it for | Required symbolic dependency |
| --- | --- | --- | --- |
| Portable | C++ | Expression construction, substitution, numeric evaluation, and Python-compatible export | None beyond GSL |
| GiNaC | C++ | Native C++ symbolic algebra, series operations, and GiNaC output | GiNaC and CLN |
| SymPy | Python | Simplification, manipulation, numerical arrays, plotting, and code generation | SymPy |

The portable backend is always compiled into `seb-symbolic`. Enabling GiNaC
adds `ginac` without removing `portable`. The Python `sympy` adapter uses the
portable C++ backend and converts the result into a real `sympy.Expr`; there is
no separate SymPy CMake backend.

## Choose your platform

- [Building on Linux](Building-on-Linux)
- [Building on macOS](Building-on-macOS)
- [Building on Windows](Building-on-Windows)

Each platform page contains copyable commands for portable C++, GiNaC, and
Python/SymPy builds.

## Common source checkout

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
```

Use a separate build directory for every configuration:

| Configuration | Build directory | Shortcut |
| --- | --- | --- |
| Portable C++ | `build-core` | `make core` |
| GiNaC C++ | `build-ninja-ginac` | `make ginac` |
| Python extension | `build-python` | `make python` |
| C++ tests | `Tests/build-ninja` | `make tests` |

## Backend selection

Portable C++:

```cpp
#include <Symbolic.hpp>

sebsym::initialize();
sebsym::set_backend("portable");
```

GiNaC C++ in a GiNaC-enabled build:

```cpp
#include <Symbolic.hpp>

sebsym::initialize();
sebsym::set_backend("ginac");
```

Python with SymPy conversion:

```python
import pyseb

pyseb.set_backend("sympy")
x = pyseb.symbol("x")
expression = pyseb.to_sympy(pyseb.sin(x) + x * x)
```

## Verify a source build

For C++, a successful build produces `libseb` and `libseb-symbolic` in the
selected build directory. For Python:

```bash
python -c "import pyseb; print(pyseb.available_backends())"
```

## Manual dependencies

If a Linux package manager does not provide suitable CLN and GiNaC development
packages, follow [Manual CLN and GiNaC Builds](Manual-Dependency-Builds). Build
CLN first because GiNaC depends on it.

Continue with [Getting Started](Getting-Started) or browse the
[Python](Python-Examples) and [C++](Cpp-Examples) examples.
