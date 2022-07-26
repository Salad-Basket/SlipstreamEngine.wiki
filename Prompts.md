# Prompts

***

## Referencing
Prompt is a class and therefore must be created:
```c#
using SlipstreamEngine.Prompts;
Prompt prompt = new Prompt({string text}, {List<string> answers});
```
## Methods
| Method | Arguments | What it does |
|:----:|:-------:|:----------:|
| AddAnswer | (string) | Adds an answer to the list |
| GetFullString | N/A | Returns a string ready to print to the console |
| SetText | (string) | Sets the prompt text |