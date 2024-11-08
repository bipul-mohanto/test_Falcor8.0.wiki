- ([Scene Graph](https://github.com/bipul-mohanto/fovtix/wiki/scene-and-render-graph), [SAS](https://github.com/bipul-mohanto/theory/wiki/Spatial-Acceleration-Structure), [BVH](https://github.com/bipul-mohanto/theory/wiki/BVH), [3d models and format](https://github.com/bipul-mohanto/fovtix/wiki/3D-Model-and-File-Format), [3d scene loader](https://github.com/bipul-mohanto/fovtix/wiki))

***
### Scene Description
- a flat, non-hierarchical representation that lists the elements within a scene (models, lights, materials, cameras, etc.) along with their properties, without enforcing a hierarchical or relational structure. 
- Scene descriptions are more about providing a list of items with attributes and less about managing how they relate to one another (ai)
- if scene description is so simple then why USD: https://openusd.org/docs/, OpenUSD are so popular instead of scenegraph? 
- nvidia USD: https://developer.nvidia.com/usd#section-usd-nim-microservices
- what are the popular formats of scene descriptor? 

(ai: doubt about the table).
<img width="973" alt="scene_des" src="https://github.com/user-attachments/assets/80477aff-713a-43cb-8d50-9f25d9d87fd6">

Resources: [scratchapixel](https://www.scratchapixel.com/lessons/3d-basic-rendering/rendering-3d-scene-overview/rendering-3d-scene.html)

### .fscene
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