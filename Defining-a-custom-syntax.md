Extending xBehave.net is very easy. It is itself an extension to xUnit.net and has been built with extensibility in mind.

For example, the default syntax in xBehave.net is Given, When, Then but this is easy to change. You can of course use the [[f or _|The f and underscore methods]] methods (or [[define a custom method|defining a custom step method]]) but you can also define your own entire syntax. You can even inherit from the `[Scenario]` attribute to provide your own alternative language for the 'scenario' concept.

E.g. adding xSpec style `Establish`, `Because` and `It` methods and a `[Spec]` attribute.

```csharp
namespace Widget.Specs
{
    using System;
    using FluentAssertions;
    using Xbehave;
    using Xbehave.Fluent;

    public class Calculator
    {
        public int Add(int x, int y)
        {
            return x + y;
        }
    }

    public class DescribeCalculator
    {
        [Spec]
        public void When1And2AreAdded(Calculator calculator, int answer)
        {
            "Establish a calculator"
                .Establish(() => calculator = new Calculator());

            "Because I add 1 and 2 together"
                .Because(() => answer = calculator.Add(1, 2));

            "It answers 3"
                .It(() => answer.Should().Be(3));
        }
    }

    public class SpecAttribute : ScenarioAttribute
    {
    }

    public static class XSpecExtensions
    {
        public static IStep Establish(this string text, Action body)
        {
            return text.f(body);
        }

        public static IStep Because(this string text, Action body)
        {
            return text.f(body);
        }

        public static IStep It(this string text, Action body)
        {
            return text.f(body);
        }
    }
}
```

Note that to support [[object disposal]] and [[async steps]] you need to define overloads of each of your custom step methods as detailed in [[defining a custom step method]].