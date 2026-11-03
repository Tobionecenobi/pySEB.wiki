# InvisiblePoint

`InvisiblePoint` is a non-scattering, zero-size connector for star centers
and other junctions. It preserves the behavior previously called `Point`.

Its form factor and amplitudes are zero, its self phase factor is one, and all
internal mean-square distances are zero. It has no beta or structural parameters
and is omitted from subunit and pair counts. Its only reference is `point`.
The Python and C++ type strings are `InvisiblePoint` and `pyseb/InvisiblePoint`.

```python
graph = world.Add("InvisiblePoint", "core")
world.Link("GaussianPolymer", "arm1.end1", "core.point", "arm")
world.Link("GaussianPolymer", "arm2.end1", "core.point", "arm")
world.Add(graph, "two_arm_star")
```

For a point that contributes scattering, use [`Point`](Subunit-Point).
