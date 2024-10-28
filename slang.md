### slang
* extension of HLSL ([ref](https://blog-udemegane-net.translate.goog/p/nvidia-falcor%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%A8writing-shader%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en))
* co-developed with `path tracing research`, shader specialization, and designed for modern real-time rendering system
* production process (omniverse)
* APIs: VK, D3D12, D3D11, CUDA, OptiX (experimental)

#### Shader Files 
  * shader files should have a `.slang`, `.slangh`, `.hlsl`, or `.hlsli` extension
  * Headers with a `.h` should be used for `host-only` files
  * Headers that will be `shared` between host and shader files should use the `.slang` or `.slangh` extension
  * Falcor uses the Slang shading language and compiler. Users can write **HLSL/Slang shader** code in `.hlsl` or `.slang` files
  * it is customary to name it `<SHADER_NAME>.3d.slang`, e.g., `Wireframe.3d.slang`.  For HWRT shaders, it seems to be named <SHADER_NAME>.rt.slang

### Resources
* [github repo](https://github.com/shader-slang/slang) with [docs](https://github.com/shader-slang/slang/tree/master/docs), and [user's guide](https://shader-slang.com/slang/user-guide/)
* official slang syntax highlighter: https://marketplace.visualstudio.com/items?itemName=shader-slang.slang-vs-extension
  * unofficial [syntax highlighter](https://github.com/shader-slang/slang-vs-extension): vs2022 17.8 or later (do not use) 👎🏽 
* https://www.youtube.com/watch?v=DUOn9ek0bdI&ab_channel=Shader-Slang
