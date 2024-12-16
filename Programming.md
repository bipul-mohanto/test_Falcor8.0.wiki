### How to program:
- Option 1: Create a new sample application 👎🏽 
- Option 2: Create new renderPass (following) 👍🏽 

### Create new renderPass

1. Run: `tools -> make_new_render_pass.bat nameRenderPass` ( will create `nameRenderPass.h, nameRenderPass,cpp, CMakeLists.txt`
   - Location: `Falcor/Source/RenderPasses` (Compiled as shared libraries (plugins))
   - create a shader, e.g., `simpleShader.3d.slang` and add to `CMakeLists` (more see [cmake function](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/development/cmake.md))
1. build either `.\setup_vs2022.bat`, `cmake --build build/windows-vs2022` or from vs, build, rebuild.
1. [Yijie Deng](https://github.com/yijie21/Falcor-7.0-Tutorial?tab=readme-ov-file) mentioned edit `.vcxproj` like this:
```diff
- <TreatWarningAsError>true</TreatWarningAsError>
+ <TreatWarningAsError>false</TreatWarningAsError>
``` 
The `.vcxproj` can be found under `RenderPass/nameRenderPass.vcxprpoj`, as well as under other build folders, e.g., Falcor, Mogwai. Changing true to false, or just keeping as true is not making any difference for now. 

4. 

5. renderPass input: create a new python file with any random name (more [python scripting](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/tutorials/03-creating-and-editing-render-graphs.md), [for more renderPass](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/usage/scripting.md))
  - Render graph editor or, live editor (currently crashing)
  - [usage](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/usage/index.md)->[pathTracer](https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/usage/path-tracer.md) 👍🏽 


### Resources
* [Yijie Deng](https://github.com/yijie21/Falcor-7.0-Tutorial?tab=readme-ov-file)




