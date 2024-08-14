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
```



### How To Program
Two workflows: 
1. Mogwai ( render graphs) run
  - `Render graph` is calling `renderpasses`
- load script: (ctrl+o) -> `\tests\image_tests\renderpasses\graphs` (render passes)
- load scene: (ctrl+shift+o) -> `\media\Arcade\Arcade.pyscene`
- create a new renderpass library: cmd -> `make_new_render_pass.bat <name>` 

2. sample application 
* `tools/make_new_sample_app.bat sample_application_name`


### diff. btw. mogwei and sample application