# World Import and Export

pySEB can save a complete analytic world as a versioned
`.pyseb-world.yaml` document and reconstruct it later. A world document stores
the world ID, subunit instances, parameter-sharing tags, reusable structures,
graph membership, links, and root graphs.

Numerical evaluation parameters are deliberately separate from the topology.
Supply them to `Evaluate*` after loading the world.

## Python quick start

Save and load a file:

```python
import pyseb

world = pyseb.World("diblock-example")
graph = world.Add("GaussianPolymer", "A")
world.Link("GaussianPolymer", "B.end1", "A.end2")
world.Add(graph, "diblock")

world.save("diblock.pyseb-world.yaml")
loaded = pyseb.load_world("diblock.pyseb-world.yaml")
```

The equivalent module-level save function is:

```python
pyseb.save_world(world, "diblock.pyseb-world.yaml")
```

Serialize in memory when no file is needed:

```python
yaml_text = world.to_yaml()
loaded = pyseb.world_from_yaml(yaml_text)

# Equivalent module-level spelling:
yaml_text = pyseb.world_to_yaml(world)
```

`load_world` and `save_world` require the `.pyseb-world.yaml` suffix.
`world_from_yaml` and `world_to_yaml` operate directly on strings.

## External subunit models

Bundled catalogue models are registered automatically. A world document refers
to each model by canonical ID; it does not embed the model definition. Register
external `.pyseb.yaml` definitions while loading:

```python
loaded = pyseb.load_world(
    "experiment.pyseb-world.yaml",
    model_files=[
        "models/CustomParticle.pyseb.yaml",
        "models/CustomLinker.pyseb.yaml",
    ],
)
```

The same argument is available to `world_from_yaml`:

```python
loaded = pyseb.world_from_yaml(
    yaml_text,
    model_files=["models/CustomParticle.pyseb.yaml"],
)
```

Keep the referenced model files with the world file or otherwise make their
versions available when reloading. See [File-Defined Subunits](File-Defined-Subunits)
for model registration and validation.

## World YAML schema version 1

The following document describes a reusable diblock and a root structure that
contains one instance of it:

```yaml
format: pyseb-world
schema_version: 1

world:
  id: diblock-example

subunits:
  - name: A
    model: pyseb/GaussianPolymer
    tag: polymerA
  - name: B
    model: pyseb/GaussianPolymer
    tag: polymerB

structures:
  - name: diblock
    graph: diblock-graph

graphs:
  - id: diblock-graph
    members: [A, B]
    links:
      - [A.end2, B.end1]
  - id: root
    members: [diblock]
    links: []

roots: [root]
```

All seven top-level fields are required:

| Field | Meaning |
| --- | --- |
| `format` | Must be `pyseb-world`. |
| `schema_version` | Must currently be `1`. |
| `world.id` | Non-empty ID assigned to the reconstructed `World`. |
| `subunits` | Named model instances and their parameter-sharing tags. |
| `structures` | Named instances that refer to reusable graph definitions. |
| `graphs` | Members and links for every connected graph. |
| `roots` | Graphs that are not wrapped by another structure. |

An omitted subunit `tag` defaults to that subunit's name. Canonical output
always writes the effective tag explicitly.

## Graph and naming rules

- Subunit and structure names start with a letter and otherwise contain only
  letters and digits. Names are unique across the whole world document.
- Tags follow the same naming rule.
- Graph IDs contain letters, digits, `_`, or `-` and are unique.
- Every subunit and structure belongs to exactly one outer graph.
- A graph contains subunits or structures, never a mixture of both.
- A graph with `n` members has exactly `n - 1` links and must be connected.
  A singleton graph therefore uses `links: []`.
- Link endpoints name two different members of that graph. A subunit endpoint
  uses `name.reference`; a structure endpoint uses a complete path such as
  `instance:nested:subunit.reference`.
- Structure-to-graph dependencies are acyclic. Multiple structure instances
  may refer to the same reusable graph.
- Every graph is reachable from a declared root, and a root cannot also be
  wrapped by a structure.

World hierarchy depth is not limited to 64 structure levels. Graph dependency
checking and construction use iterative traversal, so deeply nested structures
do not consume the C++ call stack. The separate 64-level parser guard applies
only to literal YAML node nesting; world graph definitions are represented as
flat sequences and are unaffected by that guard.

## Canonical output and round trips

`world.to_yaml()`, `world_to_yaml`, and `pyseb-world inspect` produce the same
canonical representation. Objects, graph members, links, and roots are sorted,
strings are quoted safely, and control characters are escaped. Formatting and
input ordering may therefore change while graph semantics remain unchanged.

A useful stability check is:

```python
first = pyseb.world_from_yaml(yaml_text).to_yaml()
second = pyseb.world_from_yaml(first).to_yaml()
assert first == second
```

## Command line

Validate the schema, referenced models, names, paths, and graph construction:

```bash
pyseb-world validate model.pyseb-world.yaml
```

Print canonical YAML:

```bash
pyseb-world inspect model.pyseb-world.yaml
```

Register external model files by repeating `--model-file`:

```bash
pyseb-world validate experiment.pyseb-world.yaml \
  --model-file models/CustomParticle.pyseb.yaml \
  --model-file models/CustomLinker.pyseb.yaml
```

Both commands return status `0` on success and `2` on an error. Diagnostics are
written to standard error.

## C++ API

Include the world parser explicitly:

```cpp
#include "WorldIO/WorldParser.hpp"

auto loaded = pyseb::LoadWorld("model.pyseb-world.yaml");
pyseb::SaveWorld(*loaded, "copy.pyseb-world.yaml");

std::string yaml = pyseb::WorldToYaml(*loaded);
auto fromText = pyseb::WorldFromYaml(yaml);
```

External model files are the second argument to `LoadWorld` or
`WorldFromYaml`:

```cpp
auto loaded = pyseb::LoadWorld(
    "experiment.pyseb-world.yaml",
    {"models/CustomParticle.pyseb.yaml"});
```

The lower-level C++ API also exposes `WorldDefinition`,
`LoadWorldDefinitionFile`, `LoadWorldDefinitionYaml`,
`ValidateWorldDefinition`, `SerializeWorldDefinition`, `BuildWorld`, and
`SaveWorldDefinitionFile`.

## Validation and current scope

Loading rejects unknown or missing fields, malformed endpoint paths, unknown
models and references, duplicate membership, disconnected graphs, dependency
cycles, unreachable graphs, and unsupported YAML features. A world YAML string
or file is limited to 4 MiB. Multiple YAML documents, anchors, aliases, and
custom tags are not supported.

Schema version 1 serializes file-defined analytic subunits, including the
bundled catalogue. Callback-based numerical subunits and `SymbolicSubunit`
objects do not have a portable schema-v1 representation, so exporting a world
that contains them raises an error. Python exposes C++ load and validation
errors as `RuntimeError`.

Serialization completes before a destination file is opened. Consequently, a
schema or representation error does not truncate an existing file.

## Related pages

- [Python User Guide](Python-User-Guide)
- [Python API Reference](Python-API-Reference)
- [C++ API Reference](Cpp-API-Reference)
- [File-Defined Subunits](File-Defined-Subunits)
- [Core Concepts](Core-Concepts)
- [Naming and Linking](Naming-and-Linking)
