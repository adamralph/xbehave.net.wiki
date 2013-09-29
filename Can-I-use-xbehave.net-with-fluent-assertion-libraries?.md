Of course!

You can use any fluent assertion library you like with xBehave.net.

Our recommendation is [FluentAssertions](https://github.com/dennisdoomen/FluentAssertions).

E.g.
```csharp
using FluentAssertions;

public class CalculatorFeature
{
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

        "Then the answer is 3"
            .Then(() => answer.Should().Be(3));
    }
}
```