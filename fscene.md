- ([Scene Graph](https://github.com/bipul-mohanto/fovtix/wiki/scene-and-render-graph), [SAS](https://github.com/bipul-mohanto/theory/wiki/Spatial-Acceleration-Structure), [BVH](https://github.com/bipul-mohanto/theory/wiki/BVH))

### Scene Description


### fscene
`.fscene` files (`.json` file format) is a model file in a format supported by `assimp`. It can potentially contain the data below. However, the format doesn’t have an explicit hierarchical structure, like nested nodes (e.g., a parent model with child components). Instead, it’s a flat, JSON-based format without strict parent-child relationships, making it closer to a `scene description` rather than a fully featured hierarchical scene graph (ai).

* mesh data, their materials, and animations
* light source data
* cameras
* light probes
* animation paths (for cameras, for example)
* Scene hierarchy

- `Falcor 4.0 Preview` Falcor scene files (.fscene) are deprecated. Cameras, lights, and animations can now be loaded from model files ((ref)[https://github.com/NVIDIAGameWorks/Falcor/releases?page=2]).
- 4.3

### Fbx with .fscene
- blender python script?
- autodesk?
- manual?