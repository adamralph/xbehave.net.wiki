xBehave.net allows the addition of background steps, equivalent to Cucumber [Background](https://github.com/cucumber/cucumber/wiki/Background).

E.g.
```csharp
public class CalculatorFeature
{
    private Calculator calculator;

    [Background]
    public void Background()
    {
        "Given a calculator"
            .Given(() => this.calculator = new Calculator());
    }

    [Scenario]
    public void Addition(int x, int y, int answer)
    {
        "Given the number 1"
            .Given(() => x = 1);

        "And the number 2"
            .And(() => y = 2);

        "When I add the numbers together"
            .When(() => answer = calculator.Add(x, y));

        "Then the answer is 3"
            .Then(() => Assert.Equal(3, answer));
    }

    [Scenario]
    public void Multiplication(int x, int y, int answer)
    {
        "Given the number 2"
            .Given(() => x = 2);

        "And the number 3"
            .And(() => y = 3);

        "When I multiply the numbers together"
            .When(() => answer = calculator.Multiply(x, y));

        "Then the answer is 6"
            .Then(() => Assert.Equal(6, answer));
    }
}
```

The background method is executed exactly once before *each* scenario.

Any [[disposable objects|Object disposal]] or [[teardown|Teardown]] delegates registered in a background method are executed after the execution of *each* scenario.

For another example see the blog post ["New Background Attribute in xBehave.net 0.12.0"](http://adamralph.com/2012/07/28/new-background-attribute-in-xbehave-net-0-12-0/).