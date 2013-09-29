xBehave.net provides an easy way to ensure the execution of teardown code after execution of a scenario.

This is done by simply providing a teardown delegate to the `Teardown()` extension method. The teardown is then registered by xBehave.net for execution immediately after all the steps in the scenario have been executed. xBehave.net also guarantees execution of the teardown in the event of unhandled exceptions, rather like C# `try { } finally { }` blocks.

E.g. let us imagine our `Calculator` is some bizarre steampunk museum piece which needs careful cooling down after usage.
```csharp
[Scenario]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1"
        .Given(() => x = 1);

    "And the number 2"
        .And(() => y = 2);

    "And a calculator"
        .And(() => calculator = new Calculator())
        .Teardown(() => calculator.CoolDown());

    "When I add the numbers together"
        .When(() => answer = calculator.Add(x, y));

    "Then the answer is one less than 4"
        .Then(() => Assert.Equal(4, ++answer))
        .InIsolation();

    "Then the answer is 3"
        .Then(() => Assert.Equal(3, answer));
}
```