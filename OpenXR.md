### [Render Runtime](https://hub.vive.com/storage/docs/en-us/RenderRuntime.html)
* Render runtime is a subsystem of `WVR runtime` and is primarily used to control the render thread and update the render target on the display. 
* The `render thread` deals with graphics context management, buffer/surface binding (unbinding), and rendering synchronization.
*  Render runtime is responsible for updating the `render target` to the display device. 
* It also handles visual experience improvement, distortion, and prediction after the content is generated from the game logic.
***

- OpenVR support is deprecated at Falcor4.2
- Integrating OpenXR with the NVIDIA Falcor Framework can enhance its capabilities by enabling cross-platform virtual reality (VR) and augmented reality (AR) support. 
- [OpenXR-SDK](https://github.com/KhronosGroup/OpenXR-SDK) 👎🏽 , used vcpkg 👍🏽 
```
// for openxr-sdk build
// 1.
git clone --recursive https://github.com/KhronosGroup/OpenXR-SDK
mkdir build\win64
cd build\win64
cmake -G "Visual Studio 17 Win64" ..\..
//VS2022 = 17, 2019=16
//2. open: build\win64\OPENXR.sln
//3. build Loader
```

```
// vcpkg, but did not use in falcor
    # this is heuristically generated, and may not be correct
    find_package(OpenXR CONFIG REQUIRED)
    target_link_libraries(main PRIVATE OpenXR::headers OpenXR::openxr_loader)
```




***
### Resources
* **[OpenXR-experiments](https://github.com/lewa-j/OpenXR-experiments)** 👍🏼 following 
  * [DX11-Oculus git sample](https://github.com/maluoi/OpenXRSamples/tree/master/SingleFileExample) 💯 👍🏼 
* [Blender Cycles OpenXR Developer Log](https://devtalk.blender.org/t/gsoc-2019-vr-support-through-openxr-weekly-reports/7665)

