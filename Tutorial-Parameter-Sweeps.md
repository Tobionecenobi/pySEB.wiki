# Tutorial: Parameter Sweeps

This tutorial evaluates one diblock model for several values of the second
block's radius of gyration. The structure is constructed once; only the
parameter collection changes.

## Question and prerequisites

How does the normalized form factor change when block B becomes larger while
its excess scattering length stays fixed? First complete the
[diblock tutorial](Tutorial-Diblock-Copolymer). The Python plot also requires
NumPy and Matplotlib.

## Python: calculate and plot the sweep

```python
import matplotlib.pyplot as plt
import numpy as np
import pyseb

world = pyseb.World("SweepTutorial")
graph = world.Add("GaussianPolymer", "blockA")
world.Link("GaussianPolymer", "blockB.end1", "blockA.end2")
world.Add(graph, "diblock")

q = np.logspace(-3, 0, 250)
base = {
    "beta_blockA": 1.0,
    "beta_blockB": 0.8,
    "Rg_blockA": 5.0,
}

for rg_b in (4.0, 8.0, 16.0):
    parameters = dict(base)
    parameters["Rg_blockB"] = rg_b
    values = world.EvaluateFormFactor("diblock", parameters, q)
    plt.loglog(q, values, label=fr"$R_{{g,B}}={rg_b}$")

plt.xlabel(r"$q$")
plt.ylabel(r"$F(q)$")
plt.legend()
plt.tight_layout()
plt.savefig("diblock-sweep.png", dpi=150)
print("wrote diblock-sweep.png")
```

## C++: write the sweep as CSV

```cpp
#include <iostream>
#include <vector>
#include "SEB.hpp"
#include "Symbolic.hpp"

int main()
{
    sebsym::initialize();
    sebsym::set_backend("portable");

    World world("SweepTutorial");
    GraphID graph = world.Add("GaussianPolymer", "blockA");
    world.Link("GaussianPolymer", "blockB.end1", "blockA.end2");
    world.Add(graph, "diblock");

    DoubleVector q = world.logspace(1e-3, 1.0, 100);
    const std::vector<double> rgValues{4.0, 8.0, 16.0};

    std::cout << "Rg_blockB,q,F(q)\n";
    for (double rgB : rgValues) {
        ParameterList parameters;
        world.setParameter(parameters, "beta_blockA", 1.0);
        world.setParameter(parameters, "beta_blockB", 0.8);
        world.setParameter(parameters, "Rg_blockA", 5.0);
        world.setParameter(parameters, "Rg_blockB", rgB);

        DoubleVector values = world.EvaluateFormFactor(
            "diblock", parameters, q
        );
        for (std::size_t i = 0; i < q.size(); ++i) {
            std::cout << rgB << ',' << q[i] << ',' << values[i] << '\n';
        }
    }
}
```

Run the C++ version with `./build/tutorial > diblock-sweep.csv`.

## Interpret the result

All curves approach one at low q because the form factor is normalized. A
larger `Rg_blockB` moves the size-dependent decay toward lower q. The beta
values determine how strongly each block contributes to the total curve.

Construct the `World` once, use a logarithmic q grid, keep reciprocal units
consistent, and include varied parameters in plot labels or output columns.

## Next steps

- [Scattering Quantities](Scattering-Quantities)
- [Python API Reference](Python-API-Reference)
- [C++ API Reference](Cpp-API-Reference)
- [Symbolic Backends](Symbolic-Backends)
