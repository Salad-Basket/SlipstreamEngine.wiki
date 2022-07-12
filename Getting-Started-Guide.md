# Getting Started Guide

***

## Creating A Window
Creating a window is quite easy. Simply Declare you're using the namespace: <br />
```c#
using SlipstreamEngine.Menus;
```
The window class is found in the menus folder, as it is a 'menu'. Next simply create a Window: <br />
```c#
Window window = new Window();
```
The window is a winform so however you want to show the window you can, any of the following work, just have different use cases: <br />
```c#
window.Show();  
window.ShowDialog();  
window.visible = true;  
Application.Run(window);
```
Since all three are winform functions and variables the pros and cons are easy enough to find that I don't have to explain them here. In order to actually 'render' anything, you need to call either: <br />
```c#
window.Write({string});
```
or
```c#
window.WriteLine({string});
```
The only difference is WriteLine() appends a line break character at the end of the inputted string, this can be done manually as well. <br />

***

## Creating A Menu
Creating a menu is just as easy as a window. The MainMenu class is located in the Menus namespace so we have to make sure were using that: <br />
```c#
using SlipstreamEngine.Menus;
```
Next we need to create a new MainMenu object: <br />
```c#
MainMenu mainMenu = new MainMenu("gameName");
``` 
```c#
public MainMenu(string gameName, bool centered = true, bool optionsMenu = false)
```
Centered is if you want to center your menu. OptionsMenu is if you want an options menu. <br />
MainMenu comes with a function called `displayMenu(Window window, Action playAction)` when called it will write the menu on the window provided. <br />
Make sure the InputManager window is set using: <br />
```c#
using SlipstreamEngine.InputManager;
InputManager im = InputManager.GetInstance;
im.setWindow(window);
```
