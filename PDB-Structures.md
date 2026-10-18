# PDB Structures

pySEB can parse PDB atom records, assign radius and beta values, convert the
atoms into a `DebyeSphereCloud`, and combine that numerical cloud with analytic
subunits.

For atomic SAXS weights, displaced solvent, and hydration shells, see
[Point Clouds and Hydration](Point-Clouds-and-Hydration). The simple profile
below assigns fixed weights; it does not automatically add these solvent terms.

## Pipeline

```text
PDBParser -> AtomRecord[] -> AtomParameterProfile -> AtomCloudBuilder
          -> DebyeSphereCloud -> World
```

## Units

PDB coordinates are normally in ångström. Supply radii in ångström and evaluate
q in inverse ångström. Beta values define the chosen illustrative or physical
contrast model.

## Parse options

```python
options = pyseb.StructureParseOptions()
options.model_number = 1
options.include_hetatm = True
options.include_water = False
options.include_hydrogen = False
options.alternate_locations = pyseb.AlternateLocationPolicy.Primary

atoms = pyseb.PDBParser().parse_file("protein.pdb", options)
```

`parse_string` accepts PDB text directly. `AlternateLocationPolicy.All` keeps
all alternate-location records.

## Parameter profile

```python
profile = pyseb.AtomParameterProfile()
profile.set_element("C", radius=1.70, beta=6.0)
profile.set_element("N", radius=1.55, beta=7.0)
profile.set_element("O", radius=1.52, beta=8.0)
profile.set_element("S", radius=1.80, beta=16.0)
```

`set_atom(residue_name, atom_name, radius, beta)` overrides an element rule for
a particular residue/atom pair. Every retained atom must resolve through the
profile.

## Build a cloud

The convenience loader performs parsing and construction:

```python
cloud = pyseb.StructureCloudLoader.load_pdb(
    "protein.pdb", profile, options
)
world = pyseb.World()
world.Add(cloud, "protein")
```

For separate stages:

```python
build = pyseb.AtomCloudBuildOptions()
build.scale_beta_by_occupancy = True
cloud = pyseb.AtomCloudBuilder.build(atoms, profile, build)
```

## Named atom references

Map a reference name to a PDB atom serial before building:

```python
build.reference_atom_serials = {"terminal": 327}
cloud = pyseb.AtomCloudBuilder.build(atoms, profile, build)
```

The resulting `protein.terminal` reference can be used in `Link`.

## Combine with an analytic subunit

```python
graph = world.Add(cloud, "protein")
world.Link(
    "GaussianPolymer",
    "polymer.end1",
    "protein.terminal",
)
world.Add(graph, "protein_polymer")
```

The same numerical traversal evaluates the cloud, polymer, and interference
terms of the combined structure.

## Evaluate

```python
q = [0.0, 0.01, 0.05, 0.1]
form_factor = world.EvaluateFormFactor("protein", {}, q)
rg2 = world.EvaluateRadiusOfGyration2("protein", {})
```

## Expected result

`scattererCount()` equals the number of retained, parameterized atoms. Form
factors and size quantities are finite, with q expressed in reciprocal
coordinate units.

## Next steps

- [Crambin form-factor example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/crambin_form_factor.py)
- [Mixed Crambin/polymer example](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/crambin_polymer_form_factor.py)
- [Numerical Subunits](Numerical-Subunits)
- [Debye Sphere Cloud](Subunit-Debye-Sphere-Cloud)
