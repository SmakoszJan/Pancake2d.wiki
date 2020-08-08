# pancake2d.window.Window class
This class is responsible for handling window<br>
The Window class, when initialized, needs width, height and caption. In some cases you may want to provide flags as well. Width and height should be integers and caption a string. Falgs table is optional - it tells pancake2d how the window should behave. Flags are strings. The first 3 letters are important. Rest of a flag is not read.
### Flags
- "res" - Short for "resizable". When given, window is resizable.
- "inv" - Short for "invisible". Provide it, when you want to make your window invisible. **Warning**: So far, there is no function, that would make the window visible

When the window is created, it's visible, but it's closed almost immediately after it's created (when the script ends). In order to keep it alive, you need to run `run()` on the object or create your own game loop (impossible so far).

## Usage
```python
width = 500
height = 500
caption = "This is caption"
wnd = pancake2d.window.Window(width, height, caption)

wnd.run()
```

### Result
![image](https://user-images.githubusercontent.com/54172508/89707488-b97f9e80-d96e-11ea-9345-d457abb4079f.png)

## Functions
* [close()](python-pancake2d.window.Window.close())
* [getHeight()](python-pancake2d.window.Window.getHeight())
* [getWidth()](python-pancake2d.window.Window.getWidth())
* [isFullscreen()](python-pancake2d.window.Window.isFullscreen())
* [run()](python-pancake2d.window.Window.run())
* [setFullscreen()](python-pancake2d.window.Window.setFullscreen())