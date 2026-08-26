# File-Defined Subunits

Analytic subunits can be defined in a safe, declarative `.pyseb.yaml` file and
loaded from both C++ and Python without rebuilding pySEB.

The canonical examples are `models/Point.pyseb.yaml` and
`models/GaussianPolymer.pyseb.yaml`. The rendered documentation contains the
complete [schema and usage guide](https://tobionecenobi.github.io/pySEB/file-defined-subunits.html).

## Python

```python
import pyseb

world = pyseb.World()
world.add_subunit_file("MyModel.pyseb.yaml", "particle")
```

Or register an opt-in directory and construct by namespaced ID:

```python
world.register_subunit_directory("lab-models")
world.Add("my-lab/MyModel", "particle")
```

## C++

```cpp
#include "SEB.hpp"

World world;
world.AddFile("MyModel.pyseb.yaml", "particle");
```

The related methods are `LinkFile`, `RegisterSubunitFile`,
`RegisterSubunitDirectory`, and `ListSubunitModels`.

## Validation

```bash
pyseb-subunit validate MyModel.pyseb.yaml
```

Loading always checks YAML, schema completeness, references, identifiers,
expression syntax, and dependency cycles. Numerical reference cases embedded
in the file run only through the validation API or command.

Model files contain no executable code, imports, callbacks, automatic user
directory scanning, or environment expansion. Numerical and coordinate-based
models continue to use the explicit numerical APIs.
