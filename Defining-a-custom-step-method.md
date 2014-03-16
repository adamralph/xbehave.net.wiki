If the [[f and _|The-f-and-underscore-methods]] methods are not to your taste, it's trivial to define your own synonym(s). E.g.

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
```

Note that to support [[object disposal]] and [[async steps]] you need to provide overloads of your custom step method which accept `Action<IStepContext>`, `Func<Task>` and `Func<IStepContext, Task>`. E.g. the full set of custom step methods for `x` would be:

```csharp
public static class MyExtensions
{
    public static IStep x(this string text, Action body)
    {
        return text.f(body);
    }

    public static IStep x(this string text, Action<IStepContext> body)
    {
        return text.f(body);
    }

    public static IStep x(this string text, Func<Task> body)
    {
        return text.f(body);
    }

    public static IStep x(this string text, Func<IStepContext, Task> body)
    {
        return text.f(body);
    }
}
```