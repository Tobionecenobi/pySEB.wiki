# Building pySEB on Windows

Windows users can build pySEB in WSL or directly on Windows. WSL provides the
same Ubuntu environment used by the Linux instructions. Native Windows builds
use the Microsoft C++ toolchain and vcpkg for GSL.

## Option 1: Windows Subsystem for Linux

Open PowerShell as Administrator and install WSL with Ubuntu:

```powershell
wsl --install -d Ubuntu
```

Restart Windows if requested, launch Ubuntu, and create the Linux user account.
All remaining commands in this section run inside the Ubuntu terminal.

### Get the source and dependencies

```bash
sudo apt update
sudo apt install -y build-essential git cmake ninja-build pkg-config \
  libgsl-dev libcln-dev libginac-dev python3-dev python3-venv
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
```

### Portable C++ in WSL

```bash
cmake -S . -B build-core -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=OFF
cmake --build build-core --target seb seb-symbolic
```

### GiNaC C++ in WSL

```bash
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON
cmake --build build-ninja-ginac
```

### Python and SymPy in WSL

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e .
```

Verify the Python package:

```bash
python -c "import pyseb; print(pyseb.available_backends())"
```

## Option 2: Native Windows portable build

Install these tools:

- Visual Studio 2022 or Build Tools with the **Desktop development with C++** workload
- Git
- CMake
- Ninja
- vcpkg

Open **Developer PowerShell for VS 2022**. Set up vcpkg and install GSL:

```powershell
git clone https://github.com/microsoft/vcpkg.git C:\dev\vcpkg
C:\dev\vcpkg\bootstrap-vcpkg.bat
$env:VCPKG_ROOT = "C:\dev\vcpkg"
& "$env:VCPKG_ROOT\vcpkg.exe" install gsl:x64-windows
```

Clone pySEB:

```powershell
git clone https://github.com/Tobionecenobi/pySEB.git
Set-Location pySEB
```

Configure and build the portable libraries:

```powershell
cmake -S . -B build-core -G Ninja `
  -DCMAKE_BUILD_TYPE=Release `
  -DBUILD_PYTHON=OFF `
  -DSEB_ENABLE_GINAC_BACKEND=OFF `
  "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" `
  -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build-core --target seb seb-symbolic
```

## Option 3: Native Windows Python and SymPy

Install a supported 64-bit Python version, then use Developer PowerShell with
the vcpkg setup from the previous section:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel
$env:CMAKE_ARGS = "-DCMAKE_TOOLCHAIN_FILE=$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows"
python -m pip install -e .
```

Verify the extension and SymPy adapter:

```powershell
python -c "import pyseb; pyseb.set_backend('sympy'); print(pyseb.available_backends())"
```

## Native Windows GiNaC with MSYS2

Lau Blom Grøndahl's
[MSYS2 build guide](https://lag-science.com/sebonwindows.html) describes setting
up the MINGW64 toolchain and building GSL, CLN, and GiNaC. After installing the
dependencies, install CMake, Ninja, and Git in the MSYS2 MINGW64 terminal:

```bash
pacman -S --needed git mingw-w64-x86_64-cmake mingw-w64-x86_64-ninja
```

Then clone pySEB and configure the GiNaC backend:

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
cmake -S . -B build-ninja-ginac -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=ON
cmake --build build-ninja-ginac
```

## Next steps

- [Microsoft WSL installation guide](https://learn.microsoft.com/windows/wsl/install)
- [Microsoft vcpkg CMake integration](https://learn.microsoft.com/vcpkg/users/buildsystems/cmake-integration)
- [Backend build overview](Build-Guides)
- [C++ examples](Cpp-Examples)
- [Python examples](Python-Examples)
