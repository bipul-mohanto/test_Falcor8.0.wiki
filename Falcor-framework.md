* Real-time open-source rendering framework (DXR and VKR abstraction layer), targeted for rapid prototyping for researchers 
- Rasterization, deferred (G-buffer) rendering, ray tracing genre
- DXR abstraction: abstracts many common graphics operations, e.g., Unbiased path tracer, shader compilation, model loading, scene rendering, common rendering effects such as shadows and post-processing effects
- __Render Graph system__ -> render pass
- __Scene Graph__: Handles scene objects, including geometry, materials, cameras, lights, and more
- __Python scripting__
- The Latest version (mainly): RTX SDKs: DLSS, [RTX GI](https://github.com/NVIDIAGameWorks/RTXGI/tree/main), RTXDI, NRD (how to push on Falcor old version?)
- Multi-GPU Support (How?)
* P.S. OpenVR: version 3.2.1, version 4.0 onwards do not support VR ([ref](https://link.springer.com/content/pdf/10.1007/978-3-031-79212-0_4?pdf=chapter+toc)). 

***
### Framework Structure
```bash
// Falcor 8.0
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

# Two Main workflows (Falcor 8.0) 


### [Render Graphs](https://logins.github.io/graphics/2021/05/31/RenderGraphs.html#available-direct3d-tools): Theoretical Aspect
- render scripts (creating `render graph system`, high-level scripting of Mogwai) 
* Definitions 
  - Render Graph is formed from several components called `render passe` [ref.](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/tutorials/02-implementing-a-render-pass.md)
  - The sequence in which render passes are executed is critical because each `pass` often depends on the output of previous passes. This sequence is typically organized in a `directed acyclic graph (DAG)` known as a `Render Graph`.
  *  `Nodes` represent individual `render passes`. `Edges` (dependencies) represent dependencies between passes, indicating the flow of data from the output of one pass to the input of another.

* The render graph ensures that passes are executed in the correct order, respecting dependencies. e.g., a `light` pass cannot run until the geometry pass has generated the necessary depth and color buffers. Therefore, render graph is central to defining the rendering pipeline.


#### renderpass/ pass
* Developers can write renderpass to expand it (Falcor). 
  * Every [renderpass](https://www.programmersought.com/article/99568148034/) 
    * ~(**Falcor 4.4 does not have renderpass!**) includes:~
* Each render pass typically performs a specific task, such as shading, lighting, post-processing, or any other operation that manipulates the image or scene data before it is output to the screen.
* examples: geometry, shadow, lighting, post-process, final composition Pass
* inputs and outputs are normally textures or buffers
* Modularity and Reusability: designed to be modular


### 1. Render Graphs (Mogwai) 👍🏽 recommended (practical aspect)
- Mogwai runs renderGraphs (in Python using `Pybind11`)
  - __Source/Falcor/RenderGraph? Can I create new `RenderGraph`?__
  - `RenderGraph` contains `renderpasse`
- load script (renderpasses) first: (ctrl+O)  
  - `scripts` 👍🏽 
  - `\tests\image_tests\renderpasses\graphs` 👍🏽
  - but `\tests\image_tests\renderpasses\!graphs` (test_) not working 👎🏽 , why?
- load scene second: (ctrl+shift+O) -> `\media\Arcade\Arcade.pyscene`
- create a new `renderpass` library: 
  1. cmd -> `make_new_render_pass.bat test_name`
  2. ~~`Source/RenderPasses/CMakeLists.txt`, add `add_subdirectory(test_name)`~~, `Source/RenderPasses/CMakeLists.txt` automatically updated, rebuild `Mogwai`, new renderpass will be visible

```
Source\RenderPasses\test_name\CMakeLists.txt
Source\RenderPasses\test_name\test_name.cpp
Source\RenderPasses\test_name\test_name.h
```
   

### 2. Sample Applications (`Samples`)
- Renderer class is the bootstrapper for Falcor applications
- inherit from it and override its protected methods which serve as the callback functions
- ~~no ModelViewer sample~~
- `tools/make_new_sample_app.bat sample_application_name`, rebuild the solution, cmakelists.txt automatically updated


#### 2.1. shaderToy
*  Samples/ShaderToy project, the shader Samples/ShaderToy/Toy.ps.slang will be executed with the full-screen PixelShader pass
* Several states are created in the OnLoad initialization process, but they are all unnecessary. The only process actually required in the initialization process is the following single line.
```
// Load shaders
mpMainPass = FullScreenPass::create("Samples/ShaderToy/Toy.ps.slang");
```
* When drawing, onFrameRender simply sets the value of the Constant Buffer of the initialized mpMainPass and calls execute to draw.
```
mpMainPass["ToyCB"]["iResolution"] = float2(width, height);
mpMainPass["ToyCB"]["iGlobalTime"] = (float)gpFramework->getGlobalClock().getTime();
mpMainPass->execute(pRenderContext, pTargetFbo);
```
* In this way, using the FullScreenPass class makes it easy to build a full-screen PixelShader pass for use in post-processing, etc. In addition to FullScreenPass, Falcor also provides standard classes that call extremely basic Dispatch and Draw. T


### diff. btw. mogwei and sample application?

### More Latest and Useful Resources
- [JP blog](https://shikihuiku-github-io.translate.goog/post/falcor_getting_started/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en)
- [JP blog](https://blog-udemegane-net.translate.goog/p/nvidia-falcor%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%A8writing-shader%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en)
- [Falcor 4.0 Development Snapshot](https://portrait.gitee.com/arthurduan/Falcor#shaders), use for 3.2.1 👍🏽 


***
### Questions
* two major points need to be considered to **optimize renderpass** performance:
  1. **PASS input**, that defines in the `.cpp` file
  1. **PASS algorithm**, that defined in the `shader` file (`.slang`)
* how to edit and load scene (.pyscene ?), 
- [ ] .fbx is working fine, but why `.obj` look darker, why?

