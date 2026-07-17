# Building pySEB on macOS

These instructions work with both Apple Silicon and Intel Macs by using
Homebrew's active prefix instead of hard-coded installation paths.

The macOS installation notes build on contributions from Andreas Haar Larsen
and Caolan Browne.

## Install the development tools

Install Apple's Command Line Tools:

```bash
xcode-select --install
```

Install [Homebrew](https://brew.sh/) if it is not already available, then check
the active architecture and Homebrew prefix:

```bash
uname -m
brew --prefix
```

Clone pySEB:

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
```

## Portable C++

Install the portable dependencies:

```bash
brew install cmake ninja gsl
```

Configure and build:

```bash
cmake -S . -B build-core -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=OFF \
  -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build-core --target seb seb-symbolic
```

The repository shortcut is also available after installing the dependencies:

```bash
make core
```

Optionally install the libraries under a project-local prefix:

```bash
cmake --install build-core --prefix "$PWD/install-portable"
```

## GiNaC C++

Install GSL, CLN, and GiNaC:

```bash
brew install cmake ninja gsl cln ginac
```

Confirm the installed GiNaC prefix:

```bash
brew --prefix ginac
```

Configure and build:

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON \
  -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build-ninja-ginac
```

The equivalent shortcut is:

```bash
make ginac
```

When using a custom dependency prefix, replace `$(brew --prefix)` with the
directory containing the installed dependency tree.

## Python and SymPy

Install Python and the native build dependencies:

```bash
brew install python cmake ninja gsl
```

Create a virtual environment and install pySEB:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
CMAKE_ARGS="-DCMAKE_PREFIX_PATH=$(brew --prefix)" \
  python -m pip install -e .
```

Verify the extension and SymPy conversion:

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
python -m pip install pybind11 numpy matplotlib "sympy>=1.12"
cmake -S . -B build-python -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=ON \
  -DSEB_ENABLE_GINAC_BACKEND=OFF \
  -DPython_EXECUTABLE="$(command -v python)" \
  -DCMAKE_PREFIX_PATH="$(brew --prefix)"
cmake --build build-python
```

Run the Python smoke tests:

```bash
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -m unittest discover -s pyseb/tests/python
```

## Next steps

- [Backend build overview](Build-Guides)
- [C++ examples](Cpp-Examples)
- [Python examples](Python-Examples)
- [Homebrew installation documentation](https://docs.brew.sh/Installation)
- [Apple Command Line Tools documentation](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools)
