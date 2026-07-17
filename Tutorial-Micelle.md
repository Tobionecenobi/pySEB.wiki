# Tutorial: Sphere–Polymer Micelle

This tutorial attaches six identical Gaussian-polymer chains to distributed
points on a solid-sphere surface. It introduces distributed references and
tags, which let many subunits share one parameter set.

## Model

```text
                         chain0
                           |
              chain5 -- [ core ] -- chain1
                        /   |   \
                  chain4  chain3  chain2
```

Each attachment uses a unique reference such as `core.surface#anchor0`.
All chains use the tag `chain`, so the model has `beta_chain` and `Rg_chain`
rather than six independent pairs of parameters.

## Prerequisites

- Complete [Tutorial: Diblock Copolymer](Tutorial-Diblock-Copolymer).
- Read the distributed-reference section of
  [Naming and Linking](Naming-and-Linking).

## Python walkthrough

```python
import numpy as np
import pyseb

world = pyseb.World("MicelleTutorial")
graph = world.Add("SolidSphere", "core")

for index in range(6):
    world.Link(
        "GaussianPolymer",
        f"chain{index}.end1",
        f"core.surface#anchor{index}",
        "chain",
    )

world.Add(graph, "micelle")

parameters = {
    "beta_core": 1.0,
    "R_core": 30.0,
    "beta_chain": 0.25,
    "Rg_chain": 12.0,
}
q = np.logspace(-3, -0.3, 120)
values = world.EvaluateFormFactor("micelle", parameters, q)

print("subunits: 1 core + 6 chains")
for index in (0, 40, 80, 119):
    print(f"q={q[index]:.5g} F(q)={values[index]:.8g}")
```

## C++ walkthrough

```cpp
#include <iostream>
#include <string>
#include "SEB.hpp"
#include "Symbolic.hpp"

int main()
{
    sebsym::initialize();
    sebsym::set_backend("portable");

    World world("MicelleTutorial");
    GraphID graph = world.Add("SolidSphere", "core");

    for (int index = 0; index < 6; ++index) {
        const std::string number = std::to_string(index);
        world.Link(
            "GaussianPolymer",
            "chain" + number + ".end1",
            "core.surface#anchor" + number,
            "chain"
        );
    }
    world.Add(graph, "micelle");

    ParameterList parameters;
    world.setParameter(parameters, "beta_core", 1.0);
    world.setParameter(parameters, "R_core", 30.0);
    world.setParameter(parameters, "beta_chain", 0.25);
    world.setParameter(parameters, "Rg_chain", 12.0);

    DoubleVector q{0.005, 0.02, 0.05, 0.1, 0.2};
    DoubleVector values = world.EvaluateFormFactor(
        "micelle", parameters, q
    );
    for (std::size_t i = 0; i < q.size(); ++i) {
        std::cout << q[i] << " " << values[i] << '\n';
    }
}
```

## Why the anchors matter

`surface` is a distributed reference-point type. The suffix after `#` labels
one independently sampled attachment. Reusing the same suffix would describe
the same surface point; distinct suffixes represent independently distributed
points. The tag is independent of the anchor name: it controls parameter
sharing, while the anchor controls geometry.

## Expected result

Both programs produce finite normalized values. The smallest-q value is close
to one. The curve contains contributions from the spherical core, individual
chains, and the interference between the core and chains.

## Explore the structure

After constructing the model, try these symbolic queries:

```python
print(pyseb.to_sympy(world.FormFactorAmplitude("micelle:core.center")))
print(pyseb.to_sympy(world.PhaseFactor(
    "micelle:chain0.end2", "micelle:chain1.end2"
)))
```

## Next steps

- [Solid Sphere reference](Subunit-Solid-Sphere)
- [Gaussian Polymer reference](Subunit-Gaussian-Polymer)
- [Scattering Quantities](Scattering-Quantities)
- [Maintained Python micelle example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/micelle_evaluation.py)
