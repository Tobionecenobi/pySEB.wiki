# Manual CLN and GiNaC Builds

Use this guide when your package manager does not provide suitable CLN and
GiNaC development packages. Prefer the packages in the platform build guides
when they are available.

GiNaC requires CLN, so build and install CLN first. The commands below install
both libraries under a user-owned prefix and do not modify system directories.

## Prerequisites

On Ubuntu or Debian:

```bash
sudo apt update
sudo apt install -y build-essential curl bzip2 m4 pkg-config libgmp-dev
```

Choose working and installation directories:

```bash
mkdir -p "$HOME/src" "$HOME/.local/pyseb-deps"
export PYSEB_DEPS="$HOME/.local/pyseb-deps"
cd "$HOME/src"
```

The version numbers below match the current upstream releases at the time this
page was updated. Check the official [CLN](https://www.ginac.de/CLN/) and
[GiNaC](https://www.ginac.de/Download.html) download pages before installing.

## Build CLN

Download and unpack the release archive:

```bash
export CLN_VERSION=1.3.7
curl -LO "https://www.ginac.de/CLN/cln-${CLN_VERSION}.tar.bz2"
tar -xjf "cln-${CLN_VERSION}.tar.bz2"
cd "cln-${CLN_VERSION}"
```

Configure, build, test, and install:

```bash
./configure --prefix="$PYSEB_DEPS"
make -j"$(nproc)"
make check
make install
```

## Make CLN discoverable

The exact library directory can be `lib` or `lib64`. Export both possibilities
before configuring GiNaC:

```bash
export PATH="$PYSEB_DEPS/bin:$PATH"
export CPPFLAGS="-I$PYSEB_DEPS/include ${CPPFLAGS:-}"
export LDFLAGS="-L$PYSEB_DEPS/lib -L$PYSEB_DEPS/lib64 ${LDFLAGS:-}"
export PKG_CONFIG_PATH="$PYSEB_DEPS/lib/pkgconfig:$PYSEB_DEPS/lib64/pkgconfig:${PKG_CONFIG_PATH:-}"
export LD_LIBRARY_PATH="$PYSEB_DEPS/lib:$PYSEB_DEPS/lib64:${LD_LIBRARY_PATH:-}"
```

Confirm that `pkg-config` can find CLN:

```bash
pkg-config --modversion cln
```

The command should print the installed CLN version.

## Build GiNaC

Return to the source directory, then download and unpack GiNaC:

```bash
cd "$HOME/src"
export GINAC_VERSION=1.8.10
curl -LO "https://www.ginac.de/ginac-${GINAC_VERSION}.tar.bz2"
tar -xjf "ginac-${GINAC_VERSION}.tar.bz2"
cd "ginac-${GINAC_VERSION}"
```

Configure against the same installation prefix, then build, test, and install:

```bash
./configure --prefix="$PYSEB_DEPS"
make -j"$(nproc)"
make check
make install
```

Verify both packages:

```bash
pkg-config --modversion cln
pkg-config --modversion ginac
```

## Build pySEB with GiNaC

Clone pySEB and pass the dependency prefix to CMake:

```bash
cd "$HOME/src"
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PREFIX_PATH="$PYSEB_DEPS" \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON
cmake --build build-ninja-ginac
```

Expected result: the configuration finds CLN and GiNaC under `PYSEB_DEPS`, and
the build produces the portable and GiNaC symbolic backends.

## Persist the environment

The exports above apply only to the current shell. If you keep the libraries
under this prefix, place the required `PATH`, `PKG_CONFIG_PATH`, and runtime
library-path exports in your shell startup file.

If CMake still cannot find a library, remove the old build directory before
configuring again. CMake caches failed dependency searches.

## Building from Git

The upstream repositories are hosted at
[Codeberg: CLN](https://codeberg.org/ginac/cln) and
[Codeberg: GiNaC](https://codeberg.org/ginac/ginac). Git checkouts may require
additional Autotools programs to generate `configure`; read the checkout's
`INSTALL*` files. Release archives are the simpler reproducible route for most
users.

## Related pages

- [Building on Linux](Building-on-Linux)
- [Building on macOS](Building-on-macOS)
- [Building on Windows](Building-on-Windows)
- [Symbolic Backends](Symbolic-Backends)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
