# InputManager

***

## Referencing
InputManager acts as a singleton. You can reference the same InputManager regardless of where you're calling it from.
```c#
using SlipstreamEngine.InputManager;  
InputManager im = InputManager.GetInstance;
```
## Methods
| Method | Arguments | What it does |
|:----:|:-------:|:----------:|
| setWindow | (Window) | Sets the window object the InputManager will use|
| addAction | (Action) | Adds an action to be invoked when a key is pressed|
| removeAction | (int) | Removes the action found at the index|
| switchAction | (int, Action) | Removes the action at the index and adds the action |
| checkKey | (Keys) | Returns an int coresponding to the number pressed, arrow pressed [only up or down], and the escape key|