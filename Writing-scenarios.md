xBehave.net scenarios are very similar to [Cucumber](http://cukes.info/) scenarios.

The basic anatomy of a scenario is:

* A containing assembly
* A containing type (e.g. C# class)
* A scenario (e.g. C# method)
* Some steps (e.g. delegates defined inside a C# method)

A containing assembly contains the tests for the features or specs of your system under test (SUT).  E.g. if the library you want to test is named `Widgets`, you might create a library named `Widgets.Features` or `Widget.Specs` (see [[What kind of tests can I write using xBehave.net?]]). This is the equivalent of creating a test library using xUnit.net or NUnit. 

A containing type groups your scenarios together. E.g. if one of your features is a calculator, you might create a class named `CalculatorFeature`. This is the equivalent of creating a test class to contain a set of xUnit.net facts or NUnit tests.

The name of your scenario should describe it adequately. E.g. if you want to cover the scenario of adding numbers together with your calculator then you might name the scenario `Addition`.

The steps within a scenario contain the code which is executed during the scenario and typically defined using the vocabulary of [Gherkin](https://github.com/cucumber/cucumber/wiki/Gherkin).

Let's take a look at an example.
```csharp
namespace Widgets
{
    public class Calculator
    {
        public int Add(int x, int y)
        {
            return x + y;
        }
    }
}
```

```csharp
namespace Widgets.Features
{
    using FluentAssertions;
    using Xbehave;

    // In order to build complicated widgets
    // As a widget builder
    // I want a calculator for performing basic arithmetic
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
}
```
Let's examine this scenario bit by bit.

First of all we have our feature introduction:
```csharp
    // In order to build complicated widgets
    // As a widget builder
    // I want a calculator for performing basic arithmetic
    public class CalculatorFeature
```
As in [Cucumber](https://github.com/cucumber/cucumber/wiki/Feature-Introduction), this is free text which is not parsed. Its purpose is to describe the feature to the reader. The name of the feature is the class name, which is the equivalent of the first line of a Cucumber feature introduction.

Next we have the scenario name:
```csharp
        [Scenario]
        public void Addition(int x, int y, Calculator calculator, int answer)
```
The `[Scenario]` attribute marks the method as a scenario and is the equivalent of the xUnit.net `[Fact]` and NUNit `[Test]` attributes.