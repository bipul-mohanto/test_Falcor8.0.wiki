- Handles rasterization, deferred rendering, ray tracing
- DX Raytracing abstraction: abstracts many common graphics operations, e.g., Unbiased path tracer, shader compilation, model loading, scene rendering, common rendering effects such as shadows and post-processing effects
- Render Graph system
- Python scripting
- Integration of various RTX SDKs: DLSS, RTXGI, RTXDI, NRD
* Real-time open-source rendering framework (DXR and VKR abstraction layer), targeted for rapid prototyping
* supports both rasterization and ray tracing
  * reusing the same resources btw. raster and raytracing (deferred/G-buffer) is possible
* Latest features: DLSS, RTXDI, NRD (denoiser), [RTX GI](https://github.com/NVIDIAGameWorks/RTXGI/tree/main)

* It is important to use version 3.2.1 because version 4.0 onwards do not support VR ([ref](https://link.springer.com/content/pdf/10.1007/978-3-031-79212-0_4?pdf=chapter+toc)). 

***
### Questions
* Should it be the same name, e.g., HelloDXR.cpp/.h/.rt.slang/.ps.slang?
* There are two major points that need to be considered to **optimize renderpass** performance:
  1. **PASS input**, that defines in the `.cpp` file
  1. **PASS algorithm**, that defined in the `shader` file (`.slang`)
- [ ] how to edit and load scene (what .pyscene ?), 
- [ ] .fbx is working fine, but why .obj looks darker?

