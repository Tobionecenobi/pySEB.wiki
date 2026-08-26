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

Or register an opt-in directory and construct by namespaced ID or `api_name`:

```python
world.register_subunit_directory("lab-models")
world.Add("my-lab/MyModel", "particle")
world.Add("MyModel", "secondparticle")
```

## C++

```cpp
#include "SEB.hpp"

World world;
world.AddFile("MyModel.pyseb.yaml", "particle");
```

The related methods are `LinkFile`, `RegisterSubunitFile`,
`RegisterSubunitDirectory`, and `ListSubunitModels`.

## Bundled catalogue contributions

Adding an immediate `models/MyModel.pyseb.yaml` file is sufficient. It is
automatically embedded, installed, validated, and registered under its
canonical `id` and short `api_name`. No C++ header, enum, factory branch,
binding, manifest edit, or CMake filename edit is needed.

Point and GaussianPolymer are constructed through `World.Add()` or
`World.Link()`; their old direct C++ and Python constructors are intentionally
not part of the API. Python discovery is available through
`world.list_subunit_models()`, whose entries expose both `id` and `api_name`.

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
