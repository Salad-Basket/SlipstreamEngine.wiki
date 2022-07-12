# Tutorials

## Creating A Window
Creating a window is quite easy. Simply Declare you're using the namespace: <br />
`using SlipstreamEngine.Menus;` <br />
The window class is found in the menus folder, as it is a 'menu'. Next simply create a Window: <br />
`Window window = new Window();` <br />
The window is a winform so however you want to show the window you can, any of the following work, just have different use cases: <br />
`window.Show();` <br />
`window.ShowDialog();` <br />
`window.visible = true;` <br />
`Application.Run(window);` <br />
Since all three are winform functions and variables the pros and cons are easy enough to find that I don't have to explain them here. In order to actually 'render' anything, you need to call either: <br />
`window.Write({string});` or `window.WriteLine({string});` <br />
The only difference is WriteLine() appends a line break character at the end of the inputted string, this can be done manually as well.

## Creating A Menu
Creating a menu is just as easy as a window. The MainMenu class is located in the Menus namespace so we have to make sure were using that: <br />
`using SlipstreamEngine.Menus;` <br />
Next we need to create a new MainMenu object: <br />
`MainMenu mainMenu = new MainMenu("gameName");`  `public MainMenu(string gameName, bool centered = true, bool optionsMenu = false)` <br />
Centered is if you want to center your menu. OptionsMenu is if you want an options menu. <br />
MainMenu comes with a function called `displayMenu(Window window, Action playAction)` when called it will write the menu on the window provided. <br />
Make sure the InputManager window is set using: <br />
```
using SlipstreamEngine.InputManager;
InputManager im = InputManager.GetInstance;
im.setWindow(window);
```
