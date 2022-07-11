Creating a window is quite easy. Simply Declare you're using the namespace:
`using SlipstreamEngine.Menus;`
The window class is found in the menus folder, as it is a 'menu'. Next simply create a Window:
`Window window = new Window();`
The window is a winform so however you want to show the window you can, any of the following work, just have different use cases:
`window.Show();`
`window.ShowDialog();`
`window.visible = true;`
Since all three are winform functions and variables the pros and cons are easy enough to find that I don't have to explain them here. In order to actually 'render' anything, you need to call either:
`window.Write({string});` or `window.WriteLine({string});`
The only difference is WriteLine() appends a line break character at the end of the inputted string, this can be done manually as well.