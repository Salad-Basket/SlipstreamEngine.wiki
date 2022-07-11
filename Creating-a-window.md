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