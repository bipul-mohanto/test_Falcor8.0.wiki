```
FALCOR_PYBIND11_PATH
D:\ray-vr\falcor\Framework\Externals\pybind11\include\pybind11
FALCOR_PYTHON_PATH 
D:\ray-vr\falcor\Framework\Externals\Python
```
***
* python scripts have always been executed in the `embedded interpreter` in form of either render scripts (creating render graphs, high-level scripting of Mogwai) or through `.pyscene` files for scene construction.
* `.pyscene`: define scenes ( scene's objects, their properties, materials, lighting, and camera settings) in a Python-friendly format
* Python environment: Conda suggested ([miniconda 3.10](https://docs.anaconda.com/miniconda/miniconda-other-installer-links/) suggested, but I guess the latest Python (e.g., 3.12.1 on visual studio code will do the same job)
* diff python version: 
```
# Enable/disable using system Python distribution. This requires Python 3.7 to be available.
set(FALCOR_USE_SYSTEM_PYTHON ON CACHE BOOL "Use system Python distribution") #OFF
```


### Resources
* https://github.com/NVIDIAGameWorks/Falcor/blob/master/docs/falcor-in-python.md
