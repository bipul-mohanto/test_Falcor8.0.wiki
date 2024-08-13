* RT open-source rendering framework 
* DXR and VKR abstraction layer 
* targeted for rapid prototyping
* Falcorsupports both rasterization and ray tracing
  * reusing the same resources btw. raster and raytracing (G-buffer) is possible.
  * VRS? I know deferred shading is already supported
    * NVAPI backend, then why not VRS?


### Concepts
#### Render graph
* formed from a number of component renderpasses [ref.](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/tutorials/02-implementing-a-render-pass.md)
  * render scripts (creating `render graphs`, high-level scripting of Mogwai) 
* The sequence in which render passes are executed is critical because each pass often depends on the output of previous passes. This sequence is typically organized in a `directed acyclic graph (DAG)` known as a `Render Graph`.
*  render graph:    `Nodes` represent individual render passes. `Edges` represent dependencies between passes, indicating the flow of data from the output of one pass to the input of another.
* The render graph ensures that passes are executed in the correct order, respecting dependencies. For example, a lighting pass cannot run until the geometry pass has generated the necessary depth and color buffers.

#### renderpass
* Developers can write renderpass to expand it (Falcor). 
  * Every [renderpass](https://www.programmersought.com/article/99568148034/) 
    * ~(**Falcor 4.4 does not have renderpass!**) includes:~
* Each render pass typically performs a specific task, such as shading, lighting, post-processing, or any other operation that manipulates the image or scene data before it is output to the screen.
* examples: geometry, shadow, lighting, post-process, final composition Pass
* inputs and outputs are normally textures or buffers
* Modularity and Reusability: designed to be modular

***    

***
* `header`, `cpp`, `shader` file (`.slang/.hlsl`) 
* **Q:** What is `.ps.slang` and `.rt.slang`? pixel shading, ray tracing? what are the differences?
* Should it be the same name, e.g., HelloDXR.cpp/.h/.rt.slang/.ps.slang?

There are two major points that need to be considered to **optimize renderpass** performance:
1. **PASS input**, that defines in the `.cpp` file
1. **PASS algorithm**, that defined in the `shader` file (`.slang`)
***

### 1. BUILDING Falcor: CMAKE GUI 👎🏽 
### 1.1. Prerequisites (Compulsory)
  - Win10 v20H2 or newer
  - Visual Studio 2022 ~2019~
  - Windows 10 SDK Latest
  - RTX GPU and latest driver
  - `Developer mode enable` in Windows OS (search `For Developers` in windows)

### 1.2. Installation (Optional) 
1. Windows 10 Graphics Tools (to **run DX12 application with debug layer enabled**). Two ways to install it, 
    1. Check on the `windows` icon of your computer, then search `Manage Optional Features`. Search in the `Installed features` if you have already the `Graphics Tools`. If you don't have it, add on the `Add a feature` and search `Graphics tools`. If this does not work for you go to next option.
    1. Download an offline [package](https://docs.microsoft.com/en-us/windows-hardware/test/hlk/#supplemental-content-for-graphics-media-and-mean-time-between-failures-mtbf-tests) as `.zip` that matches the OS

1. NVAPI (~R470~ R535)
   - download the latest [NVAPI](https://developer.nvidia.com/gameworksdownload#?search=nvapi) as `.zip`
   - rename the folder name to `nvapi` and paste it to `C:\Falcor\Source\Externals\packman` 
     - I did not have the `packman` folder, so I created it
   - ~go to `C:\Falcor\Source\Falcor\Core`, open `FalcorConfig.h` and change `#define _ENABLE_NVAPI` 0 to 1~
1. [aftermath](https://developer.nvidia.com/nsight-aftermath) 2023.2.0.23219
   - download, unzip, rename to `aftermath` and paste in `C:\Users\local-admin\Desktop\Falcor\external\packman`
1. OptiX __7.3__
   - copy optix install folder and paste `packman\optix`
     - create include folder and add the files, except the internal folder
1. MDL_SDK: download the zip file, unzip, rename `mdl-sdk` and paste in `packman`   
1. CUDA support (`C:\Falcor\Source\Samples\CudaInterop\README.md`) -- **pending**
1. Microsoft DirectX 12 Agility SDK -- `packman/agility-sdk`


### 1.3. Run `setup_vs2022.bat`
   - The solution files are written to `build/windows-vs2022` and the binary output is located in `build/windows-vs2022/bin`
     - `Falcor.sln`

## 2. BUILDING Falcor: CMAKE CLI 👍🏽 👍🏽 👍🏽 
1. Open the CMD and run `cmake --preset windows-vs2022`
1. Run `setup_vs2022.bat`
1. Open `Falcor\build\windows-vs2022\Falcor.sln`
1. Build the solution

```js
// Before Optional Libraries Added
-- FALCOR_HAS_D3D12: TRUE
-- FALCOR_HAS_VULKAN: ON
-- FALCOR_HAS_AFTERMATH: OFF
-- FALCOR_HAS_NVAPI: OFF
-- FALCOR_HAS_PIX: ON
-- FALCOR_HAS_CUDA: ON
-- FALCOR_HAS_OPTIX: OFF
-- FALCOR_HAS_D3D12_AGILITY_SDK: ON
-- FALCOR_HAS_NRD: ON
-- FALCOR_HAS_DLSS: ON
-- FALCOR_HAS_NV_USD: ON
-- FALCOR_HAS_MDL_SDK: OFF
-- FALCOR_ENABLE_USD: ON
```

#### After Optional Library Added
* See the `CMakeLists.txt` for missing (optional) libraries
  * optix: see previous 1.2 (4)
  * aftermath: see previous 1.2 (3)
  * nvapi: see previous 1.2 (2)
  * mdl-sdk: see previous 1.2 (5)

```js
-- FALCOR_HAS_D3D12: TRUE
-- FALCOR_HAS_VULKAN: ON
-- FALCOR_HAS_AFTERMATH: ON
-- FALCOR_HAS_NVAPI: ON
-- FALCOR_HAS_PIX: ON
-- FALCOR_HAS_CUDA: ON
-- FALCOR_HAS_OPTIX: ON
-- FALCOR_HAS_D3D12_AGILITY_SDK: ON
-- FALCOR_HAS_NRD: ON
-- FALCOR_HAS_DLSS: ON
-- FALCOR_HAS_NV_USD: ON
-- FALCOR_HAS_MDL_SDK: ON
-- FALCOR_ENABLE_USD: ON
```




***
### Troubleshooting
- [x] ~tutorial series, Falcor 3.1.0, visual studo 2017 linking error~
- [ ] VS2022 Build error
- [x] support HLSL (yes)? or only Slang? Earlier versions, 3.1.0 seems like supported HLSL, what about v4.4?
- [ ] how to load scene (what .pyscene ?), .fbx is working fine, but why .obj looks darker?

---


### Resources
* [Falcor Home](https://developer.nvidia.com/falcor)
  - [git](https://github.com/NVIDIAGameWorks/Falcor)
* [Ray tracing gems ebook](https://library.oapen.org/bitstream/20.500.12657/22837/1/1007324.pdf)
* [OlD: Chris Wyman: Falcor 3.1.0 Tutorial Series: code does not work, but documentation is good](http://cwyman.org/code/dxrTutors/dxr_tutors.md.html) 👍🏽 
  * [ACM SIGGRAPH 2018](http://intro-to-dxr.cwyman.org/)
  * [DxrTutorials](https://github.com/NVIDIAGameWorks/DxrTutorials)
  * [GettingStartedWithRTXRayTracing-Github](https://github.com/NVIDIAGameWorks/GettingStartedWithRTXRayTracing)


***
### OpenXR
* OpenVR support is deprecated at Falcor4.2
* https://github.com/KhronosGroup/OpenXR-SDK


```
cmake -G "Visual Studio 17 2022" ..\..
```

* * see: https://github.com/bipul-mohanto/fovtix/wiki/OpenXR-Update


***
* DLSS
* RTXDI
* NRD
* [RTX GI](https://github.com/NVIDIAGameWorks/RTXGI/tree/main)

***
***

### Building
1. Open the CMD and run `cmake --preset windows-vs2022`
```
  "windows-vs2022"           - Windows VS2022
  "windows-ninja-msvc"       - Windows Ninja/MSVC
```
1. Run `setup_vs2022.bat`
1. Open `Falcor\build\windows-vs2022\Falcor.sln`
1. Build the solution

### How To Program?
`Render graph` is calling `render passes`
- Mogwai ( render graphs) run
- load script: (ctrl+o) -> `\tests\image_tests\renderpasses\graphs` (render passes)
- load scene: (ctrl+shift+o) -> `\media\Arcade\Arcade.pyscene`
- create a new renderpass library: cmd -> `make_new_render_pass.bat <name>` 

diff btw. renderpass library and sample application `tools/make_new_sample_app.bat <Name>`