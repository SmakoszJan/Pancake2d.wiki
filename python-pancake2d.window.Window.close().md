# pancake2d.window.Window.close() function
This function closes the Window object. It doesn't take any arguments and doesn't return anything.

## Usage
```python
# Creating window with default arguments (500, 500, "Pancake2d project")
wnd = pancake2d.window.Window()

# ...

wnd.close()
```

**Warning**: There is a bug, that makes the function useless. When trying to use this, you will most likely get access violation error with weird address (like 0xFFFFFFFF) or WinError with strange code. This will get fixed soon.