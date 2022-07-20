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
| AddAction | (Action) | Adds an action to be invoked when a key is pressed|
| CheckKey | (Keys) | Returns an int coresponding to the number pressed, arrow pressed [only up or down], and the escape key|
| RemoveAction | (int) | Removes the action found at the index|
| SetWindow | (Window) | Sets the window object the InputManager will use|
| SwitchAction | (int, Action) | Removes the action at the index and adds the action |