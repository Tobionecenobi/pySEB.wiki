# Tutorial: Reusable Nested Structures

This tutorial builds a diblock once, reuses it to create a two-arm star, and
then reuses the star to create a chain. The workflow avoids rebuilding the
same graph and demonstrates nested reference paths.

## Three construction levels

```text
Level 1:  polyA -- polyB                         diblock
Level 2:  (polyA -- polyB) x 2                   star
Level 3:  star1 = star2                          starChain
```

Colons descend into a structure. For example,
`star1:diblock2:polyB.end2` means the `end2` reference of `polyB`, inside
`diblock2`, inside `star1`.

## Prerequisites

- [Core Concepts](Core-Concepts)
- [Naming and Linking](Naming-and-Linking)

## Python walkthrough

```python
import pyseb

world = pyseb.World("NestedTutorial")

# Level 1: reusable diblock.
diblock = world.Add("GaussianPolymer", "polyA")
world.Link("GaussianPolymer", "polyB.end1", "polyA.end2")

# Level 2: two diblocks joined at their A ends.
star = world.Add(diblock, "diblock1")
world.Link(
    diblock,
    "diblock2:polyA.end1",
    "diblock1:polyA.end1",
)

# Level 3: two stars joined at free B ends.
chain = world.Add(star, "star1")
world.Link(
    star,
    "star2:diblock1:polyB.end2",
    "star1:diblock2:polyB.end2",
)
world.Add(chain, "starChain")

parameters = {
    "beta_polyA": 1.0,
    "beta_polyB": 0.75,
    "Rg_polyA": 5.0,
    "Rg_polyB": 8.0,
}
q = [0.01, 0.03, 0.1, 0.3]
print(world.EvaluateFormFactor("starChain", parameters, q))
```

## C++ walkthrough

```cpp
#include <iostream>
#include "SEB.hpp"
#include "Symbolic.hpp"

int main()
{
    sebsym::initialize();
    sebsym::set_backend("portable");

    World world("NestedTutorial");

    GraphID diblock = world.Add("GaussianPolymer", "polyA");
    world.Link("GaussianPolymer", "polyB.end1", "polyA.end2");

    GraphID star = world.Add(diblock, "diblock1");
    world.Link(
        diblock,
        "diblock2:polyA.end1",
        "diblock1:polyA.end1"
    );

    GraphID chain = world.Add(star, "star1");
    world.Link(
        star,
        "star2:diblock1:polyB.end2",
        "star1:diblock2:polyB.end2"
    );
    world.Add(chain, "starChain");

    ParameterList parameters;
    world.setParameter(parameters, "beta_polyA", 1.0);
    world.setParameter(parameters, "beta_polyB", 0.75);
    world.setParameter(parameters, "Rg_polyA", 5.0);
    world.setParameter(parameters, "Rg_polyB", 8.0);

    DoubleVector q{0.01, 0.03, 0.1, 0.3};
    DoubleVector values = world.EvaluateFormFactor(
        "starChain", parameters, q
    );
    for (double value : values) {
        std::cout << value << '\n';
    }
}
```

## What is reused

The `GraphID` is a recipe for a connected graph. `Add(graph, name)` and
`Link(graph, ...)` instantiate that recipe. The original internal names remain
available under each instance path, which is why nested references are
unambiguous.

Because all instances retain the names `polyA` and `polyB`, they share the same
four physical parameters. Use tags or distinct names in the original graph if
instances need different parameter values.

## Expected result

The program evaluates a structure containing eight Gaussian-polymer subunits
using only four physical parameters. All four form-factor values are finite,
and the first is close to one.

## Next steps

- [Parameter Sweeps](Tutorial-Parameter-Sweeps)
- [Python nested-structure example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/nested_structures.py)
- [Published star-chain example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/figure13_star_chain.py)
