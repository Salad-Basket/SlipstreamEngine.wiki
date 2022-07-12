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
