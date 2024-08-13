* Integrating OpenXR with the NVIDIA Falcor Framework can enhance its capabilities by enabling cross-platform virtual reality (VR) and augmented reality (AR) support. 

- [OpenXR-SDK](https://github.com/KhronosGroup/OpenXR-SDK)

```
git clone --recursive https://github.com/KhronosGroup/OpenXR-SDK
mkdir build\win64
cd build\win64
cmake -G "Visual Studio 17 Win64" ..\..
//VS2022 = 17, 2019=16
//open: build\win64\OPENXR.sln
// build Loader
```


```

    # this is heuristically generated, and may not be correct
    find_package(OpenXR CONFIG REQUIRED)
    target_link_libraries(main PRIVATE OpenXR::headers OpenXR::openxr_loader)
```