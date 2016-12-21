There's nothing special about an xBehave.net scenario with respect to debugging. You can use all your usual debugging tools, such as break points, stepping, etc.

However, it's important to remember that the execution of a scenario method only *defines* the steps in the scenario. The steps themselves are executed *after* the scenario method has exited.

### The incorrect way to debug

A common mistake is to put a break point on an entire step statement like so:

![image](https://cloud.githubusercontent.com/assets/677704/19700621/4e6432d6-9af8-11e6-9b2d-26d768db8477.png)

When you hit this break point, the values of `x` and `y` will be `0` because none of the steps have been executed yet, including the step you are attempting to debug:

![image](https://cloud.githubusercontent.com/assets/677704/19715754/ac477516-9b57-11e6-918a-07b14fa3c6ff.png)

### The correct way to debug

Put your break point on a statement in the *body* of a step like so:

![image](https://cloud.githubusercontent.com/assets/677704/19700637/64fa1a56-9af8-11e6-9828-ef28168027f1.png)

When you hit this break point, the values of `x` and `y` will be `1` and `2` because the previous steps have been executed, and the step you are attempting to debug is being executed:

![image](https://cloud.githubusercontent.com/assets/677704/19700712/af353f92-9af8-11e6-8af7-e92a8581a008.png)

### Source stepping

xBehave.net (version 2.2.0 onwards) supports source stepping via [SourceLink](https://ctaggart.github.io/SourceLink/). To set this up in Visual Studio, follow the [instructions](https://ctaggart.github.io/SourceLink/visualstudio.html).