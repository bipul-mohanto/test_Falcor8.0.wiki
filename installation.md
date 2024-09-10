[Falcor Home](https://developer.nvidia.com/falcor), and [git](https://github.com/NVIDIAGameWorks/Falcor)

```
CMAKE_SYSTEM_VERSION="10.0.19041.0"
CXX compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.37.32822/bin/Hostx86/x64/cl.exe
C compiler: C:/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/MSVC/14.37.32822/bin/Hostx86/x64/cl.exe
CUDA compiler - C:/Program Files/NVIDIA GPU Computing Toolkit/CUDA/v12.1/bin/nvcc.exe
```

### Prerequisites (Compulsory)
  - Win10 v20H2 or newer
  - Visual Studio 2022 ~2019~
  - Windows 10 SDK Latest
  - RTX GPU and latest driver
  - `Developer mode enable` in Windows OS (search `For Developers` in windows)

### Installation (Optional Libraries) 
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
1. Microsoft DirectX 12 Agility SDK -- `packman/agility-sdk`
1. CUDA support ~(`C:\Falcor\Source\Samples\CudaInterop\README.md`)~ 

## BUILDING Falcor: CMAKE GUI is not recommended 👎🏽

*** 
## BUILDING: CMAKE CLI 👍🏽 👍🏽 👍🏽 

### Process 1 (MSVS)
1. Open the CMD and run `cmake --preset windows-vs2022`, I had some unexpected error with VS2017, therefore VS2019 or the latest recommended 
```
// if use visual studio 2022
  "windows-vs2022"           - Windows VS2022
// if use visual studio code
  "windows-ninja-msvc"       - Windows Ninja/MSVC
```
2. visual studio: Run `setup_vs2022.bat`; visual studio code: `setup.bat`
3. visual studio: Open `Falcor\build\windows-vs2022\Falcor.sln`; visual studio code: `...`
4. visual studio: Build the solution (two workflows: 1) Mogwei, 2) Samples); visual studio code: `...`

### Process 2 ((MSVS)untested)
1. bash script `./setup_vs2022.bat`
2. [Important] Before build the project, please change all the in each .vsxproj file, otherwise the building process will fail. And there is a quick way of doing this: use vscode to open the folder Falcor\build\windows-vs2022\Source and search for <TreatWarningAsError>true and replace them all with <TreatWarningAsError>false. ([ref](https://github.com/yijie21/Falcor-7.0-Tutorial))
3. `cmake --build build/windows-vs2022`

### Visual Studio code
1. run `setup.bat`
2. then `cmake --preset windows-ninja-msvc-d3d12`


***
#### After Optional Library Added
* See the `CMakeLists.txt` for missing (optional) libraries
  * optix: see previous  (4)
  * aftermath: see previous  (3)
  * nvapi: see previous (2)
  * mdl-sdk: see previous (5)
* If the Optional Libraries are appropriate: 

```diff 
- FALCOR_HAS_D3D12: TRUE
+ FALCOR_HAS_D3D12: TRUE
- FALCOR_HAS_VULKAN: ON
+ FALCOR_HAS_VULKAN: ON
- FALCOR_HAS_AFTERMATH: OFF
+ FALCOR_HAS_AFTERMATH: ON
- FALCOR_HAS_NVAPI: OFF
+ FALCOR_HAS_NVAPI: ON
- FALCOR_HAS_PIX: ON
+ FALCOR_HAS_PIX: ON
- FALCOR_HAS_CUDA: ON
+ FALCOR_HAS_CUDA: ON
- FALCOR_HAS_OPTIX: OFF
+ FALCOR_HAS_OPTIX: ON
- FALCOR_HAS_D3D12_AGILITY_SDK: ON
+ FALCOR_HAS_D3D12_AGILITY_SDK: ON
- FALCOR_HAS_NRD: ON
+ FALCOR_HAS_NRD: ON
- FALCOR_HAS_DLSS: ON
+ FALCOR_HAS_DLSS: ON
- FALCOR_HAS_NV_USD: ON
+ FALCOR_HAS_NV_USD: ON
- FALCOR_HAS_MDL_SDK: OFF
+ FALCOR_HAS_MDL_SDK: ON
- FALCOR_ENABLE_USD: ON
+ FALCOR_ENABLE_USD: ON
```
### New Resources
* [Falcor 7.0 Git](https://github.com/yijie21/Falcor-7.0-Tutorial)


### Old Resources (not recommended)
* [Ray tracing gems ebook (2019)](https://library.oapen.org/bitstream/20.500.12657/22837/1/1007324.pdf)
* [OlD: Chris Wyman: Falcor 3.1.0 Tutorial Series: code does not work, but documentation is good](http://cwyman.org/code/dxrTutors/dxr_tutors.md.html) 👍🏽 
  * [ACM SIGGRAPH 2018](http://intro-to-dxr.cwyman.org/)
* [DxrTutorials](https://github.com/NVIDIAGameWorks/DxrTutorials)
* [GettingStartedWithRTXRayTracing-Github](https://github.com/NVIDIAGameWorks/GettingStartedWithRTXRayTracing)


