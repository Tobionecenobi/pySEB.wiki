# Getting Started

This tutorial constructs a diblock copolymer from two Gaussian polymers,
derives its form factor, and evaluates the expression for several values of
the scattering-vector magnitude `q`.

## Prerequisites

- Python users: an activated environment containing
  `python -m pip install pyseb`.
- C++ users: a completed [platform build](Build-Guides).
- Basic familiarity with Python or C++.

The model is:

```text
poly1.end1 ---- poly1.end2 = poly2.end1 ---- poly2.end2
```

`poly2.end1` is connected to `poly1.end2`. The two subunits are then named as
one reusable structure called `diblock`.

## Python

```python
import numpy as np
import pyseb

world = pyseb.World("GettingStarted")

graph = world.Add("GaussianPolymer", "poly1")
world.Link("GaussianPolymer", "poly2.end1", "poly1.end2")
world.Add(graph, "diblock")

form_factor = world.FormFactor("diblock")
sympy_form_factor = pyseb.to_sympy(form_factor)

parameters = {
    "beta_poly1": 1.0,
    "beta_poly2": 0.8,
    "Rg_poly1": 5.0,
    "Rg_poly2": 8.0,
}
q_values = np.array([0.01, 0.05, 0.10, 0.20])
intensity = pyseb.evaluate_expression(
    world, form_factor, parameters, q_values
)

print("Parameters:", world.getParams())
print("SymPy expression:", sympy_form_factor)
print("q:", q_values)
print("F(q):", intensity)
```

Run it from the repository root after activating the installation environment.
The final two lines contain two arrays of length four: the requested `q` values
and one evaluated form-factor value for each `q`.

## C++

```cpp
#include <iostream>
#include "SEB.hpp"
#include "Symbolic.hpp"

int main()
{
    sebsym::initialize();
    sebsym::set_backend("portable");

    World world("GettingStarted");
    GraphID graph = world.Add("GaussianPolymer", "poly1");
    world.Link("GaussianPolymer", "poly2.end1", "poly1.end2");
    world.Add(graph, "diblock");

    Expression formFactor = world.FormFactor("diblock");
    ParameterList parameters;
    world.setParameter(parameters, "beta_poly1", 1.0);
    world.setParameter(parameters, "beta_poly2", 0.8);
    world.setParameter(parameters, "Rg_poly1", 5.0);
    world.setParameter(parameters, "Rg_poly2", 8.0);

    DoubleVector qValues{0.01, 0.05, 0.10, 0.20};
    DoubleVector intensity = world.Evaluate(
        formFactor, parameters, qValues
    );

    std::cout << "Form factor: " << formFactor << '\n';
    for (std::size_t index = 0; index < qValues.size(); ++index) {
        std::cout << qValues[index] << " " << intensity[index] << '\n';
    }
}
```

Link this program with `SEB::seb` and `SEB::symbolic`, as described in the
[C++ build and example guides](Cpp-Examples). The program prints the symbolic
form factor followed by four `q intensity` rows.

## What happened

1. `World` created the graph and owns its subunits and structures.
2. `Add` inserted the first polymer and returned its `GraphID`.
3. `Link` inserted the second polymer and joined two named reference points.
4. `Add(graph, "diblock")` made the graph addressable as a structure.
5. `FormFactor` derived a symbolic expression.
6. The parameter names combine the physical symbol with each subunit's name.
7. Evaluation substituted the parameters and evaluated the expression at `q`.

## Next steps

- [Core Concepts](Core-Concepts)
- [Naming and Linking](Naming-and-Linking)
- [Scattering Quantities](Scattering-Quantities)
- [Python Examples](Python-Examples)
- [C++ Examples](Cpp-Examples)
