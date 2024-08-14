```bash
├── Source
    ├── Falcor
    │   ├── Core
    |   |   ├── API
    |   |   ├── Pass
    |   |   └── ...
    |   ├── RenderGraph
    |   ├── Rendering
    |   ├── RenderPasses
    |   ├── Scene
    |   ├── Testing
    |   └── Utils
    ├── Mogwai
    |   ├── Extensions
    ├── plugins
    |   └── Importers
    ├── RenderPasses **
    │   ├── PathTracer
    |   ├── WhittedRayTracer
    └── └── ...
    ├── Samples
    |   ├── CudaInterop
    |   ├── HelloDXR
    |   ├── MultiSampling
    |   ├── SampleAppTemplate
    |   ├── ShaderToy
    |   └── Visualization2D
    └── Tools
        ├── FalcorTest
        ├── ImageCompare
        └── RenderGraphEditor
├── scripts
```



### Two main workflows 
1. Mogwai 
- Source/Falcor/RenderGraph, Source/RenderPasses ?
- recommended workflow  
- Mogwai ( renderGraphs) run
  - `RenderGraph` is calling `renderpasses`
- load script: (ctrl+o) -> `\tests\image_tests\renderpasses\graphs` (render passes)
- load scene: (ctrl+shift+o) -> `\media\Arcade\Arcade.pyscene`
- create a new renderpass library: cmd -> `make_new_render_pass.bat <name>` 

2. sample applications (`Samples`)
- Renderer class is the bootstrapper for Falcor applications
- inherit from it and override its protected methods which serve as the callback functions
- ~no ModelViewer~ sample
- `tools/make_new_sample_app.bat sample_application_name`


### diff. btw. mogwei and sample application