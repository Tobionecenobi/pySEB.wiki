# Contributing to pySEB

Contributions may improve the C++ core, symbolic backends, Python bindings,
subunits, validation data, examples, build support, or documentation.

## Before starting

For a substantial API, architecture, or scattering-model change, open an
[issue](https://github.com/Tobionecenobi/pySEB/issues) first. Describe the use
case, expected mathematical behavior, and how the result can be validated.

Read the guides relevant to the change:

- [Repository Architecture](Repository-Architecture)
- [Adding a Subunit](Adding-a-Subunit)
- [Testing and Validation](Testing-and-Validation)

## Fork and clone

Fork `Tobionecenobi/pySEB` on GitHub, then clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/pySEB.git
cd pySEB
git remote add upstream https://github.com/Tobionecenobi/pySEB.git
```

Create one focused branch for the change:

```bash
git fetch upstream
git switch -c feature/short-description upstream/main
```

## Develop and test

Keep commits focused and use descriptive commit messages. Before submitting a
pull request, run the checks that match the affected code.

Portable C++ build:

```bash
cmake -S . -B build-core -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_PYTHON=OFF \
  -DSEB_ENABLE_GINAC_BACKEND=OFF
cmake --build build-core
```

C++ tests:

```bash
cmake -S Tests -B Tests/build-ninja -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DSEB_BUILD_DIR="$PWD/build-core"
cmake --build Tests/build-ninja
ctest --test-dir Tests/build-ninja --output-on-failure
```

Python development and smoke tests:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
python -m unittest discover -s pyseb/tests/python
```

Documentation changes should render without errors:

```bash
quarto render docs
git diff --check
```

## Mathematical and physical changes

A new or modified scattering expression must include:

- the defining geometry, parameters, and reference points;
- a derivation or an authoritative literature reference;
- numerical validation over a useful q range;
- the q→0 normalization and Guinier behavior where applicable;
- backend-parity checks when the feature is symbolic;
- tests and documentation updated in the same pull request.

State units, normalization conventions, tolerances, and reference-data origins
explicitly. See [Testing and Validation](Testing-and-Validation) for the
acceptance approach.

## Submit a pull request

Push the branch to your fork:

```bash
git push -u origin feature/short-description
```

Open a pull request against `Tobionecenobi/pySEB:main`. Its description should
explain:

- what changed and why;
- which public behavior is affected;
- how the implementation was validated;
- which build configurations and platforms were tested;
- any limitations or follow-up work.

Reference related issues with `Fixes #number` when appropriate. Do not include
unrelated formatting or generated files in the same pull request.

## Review and recognition

Maintainers may request implementation, documentation, or validation changes.
Respond with additional commits so the discussion and test history remain
visible. Contributors are credited through the repository history and GitHub's
contributor list.

## Documentation-only contributions

Small corrections are welcome. Tutorial code must remain runnable, wiki links
must resolve, and Python/C++ examples should continue to use the same concepts
and terminology.

## Related pages

- [Project Status and Roadmap](Project-Status-and-Roadmap)
- [Adding a Subunit](Adding-a-Subunit)
- [Testing and Validation](Testing-and-Validation)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
