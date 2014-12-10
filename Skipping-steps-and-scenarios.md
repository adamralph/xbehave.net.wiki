In the event you want to commit an unfinished scenario, in order to keep your test suite green, you may want to temporarily skip a step within a scenario:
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
        .f(() => answer = calculator.Add(x, y));

    "Then the answer is 3"
        .f(() => Assert.Equal(3, answer))
        .Skip("I've almost got this addition thing working, I just can't quite get the right numbers out.");
}
```
or perhaps things are so bad right now you need to temporarily skip an entire scenario:
```csharp
[Scenario(Skip = "I just can't work out this addition business yet, I'm getting exceptions thrown everywhere.")]
public void Addition(int x, int y, Calculator calculator, int answer)
{
    "Given the number 1"
        .f(() => x = 1);

    "And the number 2"
        .f(() => y = 2);

    "And a calculator"
        .f(() => calculator = new Calculator());

    "When I add the numbers together"
        .f(() => answer = calculator.Add(x, y));

    "Then the answer is 3"
        .f(() => Assert.Equal(3, answer));
}
```
