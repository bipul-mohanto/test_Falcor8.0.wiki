### Repos (3.2.1)
- [Original Falcor 3.2 branch](https://github.com/NVIDIAGameWorks/Falcor/tree/f2b53b1bb9f8433f3c9e2570d2dc90dcd2440415), Restricted to clone `git clone --recursive -b f2b53b1 https://github.com/NVIDIAGameWorks/Falcor.git`. zip is the only option
  - RELEASE: Jan 30, 2019, slang 0.11.21
- 3.2.1.-> [AcceleratedStereoscopicRendering](https://github.com/cgthkoeln/AcceleratedStereoscopicRendering) 👍🏽 👍🏽 
  - need permission: https://github.com/cgthkoeln
- [ray-vr: 3.2.1](https://github.com/dsilvavinicius/ray-vr)
  - [Vinícius da Silva](https://dsilvavinicius.github.io/)
<!--
-->

### Other repos
- [philcn](https://github.com/philcn/Falcor): no update other than 3.2.1
- [ppenenko](https://github.com/ppenenko/Falcor): no update other than 3.2.1
- [5.2, restir-di, spatiotemporal importance resampling](https://github.com/karel-tomanec/Falcor-ReSTIR)
- [4.1 spatiotemporal reprojection](https://github.com/SvenHinze/SpatioTemporalReprojection)
- 4.0 OverVR(?, under develop, path tracer requires NVAPI) : https://github.com/virtuosgames/Falcor
- [4.0 says openvr](https://github.com/XiaohanCui/Falcor)
***
### More Latest and Useful Resources
- [JP blog](https://shikihuiku-github-io.translate.goog/post/falcor_getting_started/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en)
- [JP blog](https://blog-udemegane-net.translate.goog/p/nvidia-falcor%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%A8writing-shader%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en)
- [JP](https://shikihuiku-github-io.translate.goog/post/falcor_getting_started/?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en)
- [Falcor 4.0 Development Snapshot](https://portrait.gitee.com/arthurduan/Falcor#shaders), use for 3.2.1 👍🏽 
- [Falcor 7.0 Git](https://github.com/yijie21/Falcor-7.0-Tutorial)
- [Falcor 4.0 some instructions](https://portrait.gitee.com/arthurduan/Falcor#shaders)
- ReSTIR
  - [3.1.0: Reservoir-based SpatioTemporal Importance Resampling](https://github.com/lindayukeyi/ReSTIR_DX12)

***
### Installation
* Download & Install [Windows 10 SDK, v1809 (10.0.17763.0)](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/) 👍🏽 
* Setting Up Debug Layers, Falcor doesn’t support the DXR fallback layer
  - __DX: debug vs Fallback layer?__
- open `FalcorConfig.h` and modify, manually `nvapi` enable and copy-paste
* Python: `Samples\Core\LearningWithEmbeddedPython\README.txt`
  * Add environment variable: (not sure it is required after the new `packman` from `Falcor 8.0`)
```
FALCOR_PYTHON_PATH  
C:\Users\local-admin\AppData\Local\Programs\Python\Python312
was: C:\packman-repo\chk\pybind11\2.2.4\include\pybind11
nw: D:\ray-vr\falcor\Framework\Externals\pybind11\include\pybind11

FALCOR_PYBIND11_PATH 
C:\Users\local-admin\AppData\Local\Programs\Python\Python312\Lib\site-packages\torch\include\pybind11
was: C:\packman-repo\python\3.10.5-1-windows-x86_64 
nw: D:\ray-vr\falcor\Framework\Externals\Python
```
* run `.\update_dependencies.bat` 👍🏽  
  * If error: 
```
Processing project file 'D:\Falcor-3.2.1\dependencies.xml'
Package 'dxcompiler' at version '10.0.17763.0' is missing from local storage.
packman(ERROR): Unable to download file from 'https://d4i3qtqj3r0z5.cloudfront.net/dxcompiler%4010.0.17763.0' (server returned 403)
```
* replace existing `packman` with the latest Falcor version 
  * then run `packman update`
  * then `.\update_dependencies.bat` again

# Create a new project (e.g., under `Samples` folder)
1. `.vcxproj`: create `newProj` (Visual C++ Empty Project)-> add `.h and .cpp`
1. Link to Falcor: right click -> open properties -> VC++ Directories -> Include Directories -> (add) `..\Framework\Source`
1. `FalcorSharedObjects.vcxproj` and `Falcor.vcxproj` as dependencies 
   - go: view -> other Windows -> Property Manager
   - right click: `newProj` -> Add Existing Property Sheet -> track `Falcor.props` (under `Framework\Source`)
1. `newProj` -> right click -> add reference -> (Projects) Falcor (select)
1. project properties -> Linker -> System -> SubSystem -> Change to `Windows (/SUBSYSTEM:WINDOWS)` (while `WinMain()` is used)
   - if `main()` then subsystem = `Console`
   - probably, `MSVCRT.lib (exe_main.obj)` error linked to this selection
1. (if needed) Configuration Type: General -> Configuration Type -> `Application (.exe)`
1. (if needed) Properties -> Linker -> Input -> add (`FalcorSharedObjects.lib`)
1. Build using DebugD3D12 or ReleaseD3D12


