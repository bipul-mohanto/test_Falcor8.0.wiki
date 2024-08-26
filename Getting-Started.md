### Framework structure
```bash
├── Source
    ├── Falcor
    │   ├── Core
    |   |   ├── API
    |   |   ├── Pass
    |   |   └── ...
    |   ├── RenderGraph
    |   ├── Rendering
    |   ├── RenderPasses 💯 (for what?)
    |   ├── Scene
    |   ├── Testing
    |   └── Utils
    ├── Mogwai
    |   ├── Extensions
    ├── plugins
    |   └── Importers
    ├── RenderPasses 💯 💯 -> Follow this renderpass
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
    └── Tools 🔢 
        ├── FalcorTest
        ├── ImageCompare
        └── RenderGraphEditor
|
├── scripts 💯 💯  -> Follow this scripts
├── tools 🔢 
```



## Two main workflows 
### 1. Render Graphs (Mogwai) 
- recommended workflow   
- Mogwai runs renderGraphs
  - Source/Falcor/RenderGraph? Can I create new `RenderGraph`?
  - `RenderGraph` is calling `renderpasses`
- load script (renderpasses) first: (ctrl+o)  
  - `scripts` 👍🏽 
  - `\tests\image_tests\renderpasses\graphs` 👍🏽
  - but `\tests\image_tests\renderpasses\!graphs` (test_) not working 👎🏽 , why?
- load scene second: (ctrl+shift+o) -> `\media\Arcade\Arcade.pyscene`
- create a new `renderpass` library: 
  1. cmd -> `make_new_render_pass.bat test_name`
  2. ~~`Source/RenderPasses/CMakeLists.txt`, add `add_subdirectory(test_name)`~~, `Source/RenderPasses/CMakeLists.txt` automatically updated, rebuild `Mogwai`, new renderpass will be visible

```
Source\RenderPasses\test_name\CMakeLists.txt
Source\RenderPasses\test_name\test_name.cpp
Source\RenderPasses\test_name\test_name.h
// what about .slang naming?
```
   

***
### 2. Sample Applications (`Samples`)
- Renderer class is the bootstrapper for Falcor applications
- inherit from it and override its protected methods which serve as the callback functions
- ~no ModelViewer sample~
- `tools/make_new_sample_app.bat sample_application_name`, rebuild the solution, cmakelists.txt automatically updated


### diff. btw. mogwei and sample application