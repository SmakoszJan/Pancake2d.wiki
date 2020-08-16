# pancake2d.window.Window.isFullscreen()
This function checks whether window object is in fullscreen mode. It does't take any arguments and returns bool.

## Usage
```python
wnd = pancake2d.window.Window(100, 100, "Full")

print(wnd.isFullscreen())

wnd.setFullscreen(True)

print(wnd.isFullscreen())
```
### Result
```
False
True
```
