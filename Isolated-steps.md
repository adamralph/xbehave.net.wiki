xBehave.net provides the ability for certain steps to be executed in isolation, so that any side effects which the produce do not affect any other steps.

E.g.
```csharp
[Scenario]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1"
        .Given(() => x = 1);

    "And the number 2"
        .And(() => y = 2);

    "And a calculator"
        .And(() => calculator = new Calculator());

    "When I add the numbers together"
        .When(() => answer = calculator.Add(x, y));

    "Then the answer is one less than 4"
        .Then(() => Assert.Equal(4, ++answer))
        .InIsolation();

    "And the answer is 3"
        .And(() => Assert.Equal(3, answer));
}
```

In this (somewhat contrived) example the "Then the answer is one less than 4" mutates the `answer` variable by incrementing it, but since the step is executed in isolation, the side effect is not seen by the "And the answer is 3" step.

What is this sorcery? It's actually a rather brute force method. When xBehave.net sees an isolated steo, it creates an isolated context containing a copy of all preceding steps plus the defined step, executes this context, and then continues executing the original context with the isolated step ommitted. I.e. an extra scenario is generated just for the isolated step, containing all steps up to and including the isolated step.

The test output looks like this:

![xbehave.xunit.console.html.isolated.step.png](http://xbehave.github.io/img/xbehave.xunit.console.html.isolated.step.png)

As you can see, the first context contains all steps up to and including the isolated step. The second context contains all the steps except the isolated step. The context number is indicated by the second number in the three part numeric.