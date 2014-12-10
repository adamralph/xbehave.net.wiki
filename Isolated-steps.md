*This feature has been removed in version 2.0.*

xBehave.net provides the ability for certain steps to be executed in isolation, so that any side effects which those steps produce do not affect any other steps.

E.g.
```csharp
[Scenario]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1"
        .f(() => x = 1);

    "And the number 2"
        .f(() => y = 2);

    "And a calculator"
        .f(() => calculator = new Calculator());

    "When I add the numbers together"
        .f(() => answer = calculator.Add(x, y));

    "Then the answer is one less than 4"
        .f(() => Assert.Equal(4, ++answer))
        .InIsolation();

    "And the answer is 3"
        .f(() => Assert.Equal(3, answer));
}
```

In this (somewhat contrived) example the "Then the answer is one less than 4" step mutates the `answer` variable by incrementing it, but because the step is executed in isolation, this side effect is not seen by the "And the answer is 3" step.

What is this sorcery? It's actually a rather brute force method. When xBehave.net sees an isolated step, it creates a separate execution context containing a copy of all preceding steps plus the isolated step, executes this context, and then continues executing the original context with the isolated step omitted.

The test output looks like this:

![xbehave.xunit.console.html.isolated.step.png](http://xbehave.github.io/img/xbehave.xunit.console.html.isolated.step.png)

The first context contains all steps up to and including the isolated step. The second context contains all the steps except the isolated step. The context number is indicated by the second number in the [[three part numeric|Running-scenarios#three-part-numeric]].