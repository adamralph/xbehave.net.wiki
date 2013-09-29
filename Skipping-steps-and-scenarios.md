In the event you want to commit an unfinished scenario, in order to keep your test suite green, you may want to temporarily skip a step within a scenario:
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

    "Then the answer is 3"
        .Then(() => Assert.Equal(3, answer))
        .Skip("I've almost got this addition thing working, I just can't quite get the right numbers out.");
}
```
or perhaps things are so bad right now you need to temporarily skip an entire scenario:
```csharp
[Scenario(Skip = "I just can't work out this addition business yet, I'm getting exceptions thrown everywhere.")]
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

    "Then the answer is 3"
        .Then(() => Assert.Equal(3, answer));
}
```
