```cmake
mkdir build\win64
cd build\win64
cmake -G "Visual Studio 17 2022" -A x64 ..\.. 
//for .dll
 cmake -DDYNAMIC_LOADER=ON -G "Visual Studio 17 2022" -A x64 ..\..
```