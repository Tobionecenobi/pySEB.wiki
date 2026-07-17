# Tutorial: PDB Cloud with an Attached Polymer

This tutorial parses a small PDB fragment, converts its atoms into a numerical
Debye sphere cloud, exposes one atom as a named reference, and attaches an
analytic Gaussian polymer at that reference.

The inline two-atom fragment keeps the workflow reproducible. The same steps
apply to a complete PDB file. Coordinates and radii use ångström, so q uses
inverse ångström.

## Pipeline and prerequisites

```text
PDB text -> AtomRecord objects -> parameter profile -> DebyeSphereCloud
         -> named atom reference -> GaussianPolymer -> combined structure
```

Read [PDB Structures](PDB-Structures) and
[Numerical Subunits](Numerical-Subunits) first.

## Python walkthrough

```python
import pyseb

pdb_text = """\
ATOM      1  N   GLY A   1       0.000   0.000   0.000  1.00 20.00           N
ATOM      2  C   GLY A   1       4.000   0.000   0.000  1.00 20.00           C
END
"""

atoms = pyseb.PDBParser().parse_string(pdb_text)
profile = pyseb.AtomParameterProfile()
profile.set_element("N", radius=1.55, beta=7.0)
profile.set_element("C", radius=1.70, beta=6.0)

build = pyseb.AtomCloudBuildOptions()
build.reference_atom_serials = {"attachment": 2}
cloud = pyseb.AtomCloudBuilder.build(atoms, profile, build)

world = pyseb.World("PDBTutorial")
graph = world.Add(cloud, "fragment")
world.Link("GaussianPolymer", "polymer.end1", "fragment.attachment")
world.Add(graph, "conjugate")

parameters = {"beta_polymer": 4.0, "Rg_polymer": 6.0}
q = [0.0, 0.02, 0.05, 0.1, 0.2]

print("atoms:", cloud.scattererCount())
print("fragment:", world.EvaluateFormFactor("fragment", {}, q))
print("conjugate:", world.EvaluateFormFactor(
    "conjugate", parameters, q
))
print("conjugate Rg^2:", world.EvaluateRadiusOfGyration2(
    "conjugate", parameters
))
```

## C++ walkthrough

```cpp
#include <iostream>
#include <memory>
#include <sstream>
#include <vector>
#include "SEB.hpp"

int main()
{
    const std::string pdbText =
        "ATOM      1  N   GLY A   1       0.000   0.000   0.000  "
        "1.00 20.00           N\n"
        "ATOM      2  C   GLY A   1       4.000   0.000   0.000  "
        "1.00 20.00           C\n"
        "END\n";

    std::istringstream input(pdbText);
    PDBParser parser;
    std::vector<AtomRecord> atoms = parser.Parse(input);

    AtomParameterProfile profile;
    profile.SetElement("N", 1.55, 7.0);
    profile.SetElement("C", 1.70, 6.0);

    AtomCloudBuildOptions build;
    build.referenceAtomSerials["attachment"] = 2;
    std::unique_ptr<DebyeSphereCloud> cloud =
        AtomCloudBuilder::Build(atoms, profile, build);

    World world("PDBTutorial");
    GraphID graph = world.Add(cloud.release(), "fragment");
    world.Link("GaussianPolymer", "polymer.end1", "fragment.attachment");
    world.Add(graph, "conjugate");

    ParameterList parameters;
    world.setParameter(parameters, "beta_polymer", 4.0);
    world.setParameter(parameters, "Rg_polymer", 6.0);

    DoubleVector q{0.0, 0.02, 0.05, 0.1, 0.2};
    DoubleVector values = world.EvaluateFormFactor(
        "conjugate", parameters, q
    );
    for (std::size_t i = 0; i < q.size(); ++i) {
        std::cout << q[i] << " " << values[i] << '\n';
    }
}
```

`World` takes ownership of the cloud pointer released by the `unique_ptr`.

## Expected result

The cloud reports two scatterers. The fragment and conjugate form factors are
one at q = 0 and finite at every supplied q. The conjugate includes numerical
cloud scattering, analytic polymer scattering, and their interference term.

For a real PDB file, use `parse_file`, define element rules for every retained
element, and select an attachment atom by serial number. See the maintained
[Crambin form factor](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/crambin_form_factor.py)
and [Crambin–polymer](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/crambin_polymer_form_factor.py)
workflows.

## Next steps

- [PDB Structures](PDB-Structures)
- [Debye Sphere Cloud](Subunit-Debye-Sphere-Cloud)
- [Python API Reference](Python-API-Reference)
- [C++ API Reference](Cpp-API-Reference)
