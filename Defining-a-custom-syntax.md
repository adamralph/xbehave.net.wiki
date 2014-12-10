Extending xBehave.net is very easy. It is itself an extension to xUnit.net and has been built with extensibility in mind.

For example, the default syntax in xBehave.net is `f()` but this is easy to change. You can of course use the [[_|The f and underscore methods]] method (or [[define a custom method|defining a custom step method]]) but you can also define your own entire syntax. E.g. you can even inherit from the `[Scenario]` attribute to provide your own alternative language for the 'scenario' concept.

E.g. adding xSpec style `Do` and a `[Spec]` attribute.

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
                .Do(() => calculator = new Calculator());

            "Because I add 1 and 2 together"
                .Do(() => answer = calculator.Add(1, 2));

            "It answers 3"
                .Do(() => answer.Should().Be(3));
        }
    }

    public class SpecAttribute : ScenarioAttribute
    {
    }

    public static class XSpecExtensions
    {
        public static IStep Do(this string text, Action body)
        {
            return text.f(body);
        }
    }
}
```

Note that to support [[object disposal]] and [[async steps]] you need to define overloads of each of your custom step methods as shown in [[defining a custom step method]].