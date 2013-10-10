Like [Cucumber](https://github.com/cucumber/cucumber/wiki/Given-When-Then), xBehave.net does not make any distinction between Given, When, Then, And and But steps. It also makes no distinction between these and two other methods, `f` and `_`.

The `f` and `_` methods were added for two reasons:
* Less typing
* Custom vocabulary

(`f` and `_` are interchangeable according to taste).

E.g. instead of typing out the Given, When, And, Then longhand, you can just write:
```csharp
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
```

or instead of using Given, When, Then, you may choose to use another vocabulary, such as Arrange, Act, Assert (3A's)

```csharp
"Arrange 1"
    .f(() => x = 1);

"Arrange 2"
    .f(() => y = 2);

"Arrange calculator"
    .f(() => calculator = new Calculator());

"Act"
    .f(() => answer = calculator.Add(x, y));

"Assert"
    .f(() => Assert.Equal(3, answer));
```

or xSpec style:
```csharp
"Establish 1"
    .f(() => x = 1);

"Establish 2"
    .f(() => y = 2);

"Establish calculator"
    .f(() => calculator = new Calculator());

"Because I add the numbers together"
    .f(() => answer = calculator.Add(x, y));

"It answers 3"
    .f(() => Assert.Equal(3, answer));
```

You can also take this a step further and define your own syntax, see [[Extending xBehave.net]].

### Add your own method ###

If `f` and `_` are not to your taste, it's trivial to add your own synonym(s). E.g.

```csharp
public static class MyExtensions
{
    public static IStep x(this string text, Action body)
    {
        return text.f(body);
    }

    public static IStep ʃ(this string text, Action body)
    {
        return text.f(body);
    }

    public static IStep σʃσ(this string text, Action body)
    {
        return text.f(body);
    }

    public static IStep 梟(this string text, Action body)
    {
        return text.f(body);
    }

    public static IStep χ(this string text, Action body)
    {
        return text.f(body);
    }
}