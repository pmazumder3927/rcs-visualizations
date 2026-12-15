# rcs-visualizations

manim animations of the physics behind radar cross section and why stealth shapes look the way they do. they go with [nighthawk_rcs](https://github.com/pmazumder3927/nighthawk_rcs), which is the actual physical optics solver and optimizer.

### radar facets

![Radar facets, discretizing the body](docs/img/scene_5.gif)

physical optics turns a smooth body into a triangle mesh and computes scattering one facet at a time. a facet counts if the incident wave hits it (`-k_i · n > 0`), its contribution is the local surface current times the phase `exp(i k · r)`, and the phases are what make facets interfere. a sphere is an icosahedron with enough subdivisions.

### flat plate

![Specular reflection from a plate](docs/img/scene_1.gif)

a flat metal plate facing the radar is the worst case. every point reflects in phase, so it all adds up coherently and the return is huge (`σ ∝ A² / λ²`). tilt the plate and the spike goes somewhere else, which is the whole idea behind the f-117's facets.

### current on one facet

![Magnetic field on a single facet](docs/img/scene_2.gif)

on a single triangle, PO replaces the true surface current with `J_s ≈ 2 n × H_inc` (assuming a perfect conductor). the facet's scattered field is then an integral of that over its area.

### the sum

![Scattered-field equation](docs/img/scene_3.gif)

add up every lit facet, weighted by area `A_i`, current `J_{s,i}` and phase `e^{j k r_i}`, and you get the scattered field in the observer direction. that sum is what an RCS solver computes.

### destructive interference

![Incident and scattered wave vectors](docs/img/scene_4.gif)

move a vertex by `Δr` and that facet's contribution rotates around the unit circle. a shape optimizer looks for deformations that push contributions into opposition so the backscatter cancels.

### creeping waves

![Creeping waves on a sphere](docs/img/scene_6.gif)

PO only sees the lit side. real returns also include currents that creep around the shadowed side and re-radiate (the orange paths). on curved bodies that matters, and PO alone won't catch it.

## rendering

```bash
pip install -r requirements.txt

./render --list                  # registered scenes
./render all --parallel -q high  # everything
./render "Radar Facets" -q low   # one scene, quick
./render                         # interactive menu
```

output goes to `media/videos/<scene>/<resolution>/<Class>.mp4`. quality presets, speed tips and how to add a scene are in [`docs/rendering.md`](docs/rendering.md).

scenes in `scenes/registry.py`:

| name | class | |
|---|---|---|
| Radar Facets | `RadarFacetsVisualization` | faceted body, illumination, phase |
| Deformation Vectors | `DeformationVectorsVisualization` | per-vertex offsets changing the shape |
| Voxel Topology | `VoxelTopologyVisualization` | density-based topology optimization |
| Optimizer Comparison | `OptimizerComparisonVisualization` | gradient descent vs Adam on a loss surface |
| Creeping Waves Basic | `CreepingWavesVisualization` | basic creeping waves |
| Creeping Waves Enhanced | `CreepingWavesEnhanced` | longer creeping waves version |
| Topology Optimization | `TopOptRCS` | toy demo that shrinks the rear of a body |

MIT, see [LICENSE](LICENSE).
