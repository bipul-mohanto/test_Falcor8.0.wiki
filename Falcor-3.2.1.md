### Repos (3.2.1 and 3.2.2)
- [Original Falcor 3.2 branch](https://github.com/NVIDIAGameWorks/Falcor/tree/f2b53b1bb9f8433f3c9e2570d2dc90dcd2440415), Restricted to clone `git clone --recursive -b f2b53b1 https://github.com/NVIDIAGameWorks/Falcor.git`. zip is the only option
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

### Installation
* Download & Install [Windows 10 SDK, v1809 (10.0.17763.0)](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/) 👍🏽 
* Setting Up Debug Layers, Falcor doesn’t support the DXR fallback layer
  - __DX: debug vs Fallback layer?__
- open `FalcorConfig.h` and modify, manually `nvapi` enable and copy-paste
* Python: `Samples\Core\LearningWithEmbeddedPython\README.txt`
  * Add environment variable: (not sure it is required after the new `packman` from `Falcor 8.0`)
```
FALCOR_PYTHON_PATH  C:\Users\local-admin\AppData\Local\Programs\Python\Python312
FALCOR_PYBIND11_PATH C:\Users\local-admin\AppData\Local\Programs\Python\Python312\Lib\site-packages\torch\include\pybind11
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

### Create a new example (e.g., under `Samples` folder)
1. .vcxproj: create `newProj` (Visual C++ Empty Project)-> add `.h and .cpp`
1. Link to Falcor: right click -> open properties -> VC++ Directories -> Include Directories -> (add) `..\Framework\Source`
1. `FalcorSharedObjects.vcxproj` and `Falcor.vcxproj` as dependencies 
   - go: view -> other Windows -> Property Manager
   - right click: `newProj` -> Add Existing Property Sheet -> track `Falcor.props` (under `Framework\Source`)
1. `newProj` -> right click -> add reference -> (Projects) Falcor (select)
1. project properties -> Linker -> System -> SubSystem -> Change to `Windows (/SUBSYSTEM:WINDOWS)` (while `WinMain()` is used)
   - if `main()` then subsystem = `Console`
1. (if needed) Configuration Type: General -> Configuration Type -> `Application (.exe)`
1. (if needed) Properties -> Linked -> Input -> add (`FalcorSharedObjects.lib`)
1. Build using DebugD3D12 or ReleaseD3D12


