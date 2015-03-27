xBehave.net provides an easy way to ensure an object implementing `IDisposable` is disposed after execution of a scenario.

This is done by simply calling the `Using()` extension method immediately after creation of the `IDisposable` object. The object is then registered by xBehave.net for disposal immediately after all the steps in the scenario have been executed. xBehave.net also guarantees disposal in the event of unhandled exceptions, rather like a C# `using { }` block.

E.g. let us imagine our `Calculator` is some bizarre steampunk museum piece which needs careful cooling down after usage and its `Dispose()` method does this for us.
```csharp
[Scenario]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1"
        .f(() => x = 1);

    "And the number 2"
        .f(() => y = 2);

    "And a calculator"
        .f(c => calculator = new Calculator().Using(c));

    "When I add the numbers together"
        .f(() => answer = calculator.Add(x, y));

    "Then the answer is 3"
        .f(() => Assert.Equal(3, answer));
}
```

`c` is a context object managed by xBehave.net. Simply pass it through to the `Using()` extension method.

### Deprecated overload

In xBehave.net 1.x, there is a parameterless overload of `Using()`. This has been deprecated and **should not be used**. The problem with this overload is that it works for the simple case, but for an `async` step, or a step with a [[Timeout|Timeouts]], disposal of the registered object **does not occur**.