# Building pySEB on Linux

This guide uses Ubuntu or Debian package names. On another Linux distribution,
install the equivalent compiler, CMake, Ninja, GSL, and optional GiNaC/CLN
development packages.

## Choose a build

| Build | Result | Required dependencies |
| --- | --- | --- |
| Portable C++ | `seb` and `seb-symbolic` with the portable backend | C++ compiler, CMake, Ninja, GSL |
| GiNaC C++ | Portable and GiNaC backends | Portable dependencies, GiNaC, CLN |
| Python/SymPy | `pyseb` Python package and `_pyseb` extension | Portable dependencies, Python 3.9+ |

## Get the source

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
```

## Portable C++

Install the build tools and GSL:

```bash
sudo apt update
sudo apt install -y build-essential git cmake ninja-build pkg-config libgsl-dev
```

Configure and build:

```bash
cmake -S . -B build-core -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=OFF
cmake --build build-core --target seb seb-symbolic
```

The repository shortcut performs the same build:

```bash
make core
```

Optionally install the C++ libraries under a local prefix:

```bash
cmake --install build-core --prefix "$PWD/install-portable"
```

## GiNaC C++

Install the build tools, GSL, GiNaC, and CLN:

```bash
sudo apt update
sudo apt install -y build-essential git cmake ninja-build pkg-config \
  libgsl-dev libcln-dev libginac-dev
```

Configure and build:

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON
cmake --build build-ninja-ginac
```

The repository shortcut is:

```bash
make ginac
```

### Run the C++ tests

```bash
sudo apt install -y libgtest-dev
cmake -S Tests -B Tests/build-ninja -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSEB_BUILD_DIR="$PWD/build-ninja-ginac"
cmake --build Tests/build-ninja
ctest --test-dir Tests/build-ninja --output-on-failure
```

You can also build and run the GiNaC test configuration with:

```bash
make tests
```

## Python and SymPy

Install the compiler, GSL, and Python development tools:

```bash
sudo apt update
sudo apt install -y build-essential git cmake ninja-build libgsl-dev \
  python3-dev python3-venv
```

Create a virtual environment and install pySEB from source:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e .
```

Verify the installation and SymPy adapter:

```bash
python - <<'PY'
import pyseb

pyseb.set_backend("sympy")
x = pyseb.symbol("x")
expr = pyseb.to_sympy(pyseb.sin(x) + x * x)
print("Available backends:", pyseb.available_backends())
print("Expression:", expr)
print("Value at x=1:", expr.subs({"x": 1}).evalf())
PY
```

### Direct developer build

```bash
make python
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -c "import pyseb; print(pyseb.available_backends())"
```

Run the Python smoke tests:

```bash
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -m unittest discover -s pyseb/tests/python
```

## Dependency discovery

If GSL, GiNaC, or CLN is installed under a custom prefix, add it while
configuring:

```bash
-DCMAKE_PREFIX_PATH=/path/to/dependency/prefix
```

The [manual GiNaC and GSL dependency guide](https://github.com/Tobionecenobi/SEB/wiki/Installing-SEB:-Guide-for-GiNaC-and-GSL-Dependencies)
describes building CLN first and GiNaC second when distribution packages are
not available.

## Next steps

- [Backend build overview](Build-Guides)
- [C++ examples](Cpp-Examples)
- [Python examples](Python-Examples)
