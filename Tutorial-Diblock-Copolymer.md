# Tutorial: Diblock Copolymer

This tutorial builds two Gaussian polymers joined end to end, evaluates the
normalized form factor, and plots or prints the resulting q dependence.

## Model

```text
blockA.end1 ---- blockA.end2 = blockB.end1 ---- blockB.end2
```

The `=` is created by linking `blockB.end1` to `blockA.end2`. Naming the graph
`diblock` makes the complete structure available to scattering queries.

## Prerequisites

- A working [Python or C++ installation](Build-Guides).
- The meanings of `beta`, `Rg`, and `q` from
  [Scattering Quantities](Scattering-Quantities).

## Python walkthrough

```python
import matplotlib.pyplot as plt
import numpy as np
import pyseb

world = pyseb.World("DiblockTutorial")

# Start a graph with block A, attach block B, and name the result.
graph = world.Add("GaussianPolymer", "blockA")
world.Link("GaussianPolymer", "blockB.end1", "blockA.end2")
world.Add(graph, "diblock")

parameters = {
    "beta_blockA": 1.0,
    "beta_blockB": 0.8,
    "Rg_blockA": 5.0,
    "Rg_blockB": 8.0,
}
q = np.logspace(-3, 0, 200)
form_factor = world.EvaluateFormFactor("diblock", parameters, q)

symbolic = world.FormFactor("diblock")
print("Parameters:", world.getParams())
print("F(0.001):", form_factor[0])
print("F(1.0):", form_factor[-1])

plt.loglog(q, form_factor)
plt.xlabel(r"$q$")
plt.ylabel(r"$F(q)$")
plt.tight_layout()
plt.show()
```

`FormFactor` in the first `print` derives the symbolic expression and collects
its parameter names. `EvaluateFormFactor` performs direct numerical traversal
for the q array.

## C++ walkthrough

```cpp
#include <iostream>
#include "SEB.hpp"
#include "Symbolic.hpp"

int main()
{
    sebsym::initialize();
    sebsym::set_backend("portable");

    World world("DiblockTutorial");
    GraphID graph = world.Add("GaussianPolymer", "blockA");
    world.Link("GaussianPolymer", "blockB.end1", "blockA.end2");
    world.Add(graph, "diblock");

    ParameterList parameters;
    world.setParameter(parameters, "beta_blockA", 1.0);
    world.setParameter(parameters, "beta_blockB", 0.8);
    world.setParameter(parameters, "Rg_blockA", 5.0);
    world.setParameter(parameters, "Rg_blockB", 8.0);

    DoubleVector q = world.logspace(1e-3, 1.0, 20);
    DoubleVector values = world.EvaluateFormFactor(
        "diblock", parameters, q
    );

    std::cout << "q,F(q)\n";
    for (std::size_t i = 0; i < q.size(); ++i) {
        std::cout << q[i] << ',' << values[i] << '\n';
    }
}
```

The output is CSV and can be redirected to a file:

```bash
./build/tutorial > diblock.csv
```

## Expected result

The form factor is close to one at the smallest q and decreases as q resolves
the two blocks. The Python plot and C++ CSV describe the same normalized model.

## Try these changes

1. Set both beta values to `1.0` and compare the curve.
2. Increase `Rg_blockB` while keeping block A fixed.
3. Query the end-to-end phase factor with
   `diblock:blockA.end1` and `diblock:blockB.end2`.
4. Convert `world.FormFactor("diblock")` to SymPy or LaTeX.

## Next steps

- [Parameter Sweeps](Tutorial-Parameter-Sweeps)
- [Naming and Linking](Naming-and-Linking)
- [Gaussian Polymer reference](Subunit-Gaussian-Polymer)
- [Maintained Python example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/diblock_evaluation.py)
