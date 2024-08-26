- Handles both rasterization and ray tracing
- Abstracting many common graphics operations, such as shader compilation, model loading, and scene rendering
- DirectX Raytracing abstraction
- Render Graph system
- Python scripting
- Common rendering effects such as shadows and post-processing effects
- Unbiased path tracer
- Integration of various RTX SDKs: DLSS, RTXGI, RTXDI, NRD
* Real-time open-source rendering framework (DXR and VKR abstraction layer), targeted for rapid prototyping
* supports both rasterization and ray tracing
  * reusing the same resources btw. raster and raytracing (deferred/G-buffer) is possible
* Latest features: DLSS, RTXDI, NRD (denoiser), [RTX GI](https://github.com/NVIDIAGameWorks/RTXGI/tree/main)

***
### Questions
* Should it be the same name, e.g., HelloDXR.cpp/.h/.rt.slang/.ps.slang?
* There are two major points that need to be considered to **optimize renderpass** performance:
  1. **PASS input**, that defines in the `.cpp` file
  1. **PASS algorithm**, that defined in the `shader` file (`.slang`)
- [ ] how to edit and load scene (what .pyscene ?), 
- [ ] .fbx is working fine, but why .obj looks darker?

