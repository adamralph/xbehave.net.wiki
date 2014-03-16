xBehave.net provides the ability to define asynchronous steps using the `async` and `await` keywords.

```C#
[Scenario]
public void Addition(int x, int y, AsyncCalculator calculator, int answer)
{
    "Given the number 1"
        .Given(() => x = 1);

    "And the number 2"
        .And(() => y = 2);

    "And an asynchronous calculator"
        .And(() => calculator = new AsyncCalculator());

    "When I add the numbers together"
        .When(async () => answer = await calculator.Add(x, y));

    "Then the answer is 3"
        .Then(() => answer.Should().Be(3));
}
```