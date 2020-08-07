# pancake2d.init()

This is the most important function of the entire engine. Since the engine is actually C++ and OpenGl code compiled into DLL and wrapped in python with ctypes, some functions must be set up before usage. This function sets DLL's functions' argtypes and restypes and loads the DLL, so the engine can use it. This function should be called only once, unless you are using pancake2d in seperate files by using the `import pancake2d` line in each of them.

## Usage
```python
import pancake2d # importing engine
pancake2d.init() # initializing pancake2d (should be called ASAP after import)
```