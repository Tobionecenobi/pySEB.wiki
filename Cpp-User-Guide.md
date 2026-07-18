# C++ User Guide

The C++ API builds composite structures and derives their scattering through
the portable or optional GiNaC symbolic backend.

## Prerequisites and linking

Complete a [portable or GiNaC platform build](Build-Guides). An installed CMake
consumer uses:

```cmake
find_package(SEBSymbolic CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE SEB::seb SEB::symbolic)
```

Include the public SEB and symbolic headers:

```cpp
#include "SEB.hpp"
#include "Symbolic.hpp"
```

## Initialize a backend

```cpp
sebsym::initialize();
if (!sebsym::set_backend("portable")) {
    throw std::runtime_error("portable backend unavailable");
}
```

## Inspect a model

For a large nested structure, use `hasName`, `getGraphID`, `printLinks`,
`printGraphIDs`, and `folderprint` to verify construction before requesting a
symbolic result. See [Inspecting Structures](Inspecting-Structures).

Use `ginac` instead of `portable` in a GiNaC-enabled build.

## Construct and name a structure

```cpp
World world("example");
GraphID graph = world.Add("GaussianPolymer", "A");
world.Link("GaussianPolymer", "B.end1", "A.end2");
world.Add(graph, "diblock");
```

Subunit names must be unique within a graph. The returned `GraphID` identifies
the connected graph; naming it creates a reusable structure.

## Reuse a structure

```cpp
GraphID pair = world.Add(graph, "diblock1");
world.Link(graph, "diblock2:A.end1", "diblock1:A.end1");
world.Add(pair, "pair_of_diblocks");
```

## Derive expressions

```cpp
Expression formFactor = world.FormFactor("diblock");
Expression unnormalized = world.FormFactor_Unnormalized("diblock");
Expression amplitude = world.FormFactorAmplitude("diblock:A.end1");
Expression phase = world.PhaseFactor(
    "diblock:A.end1", "diblock:B.end2"
);
Expression rg2 = world.RadiusOfGyration2("diblock");
```

## Parameters and evaluation

```cpp
ParameterList parameters;
world.setParameter(parameters, "beta_A", 1.0);
world.setParameter(parameters, "beta_B", 0.8);
world.setParameter(parameters, "Rg_A", 5.0);
world.setParameter(parameters, "Rg_B", 8.0);

double atQ = world.Evaluate(formFactor, parameters, 0.1);
DoubleVector q{0.01, 0.05, 0.1, 0.2};
DoubleVector values = world.Evaluate(formFactor, parameters, q);
```

`getParams()` reports the parameters collected during the most recent symbolic
derivation. `linspace` and `logspace` create q grids.

## Output formats

```cpp
std::cout << formFactor.to_string() << '\n';
std::cout << formFactor.to_latex() << '\n';
std::cout << formFactor.to_python() << '\n';
std::cout << formFactor.to_cform() << '\n';
```

Backend capabilities determine which transformations and printers are
available. See [Symbolic Backends](Symbolic-Backends).

## Exceptions

Invalid names, paths, references, parameter values, or unsupported backend
operations raise `SEBException` or a standard exception:

```cpp
try {
    Expression result = world.FormFactor("diblock");
    std::cout << result << '\n';
} catch (const SEBException& error) {
    std::cerr << error << '\n';
    return 1;
}
```

## Expected result

A successful program links against `seb` and `seb-symbolic`, prints a symbolic
expression, and evaluates finite results for a fully specified parameter list.

## Next steps

- [C++ API Reference](Cpp-API-Reference)
- [C++ Examples](Cpp-Examples)
- [Naming and Linking](Naming-and-Linking)
- [Build Guides](Build-Guides)
- [Inspecting Structures](Inspecting-Structures)
