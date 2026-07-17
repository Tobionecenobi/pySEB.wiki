# Symbolic Backends

SEB builds expressions through `seb-symbolic`. The active backend controls the
concrete expression representation and optional symbolic capabilities.

## Capability matrix

| Capability | Portable C++ | GiNaC C++ | SymPy adapter |
| --- | --- | --- | --- |
| Included by default | Yes | No | With Python package |
| Expression construction | Yes | Yes | Yes, after conversion |
| Numeric substitution/evaluation | Yes | Yes | Yes |
| SymPy/Python export | Yes | Yes | Native |
| LaTeX and C output | Backend-dependent export | Yes | Yes |
| Series and coefficients | No | Yes | Use SymPy operations |
| Simplification | Limited | GiNaC operations | SymPy operations |
| GSL special-function evaluation | Yes | Yes | Converted SymPy functions |

## Portable

Portable is the neutral C++ expression tree and is always built. It supports
construction, substitution, numeric evaluation of supported functions, and
Python-compatible export without requiring an external computer-algebra
library.

```cpp
sebsym::initialize();
sebsym::set_backend("portable");
```

## GiNaC

GiNaC is compiled when `SEB_ENABLE_GINAC_BACKEND=ON`. It adds native C++
symbolic algebra, printers, numeric evaluation, and series-related operations.
CLN and GiNaC must be discoverable when CMake configures the build.

```cpp
sebsym::initialize();
if (!sebsym::set_backend("ginac")) {
    throw std::runtime_error("GiNaC was not compiled into this build");
}
```

## SymPy

SymPy is a Python adapter rather than a compiled C++ backend. Selecting it
activates portable internally, then `pyseb.to_sympy` returns a real
`sympy.Expr`.

```python
import pyseb
import sympy

pyseb.set_backend("sympy")
x = pyseb.symbol("x")
native = pyseb.to_sympy(pyseb.sin(x) + pyseb.exp(x))
print(sympy.simplify(native))
```

## Choosing a backend

- Choose portable for dependency-minimal C++ and portable expression export.
- Choose GiNaC for native C++ symbolic operations and series support.
- Choose SymPy for Python manipulation, NumPy evaluation, plotting, and code
  generation.

Backend selection is global for subsequently constructed expressions. Select
it before creating a `World` or expression tree.

## Common numeric subset

The tested common subset includes arithmetic, substitution, `sin`, `exp`,
`log`, `sqrt`, pi, e, error functions, Bessel J0/J1, and Dawson's function.

## Build and verification

- [Build Overview](Build-Guides)
- [Linux](Building-on-Linux)
- [macOS](Building-on-macOS)
- [Windows](Building-on-Windows)

Print `available_backends()` after initialization to verify what the current
build exposes.

## Related pages

- [Python User Guide](Python-User-Guide)
- [C++ User Guide](Cpp-User-Guide)
- [Scattering Quantities](Scattering-Quantities)
