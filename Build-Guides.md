# Build Guides

pySEB has three user-facing symbolic paths. Choose the backend and operating
system that match your workflow.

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

## Verify a build

For C++, a successful build produces `libseb` and `libseb-symbolic` in the
selected build directory. For Python:

```bash
python -c "import pyseb; print(pyseb.available_backends())"
```

Continue with [Getting Started](Getting-Started) or browse the
[Python](Python-Examples) and [C++](Cpp-Examples) examples.
