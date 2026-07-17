# Thin Rod

## 1. Purpose and geometry

`ThinRod` models an infinitesimally thin straight rod of length `L`.

## 2. API names

Python class and C++ class/type string: `ThinRod`.

## 3. Parameters

`L_<name-or-tag>` is the rod length; visible rods also use beta.

## 4. Reference points

Specific: `end1`, `middle`, `end2`. Distributed: `contour`.

## 5. Scattering and size quantities

Provides rod form factor, amplitudes, reference-pair phase factors, radius of
gyration, and mean-square distances.

## 6. Variables and equations

The natural variable is `x = q L`; the orientationally averaged expression uses
trigonometric and sine-integral functions.

## 7. Python example

```python
graph = world.Add("ThinRod", "rod1")
world.Link("ThinRod", "rod2.end1", "rod1.end2")
world.Add(graph, "rod_chain")
```

## 8. C++ example

```cpp
GraphID graph = world.Add("ThinRod", "rod1");
world.Link("ThinRod", "rod2.end1", "rod1.end2");
world.Add(graph, "rod_chain");
```

## 9. Validation

[Thin-rod validation data](https://github.com/Tobionecenobi/pySEB/tree/main/Examples/Validation/ThinRod)
cover its form factor, amplitudes, and phase factors.

## 10. Literature and examples

The implementation cites Neugebauer and Teixeira, Read, and McLeish. See the
[rod-chain C++ example](https://github.com/Tobionecenobi/pySEB/blob/main/Examples/Chain_Rod_end-to-end.cpp).
