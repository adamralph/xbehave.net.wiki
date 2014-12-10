*This feature has been removed in version 2.0.*

xBehave.net provides the ability to specify a timeout for a given step.

If execution of the step takes longer than the specified timeout (in milliseconds) then the step fails.

E.g. let us imagine our `Calculator` is some steampunk museum piece and part of the upkeep is making sure it doesn't get too slow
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
        .f(() => answer = calculator.Add(x, y))
        .WithTimeout(1000);

    "Then the answer is 3"
        .f(() => Assert.Equal(3, answer));
}
```