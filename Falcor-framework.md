* Real-time open-source rendering framework (DXR and VKR abstraction layer), targeted for rapid prototyping for researchers 
- Rasterization, deferred (G-buffer) rendering, ray tracing genre
- DXR abstraction: abstracts many common graphics operations, e.g., Unbiased path tracer, shader compilation, model loading, scene rendering, common rendering effects such as shadows and post-processing effects
- __Render Graph system__
- __Python scripting__
- Integration of RTX SDKs (features): DLSS, [RTX GI](https://github.com/NVIDIAGameWorks/RTXGI/tree/main), RTXDI, NRD
- Multi-GPU Support
* P.s. OpenVR: version 3.2.1, version 4.0 onwards do not support VR ([ref](https://link.springer.com/content/pdf/10.1007/978-3-031-79212-0_4?pdf=chapter+toc)). 

***
### Questions
* two major points need to be considered to **optimize renderpass** performance:
  1. **PASS input**, that defines in the `.cpp` file
  1. **PASS algorithm**, that defined in the `shader` file (`.slang`)
* how to edit and load scene (.pyscene ?), 
- [ ] .fbx is working fine, but why `.obj` look darker?

