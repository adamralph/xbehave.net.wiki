A [bug](https://github.com/xbehave/xbehave.net/issues/87) has been raised for this.

Until this the bug is fixed (which should be soon), the workaround is to make the field which stores your fixture data `static`, e.g.:

```csharp
public class MyFeature : IUseFixture<MyFixture>
{
    public void SetFixture(MyFixture myFixture)
    {
        this.MyFixture = myFixture;
    }

    private static MyFixture MyFixture { get; set; }

    [Scenario]
    public void HostExistsForScenario()
    {
        "Given my fixture"
            .Given(() => { });

        "When..."
            .Then(() => ...);

        "Then..."
            .And(() => ...);
    }
}
```