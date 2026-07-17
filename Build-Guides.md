# Build Guides

pySEB supports two C++ symbolic backends and a Python-facing SymPy adapter.
Choose the path that matches how you plan to use the project:

| Path | Language | Best for | Extra symbolic dependency |
| --- | --- | --- | --- |
| Portable | C++ | Lightweight, dependency-minimal C++ builds | None beyond GSL |
| GiNaC | C++ | Native C++ algebra, series expansion, and GiNaC output | GiNaC and CLN |
| SymPy | Python | Python workflows, simplification, plotting, and numerical evaluation | SymPy |

The portable backend is always part of `seb-symbolic`. A GiNaC-enabled build
contains both `portable` and `ginac`. The Python `sympy` adapter selects the
portable C++ backend and converts its expressions into real `sympy.Expr`
objects; there is no separate `sympy` CMake backend.

## Platform support

Linux is the primary development platform for the C++ core and the GiNaC test
suite. Packaging CI also builds Python wheels for Linux x86_64, Windows AMD64,
macOS Intel, and macOS Apple Silicon, but native C++ use on Windows and macOS is
less extensively exercised than Linux.

For Windows C++ development, WSL with Ubuntu is the recommended starting point;
use the Ubuntu commands on this page inside WSL. Native Windows users may also
find Lau Blom Grøndahl's
[community MSYS2 guide](https://lag-science.com/sebonwindows.html) helpful for
installing GSL, CLN, and GiNaC. That guide targets the older `SEB` repository
and Makefile, so use its dependency setup as background and return to the
current pySEB CMake commands below for the actual build.

## Get the source

All three paths start from the same checkout:

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
```

Use a different build directory for each configuration. Reusing a CMake build
directory after changing backend options can leave stale cached settings.

## Portable C++ build

### Prerequisites

- A C++14 compiler
- CMake 3.18 or newer
- Ninja
- GNU Scientific Library (GSL)

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build libgsl-dev pkg-config
```

macOS with Homebrew:

```bash
brew install cmake ninja gsl
```

The macOS dependency notes build on earlier installation work by Andreas Haar
Larsen and Caolan Browne.

On Windows, the simplest supported route is an Ubuntu environment under WSL
using the commands above. A native Windows build needs a C++ build environment
and GSL, such as the Visual Studio C++ tools with a vcpkg GSL installation. See
the platform-support note above for the community MSYS2 route.

### Configure and build

```bash
cmake -S . -B build-core -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=OFF
cmake --build build-core --target seb seb-symbolic
```

The equivalent repository shortcut is:

```bash
make core
```

The completed build contains `libseb` and `libseb-symbolic` in `build-core/`.
To install them under a project-local prefix:

```bash
cmake --install build-core --prefix "$PWD/install-portable"
```

An installed CMake consumer can then use:

```cmake
find_package(SEBSymbolic CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE SEB::seb SEB::symbolic)
```

Select the portable backend in C++ with:

```cpp
#include <Symbolic.hpp>
#include <stdexcept>

sebsym::initialize();
if (!sebsym::set_backend("portable")) {
    throw std::runtime_error("portable backend is unavailable");
}
```

## GiNaC C++ build

Use this configuration when C++ code needs GiNaC's native symbolic algebra,
series support, or GiNaC-specific printers. The portable backend remains
available in the same build.

### Prerequisites

Install the portable prerequisites plus GiNaC and CLN.

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build pkg-config \
  libgsl-dev libcln-dev libginac-dev
```

macOS with Homebrew:

```bash
brew install cmake ninja gsl cln ginac
```

### Configure and build

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON
cmake --build build-ninja-ginac
```

The equivalent shortcut is:

```bash
make ginac
```

On macOS, if CMake cannot find a Homebrew dependency, supply its prefix:

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON \
  -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build-ninja-ginac
```

Select GiNaC at runtime:

```cpp
#include <Symbolic.hpp>
#include <stdexcept>

sebsym::initialize();
if (!sebsym::set_backend("ginac")) {
    throw std::runtime_error("this build does not include GiNaC");
}
```

### Run the C++ tests

The test build also needs GoogleTest. On Ubuntu or Debian:

```bash
sudo apt install -y libgtest-dev
cmake -S Tests -B Tests/build-ninja -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSEB_BUILD_DIR="$PWD/build-ninja-ginac"
cmake --build Tests/build-ninja
ctest --test-dir Tests/build-ninja --output-on-failure
```

The `make tests` shortcut performs the GiNaC build and these test steps.

## Python and SymPy build

The Python package builds a pybind11 extension around the portable C++ core.
SymPy, NumPy, and Matplotlib are installed as Python dependencies. GiNaC is not
needed for the default Python build.

### Prerequisites

- Python 3.9 or newer, including virtual-environment and development support
- A C++ compiler
- CMake 3.18 or newer
- GSL

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build libgsl-dev \
  python3-dev python3-venv
```

macOS with Homebrew:

```bash
brew install python cmake ninja gsl
```

### Editable source installation

From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e .
```

On Windows PowerShell, activate the environment with
`.venv\Scripts\Activate.ps1` instead of `source .venv/bin/activate`.

Verify the extension and SymPy conversion:

```bash
python - <<'PY'
import pyseb
import sympy

print("Available backends:", pyseb.available_backends())
pyseb.set_backend("sympy")
x = pyseb.symbol("x")
expr = pyseb.sin(x) + x * x
sympy_expr = pyseb.to_sympy(expr)
print("Converted type:", type(sympy_expr).__name__)
print("Value at x=1:", sympy_expr.subs({"x": 1}).evalf())
PY
```

### Developer build without installation

To build the extension directly:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel pybind11 \
  numpy matplotlib "sympy>=1.12"
cmake -S . -B build-python -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=ON \
  -DSEB_ENABLE_GINAC_BACKEND=OFF \
  -DPython_EXECUTABLE="$(command -v python)"
cmake --build build-python
```

Run Python against the directly built extension:

```bash
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -c "import pyseb; print(pyseb.available_backends())"
```

Run the Python smoke tests:

```bash
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -m unittest discover -s pyseb/tests/python
```

The shorter `make python` command configures and builds the same default Python
configuration in `build-python/`.

## Troubleshooting

### CMake cannot find GSL

Confirm that the development package, not only the runtime library, is
installed. On macOS, try configuring with:

```bash
-DCMAKE_PREFIX_PATH="$(brew --prefix)"
```

For native Windows builds using vcpkg, pass the vcpkg CMake toolchain file and
the same target triplet used to install GSL.

### CMake cannot find GiNaC or CLN

Check that the packages are visible to `pkg-config`:

```bash
pkg-config --modversion ginac
pkg-config --modversion cln
```

If they are installed under a custom prefix, add that prefix through
`-DCMAKE_PREFIX_PATH=/path/to/prefix` when configuring.

### Building CLN and GiNaC from source

Prefer distribution or Homebrew packages when possible. If GiNaC is not
available from your package manager, the older SEB wiki has a
[manual CLN and GiNaC dependency guide](https://github.com/Tobionecenobi/SEB/wiki/Installing-SEB:-Guide-for-GiNaC-and-GSL-Dependencies).
It covers building CLN first, then GiNaC, and recommends running each upstream
test suite before installation. Also read the `INSTALL` files shipped with the
exact CLN and GiNaC versions you download.

Install both libraries under the same prefix and give that prefix to pySEB:

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON \
  -DCMAKE_PREFIX_PATH=/path/to/dependency/prefix
cmake --build build-ninja-ginac
```

The historical guides may mention C++11, cloning the old `SEB` repository,
modifying an `INC` or `LIB` line in its Makefile, or hard-coding a versioned
Homebrew Cellar path. Current pySEB requires C++14, and those old build steps do
**not** apply. Clone the `pySEB` repository and let CMake locate the dependencies
through `CMAKE_PREFIX_PATH`.

### Python imports the package but not `_pyseb`

For normal use, activate the same virtual environment in which
`python -m pip install -e .` completed. For a direct CMake developer build, set
`PYTHONPATH` exactly as shown above so Python can see both the package and the
compiled extension.

### Changing backend options

Configure into a new directory (`build-core`, `build-ninja-ginac`, or
`build-python`) instead of changing flags in an existing build tree.

## Related documentation

- [Symbolic backend architecture](https://github.com/Tobionecenobi/pySEB/blob/main/docs/symbolic-backends.md)
- [Python usage and packaging](https://github.com/Tobionecenobi/pySEB/blob/main/docs/python.md)
- [C++ examples](Cpp-Examples)
- [Python examples](Python-Examples)
- [Community guide: compiling legacy SEB on Windows with MSYS2](https://lag-science.com/sebonwindows.html)
- [Historical manual GiNaC and GSL dependency guide](https://github.com/Tobionecenobi/SEB/wiki/Installing-SEB:-Guide-for-GiNaC-and-GSL-Dependencies)
