### Repos (3.2.1 and 3.2.2)
- [original branch: Falcor 3.2](https://github.com/NVIDIAGameWorks/Falcor/tree/f2b53b1bb9f8433f3c9e2570d2dc90dcd2440415): restricted to clone 
- 3.2.2.-> [AcceleratedStereoscopicRendering](https://github.com/cgthkoeln/AcceleratedStereoscopicRendering) 👍🏽 👍🏽 
  - need permission: https://github.com/cgthkoeln
- [ray-vr: 3.2.1](https://github.com/dsilvavinicius/ray-vr)
  - [Vinícius da Silva](https://dsilvavinicius.github.io/)
- [philcn](https://github.com/philcn/Falcor): no update other than 3.2.1
- [ppenenko](https://github.com/ppenenko/Falcor): no update other than 3.2.1

### other imp repos
- [5.2, restir-di, spatiotemporal importance resampling](https://github.com/karel-tomanec/Falcor-ReSTIR)
- [4.1 spatiotemporal reprojection](https://github.com/SvenHinze/SpatioTemporalReprojection)
- 4.0 OverVR(?, under develop, path tracer requires NVAPI) : https://github.com/virtuosgames/Falcor
- [4.0 says openvr](https://github.com/XiaohanCui/Falcor)
***
### Installation
* Download and Install [Windows 10 SDK, version 1809 (10.0.17763.0)](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive/) 👍🏽 
* Setting Up Debug Layers 👍🏽 , Falcor doesn’t support the DXR fallback layer __DX: debug vs Fallback layer?__
* From `Samples\Core\LearningWithEmbeddedPython\README.txt`, open `FalcorConfig.h` under modify
* Add the environment variable (not sure it is required after the new `packman` from `Falcor 8.0`
```
FALCOR_PYTHON_PATH  C:\Users\local-admin\AppData\Local\Programs\Python\Python312
FALCOR_PYBIND11_PATH C:\Users\local-admin\AppData\Local\Programs\Python\Python312\Lib\site-packages\torch\include\pybind11
```
* If error while running `.\update_dependencies.bat`
```
Processing project file 'D:\Falcor-3.2.1\dependencies.xml'
Package 'dxcompiler' at version '10.0.17763.0' is missing from local storage.
packman(ERROR): Unable to download file from 'https://d4i3qtqj3r0z5.cloudfront.net/dxcompiler%4010.0.17763.0' (server returned 403)
```

* replace existing packman with any latest Falcor version 
* run `packman update`
* then `.\update_dependencies.bat` again


```
// LOG: delete later (bm)
PS D:\Falcor-3.2.1> .\update_dependencies.bat
Package 'openvr' at version '1.0.14' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/openvr%401.0.14.7z (2.513 MiB)
100.00% (speed 33.7 mb/s)
Total of 0.63 seconds
Extracting: openvr@1.0.14.7z (2.513 MiB)

100% (speed 1.23 gb/s)
Total of 0.10 seconds
Output size: 14.78 MiB
Package successfully installed to C:\packman-repo\chk\openvr\1.0.14
Package 'assimp' at version '4.1.0' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/assimp%404.1.0.7z (1.344 MiB)
100.00% (speed 21.2 mb/s)
Total of 0.53 seconds
Extracting: assimp@4.1.0.7z (1.344 MiB)

100% (speed 672 mb/s)
Total of 0.07 seconds
Output size: 5.989 MiB
Package successfully installed to C:\packman-repo\chk\assimp\4.1.0
Package 'dear_imgui' at version '1.65' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/dear_imgui%401.65.7z (334.1 KiB)
100.00% (speed 7.85 mb/s)
Total of 0.35 seconds
Extracting: dear_imgui@1.65.7z (334.1 KiB)

100% (speed 540 mb/s)
Total of 0.03 seconds
Output size: 1.667 MiB
Package successfully installed to C:\packman-repo\chk\dear_imgui\1.65
Package 'glm' at version '0.9.9.2' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/glm%400.9.9.2.7z (149.8 KiB)
100.00% (speed 72.8 mb/s)
Total of 0.02 seconds
Extracting: glm@0.9.9.2.7z (149.8 KiB)

100% (speed 137 mb/s)
Total of 0.12 seconds
Output size: 1.914 MiB
Package successfully installed to C:\packman-repo\chk\glm\0.9.9.2
Package 'ffmpeg' at version '3.4.2' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/ffmpeg%403.4.2.7z (14.24 MiB)
100.00% (speed 8.48 mb/s)
Total of 14.09 seconds
Extracting: ffmpeg@3.4.2.7z (14.24 MiB)

100% (speed 1.06 gb/s)
Total of 0.53 seconds
Output size: 66.55 MiB
Package successfully installed to C:\packman-repo\chk\ffmpeg\3.4.2
Package 'freeimage' at version '3.17.0' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/freeimage%403.17.0.zip (2.201 MiB)
100.00% (speed 34.1 mb/s)
Total of 0.54 seconds
Extracting: freeimage@3.17.0.zip (6.372 MiB)
100.00% (speed 2.23 gb/s)
Total of 0.02 seconds
Package successfully installed to C:\packman-repo\chk\freeimage\3.17.0
Package 'vulkansdk' at version '1.1.82.1' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/vulkansdk%401.1.82.1.7z (221.2 KiB)
100.00% (speed 5.27 mb/s)
Total of 0.34 seconds
Extracting: vulkansdk@1.1.82.1.7z (221.2 KiB)

100% (speed 713 mb/s)
Total of 0.03 seconds
Output size: 2.559 MiB
Package successfully installed to C:\packman-repo\chk\vulkansdk\1.1.82.1
Package 'rapidjson' at version '1.1.0' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/rapidjson%401.1.0.7z (613.8 KiB)
100.00% (speed 13.8 mb/s)
Total of 0.36 seconds
Extracting: rapidjson@1.1.0.7z (613.8 KiB)

100% (speed 220 mb/s)
Total of 0.06 seconds
Output size: 1.514 MiB
Package successfully installed to C:\packman-repo\chk\rapidjson\1.1.0
Package 'slang' at version '0.11.21' is missing from local storage.
Downloading from https://objects.githubusercontent.com/github-production-release-asset-2e65be/93882897/97167200-1fd0-11e9-9625-a42a99509974?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=releaseassetproduction%2F20240911%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240911T084729Z&X-Amz-Expires=300&X-Amz-Signature=b5868e57251f43312378875f4dad935b1931fc84f47528244174d43f6bbb84ac&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=93882897&response-content-disposition=attachment%3B%20filename%3Dslang-0.11.21-win64.zip&response-content-type=application%2Foctet-stream (1.471 MiB)
100.00% (speed 159 mb/s)
Total of 0.08 seconds
Extracting: slang-0.11.21-win64.zip (3.987 MiB)
100.00% (speed 1.60 gb/s)
Total of 0.02 seconds
Package successfully installed to C:\packman-repo\chk\slang\0.11.21
Package 'glfw' at version '3.2.1' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/glfw%403.2.1.zip (163.0 KiB)
100.00% (speed 5.15 mb/s)
Total of 0.26 seconds
Extracting: glfw@3.2.1.zip (583.9 KiB)
100.00% (speed 1.20 gb/s)
Total of 0.00 seconds
Package successfully installed to C:\packman-repo\chk\glfw\3.2.1
Package 'falcor_media' at version '2.2.1' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/falcor_media%402.2.1.7z (72.39 MiB)
100.00% (speed 163 mb/s)
Total of 3.72 seconds
Extracting: falcor_media@2.2.1.7z (72.39 MiB)

100% (speed 1.16 gb/s)
Total of 0.66 seconds
Output size: 91.84 MiB
Package successfully installed to C:\packman-repo\chk\falcor_media\2.2.1
Package 'dxcompiler' at version '10.0.17763.0' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/dxcompiler%4010.0.17763.0.7z (3.486 MiB)
100.00% (speed 47.0 mb/s)
Total of 0.62 seconds
Extracting: dxcompiler@10.0.17763.0.7z (3.486 MiB)

100% (speed 985 mb/s)
Total of 0.11 seconds
Output size: 12.85 MiB
Package successfully installed to C:\packman-repo\chk\dxcompiler\10.0.17763.0
Package 'python' at version '3.7.0-windows-x64' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/python%403.7.0-windows-x64.7z (12.12 MiB)
100.00% (speed 110 mb/s)
Total of 0.92 seconds
Extracting: python@3.7.0-windows-x64.7z (12.12 MiB)

100% (speed 650 mb/s)
Total of 0.84 seconds
Output size: 64.99 MiB
Package successfully installed to C:\packman-repo\chk\python\3.7.0-windows-x64
Package 'pybind11' at version '2.2.4' is missing from local storage.
Downloading from https://d4i3qtqj3r0z5.cloudfront.net/pybind11%402.2.4.7z (432.8 KiB)
100.00% (speed 10.2 mb/s)
Total of 0.35 seconds
Extracting: pybind11@2.2.4.7z (432.8 KiB)

100% (speed 194 mb/s)
Total of 0.07 seconds
Output size: 1.702 MiB
Package successfully installed to C:\packman-repo\chk\pybind11\2.2.4
```

### Create a new example (under `Samples` folder)
1. .vcxproj: create `newProj` (Visual C++ Empty Project), add .h and .cpp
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


