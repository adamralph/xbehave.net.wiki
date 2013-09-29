Like [Cucumber](https://github.com/cucumber/cucumber/wiki/Given-When-Then), xBehave.net does not make any distinction between Given, When, Then, And and But steps. It also makes no distinction between these and two other methods, `f` and `_`.

The `f` and `_` methods were added for two reasons:
* Less typing
* Custom vocabulary

(`f` and `_` are interchangeable according to taste).

E.g. instead of typing out the Given, When, And, Then longhand, you can just write:
```csharp
"Given a feature with a scenario with a single step which does not exceed it's timeout"
    .f(() => feature = typeof(StepFastEnough));

"When the test runner runs the feature"
    .f(() => results = TestRunner.Run(feature).ToArray());

"Then there should be one result"
    .f(() => results.Count().Should().Be(1));

"And the result should be a pass"
    .f(() => results.Should().ContainItemsAssignableTo<PassedResult>());
```

or instead of using Given, When, Then, you may choose to use another vocabulary, such as Arrange, Act, Assert (3A's)

```csharp
"Arrange"
    .f(() => feature = typeof(StepFastEnough));

"Act"
    .f(() => results = TestRunner.Run(feature).ToArray());

"Assert there should be one result"
    .f(() => results.Count().Should().Be(1));

"Assert the result should be a pass"
    .f(() => results.Should().ContainItemsAssignableTo<PassedResult>());
```

or xSpec style:
```csharp
"Establish a feature with a scenario with a single step which does not exceed it's timeout"
    ._(() => feature = typeof(StepFastEnough));

"Because the test runner runs the feature"
    ._(() => results = TestRunner.Run(feature).ToArray());

"It should have one result"
    ._(() => results.Count().Should().Be(1));

"It should be a pass"
    ._(() => results.Should().ContainItemsAssignableTo<PassedResult>());
```

You can also take this a step further and define your own syntax, see [[Extending xBehave.net]].