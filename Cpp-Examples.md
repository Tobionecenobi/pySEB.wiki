# C++ Examples

The repository contains C++ programs demonstrating how to construct SEB
structures, derive scattering expressions, evaluate them, and validate the
implemented subunits.

For step-by-step models using the current portable interface, start with the
[Tutorial Overview](Tutorials).

[Browse all C++ example sources](https://github.com/Tobionecenobi/pySEB/tree/main/Examples)

## Choose an example by task

| Task | Start with |
| --- | --- |
| Link rods end to end | [Random-walk rod tutorial](https://tobionecenobi.github.io/pySEB/tutorials/random-walk-rods.html) |
| Construct a star or micelle | `Star.cpp` or `Micelle.cpp` |
| Build reusable branched structures | `Dendrimer.cpp` |
| Reproduce a published star chain | `DiBlockStarChain.cpp` |
| Evaluate q values | `Evaluating.cpp` |
| Export expression formats | `Output.cpp` |
| Handle user errors | `Exceptions.cpp` |
| Use symbolic subunits | `TriBlockSymbolic.cpp` |
| Validate analytic subunits | `Validation_*.cpp` |

## Structure construction

| Example | Description |
| --- | --- |
| [Chain_Rod_end-to-end.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Chain_Rod_end-to-end.cpp) | Builds a polymer-like chain by linking thin rods end to end. |
| [Dendrimer.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Dendrimer.cpp) | Builds the dendritic structures discussed in the SEB paper. |
| [DiBlockStarChain.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/DiBlockStarChain.cpp) | Builds a chain of five four-functional diblock-copolymer stars. |
| [Micelle.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Micelle.cpp) | Attaches polymers to the surface of a spherical core. |
| [RandomLinearPolymer.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/RandomLinearPolymer.cpp) | Builds a randomly connected linear polymer structure. |
| [Star.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Star.cpp) | Attaches several polymers to a central point to create a star. |
| [TriBlockCopolymer.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/TriBlockCopolymer.cpp) | Constructs an ABC triblock copolymer. |

## Expressions, evaluation, and output

| Example | Description |
| --- | --- |
| [Evaluating.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Evaluating.cpp) | Evaluates a diblock form factor for scalar and vector q values. |
| [Evaluating2.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Evaluating2.cpp) | Shows a more involved expression-evaluation workflow. |
| [Output.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Output.cpp) | Emits expressions in default, C++, Python, and LaTeX formats. |
| [Output2.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Output2.cpp) | Converts GiNaC expressions to formatted strings. |
| [Exceptions.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Exceptions.cpp) | Demonstrates catching and reporting SEB exceptions. |
| [SymbolInterface.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/SymbolInterface.cpp) | Uses SEB's symbol interface with GiNaC. |
| [SymbolicInterface.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/SymbolicInterface.cpp) | Demonstrates the symbolic interface. |
| [TriBlockSymbolic.cpp](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/TriBlockSymbolic.cpp) | Builds a triblock from symbolic subunits. |

## Validation examples

The `Validation_*.cpp` programs compare subunit expressions with reference data
stored in `Examples/Validation/`:

- [Browse validation programs and data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples)
- [Read the validation notes](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Validation/README)

## Building the C++ libraries

The canonical portable build uses CMake and Ninja:

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
cmake -S . -B build-core -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=OFF
cmake --build build-core --target seb seb-symbolic
```

Some examples use the legacy GiNaC API. For those, configure the project with
`-DSEB_ENABLE_GINAC_BACKEND=ON` and install GiNaC and CLN first. The example
programs are currently provided as source references and are not registered as
standalone targets in the top-level CMake build.

See the [project README](https://github.com/Tobionecenobi/pySEB#readme) for
platform requirements and the current build commands.

## Representative example

```cpp
#include <iostream>
#include "SEB.hpp"
#include "Symbolic.hpp"

int main()
{
    sebsym::initialize();
    sebsym::set_backend("portable");

    World world("example");
    GraphID graph = world.Add("InvisiblePoint", "center");
    world.Link("GaussianPolymer", "arm1.end1", "center.point", "arm");
    world.Link("GaussianPolymer", "arm2.end1", "center.point", "arm");
    world.Add(graph, "star");

    std::cout << world.FormFactor("star") << '\n';
}
```

The program prints the symbolic normalized form factor for a two-arm star.

## Related guides

- [C++ User Guide](Cpp-User-Guide)
- [Random-walk rod tutorial](https://tobionecenobi.github.io/pySEB/tutorials/random-walk-rods.html)
- [Inspecting Structures](Inspecting-Structures)
- [Subunit Catalogue](Subunit-Catalogue)
- [Testing and validation sources](https://github.com/Tobionecenobi/pySEB/tree/main/Tests)
