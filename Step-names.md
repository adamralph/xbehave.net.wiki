`x`, `f` and `_` are interchangeable according to taste.

```csharp
"Given the number 1"
    .x(() => x = 1);

"And the number 2"
    .f(() => y = 2);

"And a calculator"
    ._(() => calculator = new Calculator());

...
```

You can take this a step further and [[define your own method|defining a custom step method]] or even [[define your own entire syntax|defining a custom syntax]].