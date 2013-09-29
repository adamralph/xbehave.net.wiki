xBehave.net allows the passing of example values for the parameters in a scenario method.

This is equivalent to Cucumber's [Scenario Outlines](https://github.com/cucumber/cucumber/wiki/Scenario-Outlines) and works in a similar manner to xUnit.net's `[Theory]` attribute for data driven testing.

E.g.
```csharp
[Scenario]
[Example(1, 2, 3)]
[Example(2, 3, 5)]
public void Addition(int x, int y, int expectedAnswer, Calculator calculator, int answer)
{
    "Given the number {0}"
        .Given(() => { });

    "And the number {1}"
        .And(() => { });

    "And a calculator"
        .And(() => calculator = new Calculator());

    "When I add the numbers together"
        .When(() => answer = calculator.Add(x, y));

    "Then the answer is {2}"
        .Then(() => Assert.Equal(expectedAnswer, answer));
}
```
results in this output:
![xbehave.xunit.console.html.examples.png](http://xbehave.github.io/img/xbehave.xunit.console.html.examples.png)

There are few things to note here:
* Each parameter which does not have a corresponding example value (based purely on number of values/parameters) continues to have its default value passed (`null` for reference types and zero values for value types).
* You are not limited to using only the `[Example]` attribute for providing values. Any attribute which inherits from the xUnit.net `[InlineData]` attribute will also work, including xUnit.net's own `[ClassData]`, `[OleDbData]`, `[SqlServerData]`, `[ExcelData]` and `[PropertyData]`.
* Each `[Example]` effectively generates a new scenario, and the first number in the three part numeric shows the ordinal number of each scenario
* The example values can be injected into the step descriptions using the format `{n}` where `n` is the ordinal number of the example value.

Also note that the example values are included in the test output, between the scenario name and the three part numeric. If you are taking advantage of the ability to inject the example values into the step descriptions as in the above example, the extra rendering of the example values is redundant and can be omitted.

This is done by applying the attribute `[OmitArgumentsFromScenarioNames(true)]` to your scenario. Note that this attribute can be applied at the assembly, type or method level.

This results in much cleaner output:

![xbehave.xunit.console.html.examples.ommitted.png](http://xbehave.github.io/img/xbehave.xunit.console.html.examples.ommitted.png)