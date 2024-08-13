### Falcor 7.0
* Real-time open-source rendering framework (DXR and VKR abstraction layer), targeted for rapid prototyping
* supports both rasterization and ray tracing
  * reusing the same resources btw. raster and raytracing (deferred/G-buffer) is possible
* Latest features: DLSS, RTXDI, NRD (denoiser), [RTX GI](https://github.com/NVIDIAGameWorks/RTXGI/tree/main)


### Render graph
* formed from a number of component renderpasses [ref.](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/tutorials/02-implementing-a-render-pass.md)
  * render scripts (creating `render graphs`, high-level scripting of Mogwai) 
* The sequence in which render passes are executed is critical because each pass often depends on the output of previous passes. This sequence is typically organized in a `directed acyclic graph (DAG)` known as a `Render Graph`.
*  render graph:    `Nodes` represent individual render passes. `Edges` represent dependencies between passes, indicating the flow of data from the output of one pass to the input of another.
* The render graph ensures that passes are executed in the correct order, respecting dependencies. For example, a lighting pass cannot run until the geometry pass has generated the necessary depth and color buffers.
- nodes (renderPasses), edges(dependencies)
- Render Graph: https://logins.github.io/graphics/2021/05/31/RenderGraphs.html#available-direct3d-tools


#### renderpass/ pass
* Developers can write renderpass to expand it (Falcor). 
  * Every [renderpass](https://www.programmersought.com/article/99568148034/) 
    * ~(**Falcor 4.4 does not have renderpass!**) includes:~
* Each render pass typically performs a specific task, such as shading, lighting, post-processing, or any other operation that manipulates the image or scene data before it is output to the screen.
* examples: geometry, shadow, lighting, post-process, final composition Pass
* inputs and outputs are normally textures or buffers
* Modularity and Reusability: designed to be modular

***    
### Questions
* Should it be the same name, e.g., HelloDXR.cpp/.h/.rt.slang/.ps.slang?
* There are two major points that need to be considered to **optimize renderpass** performance:
  1. **PASS input**, that defines in the `.cpp` file
  1. **PASS algorithm**, that defined in the `shader` file (`.slang`)
- [ ] how to edit and load scene (what .pyscene ?), 
- [ ] .fbx is working fine, but why .obj looks darker?
* VRS?
  * NVAPI backend, then why not VRS?

