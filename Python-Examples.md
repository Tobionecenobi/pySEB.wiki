# Python Examples

The maintained Python examples are distributed with the pySEB source under
[`pyseb/examples/python/`](https://github.com/Tobionecenobi/pySEB/tree/main/pyseb/examples/python).
They cover symbolic and numerical scattering workflows using the Python API.

## Run an example

Install pySEB from source in a virtual environment:

```bash
git clone https://github.com/Tobionecenobi/pySEB.git
cd pySEB
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Then run an example from the repository root:

```bash
python pyseb/examples/python/sympy_example.py
```

## Example index

| Example | Description |
| --- | --- |
| [sympy_example.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/sympy_example.py) | Builds a diblock copolymer and exports its form factor to SymPy, LaTeX, and C code. |
| [diblock_evaluation.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/diblock_evaluation.py) | Evaluates a diblock form factor over several q values. |
| [micelle_evaluation.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/micelle_evaluation.py) | Builds and evaluates a sphere-polymer micelle. |
| [nested_structures.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/nested_structures.py) | Creates reusable substructures and combines them into a nested model. |
| [figure13_star_chain.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/figure13_star_chain.py) | Recreates the Figure 13 chain of diblock-copolymer stars and plots its form factor. |
| [symbolic_backend.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/symbolic_backend.py) | Constructs expressions directly and converts them to SymPy and LaTeX. |
| [backend_simplification_comparison.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/backend_simplification_comparison.py) | Compares SymPy simplification of expressions exported by available backends. |
| [symbolic_integral.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/symbolic_integral.py) | Inspects and numerically evaluates symbolic integral terms. |
| [debye_sphere_cloud.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/debye_sphere_cloud.py) | Evaluates Debye scattering for a small cloud of finite spheres. |
| [crambin_form_factor.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/crambin_form_factor.py) | Downloads the 1CRN PDB structure and calculates an illustrative Debye form factor. |
| [crambin_polymer_form_factor.py](https://github.com/Tobionecenobi/pySEB/blob/main/pyseb/examples/python/crambin_polymer_form_factor.py) | Attaches an analytic Gaussian polymer to a numerical Crambin atom cloud. |

The standard installation includes NumPy, Matplotlib, and SymPy. The symbolic
integral example also requires SciPy:

```bash
python -m pip install scipy
```

The Crambin examples need network access to download the official 1CRN PDB
file. They verify its checksum and remove the temporary download after use.

## More Python documentation

- [Python usage and packaging](https://github.com/Tobionecenobi/pySEB/blob/main/docs/python.md)
- [Executable Quarto tutorial](https://github.com/Tobionecenobi/pySEB/blob/main/docs/tutorials/pyseb_tutorial.qmd)
- [Python smoke tests](https://github.com/Tobionecenobi/pySEB/tree/main/pyseb/tests/python)

Older Python scripts also remain in the top-level
[`Examples/`](https://github.com/Tobionecenobi/pySEB/tree/main/Examples)
directory for historical reference. Prefer the packaged examples indexed above
for the current API.
