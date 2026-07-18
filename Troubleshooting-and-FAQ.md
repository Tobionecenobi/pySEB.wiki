# Troubleshooting and FAQ

## CMake cannot find GSL

Install the development package (`libgsl-dev` on Ubuntu or `gsl` with
Homebrew/vcpkg). For a custom prefix, configure with:

```bash
-DCMAKE_PREFIX_PATH=/path/to/prefix
```

Native Windows vcpkg builds must also pass the vcpkg toolchain file and matching
target triplet.

## CMake cannot find GiNaC or CLN

Confirm both packages are installed and visible:

```bash
pkg-config --modversion ginac
pkg-config --modversion cln
```

Then configure a fresh `build-ninja-ginac` directory with
`SEB_ENABLE_GINAC_BACKEND=ON` and the dependency prefix if needed.

If packages are unavailable, build both under a user-owned prefix with
[Manual CLN and GiNaC Builds](Manual-Dependency-Builds).

## Why use separate build directories?

CMake caches backend and Python options. Use `build-core`,
`build-ninja-ginac`, and `build-python` separately so configurations do not
inherit incompatible cached values.

## Python cannot import `_pyseb`

Activate the environment where `python -m pip install -e .` completed. For a
direct developer build, use:

```bash
PYTHONPATH="$PWD/build-python/pyseb:$PWD" \
  python -c "import pyseb; print(pyseb.available_backends())"
```

Also confirm that Python architecture and the compiled extension architecture
match.

## A backend is unavailable

Print `available_backends()`. Portable is always compiled. GiNaC appears only
in a GiNaC-enabled build. `sympy` appears through the Python adapter.

## An expected parameter is missing

Derive the expression first, then print `world.getParams()`. Parameter names
use the subunit tag when present and otherwise use the subunit name. Supply `q`
through the evaluation call.

## A reference path is rejected

Check the following:

- use `name.reference` for the final component;
- use colons for nested structures;
- spell the reference exactly as listed in the subunit catalogue;
- give distributed anchors a nonempty `#suffix`;
- ensure subunit names are unique within the graph.

See [Naming and Linking](Naming-and-Linking).

## Linker errors in C++

Link both `SEB::seb` and `SEB::symbolic`, plus the dependencies selected by the
build. Do not mix libraries from portable and GiNaC build directories.

## Numeric results are non-finite

Verify that every required beta and structural parameter is present, lengths
are physically valid, q uses reciprocal length units, and custom callbacks
return finite values. Run `ValidateNumerically` for numerical subunits.

## Which platform instructions should I use?

- [Linux](Building-on-Linux)
- [macOS](Building-on-macOS)
- [Windows and WSL](Building-on-Windows)

## Where should I report a problem?

Search the [issue tracker](https://github.com/Tobionecenobi/pySEB/issues), then
open an issue containing the platform, compiler/Python versions, build command,
complete error, backend, and smallest reproducing model.

## Related pages

- [Build Overview](Build-Guides)
- [Python User Guide](Python-User-Guide)
- [C++ User Guide](Cpp-User-Guide)
- [Testing and Validation](Testing-and-Validation)
