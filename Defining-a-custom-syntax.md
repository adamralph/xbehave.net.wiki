Extending xBehave.net is very easy. It is itself an extension to xUnit.net and has been built with extensibility in mind.

For example, the default syntax in xBehave.net is `[Scenario]` and `x()` but this is easy to change. You can inherit from the `[Scenario]` attribute to provide your own alternative language for the 'scenario' concept. You can [[define a custom method|defining a custom step method]]) to replace `x()`.

E.g. adding xSpec style `[Spec]` and `Do`:

```csharp
namespace Widget.Specs
{
    using System;
    using FluentAssertions;
    using Xbehave;
    using Xbehave.Fluent;

    // custom syntax
    public class SpecAttribute : ScenarioAttribute
    {
    }

    public static class XSpecExtensions
    {
        public static IStep Do(this string text, Action body)
        {
            return text.x(body);
        }
    }

    // specs
    public class DescribeCalculator
    {
        [Spec]
        public void When1And2AreAdded(Calculator calculator, int answer)
        {
            "Establish a calculator"
                .Do(() => calculator = new Calculator());

            "Because I add 1 and 2 together"
                .Do(() => answer = calculator.Add(1, 2));

            "It answers 3"
                .Do(() => answer.Should().Be(3));
        }
    }

    // system under test
    public class Calculator
    {
        public int Add(int x, int y)
        {
            return x + y;
        }
    }
}
```

Note that to support [[object disposal]] and [[async steps]] you need to define overloads of each of your custom step methods as shown in [[defining a custom step method]].